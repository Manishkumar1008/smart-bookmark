# Smart Bookmark

_Updated by humanize._

Smart Bookmark is a web app for saving and managing your favorite links. Users sign in with Google, add bookmarks (title + URL), and see them update in real time across every open browser tab or device.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 16 (App Router) with React 19 |
| Styling | Tailwind CSS 4 |
| Authentication | Supabase Auth (Google OAuth) |
| Database | Supabase Postgres (`bookmarks` table) |
| Real-time | Supabase Realtime (`postgres_changes`) |
| Supabase client | `@supabase/ssr` (`createBrowserClient`) |
| Hosting | Vercel |

## Project Structure

```text
app/
├── layout.tsx                  # Root layout (fonts, global CSS)
├── page.tsx                    # Landing / login page ("/")
├── globals.css                 # Global styles (Tailwind)
├── lib/
│   └── supabaseClient.js       # getSupabase() – browser Supabase client factory
├── dashboard/
│   ├── page.js                 # Server wrapper, forced dynamic rendering ("/dashboard")
│   └── DashboardClient.js      # Client component: auth guard, data fetch, realtime, logout
└── components/
    ├── AddBookmark.jsx         # Form to validate and insert a bookmark
    ├── BookmarkList.jsx        # Renders bookmarks, handles delete
    └── Navbar.jsx              # Currently empty (not used)
```

## Application Flow

### 1. High-level flow

```mermaid
flowchart TD
    A["`User opens the app at /`"] --> B{"`Already signed in?`"}
    B -- Yes --> D["`Redirect to /dashboard`"]
    B -- No --> C["`Click Continue with Google`"]
    C --> E["`Supabase redirects to Google OAuth`"]
    E --> F["`User selects a Google account`"]
    F --> G["`Google returns to Supabase, session is created`"]
    G --> D
    D --> H{"`Valid session?`"}
    H -- No --> A
    H -- Yes --> I["`Fetch user's bookmarks`"]
    I --> J["`Subscribe to realtime changes`"]
    J --> K["`Add, view, or delete bookmarks`"]
    K --> L["`Logout`"]
    L --> A
```

### 2. Step-by-step

#### Step 1 – Landing page (`app/page.tsx`)

1. On mount, the page calls `supabase.auth.getUser()`.
2. If a user session already exists, the browser is sent straight to `/dashboard`.
3. Otherwise, the "Continue with Google" button is shown.
4. Clicking it calls `supabase.auth.signInWithOAuth` with:
   - `provider: "google"`
   - `redirectTo: window.location.origin + "/dashboard"` – works in both local and production environments
   - `queryParams: { prompt: "select_account" }` – always lets the user choose a Google account

#### Step 2 – Google OAuth

```mermaid
sequenceDiagram
    actor U as User
    participant App as Next.js App
    participant SB as Supabase Auth
    participant G as Google

    U->>App: Click "Continue with Google"
    App->>SB: signInWithOAuth(google, redirectTo=/dashboard)
    SB->>G: Redirect to Google consent screen
    U->>G: Select account and approve
    G->>SB: Return authorization result
    SB->>App: Redirect to /dashboard with session
```

The Supabase project must list the app's production URL as the **Site URL** and include `<origin>/dashboard` in the **Redirect URLs**.

#### Step 3 – Dashboard (`app/dashboard/page.js` and `DashboardClient.js`)

- `page.js` exports `dynamic = "force-dynamic"` so the page is rendered on demand and never prerendered at build time (it depends on client-side auth). It simply renders `DashboardClient`.
- `DashboardClient.js` is a client component that runs two effects:

**Effect 1 – Auth guard**

1. Calls `supabase.auth.getUser()`.
2. No user: redirects to `/`.
3. User found: stores it in state and hides the "Loading..." screen.

**Effect 2 – Initial load and realtime (runs once the user is known)**

1. Fetches the user's bookmarks:
   `select * from bookmarks where user_id = <user.id> order by created_at desc`.
2. Opens a realtime channel `bookmarks-realtime` listening to `postgres_changes` on `public.bookmarks`, filtered by `user_id=eq.<user.id>`, and updates local state:

| Event | State update |
| --- | --- |
| `INSERT` | Prepend `payload.new` to the list |
| `UPDATE` | Replace the item whose `id` matches `payload.new.id` |
| `DELETE` | Remove the item whose `id` matches `payload.old.id` |

3. On unmount (or user change) the channel is removed with `supabase.removeChannel`.

The page then renders a header (app title, user email, **Logout** button), the **AddBookmark** form, and the **BookmarkList**.

#### Step 4 – Adding a bookmark (`AddBookmark.jsx`)

```mermaid
flowchart TD
    A["`User enters Title and URL`"] --> B{"`Title and URL non-empty?`"}
    B -- No --> X1["`Add button disabled / error: Title and URL cannot be empty`"]
    B -- Yes --> C{"`URL starts with http:// or https://?`"}
    C -- No --> X2["`Error: URL must start with http:// or https://`"]
    C -- Yes --> D["`Insert row into bookmarks: title, url, user_id`"]
    D --> E["`Clear the form`"]
    D --> F["`Supabase Realtime emits INSERT`"]
    F --> G["`All open sessions of this user add the bookmark to the list`"]
```

The component does not update the list directly. The new row appears through the realtime `INSERT` event, which keeps every tab in sync and avoids duplicate entries.

#### Step 5 – Viewing and deleting bookmarks (`BookmarkList.jsx`)

- With no bookmarks, it shows "No bookmarks yet."
- Otherwise each bookmark is a link (opens in a new tab with `rel="noopener noreferrer"`) plus a **Delete** button.
- Delete runs `delete from bookmarks where id = <id>`. The realtime `DELETE` event then removes the item from the list in all open tabs.

#### Step 6 – Logout

The **Logout** button calls `supabase.auth.signOut()` and redirects to `/`.

### 3. Real-time sync across tabs

```mermaid
sequenceDiagram
    participant T1 as Browser Tab 1
    participant DB as Supabase Postgres + Realtime
    participant T2 as Browser Tab 2

    T1->>DB: insert into bookmarks
    DB-->>T1: postgres_changes INSERT
    DB-->>T2: postgres_changes INSERT
    T1->>T1: Prepend bookmark to list
    T2->>T2: Prepend bookmark to list
```

## Data Model

The app reads and writes a single table, `public.bookmarks`. Based on the code, it uses these columns:

| Column | Description |
| --- | --- |
| `id` | Unique bookmark ID (used as the React key and for delete) |
| `title` | Display title |
| `url` | Link target |
| `user_id` | Owner (the authenticated Supabase user's ID) |
| `created_at` | Timestamp used for sorting (newest first) |

For realtime to work, the table must be added to the `supabase_realtime` publication.

## Getting Started

### Prerequisites

- Node.js 20+
- A Supabase project with:
  - Google provider enabled under Authentication
  - A `bookmarks` table (see Data Model) with Realtime enabled
  - Site URL and Redirect URLs configured (for example `http://localhost:3000/dashboard` for local development)

### Environment variables

Create a `.env.local` file in the project root:

```env
NEXT_PUBLIC_SUPABASE_URL=<your-supabase-project-url>
NEXT_PUBLIC_SUPABASE_ANON_KEY=<your-supabase-anon-key>
```

When deploying to Vercel, add the same two variables in the Vercel project settings.

### Run locally

```bash
npm install
npm run dev
```

Open <http://localhost:3000>.

### Scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm start` | Start the production server |
| `npm run lint` | Run ESLint |

## Troubleshooting and Lessons Learned

Issues encountered during development and deployment, and how they were resolved:

1. **OAuth redirected to `http://localhost:3000` after deploying to Vercel** (`ERR_CONNECTION_REFUSED`).
   The redirect URL was hardcoded for local development. It is now set dynamically with `window.location.origin + "/dashboard"`, and the Site URL and Redirect URLs are configured in the Supabase Authentication settings.

2. **Vercel build failed: Supabase URL and API key are required.**
   The environment variables were missing in Vercel. Adding `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` in the Vercel project settings and redeploying fixed it.

3. **Next.js prerendering errors on the dashboard.**
   The dashboard relies on authentication and client-side Supabase logic, but Next.js tried to prerender it statically. Forcing dynamic rendering (`export const dynamic = "force-dynamic"`) makes it render on demand instead of at build time.

4. **Realtime updates did not appear across multiple tabs.**
   Fixed by enabling Realtime for the `bookmarks` table in Supabase, adding it to the `supabase_realtime` publication, and implementing a proper `postgres_changes` listener in the dashboard component.

5. **React duplicate key error during realtime updates.**
   Caused by improper state handling. It was fixed by managing `INSERT` and `DELETE` events correctly: the list is changed only through realtime events, not also directly after the insert or delete call.
