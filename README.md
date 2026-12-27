# Aegis Web

English | [한국어](./README-ko_kr.md)

Aegis Web is the membership and study group platform for **Aegis**, Dankook University's software development and security club. Students can join the club, find a study group and check in at each session. Group leaders use the same site to review applications and track attendance.

[Visit dkuaegis.org](https://dkuaegis.org/) · [Engineering decisions](#engineering-decisions) · [Local development](#local-development)

![Aegis home page with links to join the club and read the FAQ](docs/screenshots/home-en.webp)

## Member experience

The site is available in English and Korean. The mobile screenshots below use sample data so you can explore the member experience without signing in.

| Membership | Study groups | My page |
| :---: | :---: | :---: |
| <img src="docs/screenshots/join-en.webp" width="270" alt="Step three of five, with a selected referral source and a reason for joining"> | <img src="docs/screenshots/study-en.webp" width="270" alt="Study groups with category filters, meeting times and available seats"> | <img src="docs/screenshots/mypage-en.webp" width="270" alt="Member dashboard with a QR code button, coupons, ranking and point history"> |

- **[Join the club](app/routes/join/)** — Sign in with Google, accept the club rules, enter your details, answer a short survey and join the group chats. Apply coupons and check whether the club has confirmed your dues payment.
- **[Run or join a study group](app/routes/study/)** — Choose a group with open seats or submit an application for review. Leaders can issue attendance codes and view attendance by session.
- **[Track participation](app/routes/mypage/)** — Show a QR code at events, check your point history and ranking, and spend points on prize draws.

## Engineering decisions

### Bring separate apps under one router

[Membership, study groups and member services](https://github.com/dkuaegis/aegis-web/commit/c42128d39e0747a3d5f62a3978689fd8c19bff23) now share a [site layout](app/routes/site-layout.tsx) and [session state](app/lib/session.ts). When the header and a route both need the current membership status, they share one pending `/auth/check` request. After payment confirmation, the app refreshes that status so the new member can access study groups.

### Keep shared study links useful after sign-in

The [study list](app/routes/study/list.tsx) stores filters in the URL, so a member can share `/study?category=WEB` to show only web development groups. If the recipient is signed out, the [route guard](app/lib/auth.ts) saves the path and query string in `returnTo` during Google sign-in.

The [login route](app/routes/login.tsx) validates the destination against the site's origin. Members [return to the filtered list](https://github.com/dkuaegis/aegis-web/pull/26), while students who still need to join go to `/join`.

### Give API calls consistent behavior

[Consolidating the API clients](https://github.com/dkuaegis/aegis-web/pull/13) moved request handling out of individual features. Today, [Orval](orval.config.ts) generates typed functions from the [OpenAPI document](openapi/aegis-server.json). Every function uses [`apiFetch`](app/api/client.ts) for session cookies, timeouts and errors. When a navigation cancels a request, the caller still receives an `AbortError`.

### Serve deep links and missing assets differently

[React Router](react-router.config.ts) prerenders `/` at build time so crawlers can read the club introduction. [Nginx](nginx/default.conf) serves `__spa-fallback.html` for routes such as `/study/42`, which React renders in the browser. A [missing file under `/assets/`](https://github.com/dkuaegis/aegis-web/commit/3368868ea0a9b43cb824076810f3df12ef3c92b6) returns HTTP 404 so browsers never try to run an HTML page as JavaScript.

## Architecture

| Area | Implementation |
| --- | --- |
| [Routes](app/routes.ts) | React 19, TypeScript and React Router 8. Route loaders read data and actions handle submissions. |
| [UI](app/components/) | Tailwind CSS 4 and [Base UI controls](app/components/ui/) shared across features. |
| [Forms](app/lib/forms.ts) | React Hook Form and Zod validate input in the [selected language](app/i18n/). |
| [API](app/api/) | Route loaders and actions call the generated client directly from the browser. |
| [Build](vite.config.ts) | Vite 8 produces static files. The production container runs Nginx without a Node.js server. |

## Local development

Use Node.js 26.x and the pnpm version pinned in [`package.json`](package.json). From the repository root, run the following commands.

```sh
pnpm install --frozen-lockfile
cp .env.example .env
pnpm dev
```

Open the URL printed by Vite. [`.env.example`](.env.example) points to `https://dev-api.dkuaegis.org`. To use a local backend, set `VITE_API_URL=http://localhost:8080` in `.env` and restart Vite. Sign-in and member features require a reachable backend that allows the development origin and credentials through CORS.

<details>
<summary>Commands and API generation</summary>

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Start the development server |
| `pnpm typecheck` | Generate route types and run TypeScript |
| `pnpm build` | Type-check and build the site in `build/client` |
| `pnpm preview` | Serve the last build with local `.env` values |
| `pnpm check:ci` | Run Biome without changing files |
| `pnpm lint` | Run the Biome linter |
| `pnpm format` | Format files in place |
| `pnpm check` | Run Biome and apply fixes in place |
| `pnpm i18n:check` | Check the English and Korean dictionaries and translation keys |
| `pnpm knip` | Find unused files, exports and dependencies |
| `pnpm api:fetch` | Update the OpenAPI document from `http://localhost:8080/docs/api` or use `pnpm api:fetch <url>` |
| `pnpm api:generate` | Regenerate the client in `app/api/generated` from that document |

When the API changes, run `pnpm api:fetch` before `pnpm api:generate`. Edit shared request behavior in [`app/api/client.ts`](app/api/client.ts). Regeneration overwrites changes inside `app/api/generated`.

</details>

<details>
<summary>Routes and source files</summary>

| Route | Source |
| --- | --- |
| `/` | [Home and FAQ](app/routes/home.tsx) |
| `/login` | [Google sign-in and return navigation](app/routes/login.tsx) |
| `/auth/continue` | [Compatibility with older sign-in links](app/routes/auth-continue.tsx) |
| `/join/*` | [Membership steps](app/routes/join/) and [forms](app/components/join/) |
| `/study/*` | [Study routes](app/routes/study/) and [group controls](app/components/study/) |
| `/mypage/*` | [Member services](app/routes/mypage/) and [dashboard components](app/components/mypage/) |

Shared [page states](app/components/page/) and [site navigation](app/components/site/) sit alongside the feature components. [`app/lib/`](app/lib/) contains shared helpers. [`scripts/`](scripts/) contains build and validation tools.

</details>

## Deployment

The [checks workflow](.github/workflows/check.yaml) runs Biome, Knip and the production build on pull requests and pushes to `dev` and `main`. For pushes matching its path filters, the [deployment workflow](.github/workflows/build_and_deploy.yaml) publishes a `linux/arm64` image to GitHub Container Registry and deploys it through Coolify to development (`dev`) or production (`main`).

<details>
<summary>Container configuration</summary>

The [Dockerfile](Dockerfile) builds the site once. At startup, [the entrypoint script](docker/40-runtime-config.sh) injects the [client configuration keys](scripts/runtimeEnvPlugin.ts) into the HTML so the same image can run in either environment. The container requires all three values below.

| Variable | Purpose |
| --- | --- |
| `VITE_API_URL` | Backend base URL |
| `VITE_ADMIN_ACCOUNT_HOLDER_KO` | Account holder shown in Korean for dues transfers |
| `VITE_ADMIN_ACCOUNT_HOLDER_EN` | Account holder shown in English for dues transfers |

See [`.env.example`](.env.example) for payment contact details and KakaoTalk links. **All values delivered to the browser are public.** Keep passwords, tokens and other secrets out of `VITE_*` variables.

</details>

<details>
<summary>Troubleshooting a blank page or a loading screen that persists</summary>

1. Check the browser console and network panel for JavaScript errors and failed requests.
2. In production, check the page source for `window.__RUNTIME_CONFIG__` inside `<script id="runtime-config">`. If it is missing, check the container logs and required variables.
3. If an asset returns 404, verify that the deployed HTML references files present in `build/client/assets`.
4. If the page loads but sign-in or member features fail, check `VITE_API_URL`, backend availability, CORS and session cookies.

</details>

## Contributors and license

Built by the [Aegis Web contributors](https://github.com/dkuaegis/aegis-web/graphs/contributors). Released under the [MIT License](LICENSE).
