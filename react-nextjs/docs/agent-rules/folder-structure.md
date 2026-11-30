# Project Folder Structure Rules

Follow this directory layout whenever creating or organizing files across the project. Keep all main code folders directly at the project root (no `src/` prefix).

---

## 1. Directory Structure

```text
project-root/
├── .env.example
├── .env.local
├── app/                        # Next.js App Router pages, layouts, and API routes
│   ├── layout.tsx              # Root layout (<html>, <body>, global styles/providers)
│   ├── globals.css
│   ├── (public)/               # Openly accessible pages (e.g., /, /about-us, /pricing)
│   │   ├── layout.tsx          # Public site layout (header, footer)
│   │   ├── page.tsx
│   │   └── about-us/
│   │       └── page.tsx
│   ├── (auth)/                 # Authentication flow pages (e.g., /login, /register)
│   │   ├── layout.tsx          # Minimal auth layout
│   │   └── login/
│   │       └── page.tsx
│   ├── (protected)/            # Authenticated pages only (e.g., /dashboard, /settings)
│   │   ├── layout.tsx          # Authenticated shell + server-side auth guard
│   │   └── dashboard/
│   │       └── page.tsx
│   └── api/                    # API endpoints (see api-routes.md)
│       └── ...
├── components/                 # Reusable React .tsx components (see react-components.md)
│   └── index.ts
├── data/                       # Static .ts (preferred) or .json data files (see data-files.md)
├── public/                     # Static media served from "/" (see public-assets.md)
│   ├── images/
│   └── videos/
├── types/                      # Shared TypeScript types (see typescript-types.md)
│   ├── data/                   # Types backing files in data/
│   └── index.ts
└── utils/                      # Focused, single-purpose utility functions (see utils.md)
```

---

## 2. Folder Responsibilities

- **`app/(public)/`**: Openly accessible pages (landing page, marketing pages, about page, etc.) and their shared public layout.
- **`app/(auth)/`**: Unauthenticated authentication flow pages (`/login`, `/register`, `/forgot-password`) using a minimal layout and redirecting already-authenticated users away.
- **`app/(protected)/`**: Pages that require a logged-in user (dashboard, account settings, etc.).
  - **Security note**: Next.js route groups are organizational and layout boundaries only — they do **not** enforce authentication on their own. Always enforce real auth checks in server-side layout/page guards and middleware/proxy.
- **`app/api/`**: API route handlers following [api-routes.md](./api-routes.md).
- **`components/`**: Reusable `.tsx` component files used across pages, following [react-components.md](./react-components.md).
- **`data/`**: Static `.ts` (preferred) or `.json` files holding data used on pages or queried by API endpoints, following [data-files.md](./data-files.md).
- **`public/`**: Static images and videos served from `/`, following [public-assets.md](./public-assets.md).
- **`types/`**: Shared TypeScript types (including `types/data/` for data models), following [typescript-types.md](./typescript-types.md).
- **`utils/`**: Focused, single-purpose reusable functions used throughout the application, following [utils.md](./utils.md).
- **`.env.local` & `.env.example`**: Root environment files following [environment.md](./environment.md).

---

## 3. Route Group Rules (Next.js App Router)

- Route groups (`(folder)`) organize routes and layouts without affecting the URL path (e.g., `app/(public)/about-us/page.tsx` resolves to `/about-us`).
- Never define conflicting URL paths across different route groups (for example, do not define `page.tsx` for `/` in two separate route groups).
- Keep a single root `app/layout.tsx` containing `<html>` and `<body>`, and use nested `layout.tsx` files inside `(public)`, `(auth)`, and `(protected)` for section-specific UI shells.

---

## 4. Optional Folders

- Optional root folders such as `hooks/` (shared custom React hooks) or `lib/` (third-party SDK clients, database clients, or auth configuration) may be added only when the project requires them.

---

## Verification Checklist

Before finishing any task involving new files or routes, verify:

- [ ] No `src/` directory prefix is used; top-level folders live directly at the project root.
- [ ] Every new file is placed in the folder matching its responsibility (`app/`, `components/`, `data/`, `public/`, `types/`, or `utils/`).
- [ ] Pages are placed in the correct route group (`(public)`, `(auth)`, or `(protected)`).
- [ ] Routes inside `(protected)` enforce actual server-side authentication rather than relying solely on folder placement.
- [ ] Each folder follows its corresponding rule specification in `docs/agent-rules/`.

