# AI Gaussian Splatter

Upload multi-angle photos of a physical object, get back a real-time 3D Gaussian Splat viewable and shareable in-browser. This app is public-facing with real abuse protection. A secondary goal is using AWS to do AI processing in the cloud for as cheaply as possible. 

**Read [`ARCHITECTURE.md`](ARCHITECTURE.md) for the "why" behind every stack choice, and [`RUNBOOK.md`](RUNBOOK.md) for local dev/ops commands before making changes.**

- [1. Writing docs and comments](#1-writing-docs-and-comments)
- [2. Structure](#2-structure)
- [3. Auth (Clerk)](#3-auth-clerk)
- [4. Coding standards](#4-coding-standards)
- [5. Next.js & TypeScript](#5-nextjs--typescript)
- [6. Tailwind & theming](#6-tailwind--theming)
- [7. CI & repo tooling](#7-ci--repo-tooling)
  - [7.1 Workflows & branch protection](#71-workflows--branch-protection)
  - [7.2 Formatting & linting](#72-formatting--linting)
  - [7.3 Shell scripts](#73-shell-scripts)
  - [7.4 Git workflow](#74-git-workflow)
  - [7.5 Testing](#75-testing)
- [8. Worker (GPU pipeline)](#8-worker-gpu-pipeline)
- [9. Infra (Terraform / AWS)](#9-infra-terraform--aws)
  - [9.1 Structure & state](#91-structure--state)
  - [9.2 Networking & TLS](#92-networking--tls)
  - [9.3 IAM & secrets](#93-iam--secrets)
  - [9.4 Deploy: image tags](#94-deploy-image-tags)
  - [9.5 Variables & state backend](#95-variables--state-backend)
  - [9.6 Stack construction](#96-stack-construction)
- [10. Database](#10-database)
  - [10.1 Schema & migrations (Drizzle)](#101-schema--migrations-drizzle)
  - [10.2 Query patterns](#102-query-patterns)
  - [10.3 Local dev & tests](#103-local-dev--tests)
  - [10.4 Connecting to RDS in production](#104-connecting-to-rds-in-production)
- [11. State / what's next](#11-state--whats-next)

---

## 1. Writing docs and comments

- **Each fact lives in exactly one of the three docs.**
  - [`ARCHITECTURE.md`](ARCHITECTURE.md) is why — decisions, alternatives rejected, costs accepted.
  - [`RUNBOOK.md`](RUNBOOK.md) is how to run and operate it.
  - This file is what breaks if you don't know it: gotchas, conventions, and current state. Where a gotcha needs its rationale, name the other file instead of restating it.
- **Docs and code comments describe current behavior only** — not prior libraries, old version numbers, or "this used to fail with X." Use `git log` for this instead.
- **Write for a junior full-stack engineer.** Assume the reader knows TypeScript, React, SQL, and HTTP but not this codebase, AWS internals, or 3D graphics. Spell out an acronym or a piece of jargon the first time a doc or comment uses it, and say what a step is for rather than only what it does.
- **Be human readable — fact plus the non-obvious reason.** Shortest accurate statement; no walkthrough of alternatives or restating the same point from multiple angles.
- **Cut anything the reader wouldn't act on differently.**
  - A sentence that only reassures — that nothing goes wrong, or that a service accepts what the code already does — costs the reader attention and changes nothing they do.
  - Mechanism a reader never invokes themselves costs the same: name the requirement it implies and drop the mechanism.
- **When asked why something is the way it is, answer in the conversation rather than by growing the doc.** Edit the doc only when the answer is a fact a reader needs at that spot, and then write the shortest version of it.
- **Write comments as real sentences, not em-dash-fused fragments.**
  - Each independent clause gets its own sentence with a period; don't join two of them with ` — ` where a period would do.
  - An em dash is fine for a single aside inside one sentence, not as a substitute for ending it.
- **One idea per sentence.**
  - When a comment has two reasons, two caveats, or a reason plus a caveat, give each its own sentence rather than nesting one inside the other's clause.
  - A sentence stacking multiple qualifiers is harder to parse than the same content split, even when every word is accurate.
- **Keep parallel facts in parallel shapes, and prefer positive verbs.**
  - Several facts hung off one subject only read cleanly when they're the same kind of fact. A failure condition, an action, and a conditional action need their own sentences.
  - Don't coordinate a negated verb with a positive one, as in "won't run unless you're signed in, and prints the account". The reader has to work out that the second half applies in the case the first half rules out.
- **Reference files by their full package-relative path, not a bare filename** — `web/proxy.ts`, not `proxy.ts`. Do this every time the file is named, even right next to an earlier mention that already gave the full path; don't rely on the reader having seen that earlier sentence.
- **A sentence naming more than one file path becomes a bulleted list instead, sorted, one path per line** — even where that costs a sub-bullet under the sentence introducing them.
  - Each path is then greppable, and adding or removing one touches one line of diff.
  - Write that introducing sentence as the rule the listed files share, rather than as a subject made of their names.
- **Name the subject instead of pointing at it.** The full-path rule applies to every subject, not just files.
  - "the root module", "this app", and "this config" all make the reader work out which thing is meant, and each one goes stale the moment that thing is renamed or split. Write `infra/`, or the ECS task, or whichever it is.
  - A bare "one" or "the AWS ones" standing in for a noun from an earlier sentence has the same problem. Repeat the noun.
  - A demonstrative pointing at the immediately preceding noun in the same sentence is fine.
- **Never write a bare "job".** Two unrelated things are called that, often in the same paragraph.
  - A GitHub Actions job is named: the `deploy` job, CI's `web` job, `capture-deploy-enabled`.
  - A **worker job** is one splat's run through the pipeline: a `jobs` row, plus a spot instance per stage. Say "worker job" for the run, "worker instance" for the EC2 instance, and "stage" for the reconstruct or train half that one instance runs.
- **Every heading is numbered — `## 2.`, `### 2.3` — and a `---` rule goes immediately before every `##`.**
  - The number is what tells the reader which section a subsection belongs to once its parent has scrolled off. The rule marks where each top-level section starts.
  - Headings stop at `###`, because GitHub renders `####` at body size, where it stops reading as a heading at all. Where a section needs steps, each step becomes a `###` of its own and the parent opens with an ordered list linking them, as [Deploying to production](RUNBOOK.md#2-deploying-to-production) does.
  - Renumbering moves every anchor below the change, so inserting or reordering a section means repointing the links into the ones after it. The ToC labels carry the number; prose links keep the plain section name.
  - Put the rule under a blank line. Directly below text, `---` turns that text into a heading instead.
- **When prose names another section — in the same doc or a different one — link it, don't just quote or bold the name.**
  - Use `[Section name](#section-name)` for a same-file reference and `[Section name](OTHER.md#section-name)` across files, with the anchor GitHub/VS Code derive from the heading (lowercase, spaces to hyphens, punctuation stripped).
  - A plain quoted or bolded name silently goes stale the moment the target heading is renamed; a broken link is easier to spot in review.
- **A bare mention of one of the other root docs (`AGENTS.md`, `RUNBOOK.md`, `ARCHITECTURE.md`, `README.md`) gets linked to the file too** — `` [`AGENTS.md`](AGENTS.md) ``, not just backtick text.
  - This doesn't extend to code file paths: those stay as inline code per the rule above, since linking every one would be churn for no navigational benefit.
- **A reply includes a plain-text diagram when it turns on order, ownership, or how parts connect.** Draw it with box-drawing characters in a `text` code block, the way the diagrams in [`ARCHITECTURE.md`](ARCHITECTURE.md) and [`RUNBOOK.md`](RUNBOOK.md) are drawn. Don't use Mermaid, because the Claude Code VS Code extension's chat panel shows it as raw source.
  - A plan.
  - An answer to a question about the codebase.
  - The actions the agent is about to take.
  - A request path, a state change, a pipeline stage, or which piece of code reads which data needs a diagram.
  - A short list of independent edits stays prose.
  - A question a few sentences already answer stays prose.
  - Each box uses the same name the code uses.
  - The diagram shows a relationship the sentences beside it do not already state.
- **Diagrams in the docs are plain text in `text` code blocks, never Mermaid.** Plain text renders the same in GitHub, VS Code and the terminal.
  - Draw arrowheads with `►`, `◄`, `▲` and `▼`. The solid triangles `▶` and `◀` come out wider than the surrounding text in many fonts, which pushes the box sides on that row out of line.
  - Write a file's path on one line, even when that makes a column wider, because a path split across two lines can't be grepped.

---

## 2. Structure

Monorepo, three independent packages:

- `web/` — Next.js 16 (App Router) + Tailwind CSS + SWR + React Three Fiber, **and** the REST API as Route Handlers under `app/api/v1/` backed by Drizzle.
- `worker/` — COLMAP + gsplat pipeline, runs on an EC2 GPU spot instance per worker-job stage.
- `infra/` — Terraform. Network, registry, data, worker IAM, worker sweeper, web, settings, alarms, and budgets in separate `.tf` files, one state.

Server-only code lives in `web/lib/server/` — never import it from a `"use client"` file. Modules directly under `web/lib/` are client-safe and shared with the server. `web/lib/statuses.ts` holds the status enums that `web/lib/server/db/schema.ts` hands to Drizzle `pgEnum`s, so import runs statuses → schema, never the reverse.

---

## 3. Auth (Clerk)

`web/proxy.ts` exports `clerkMiddleware()` as `proxy`. It reads the Clerk cookie so later code can tell who is signed in, if anyone. Sign-in checks happen later using `auth.protect()` on pages and `requireUser()` / `requireClerkUserId()` on API routes.

`config.matcher` in `web/proxy.ts` is the list of URL patterns that decide whether `clerkMiddleware()` is run. Keep it covering pages and `/api/*` — if not run the Clerk cookie isn't read and any later `auth()` calls will throw instead of sending the visitor to sign-in.

- **`web/proxy.ts` only loads from `web/`'s root, beside `app/`** — not the repo root, not inside `app/`.
  - Next reads it from nowhere else and says nothing when it's misplaced; the symptom is every authenticated route 500ing with "clerkMiddleware() was not run".
  - Confirm `ƒ Proxy (Middleware)` appears in `next build`'s route table.
- **The matcher skips static files by file extension (`.js`, `.png`, …), not by "the path contains a dot".** A page like `/splats/my.splat.v2` still needs `clerkMiddleware()` to run.
- **API routes check auth themselves.** Each authenticated handler calls `requireUser()` or `requireClerkUserId()` (`web/lib/server/auth.ts`). Public routes (`public/splats/[splatId]`, healthz, the worker's token callback) simply don't call those.
- **`auth.protect()` in `web/app/(authenticated)/layout.tsx` only redirects unsigned visitors to sign-in.**
  - The API is protected by `requireUser()` / `requireClerkUserId()` in each handler, not by this layout.
  - Next reuses a layout when navigating between the routes under it, so `auth.protect()` does not re-run on every navigation.
  - If a page starts rendering protected data on the server, that page needs its own `auth.protect()`.
- **Account deletion goes through `web/app/api/v1/account/route.ts`, never Clerk's own self-delete.** Nothing listens for Clerk's `user.deleted` event, so an account deleted in Clerk would leave its splats, photos and S3 objects behind. Clerk's self-delete stays turned off ([Going live](RUNBOOK.md#22-going-live)).
- **A signed-in page's data hooks must not run before Clerk has a session in the browser.** Clerk clears its session while it navigates away from the sign-in page, so `useAuth().getToken()` returns `null` for a moment after every sign-in. `web/app/(authenticated)/splats/layout.tsx` wraps its pages in `SignedInGate` (`web/components/layout/SignedInGate.tsx`) for this. A page outside that layout needs the same wrapper.
- **Inside a signed-in page, call `mutate` from `useSWRConfig()`, never the `mutate` exported by `swr`.** `SignedInGate` (`web/components/layout/SignedInGate.tsx`) gives each Clerk user their own SWR cache, so switching accounts in one tab never shows the previous account's data. The exported `mutate` only reaches SWR's global cache, which those pages don't read, so calling it silently refreshes nothing.
  - Biome's `noRestrictedImports` in `biome.json` only allows `swr`'s default export, `SWRConfig` and `useSWRConfig`, which also rules out `import * as swr`. Allow another name there only after checking it doesn't touch the global cache.
- **This Clerk SDK has no `<SignedIn>` / `<SignedOut>`.** Use `<Show when="signed-in">` (`web/components/layout/SiteHeader.tsx`).
  - Pass `fallback` for the signed-out UI.
  - While Clerk is still loading the session, `<Show>` renders nothing — not the fallback.
- **`NEXT_PUBLIC_CLERK_SIGN_IN_URL` and `NEXT_PUBLIC_CLERK_SIGN_UP_URL` are set once, in the `env` block of `web/next.config.ts`**, or Clerk sends users to its hosted Account Portal instead of the app's own sign-in pages.
  - The paths never change, so `env` inlines them at build time and no `.env` file, Dockerfile, or workflow repeats them. The two `..._FALLBACK_REDIRECT_URL` variables live there too.
  - Both pages need an optional catch-all (`web/app/(public)/sign-in/[[...sign-in]]/page.tsx`) because Clerk puts verification and SSO steps on sub-paths; a plain `page.tsx` 404s mid-sign-in.
- **A dummy Clerk publishable key still has to look like a real one.** `clerkMiddleware()` parses the key and rejects a malformed string. CI uses `pk_test_ZXhhbXBsZS5jbGVyay5hY2NvdW50cy5kZXYk` (base64 of `"example.clerk.accounts.dev$"`), which parses without contacting Clerk.
- **Turn off telemetry with `NEXT_PUBLIC_CLERK_TELEMETRY_DISABLED`** (set in the `env` block of `web/next.config.ts`).
  - The package reads that name on the server and also bakes it into the browser bundle. `CLERK_TELEMETRY_DISABLED` (no `NEXT_PUBLIC_`) only covers the server collector.
  - `isCI()` hides the console notice; it does not stop reporting.
  - A `pk_test_*` key reports unless this is set; a `pk_live_*` key does not.
- **`NEXT_PUBLIC_*` values are baked into the JS at `next build` time.**
  - Setting `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` as a container env var at runtime does nothing. Pass it as `docker build --build-arg`.
  - `CLERK_SECRET_KEY` is the real secret and is injected at runtime from Secrets Manager.

---

## 4. Coding standards

- **Don't overengineer.** Solve the problem in front of you, not the general case it might become. Add no abstraction, config option, or extensibility hook for a second use case that doesn't exist yet. Add it when that use case actually shows up.
- **Prefer `function` declarations over arrow functions**, except closures assigned to a local (`const handleClick = () => {...}`), inline arguments (`.map(x => ...)`, `useEffect(() => {...})`), or an arrow function returned from a function (`return x => doSomething(x)`). Top-level: `export function foo() {}`, not `export const foo = () => {}`.
- **Use named exports. A file default exports only when the framework or tool that loads it accepts nothing else.** Biome `style/noDefaultExport` enforces this, and an override in `biome.json` exempts each file that needs one.
  - Next.js reads a page or layout only through its default export. So do Drizzle Kit, Next, Playwright, PostCSS and Vitest for their config files.
  - Where the loader also accepts a named export, use that. `web/proxy.ts` exports `proxy`, and `web/tests/migrate-test-db.ts` exports `setup`.
  - Add a file to the override only after checking the loader's docs rule out a named export.
- **`if`/`for`/`while`/`do` bodies always use a `{ }` block** — never `if (x) return;`. Biome `style/useBlockStatements` (enabled in `biome.json`; not in `recommended`).
- **At file scope, constants and variables come first, then types and interfaces, then functions.** A reader meets the values and shapes a file works with before the code that uses them.
  - Module state such as `let cached` counts as a variable.
  - A `const` holding a function or component counts as a function. `export const POST = withErrorHandling(…)` and `forwardRef(…)` are examples.
  - A constant computed by calling a helper in the same file sits directly below that helper, because it can't run before the helper's own inputs exist. `POINTS` below `generatePoints` in `web/components/marketing/HeroPointCloud.tsx` is the pattern.
- **Separate logical groups at file scope with a banner.** When a file's top-level declarations cover more than one subject, a banner names each group. A file with one subject has none.
  - Banner a subject, as `web/lib/server/env.ts` does for the database, AWS, the worker instance, and this Next process. The constants-then-types-then-functions order stays uncommented. So do the steps inside a function, which a blank line already separates.
  - The banner is `// --- Name ` in TypeScript and JavaScript, `# --- Name ` in Python, shell, and Terraform, and `/* --- Name ` closed by ` */` in CSS. Dashes pad the line to 88 characters.
  - The name is the subject, in the words the code uses. A sentence that explains the group stays a normal comment directly under the banner.
  - A banner is indented with the declarations it introduces. `infra/locals.tf` indents its banners inside the `locals` block, because that block holds the file's groups.
- **Define a file's sub-components and helpers above the component that uses them**, so a file reads bottom-up to its main export. A sub-component used by another sub-component goes above that one too, as `Tip` sits above `ShootingTips` in `web/app/(authenticated)/splats/new/page.tsx`.
- **A helper that only one file uses is defined in that file, not in a module of its own.** Tests don't count as a use here, so a helper used by one file and its tests still lives in that file.
  - Export it only when its tests need it. Those tests go in the using file's own test file, as `pageItems` in `web/components/ui/Pager.tsx` is tested in `web/components/ui/tests/Pager.test.tsx`.
  - Once a second file uses it, move it under `web/lib/`.
- **Export a name only when another file imports it.** Unlike the bullet above, a test file counts here, so a helper exported for its tests stays exported. A function, constant, type or interface that nothing outside its own file uses stays unexported.
  - A framework or tool that loads a name from the file is the other exemption: Next's `dynamic`, `generateMetadata` and `register`, and each Route Handler's `GET`/`POST`. So are the `pgEnum`s in `web/lib/server/db/schema.ts`, which Drizzle Kit reads from there to generate migrations.
- **Every custom hook gets its own file in `web/lib/hooks/`, named after the hook** (`web/lib/hooks/useLatestJob.ts`). This holds even for a hook only one file uses. Its tests go in `web/lib/hooks/tests/`.
- **A component's tests go in a `tests` folder beside that component**, the same way a hook's do. `web/components/ui/Pager.tsx` is tested in `web/components/ui/tests/Pager.test.tsx`.
- **Components import icons from `web/components/ui/icons.ts`, never from `react-icons` directly.** A new icon gets an alias there named for what it means on screen (`RemovePhotoIcon`, not `XIcon`), under the banner for where it appears.
  - Reusing an icon for a different meaning gets its own alias, as `LuImage` is both `PhotoPlaceholderIcon` and `ThumbnailPlaceholderIcon`.
  - Write each alias as `export const RemovePhotoIcon = LuX;`. Biome's import sorting merges `export { LuX as RemovePhotoIcon }` lists into one block and drops the banners.
- **Split a function once it grows too large to take in at once, or does more than one job.**
  - Pull each self-contained piece out into a helper, a sub-component, or a custom hook for stateful logic. `web/lib/hooks/useCameraFlight.ts` is the pattern: press tracking went to `web/lib/hooks/useClickPress.ts`, and the per-frame steps became `stepFlight` and `stepLevel`.
  - Stop where a further split would make the pieces pass shared state back and forth. A flight and levelling out stay in one hook because each cancels the other.
- **Every source file opens with a header: a one-line summary of what the file is for, a blank line, then a short paragraph a junior full-stack engineer can follow.** The paragraph says what the file does, where it fits (which page, API route, pipeline stage or deploy step), and any reason for its existence that the code doesn't show. `web/lib/hooks/usePickedPhotos.ts` is the pattern.
  - Tests and generated files have no header. That covers `web/drizzle/`, `web/next-env.d.ts`, and empty files like `worker/pipeline/__init__.py`.
  - The header describes the file. A main export's own doc comment covers how to call it. Where the two would say the same thing, the header keeps it and the export's comment is cut down.
  - Don't list a file's callers in its header. That list goes stale, and grep finds them.
  - TypeScript and JavaScript headers are a `/** … */` block above `"use client"` and the imports. An exported item's doc comment is a `/** … */` block too, so editors show it on hover. Every other comment is `//` lines. A comment inside JSX stays `{/* … */}`, since JSX has no line comment.
  - Python headers are the module docstring.
  - Shell and Terraform headers are a `#` block, after a script's shebang or `# shellcheck shell=bash` line.
- **Separate a function body's logical groups with a blank line.** A reader should be able to see where one step ends and the next begins without reading every statement.
  - In a component or hook, the groups are: context and data hooks, each piece of state with the values derived from it, effects, handlers, render branches, then the `return`.
  - A blank line goes before a comment that introduces the next statements, after a closing `}` that is followed by more statements, and before a `return` that ends a body of more than one statement.
  - A guard stays attached to the value it checks (`const [row] = …;` then `if (row === undefined) {`). The statements inside one `case` of a `switch` stay together.
- **Decide which element renders before the `return`, not inside the JSX.** Branch with `if`/`else`/`switch` or a ternary into a `React.ReactNode` variable, then place `{variable}` in the JSX where the element belongs.
  - Write `let hint: React.ReactNode = null; if (failed) { hint = <p>…</p>; }` and then `{hint}`. Never render an element through `&&`, `||`, or `??` in the JSX body.
  - `web/components/splats/SplatViewerPanel.tsx`'s `body` and `web/components/viewer/SplatViewer.tsx`'s `overlay` are the pattern.
  - A branch that Biome keeps on one line can stay inline as a ternary: `{loading ? <Spinner className="h-4 w-4" /> : null}`. Once Biome wraps it over several lines, it moves out to a variable.
  - A ternary that picks a string or a prop value (`className`, label text) is not a render branch and stays inline. So does `&&` inside `cn()`.

---

## 5. Next.js & TypeScript

- **`next typegen` before `tsc --noEmit` on a clean checkout.**
  - Route Handlers use `RouteContext<"/path">`; Next writes those helpers into gitignored `web/.next/types/` during `next dev`/`build`. Without them: `TS2304: Cannot find name 'RouteContext'`.
  - CI and the root `web:lint` script run `typegen` first.
- **`web/` uses TypeScript `^7.0.2` (no JS Compiler API).**
  - Next's typecheck needs `useTypeScriptCli` (default on as of Next `16.3.0`). Without it Next can't load `typescript`, including `web/next.config.ts`.
  - `infra/` has no TypeScript dependency.
- **There is deliberately no `start` script — `next start` is unsupported under `output: "standalone"`.**
  - Next says so and then serves anyway, so a re-added `pnpm start` looks like it works.
  - `next build` emits `.next/standalone/server.js` (the container's `CMD`), which omits `.next/static`, so running it by hand serves pages with no CSS or JS unless that directory is copied in as `web/Dockerfile` does.
- **Server Components reading request-time data need `export const dynamic = "force-dynamic"`**, or `next build` statically prerenders them. They call `web/lib/server/data.ts` directly — not the Route Handlers under `web/app/api/v1/`.
- **Playwright `page.route()` can't intercept SSR** (different Node process). Share pages read the DB via `web/lib/server/data.ts`, so HTTP mocks don't help. Seed a test DB instead ([State / what's next](#11-state--whats-next)).

---

## 6. Tailwind & theming

- **Every theme color is a CSS custom property, not a Tailwind class keyed by scheme.** `web/app/globals.css` defines each token under `:root` (light, the default) and overrides it under `[data-theme="dark"]`; a `@theme inline` block re-exports each as a Tailwind utility (`bg-background`, `text-foreground`, …).
  - A component never needs a `dark:` variant — every color utility already resolves through the variable that changes per `[data-theme]`. Writing `dark:bg-*` alongside one of these tokens is dead code, since Tailwind's `dark:` selector strategy isn't configured at all here.
  - A one-off color that needs the same scheme-awareness (a `radial-gradient` stop, a value handed to a non-Tailwind API like Clerk's `appearance.variables`) reads the variable directly — `var(--color-primary)` or `color-mix(in srgb, var(--color-primary) 10% , transparent)` — rather than a literal hex.
- **`next-themes`' `ThemeProvider` (`web/app/layout.tsx`) owns `[data-theme]`, with its own pre-hydration script setting the attribute before React hydrates.** `web/app/layout.tsx`'s `<html suppressHydrationWarning>` is required for that: the attribute the script sets deliberately doesn't match what the server rendered, and removing `suppressHydrationWarning` turns that expected mismatch into a hydration warning on every page load.
  - `web/components/layout/ThemeToggle.tsx` renders as `"light"` until it has mounted, then reads `resolvedTheme` and calls `setTheme`. `next-themes` already knows `resolvedTheme` on the first client render, so reading it before mount mismatches the server's HTML for every dark-mode visitor.
- **Global element rules in `web/app/globals.css` go inside `@layer base`.** An unlayered rule beats every Tailwind utility regardless of specificity, so an unlayered `a { color: inherit }` silently overrides the text color of every link styled with `buttonClassName()` (`web/components/ui/Button.tsx`).
- **notistack's `SnackbarProvider` is wrapped in `web/components/layout/AppSnackbarProvider.tsx` because notistack doesn't ship `"use client"`.** Rendering it straight from `web/app/layout.tsx`, a Server Component, fails. The other providers there (`next-themes`' `ThemeProvider`, `ClerkProvider`) are rendered directly and need no wrapper.
- **Radix's `Dialog` is unstyled, so `web/components/ui/Dialog.tsx` is a thin `"use client"` wrapper applying the app's Tailwind classes** via `web/lib/cn.ts`'s `cn()` (a `clsx` wrapper), rather than being styled ad hoc at each call site.
- **The `raised` (static) and `raised-button` (deeper shadow on hover, inset on press) utilities in `web/app/globals.css` lay a sheen over the element's own background color**, so each element still needs a `bg-*` class. `raised-button` also needs a `transition` class covering `box-shadow`.
- **Four layers share one flat z-index scale, since Tailwind has no built-in `zIndex` scale to reach for.** `z-1100` is the sticky site header, `z-1150` is the privacy banner (`web/components/layout/Analytics.tsx`), `z-1200` is a tooltip (`web/components/ui/Tooltip.tsx`), and `z-1300` is the dialog overlay/content. Slot a new floating layer in between the two it needs to sit between, not at the top of the scale by default.
- **Size things in rem, not raw px, so the UI scales with a user's browser zoom/font-size setting.** Prefer a Tailwind class (its default spacing scale is already rem-based) over an inline style.
  - Write a spacing value as a `--spacing` multiple (`h-12.5`, `max-w-90`), not an arbitrary `h-[3.125rem]`. Tailwind accepts any multiple of 0.25 steps.
  - Font sizes and radii have their own named scales instead (`text-4xl`, `rounded-xs`). Pick the nearest named size rather than an arbitrary value.
  - A value computed at runtime and fed into an inline `style` is the exception, such as `web/components/marketing/HeroPointCloud.tsx`'s generated dot positions. So is a value that has to match a browser API that only accepts raw pixels, like `PointerEvent.clientY`.

---

## 7. CI & repo tooling

Node is pinned in root `.nvmrc` (`24.18.0`); CI jobs use `node-version-file`. Run `nvm use` from repo root. Nothing executes `.ts` via Node directly (Next/Vitest/Playwright transform; root `scripts/*.js` are plain JavaScript).

### 7.1 Workflows & branch protection

- **Renaming/removing a CI job blocks merges until branch protection is updated too.**
  - Required checks name jobs (`lint-format`, `worker`, `web`, `infra`); a missing context leaves PRs unmergeable — `enforce_admins` is on, so `--admin` does not override either.
  - `capture-deploy-enabled` is not one of them. It only runs on `main`, for a push or a run started by hand. Making it required would block every PR.
  - Rules live in GitHub Settings → Branches, not `.github/workflows/ci.yml`.
  - List: `gh api repos/kamyy/ai-gaussian-splatter/branches/main/protection`.
- **The deploy steps live in `.github/workflows/deploy.yml`, a `workflow_call` workflow run only by `.github/workflows/ci.yml`'s `deploy` job.**
  - That caller keeps the `needs` on the check jobs plus `capture-deploy-enabled`, the `if:` gate, and the `id-token: write` grant.
  - The `if:` reads `needs.capture-deploy-enabled.outputs.enabled`, not live `vars.DEPLOY_ENABLED`. `scripts/prod/bootstrap.sh enable` and `scripts/prod/teardown.sh disable` are the switch ([Going live](RUNBOOK.md#22-going-live)). Git does not record whether that variable is set ([CI/CD](ARCHITECTURE.md#11-cicd)).
  - The `if:` on `capture-deploy-enabled` and on `deploy` both accept `workflow_dispatch` as well as `push`, on `main` only. `scripts/prod/worker-push-image.sh` and `scripts/prod/bootstrap.sh deploy` start a run that way, because a changed GitHub repository variable reaches no deploy until a run starts. Narrowing either `if:` back to `push` makes both scripts wait on a run whose `deploy` job is skipped.
  - The grant can't move into `.github/workflows/deploy.yml`, because a called workflow can only narrow its caller's permissions and this repo's default token is read-only.
  - A job run through a called workflow reports its check as `<caller job> / <called job>`, so moving a required one (`lint-format`, `worker`, `web`, `infra`) into its own file is a rename as far as branch protection is concerned.

### 7.2 Formatting & linting

- **Biome does not format Markdown, YAML, Dockerfiles, or shell scripts** (`@biomejs/biome@2.5.10`, pinned in both root and `web/`). Keep those consistent by hand.
  - It doesn't lint `.sh` either. `scripts:lint` runs shellcheck instead.
  - `biome.json` sets `lineWidth: 120`. One measure holds repo-wide.
  - When hand-wrapping comments in the files Biome skips, including comments inside a Markdown fenced code block, treat 120 as the fill target: greedily pack each line with words up to that width before wrapping to the next, the same way a `fmt`/text-fill pass would, not an early wrap at whatever width feels readable.
  - Markdown *prose* is the exception: no max width, since GitHub reflows paragraphs and fixed wraps only add diff noise. One line per paragraph/list item.
  - **The fill target governs comments, not the shell Biome skips.** Shell in `scripts/` and in a Dockerfile `RUN` is laid out to be read, so packing it to 120 is the wrong instinct.
  - **A list a loop iterates gets one item per line, sorted, once it outgrows a single line.** Each name is then greppable, and adding or removing one touches one line of diff. `worker/Dockerfile`'s prune list is the example.
  - **A guard inside that shell is `if ... then ... fi`, not `test ... || { ...; exit 1; }`.** The condition, the message and the exit each get their own line, which is how `scripts/` already writes them.

### 7.3 Shell scripts

Operational scripts live in `scripts/dev/` (local) and `scripts/prod/` (the deployed account), and are committed executable (`rwxr-xr-x`). Helpers in `scripts/lib/` are sourced, so they stay `rw-r--r--`.

- Every operational script accepts `-h`/`--help`, prints usage on stdout, exits 0, and does that before login, confirm, or any other work.
- Each helper starts with `# shellcheck shell=bash` in place of a shebang.
- Operational scripts that share a subject use topic-then-action kebab-case (`terraform-*`, `worker-*`, `logs-*`).
- A procedure of several steps is one script named for the whole procedure (`bootstrap`, `teardown`, `setup`), with each step as a subcommand.
  - Run with no subcommand, it runs every step in order.
  - Its `--help` names each subcommand, what it creates or deletes, and when to run it alone. RUNBOOK.md points at `--help` rather than repeating it.
  - An unknown subcommand prints that usage on stderr and exits 1.
- Every step is safe to run again, alone or as part of the whole, including after a run that stopped partway. A step that finds its work done says so and moves on, without a `confirm` and without failing.
- Lib files are a domain:
  - `scripts/lib/aws.sh`
  - `scripts/lib/env.sh`
  - `scripts/lib/github.sh`
  - `scripts/lib/terraform.sh`
- `scripts/lib/confirm.sh` is named after its one function.
- Lib functions take that file's prefix (`aws_`, `gh_`, `tf_`, `env_`) then a verb.
- Fail-fast helpers are `*_require_*`.
- A function defined in an operational script itself, rather than in a sourced `scripts/lib/` file, has no prefix.
- Assign each positional argument to a named variable before using it, so a later `$1` doesn't leave the reader guessing which argument it is.
  - That assignment is `local` inside a function and an ordinary variable at script top, where `local` is invalid.
  - `"$@"` is only for leftover arguments forwarded to another command.
- A script that uses the AWS CLI as a signed-in admin sources `scripts/lib/aws.sh`, and calls `aws_require_login` before any other AWS CLI invocation.
- A script that tags the AWS resources it creates sets `Project` to `ai-gaussian-splatter`, the same string as `local.project_tag` in `infra/locals.tf` (`infra/providers.tf`'s `default_tags`). The name does not change, so the scripts do not scrape it.
  - The Spot service-linked role and GitHub OIDC provider are account-wide and stay untagged.
- A script that creates or deletes anything sources `scripts/lib/confirm.sh` and calls `confirm` first. `confirm` exits on any answer but yes, so one `confirm` covers everything a step is about to do.
- A script that uses the GitHub CLI sources `scripts/lib/github.sh` and calls `gh_require_login` before its first `gh` call. Otherwise a logged-out `gh` reads the same as an unset GitHub repository variable.
- A script that acts on the deployed account also calls `gh_require_aws_deploy_account`, which checks the signed-in account against the `AWS_ACCOUNT_ID` GitHub repository variable:
  - `scripts/prod/bootstrap.sh` (its `deploy` step)
  - `scripts/prod/db-tunnel.sh`
  - `scripts/prod/logs-tail.sh`
  - `scripts/prod/logs-timings.sh`
  - `scripts/prod/ssm.sh`
  - `scripts/prod/teardown.sh`
  - `scripts/prod/terraform-plan.sh`
  - `scripts/prod/worker-push-image.sh`
- Local Terraform is `$HOME/.local/bin/terraform` (`scripts/dev/setup.sh terraform`). Scripts that run it assign `TERRAFORM=$(tf_get_bin)`, which prefers that path over PATH, because a different CLI earlier on PATH still satisfies `command -v terraform`.
  - CI has no copy there. `hashicorp/setup-terraform` in `.github/workflows/ci.yml` and `.github/workflows/deploy.yml` installs whatever `tf_get_required_version` reads from `infra/providers.tf`.
- `scripts:lint` (run by the pre-commit hook and CI's `lint-format` job) shellchecks them with `scripts/dev/shellcheck.sh`, which runs shellcheck's container image.
  - The image is pinned by digest, so neither a new shellcheck release nor a re-pushed tag can change the result for an unchanged tree.
  - The repo is mounted read-only with `--security-opt label=disable`, because a `:Z` mount relabels the whole checkout for SELinux.

### 7.4 Git workflow

- **`main` is push-protected.** All changes land via PR, including edits to docs, config, and `.gitignore`.
- **Branch names are type-prefixed** (`chore/`, `refactor/`, `docs/`, `fix/`, …). Commit messages are a separate convention.
- **Split a change into one commit per logical step**, so a reviewer can read each one on its own. A refactor, the feature built on it, and a doc update are three commits, not one.
- **Merge with `gh pr merge --merge`**, not squash/rebase — preserves scoped commits on `main`.
- **Update a stale PR with `git rebase main`** then `push --force-with-lease`, not merge `origin/main` into the branch.

### 7.5 Testing

- Three root commands cover everything CI runs. `pnpm lint` runs every format check, lint rule, and typecheck without changing a file. `pnpm format` applies every formatter and sorts imports, and leaves other lint failures for you to fix. `pnpm test` runs every test suite.
  - The pre-commit hook runs `pnpm lint`, so after a commit only `pnpm test` is left to run.
  - Postgres-dependent web tests need `TEST_DATABASE_URL` (see [`RUNBOOK.md`](RUNBOOK.md#15-full-test-suite)). Run the relevant subset of its commands after changes.
- Each root command chains per-area scripts named `<area>:<verb>` (`worker:lint`, `infra:test`, …), and CI's jobs call those directly. Each CI job installs only its own area's toolchain, so none of them can run a root command.
  - Biome is its own area. `biome:lint` checks every JS, TS, JSON and CSS file in the repo in one pass, root config files included, so `web:lint` is only the typecheck and `scripts:lint` is only shellcheck.
  - `infra:lint` runs `scripts/dev/terraform-check.sh` so it uses the pinned CLI in `scripts/lib/terraform.sh`, not whichever `terraform` is first on PATH.
  - `infra:test` stays out of the pre-commit hook for its ~10 seconds. It runs `terraform test`, the worker sweeper Lambda's unit tests, and `scripts/dev/terraform-test-lib.sh`.
- `scripts/dev/terraform-test-lib.sh` checks the HCL scrapers in `scripts/lib/terraform.sh` against `infra/variables.tf` and against fixtures. `.github/workflows/deploy.yml` signs with `tf_get_aws_region`, so a spelling in `infra/variables.tf` that it no longer reads breaks a deploy rather than a plan.

---

## 8. Worker (GPU pipeline)

- **Local pipeline runs are a Podman container: they need an NVIDIA GPU, the NVIDIA driver, and `nvidia-container-toolkit`.**
  - The CUDA runtime lives in both worker images. COLMAP lives in `worker/Dockerfile`'s `reconstruct` target and gsplat in its `train` target. Don't install any of them on the host. `worker/Dockerfile` compiles gsplat's kernels in a build stage, so neither shipped image carries `nvcc`.
  - Setup and running one are in [Local worker runs](RUNBOOK.md#14-local-worker-runs).
- **Each worker instance carries its own lifetime ceiling as a `MaxLifetimeMinutes` tag, which the sweeper Lambda (`infra/lambda/worker_sweeper.py`) and `web/lib/server/reconcileJob.ts` read.** The tag key is written in `web/lib/server/workerLauncher.ts` and in the sweeper, so change both together.
  - The sweeper never waits longer than `worker_max_lifetime_upper_bound_minutes` (`infra/locals.tf`) plus 15 minutes, whatever the tag says. Keep that local at or above the largest ceiling `web/lib/server/runtimeSettings.ts` accepts, or the sweeper kills healthy stages the setting allows.
- **A train instance type needs a GPU that `worker/Dockerfile`'s `TORCH_CUDA_ARCH_LIST` covers.** A train launch falls back to the other types in that allow-list when the setting's type has no capacity, so every type in it needs that coverage. Adding one to the `train-instance-type` allow-list in `web/lib/server/runtimeSettings.ts` means checking that list, then adding it to `scripts/prod/ssm.sh` too.
- **Every instance type either allow-list in `web/lib/server/runtimeSettings.ts` accepts must also be in `local.worker_instance_types` (`infra/locals.tf`).** The web task's `RunInstances` grant refuses any other type. A type missing there passes `scripts/prod/ssm.sh` and then fails every launch with an IAM denial.
- **The reconstruct stage runs on a CPU instance, so its container gets no GPU.** The user-data in `web/lib/server/workerLauncher.ts` passes `--gpus all` to `docker run` for the train stage only, because Docker refuses that flag on an instance with no NVIDIA device. `worker/pipeline/sfm.py` always passes COLMAP `use_gpu 0` ([Compute](ARCHITECTURE.md#3-compute)).
  - Release the worker image with `scripts/prod/worker-push-image.sh` before setting `reconstruct-instance-type` to a CPU type. An older image passes `use_gpu 1` and fails every reconstruct stage on a CPU instance.
  - Reconstruct's allow-list in `web/lib/server/runtimeSettings.ts` holds CPU types only.
  - `worker/pipeline/sfm.py` caps feature extraction at the threads whose memory fits the machine, about 3 GiB each. A CPU SIFT thread peaks near 2.2 GiB, and COLMAP's default of one thread per vCPU needs more than the 64 GiB of a `c7i.8xlarge`, so the kernel kills the process with `SIGKILL` partway through. The same cap covers a CPU instance type with a different memory-to-vCPU ratio. Beyond one thread per physical core, more threads add memory and little speed.
- **Every S3 call in `worker/` gets its client from `s3_client()` in `worker/pipeline/storage.py`, never `boto3.client("s3")`.** A worker instance's role has no S3 access, so a bare client works in a local run and fails with `AccessDenied` on AWS ([Abuse protection](ARCHITECTURE.md#10-abuse-protection)).
  - The credentials it returns cover one splat's keys only. A new object the worker writes has to sit under `splats/<splatId>/` in the splats bucket, and `web/app/api/v1/internal/jobs/[jobId]/s3-credentials/route.ts`'s session policy has to allow the action.
  - A listing outside that prefix, or a `HeadObject` of a missing key, can come back as 403 rather than 404.
- **The worker container is two hops from IMDS, so `RunInstances` sets `HttpPutResponseHopLimit: 2`** (`web/lib/server/workerLauncher.ts`).
  - At EC2's default of 1 the token PUT in `worker/pipeline/instance.py` gets no reply, `get_self_instance_id()` returns `None`, and the instance never terminates itself — logging one INFO line indistinguishable from a local run while a GPU instance keeps billing.
  - `HttpTokens: "required"` is paired with it and depends on it: on its own it removes the IMDSv1 fallback and breaks credentials too, not just self-termination.
- **The worker container's `docker run` ships its output to CloudWatch, and that depends on the instance role.** `web/lib/server/workerLauncher.ts` sets `--log-driver=awslogs`, and the role's `WriteLogs` statement (`infra/worker_iam.tf`) is what lets it write.
  - The user-data creates the log stream before `docker run` and drops the log driver when that fails, because Docker refuses to start a container whose stream it can't create. Dropping the grant therefore costs the stage its logs without failing it, and the error lands in the instance's system log. `infra/worker_iam.tf` creates the log group, because the role has no `logs:CreateLogGroup`.
  - Nothing is logged when the instance never boots or `docker login` fails, since the container never starts. The EC2 console's system log covers those ([Debugging a failed worker job](RUNBOOK.md#32-debugging-a-failed-worker-job)).
- **A local run starts only from the UI under `pnpm dev`, which needs a signed-in Clerk session.** An agent whose shell runs on a host with that setup can check `nvidia-smi` and `scripts/dev/setup.sh gpu` itself, then hand the run back to the user.
  - A `podman run` outside `launchJobLocal` (`web/lib/server/workerLauncher.ts`) also needs `--security-opt label=disable` on an SELinux host. Without it, SELinux blocks the GPU device nodes and `nvidia-smi` in the container fails with `Insufficient Permissions`.
- **`launchJobLocal` (`web/lib/server/workerLauncher.ts`) rebuilds the stage's image before every local run.** A failed build fails the worker job through the worker's own status callback.
- **`worker/pipeline/export.py` must write the `.ply` and `.spz` with their Gaussians in the same order.** `web/lib/server/cropSplat.ts` decides which Gaussians to keep from the `.spz` alone and applies that list to the `.ply` by position.
- **gsplat 1.5.3's `DefaultStrategy` never resets opacities, so `worker/pipeline/train.py` does it itself** (`_is_opacity_reset_step`). The opacity reset is the step that clears floaters, the stray Gaussians left hanging in mid-air.
  - gsplat's reset condition uses a bitwise `&` where it means `and`, which makes it always false ([gsplat#797](https://github.com/nerfstudio-project/gsplat/issues/797)). [gsplat#776](https://github.com/nerfstudio-project/gsplat/pull/776) fixes it on gsplat's `main`, but no release carries the fix yet.
  - On upgrading to a release that does, delete `_is_opacity_reset_step` and pass `reset_every=iterations * 3000 // 30_000` to `DefaultStrategy` in `_build_strategy`. Without `reset_every`, gsplat falls back to its unscaled 3000-step default, which resets only once in a 10k run.

---

## 9. Infra (Terraform / AWS)

### 9.1 Structure & state

- **All of `infra/` shares one state**, with its nine logical areas (network, registry, data, worker IAM, worker sweeper, web, settings, alarms, budgets) split across separate `.tf` files for readability ([Infra](ARCHITECTURE.md#8-infra)). Nothing references another file by name, only by resource address in that one state, so moving a resource between files or renaming an area is a file-organization change only.
- **Never add the state bucket as a resource in `infra/`.** Skip creating it ([Going live](RUNBOOK.md#22-going-live)) and `terraform init` fails.
- **`infra/tests/*.tftest.hcl` run fully offline via `mock_provider "aws" {}`.**
  - Every file needs two `mock_provider "aws"` blocks — one default, one `alias = "billing"` — since a bare `mock_provider "aws" {}` only covers the unaliased provider configuration and `providers.tf` declares a second one for `us-east-1`.
  - An assertion that a value follows a variable has to run against a second value of that variable, in a `run` block with its own `variables {}`.
    - Written against the file-level fixture, `"ai-gaussian-splatter.${var.domain_zone_name}"` and `"ai-gaussian-splatter.example.com"` are the same string. The assertion then passes whether the resource reads `local.app_hostname` or hardcodes the hostname.
    - `hostnames_follow_the_zone_variable` (`infra/tests/web.tftest.hcl`) and `cors_origins_follow_the_zone_variable` (`infra/tests/data.tftest.hcl`) are the runs that own that fact.
- **Terraform reads `aws login` credentials only through a recent AWS provider.**
  - An older `hashicorp/aws` fails at the first `plan` with `No valid credential sources found`, even though `terraform init` succeeds, because the S3 backend reads the credentials itself.
  - `terraform version` in `infra/` names the provider version actually installed.

### 9.2 Networking & TLS

- **The ACM cert (`infra/web.tf`) takes no explicit `provider`**, so it inherits the default provider's `var.aws_region` — required, since an ALB can only reference a certificate in its own region.
  - Same hostname in another region is normal (certs are free).
- **Set the HTTPS listener's `ssl_policy` explicitly** (`ELBSecurityPolicy-TLS13-1-2-2021-06`). Leaving it unset defaults to the weak `ELBSecurityPolicy-2016-08` (TLS 1.0/1.1), not the console's strong default.
- **Don't add a `data "aws_route53_zone"` block.** The zone is referenced by ID only (`var.hosted_zone_id`), for the reason in [TLS & DNS](ARCHITECTURE.md#93-tls--dns).
- **The ALB's `0.0.0.0/0` ingress rules are explicit resources** (`aws_vpc_security_group_ingress_rule.alb_https`/`alb_http` in `infra/network.tf`). Deleting these two resources still applies cleanly and refuses every connection, so their presence is what actually matters, not an assumption that some other resource implies them.
- **A second ingress rule on `aws_security_group.web` opens a path from the internet.**
  - Tasks are in public subnets with a public IP and no NAT.
  - That group's single rule, `aws_vpc_security_group_ingress_rule.web_from_alb` (`infra/web.tf`), sourced from the ALB security group on `local.container_port`, is the only network control ([Networking](ARCHITECTURE.md#92-networking)).
  - `infra/tests/network.tftest.hcl` and `infra/tests/web.tftest.hcl` assert this. Tripping either is a security change.
- **`KEEP_ALIVE_TIMEOUT` must exceed the ALB idle timeout (300s), or healthy deploys serve intermittent 502s.**
  - Node's default keep-alive is 5s; Next standalone only overrides via `KEEP_ALIVE_TIMEOUT`. ALB then hands requests to sockets the app already closed — no app log entry.
  - `infra/locals.tf` sets the idle timeout to 300s and the keep-alive to 305000 ms. A crop writes no response bytes until it finishes, so the idle timeout is how long that request may run. `web/app/api/v1/splats/[splatId]/crop/route.ts`'s `CROP_DEADLINE_MS` is the same 300s. Raising one without the others reopens the gap.

### 9.3 IAM & secrets

- **`ec2:RunInstances` needs two separate IAM statements, not one** (`infra/web.tf`'s `aws_iam_role_policy.task`, `Sid`s `RunInstances`/`RunInstancesTagged`).
  - IAM authorizes it against each resource the request touches; `web/lib/server/workerLauncher.ts` tags only the instance, so `aws:RequestTag` is absent for the AMI, subnet, and security group and a single conditioned statement denies the whole call.
  - `ec2:CreateTags` (scoped by `ec2:CreateAction`) is a separate statement that tagging-on-launch also requires. `infra/tests/web.tftest.hcl` pins all three staying split.
  - Every role's grants live in one `aws_iam_role_policy` resource per role, one `Sid`-tagged statement per grant — not one resource per grant — so tests address statements by `Sid` instead of by a dedicated resource name.
- **The Clerk secret is referenced by ARN (`var.clerk_secret_key_arn`), never created.** It must exist before the first apply ([Going live](RUNBOOK.md#22-going-live)).
  - A partial ARN applies clean and only fails at task start, because ECS resolves `valueFrom` at task start rather than at apply ([Clerk secret](ARCHITECTURE.md#94-clerk-secret)).
  - A variable validation checks the ARN's shape and names this secret specifically. `aws_iam_role_policy.execution`'s precondition checks it names this deploy's own account and region.
  - Neither confirms the value behind the ARN, so a copy-paste of the wrong environment's secret still applies clean. Check with `aws secretsmanager describe-secret` before applying.
- **The RDS master credentials come from `manage_master_user_password = true`** (`infra/data.tf`), not a hand-rolled secret.
  - RDS creates and rotates its own Secrets Manager secret holding both `username` and `password`; `infra/web.tf` reads both fields off `aws_db_instance.main.master_user_secret[0].secret_arn`.

### 9.4 Deploy: image tags

- **Image tags are `<web-tree-id>-web` and `<web-tree-id>-migrate`, not commit SHAs, and the ECR repository (`infra/registry.tf`) is `IMMUTABLE`.** `scripts/lib/terraform.sh`'s `tf_get_web_image_tag` is the one definition, used by `.github/workflows/deploy.yml` and by the no-service fallback in the same file.
  - It truncates to a fixed 12 characters rather than calling `git rev-parse --short`, whose length tracks the local object count and so differs between CI's shallow checkout and a full clone. `scripts/dev/terraform-test-lib.sh` pins the width.
  - One ECR repository (`ai-gaussian-splatter`) holds both build targets of `web/Dockerfile`; the suffix is what tells them apart, and `infra/web.tf` appends it.
  - `var.web_image_tag`/`var.migrate_image_tag` take a bare abbreviated hex object id; a variable `validation` block in `infra/variables.tf` refuses any other shape before `terraform plan` ever reaches AWS.
  - A pushed tag can never be repointed, so the deploy job skips any build whose tag is already in the ECR repository. That is what makes it re-runnable from any step, and what keeps an unchanged `web/` from rebuilding.
  - Per-build tags exist to keep the deployment circuit breaker's rollback meaningful: with a moving tag every release shares one task definition, and a rollback re-pulls the image that just failed.
- **A push that leaves `web/` byte-identical builds nothing and leaves the service's *image* unchanged. It does not mean the service keeps running.** `aws_ecs_service.web` names `aws_ecs_task_definition.web.arn`, a revision-qualified ARN with no `ignore_changes`, so any task-definition change registers a new revision and ECS replaces the tasks.
  - The image is one field among many in that task definition. `WORKER_RECONSTRUCT_IMAGE_URI`, `WORKER_TRAIN_IMAGE_URI`, `KEEP_ALIVE_TIMEOUT`, `cpu`/`memory`, `APP_ORIGIN`, and the Clerk and RDS wiring all live there too, and all of them are editable from `infra/` alone.
  - That rollout is load-bearing, not a leak. The worker-image flow depends on it: a deploy carries a new `WORKER_IMAGE_TAG` into both worker image URIs, and only a task replacement puts them in front of `web/lib/server/workerLauncher.ts` ([Releasing a worker change](RUNBOOK.md#23-releasing-a-worker-change)).
  - It lands in the *first* apply, which is untargeted. The roll-forward apply is the no-op on such a push, not the other way round.
  - **The migration task still runs, and gating it on the tag is a trap** ([Migration ordering](ARCHITECTURE.md#113-migration-ordering)).
  - `HEAD:web` is tree-root relative, so the `working-directory: infra` on "Resolve tags" doesn't change what it reads.
  - **Keep the truncation a parameter expansion, not a pipe through `cut`.** `git rev-parse` echoes an argument it cannot resolve back to stdout before exiting non-zero.
    - A pipeline reports only its last command's status unless the caller set pipefail. `.github/workflows/deploy.yml` names no `shell:`, so its steps run under Actions' default `bash -e {0}`, which leaves pipefail off.
    - A piped helper would therefore return 0 and tag images `HEAD:web-web`. `scripts/dev/terraform-test-lib.sh` drops pipefail to pin this.
  - The files `web/.dockerignore` excludes (`web/e2e/`, `web/tests/`, `web/playwright.config.ts`, `**/*.test.ts`) still change the tree id, so touching one costs a rebuild and a rollout of identical bytes. That is the safe direction to be wrong in.
- **A build input outside `web/` reaches production only through a change under `web/`**, and `gh run rerun` resolves the same tag and so rebuilds nothing. What that covers, and how to map a tag back to a commit, are in [Image tags](ARCHITECTURE.md#111-image-tags).
- **Two separate image-tag variables, one default.**
  - `web_image_tag` is the Fargate service's own image; `migrate_image_tag` is the migration task definition's, and falls back to `web_image_tag` when left empty (`infra/locals.tf`'s `local.migrate_image_tag`).
  - A plan or apply that sets only `web_image_tag`, as `scripts/prod/terraform-plan.sh` does, uses one build for both roles.
  - `.github/workflows/deploy.yml` is the one caller that ever diverges the two — see [Migration ordering](ARCHITECTURE.md#113-migration-ordering) for why.
  - `ai-gaussian-splatter-migrate` (task family), `ai-gaussian-splatter-migrate-task` (migration task role), `ai-gaussian-splatter-execution` (execution role), `ai-gaussian-splatter-task` (web task role), and `ai-gaussian-splatter-worker` (worker instance role) are fixed literal names, because `scripts/prod/ci-role-policies/deploy.json` grants the CI role `ecs:RunTask` and `iam:PassRole` on them by name. Renaming one in `infra/` alone fails the next deploy with `AccessDenied`.
    - The cluster and service names (`CLUSTER_NAME`/`SERVICE_NAME`) are fixed too. Rotating the Clerk secret is a write plus `aws ecs update-service --force-new-deployment`, not a `terraform apply`, and [Rotating the Clerk secret](RUNBOOK.md#34-rotating-the-clerk-secret) writes those names out literally.
- **The worker images live in their own ECR repository (`ai-gaussian-splatter-worker`, `infra/registry.tf`), separate from the web ECR repository above, and `var.worker_image_tag` has no default.**
  - No deploy builds them, so this variable only changes when `scripts/prod/worker-push-image.sh` builds and pushes new ones from a workstation ([Releasing a worker change](RUNBOOK.md#23-releasing-a-worker-change)).
  - Their tag is `worker/`'s git tree id on `origin/main`, from `tf_get_worker_image_tag` in `scripts/lib/terraform.sh`, truncated the same way as the web tag. The script builds an extract of `origin/main`, never the checkout, so the tag always names what is in the image.
  - A tree whose images are already pushed skips the build, so a re-run never hits `ImageTagAlreadyExists`.
  - Its lifecycle policy keeps far fewer images (`local.worker_releases_kept`, currently 2) than the web ECR repository's `local.releases_kept` (10).
    - The worker images cost real money to retain at ~0.7 GB and ~5.2 GB compressed, the size ECR bills. They are also part of no ECS rollback mechanism, since `web/lib/server/workerLauncher.ts` just reads whichever URI it is handed.
    - The count is per tag suffix, with one rule each for `-reconstruct` and `-train`, so both halves of a release expire together.

### 9.5 Variables & state backend

- **No placeholder-value fallback for required variables.**
  - `terraform validate` and `terraform test` (`mock_provider`) never touch real AWS, so required variables (`worker_ami_id`, `alert_email`, `domain_zone_name`, `hosted_zone_id`, `clerk_secret_key_arn`, `web_image_tag`, `worker_image_tag`) simply have no default in `infra/variables.tf`. CI's `infra` job never has to supply one.
  - A real `terraform plan`/`apply` fails immediately when one is unset.
  - `.github/workflows/deploy.yml` maps each from a GitHub repository variable, though, and an unset GitHub repository variable arrives as `""`, which Terraform accepts as a value. There only a `validation` block catches it, so every required variable has one that rejects `""`. Give any new required variable one too.
- **Editing an initial value in `local.runtime_settings` (`infra/locals.tf`) changes nothing on an existing stack.** `infra/settings.tf` ignores later changes to each parameter's value, so an apply never resets a tuned setting. Change a live value with `scripts/prod/ssm.sh` ([Tuning runtime settings](RUNBOOK.md#26-tuning-runtime-settings)).
- **The runtime settings' env vars (`MAX_JOBS_PER_DAY`, `PROCESSING_ENABLED`, …) only apply where `RUNTIME_SETTINGS_PATH` is unset.** The ECS task sets it, so in production those env vars are ignored and SSM is the only source. Local dev and the tests leave it unset.
- **`var.aws_region`'s default in `infra/variables.tf` is the only place the region is written.** `scripts/lib/terraform.sh`'s `tf_get_aws_region` reads it, and every AWS CLI call in `scripts/` plus the `Resolve region` step in `.github/workflows/deploy.yml` take it from there.
  - Two places keep their own copy, neither of which reaches AWS. `scripts/dev/setup.sh aws` uses `web/.env`'s own `AWS_REGION`, so the dev buckets match the region `web/lib/server/env.ts` signs upload URLs for; a new `web/.env` is seeded from the same default. `.github/workflows/ci.yml`'s web job sets it as a fixture beside `AWS_ACCESS_KEY_ID: testing`.
  - The Budgets provider (`infra/budgets.tf`) stays pinned to `us-east-1` — see [Stack construction](#96-stack-construction).
  - Moving the region means a teardown, then the whole of [Deploying to production](RUNBOOK.md#2-deploying-to-production) again. Nothing migrates an ALB, an RDS instance, or an ECR repository across regions. The state bucket, the Clerk secret, the CI role's ARNs, and `WORKER_AMI_ID` are region-specific as well. So is the committed RDS CA bundle, which needs a root CA for the new region ([Refreshing the RDS CA bundle](RUNBOOK.md#35-refreshing-the-rds-ca-bundle)).
  - Tear down before editing the default. `terraform init` looks for the state bucket in whatever the default currently says, so an edited default points `scripts/prod/teardown.sh` at a bucket that doesn't exist while the old stack keeps billing. The script then reports nothing to destroy.
- **The account id used to build IAM/ARN resources comes from `data.aws_caller_identity.current`**, evaluated fresh on every real plan or apply.
  - `.github/workflows/deploy.yml` still validates its own `AWS_ACCOUNT_ID` GitHub repository variable, but only to build the CI role's ARN and the state bucket name — nothing in `infra/` itself reads that environment variable.
- **The state bucket name (`ai-gaussian-splatter-tfstate-<account-id>`) is passed to `terraform init` via `-backend-config`, never hardcoded in `infra/providers.tf`.**
  - The bucket is account-specific and created once by hand; baking its name into the shared `backend "s3"` block would make the whole config account-specific too.

### 9.6 Stack construction

- **The billing/budgets resources (`infra/budgets.tf`) use a second, aliased `provider = aws.billing` (`us-east-1`).** The Budgets API only exists in `us-east-1`, regardless of where the rest of the app runs.

---

## 10. Database

### 10.1 Schema & migrations (Drizzle)

- **Schema edits don't write SQL — always `pnpm db:generate`.**
  - Types update on save of `web/lib/server/db/schema.ts`, so `tsc` stays green while the DB drifts.
  - Flow: edit → `db:generate` → review `web/drizzle/` → `db:migrate`. Don't hand-edit `drizzle/meta/`. `web/drizzle/` is Biome-excluded.
- **Write column names explicitly (`uuid("user_id")`); don't use `casing: "snake_case"`.**
  - That option must match in both `web/drizzle.config.ts` and the runtime `drizzle()` call, or schema and queries disagree silently. It affects identifiers only, not enum values.
- **Enum values are snake_case in Postgres, TypeScript, and JSON.**
  - `pgEnum` labels *are* the DB labels; tuples live in `web/lib/statuses.ts`, imported by `web/lib/server/db/schema.ts`. Worker emits the same strings — no translation on the callback route.
- **Migrations must be safe to run against the *previous* release's code.**
  - CI applies each migration before rolling the service forward (`.github/workflows/deploy.yml`), but a circuit-breaker rollback of the *service* does not undo an already-applied migration — the two are orthogonal once the migration has committed.
  - Expand/contract only: add a nullable column, backfill, add the constraint in a *later* release. Never a same-release drop, rename, or `NOT NULL` with no default.

### 10.2 Query patterns

- **UUID-check path params before the DB** — `uuid` columns turn `/api/v1/splats/abc` into Postgres `22P02` → 500. Use `requireUuid()` (routes) or `isUuid()` (`web/lib/server/httpError.ts`; on a miss, `web/lib/server/data.ts` returns null and the page calls `notFound()`).
- **A write that moves a job forward is conditional on the job not having ended** (`notInArray(jobs.status, JOB_ENDED_STATUSES)`). A cancel (`web/lib/server/cancelJob.ts`) can land between any read and write. An unconditional write resurrects the cancelled job after its worker has already been stopped.
- **Missing row is `undefined`, not `null`.** Idiom: `const [row] = await getDb().select()…limit(1)` then `if (row === undefined)`.
- **`onConflictDoNothing()` returns zero rows from `.returning()`.** `getOrCreateUser` uses `onConflictDoUpdate` with no-op `set: { clerkUserId }` so Postgres returns the existing row.
- **Upsert `set` must reference the column, not a pre-read JS value** — e.g. ``count: sql`${rateLimitCounters.count} + 1` ``. A plain `{ count: n + 1 }` reopens the race. Confirm real SQL with `log_statement='all'` or `drizzle(pool, { logger: true })`.
- **`.$onUpdate(() => new Date())` drives `updatedAt`** — no DB trigger; raw `sql` UPDATE skips it.

### 10.3 Local dev & tests

- **`await closeDb()` in `afterAll`** or Vitest hangs (open `pg` Pool). `web/tests/migrate-test-db.ts` closes its own migration pool in `finally`.
- **The `server` Vitest project fails outright when it can't reach `TEST_DATABASE_URL`'s Postgres**, so a green run means the DB tests actually ran.
  - `web/tests/migrate-test-db.ts` fails before any test starts, including the server tests that never touch Postgres.
  - CI starts Postgres as a `podman run` step in `.github/workflows/ci.yml`, not a `services:` container, and creates the same two databases as `scripts/dev/db.sh` — see [Postgres connectivity & TLS](ARCHITECTURE.md#7-postgres-connectivity--tls).
  - Locally `web/vitest.config.mts` defaults it to the `ai_gaussian_splatter_test` database on `splat-pg`. Run `scripts/dev/db.sh up` if Postgres seems missing ([`RUNBOOK.md`](RUNBOOK.md#12-web-frontend--rest-api)).
- **`fileParallelism: false` in `web/vitest.config.mts`.**
  - DB-backed files share one DB and clear tables in `beforeEach`; parallel runs delete each other's fixtures. Per-worker DBs would restore parallelism.
  - Transaction-per-test can't cover the real concurrency tests (`getOrCreateUser` race, rate-limit atomicity) — one connection serializes queries.

### 10.4 Connecting to RDS in production

- **Connection string assembly.** RDS secrets are JSON (`username`/`password`); ECS can inject only one JSON field at a time — no formatted `postgresql://` URL.
  - `infra/web.tf` projects `DATABASE_USER` from the secret for both containers and passes `DATABASE_HOST`/`DATABASE_PORT`/`DATABASE_NAME` as env.
  - `web/scripts/db-migrate.cjs` calls `web/lib/server/databaseUrl.ts`'s `resolveDatabaseUrl()` to reassemble and percent-encode a full URL from those plus a password; local dev, CI, and the migration task all take that same path. The long-lived web service doesn't — see the next bullet.
  - Tests: `infra/tests/web.tftest.hcl`, `web/lib/server/tests/databaseUrl.test.ts`.
- **The web service fetches its own DB password at connect time; the migration task doesn't.** RDS rotates its managed master-password secret on a schedule ([Master password refresh](ARCHITECTURE.md#71-master-password-refresh)).
  - A password ECS injects once as an env var at task start goes stale for anything long-lived, since Postgres doesn't re-authenticate already-open connections but does reject new ones with the old one.
  - `infra/web.tf` gives the web task only `DATABASE_USER` as a secret, plus a plain `DATABASE_SECRET_ARN` env var naming (not holding) the RDS secret.
  - `web/lib/server/db/index.ts`'s `getDb()` passes `pg.Pool` a `password` **function** (`web/lib/server/databaseUrl.ts`'s `fetchDatabasePassword`, cached 5 minutes) instead of a string, so it re-fetches on every new physical connection rather than once.
  - A rotation makes that cached copy wrong straight away, so `getDb()` builds a `SecretPasswordPool` that clears the cache and retries once when Postgres rejects the password (`28P01`).
  - `pg`'s dynamic password only works with `Pool`'s discrete `host`/`port`/`database`/`user`/`password` fields, not a `connectionString`. That is why `getDb()` builds no connection string, while `web/scripts/db-migrate.cjs` does.
  - The migration task takes a static `DATABASE_PASSWORD` secret instead. It runs for seconds and exits, well inside the rotation window, so the value can't go stale.
- **TLS.** RDS forces SSL, and `pg` defaults to no TLS → `no pg_hba.conf entry ... no encryption`.
  - Nothing in `infra/` sets this. RDS's default Postgres parameter group carries `rds.force_ssl = 1`, and `infra/data.tf` declares no parameter group of its own, so attaching one later would have to keep it.
  - `/api/v1/healthz` never hits the DB, so ECS can look healthy while queries 500.
  - Node's `?sslmode=require` is `verify-full`, not libpq's encrypt-only. Without Amazon's CA you get `UNABLE_TO_VERIFY_LEAF_SIGNATURE`.
  - Fix: bake the RDS CA bundle into the image (`web/Dockerfile`), set `DATABASE_SSL_CA` from `infra/web.tf`, pass `ssl: { ca }` in `web/lib/server/databaseUrl.ts`; leave `rejectUnauthorized` at default `true`. Do not use `rejectUnauthorized: false`. (Node's `sslmode` behavior was checked empirically; libpq docs don't transfer.)
  - Local dev and CI run a plain, TLS-less Postgres — `DATABASE_SSL_CA` unset makes `databaseSsl()` return undefined and the connection plain — so this whole path is otherwise unexercised until a real AWS deploy.
- **Production is read through `scripts/prod/db-tunnel.sh`, as `splatter_readonly`, never as the master user.** The master secret belongs to the web service and the migration task. The reason for the tunnel is in [Reading production data](ARCHITECTURE.md#72-reading-production-data), and the steps are in [Querying the production database](RUNBOOK.md#36-querying-the-production-database).
  - The client's SSL mode is "required" with no hostname verification, because the certificate RDS presents doesn't name `127.0.0.1`.
  - `web/drizzle/0001_readonly_role.sql` grants `rds_iam` only where that role exists, since local dev and CI Postgres have no such role. A later migration that touches an RDS-only role needs the same guard.
- **`drizzle-kit`'s CLI driver silently ignores a sibling `ssl` field in `dbCredentials` whenever `url` is also set** (checked against `drizzle-kit/bin.cjs`: `"url" in credentials ? new pg.Pool({connectionString: credentials.url}) : new pg.Pool({...credentials, ssl})`). The `url` branch never even looks at `ssl`.
  - `web/drizzle.config.ts`'s `dbCredentials` sets both, so this is dead code there. It only matters for `pnpm db:studio` against a TLS-required database, which fails loudly (the server refuses the plaintext connection) rather than connecting insecurely.
  - `pnpm db:migrate` is unaffected: `web/scripts/db-migrate.cjs` builds its own `Pool` directly, bypassing drizzle-kit's CLI driver entirely.

---

## 11. State / what's next

Scaffolding (three packages + CI) is in place. Host-run `next dev` can 500 with `ECONNREFUSED ::1` in sandboxes that block loopback to the Next proxy process. That is a sandbox limit, not an app bug.

- **Production is not deployed.** It ran on AWS and was torn down to cut cost, so there is no live site, and the `scripts/prod/` scripts other than `scripts/prod/bootstrap.sh` have nothing to act on. `DEPLOY_ENABLED` is unset, so a merge to `main` deploys nothing ([Workflows & branch protection](#71-workflows--branch-protection)). [Deploying to production](RUNBOOK.md#2-deploying-to-production) brings it back.

Known gaps, priority order:

1. **No E2E coverage.** `web/e2e/` doesn't exist yet, so CI skips Playwright; share/view pages SSR from the DB with no seeded test DB to run against. Seed one and add a spec.
2. **The worker's lifetime ceiling has been measured against only five captures of 56 to 100 photos.** The `worker-max-lifetime-minutes` setting defaults to 30 minutes. `scripts/prod/logs-timings.sh` prints the per-phase split. Times below run from instance boot to upload.
   - Reconstruct defaults to a CPU instance. It took about 4 minutes for 67 photos on a `c7a.8xlarge`, about 5 minutes for 80 photos, and about 10.5 minutes for 100 photos on a `c7i.8xlarge`. For those 100 photos, feature extraction took 1.9 minutes, exhaustive matching 1.6 and `mapper` 4.2.
   - The train stage took 5.8 to 8.5 minutes for 56 to 100 photos on a `g6.xlarge` or `g6.2xlarge`. The 10,000-iteration `train_loop` took 2.7 to 4.3 of those minutes and peaked under 4 GB of GPU memory.
   - Every train stage also spends about 3.5 minutes on fixed costs: 1.5 for OS boot, 1.5 for pulling the 5.2 GB compressed image, and 0.5 for starting the container.
   - Exhaustive matching grows with the square of the photo count, so it is the phase most likely to near the ceiling on a CPU. Feature extraction ran on 15 threads under the memory cap, while matching ran on all 32 vCPUs at 100%.
   - A legitimately slow stage that runs past it is terminated and failed exactly like a hang.
   - When the instance's own shutdown fires, no one is emailed. The sweeper only emails about instances whose own shutdown never fired ([Compute](ARCHITECTURE.md#3-compute)).
3. **A well-formed but wrong `alert_email` still deploys green.**
   - `infra/variables.tf`'s validation catches a non-email string, but a typo'd address that is still email-shaped (`alert+email@gmial.com`) passes it.
   - The sweeper's SNS email subscription is the one place a typo shows. It stays `PendingConfirmation` until someone clicks the link AWS sends, so a subscription that never confirms points to a wrong address ([Going live](RUNBOOK.md#22-going-live)). The AWS Budget emails the address directly and has no such state.

**M0 has run on AWS:** a real capture has been through COLMAP→gsplat on GPU spot instances and opened in the viewer.
