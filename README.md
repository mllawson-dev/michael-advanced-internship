# Summarist

A full-stack book-summary and audiobook app, built in a virtual internship with
Next.js (App Router), React, TypeScript, Firebase Authentication, Firestore and
Stripe (test mode).

**[Live site](https://summarist-michael-lawson.vercel.app/)** ·
**[Case study](https://www.mll-creativeeng.com/case-studies/summarist/)**

![The For You feed: a sidebar, a selected book and rows of recommended and suggested books](docs/summarist-for-you.jpg)

## About this project

This was a virtual internship. I received a written brief, a reference design,
a static HTML starter (`index.html`, `style.css` and `assets/`, kept unchanged
for reference; the first three commits are that starter) and a public book API.
I rebuilt the product in eleven stages, each on its own branch and merged
through a pull request. The sections below record each stage in order.

Features: a responsive marketing homepage; email/password, Google, and guest
login with password reset; a For You feed; book details; a reader and audio
player; search by title or author; a saved and finished-book library; monthly
and annual subscription checkout with a seven-day trial; and account settings.

Highlights:

- **Server-checked access.** Premium content comes through a server route that
  verifies the Firebase ID token (including revocation) and the live Stripe
  subscription. Firestore rules deny all direct browser access.
- **Webhooks that can't be replayed into the wrong state.** Signature
  verification, test-mode only, event IDs deduplicated in a transaction, and a
  refund or dispute block that later events can't clear.
- **40 tests** on Node's built-in test runner, plus one Firebase emulator test.

## Run locally

Use Node.js 24 LTS (the project pin is in `.nvmrc`) and npm:

```sh
nvm use
npm ci
npm run dev
```

If you do not use nvm, select Node.js 24 with your installed version manager.
Open http://localhost:3000. The homepage runs without configuration; sign-in,
library, and billing need the Firebase and Stripe settings in `.env.example`
(copy it to `.env.local`) or the local emulator setup described below.

## Checks

```sh
npm run lint
npm run typecheck
npm run build
npm start
```

`npm start` serves the production build at http://localhost:3001 after
`npm run build`. Development uses http://localhost:3000.
Type checking generates Next.js route types before running TypeScript.

## Deploy to Vercel

1. Import the repository in Vercel; it detects Next.js. Use Node.js 24.
2. Add these environment variables (Production):
   - `NEXT_PUBLIC_AUTH_MODE=firebase` and the six `NEXT_PUBLIC_FIREBASE_*` values.
   - `FIREBASE_SERVICE_ACCOUNT_KEY`: the full contents of the Firebase
     service-account JSON file (Project settings → Service accounts →
     Generate new private key). Its `project_id` must match
     `NEXT_PUBLIC_FIREBASE_PROJECT_ID`. Do not set `GOOGLE_APPLICATION_CREDENTIALS`.
   - `STRIPE_SECRET_KEY` (test mode, `sk_test_…`), `STRIPE_MONTHLY_PRICE_ID`,
     and `STRIPE_ANNUAL_PRICE_ID`.
   - `APP_URL`: the deployment's exact `https://` origin, with no trailing path.
3. In Firebase Authentication → Settings → Authorized domains, add the Vercel domain.
4. In the Stripe test-mode dashboard, add a webhook endpoint at
   `https://<domain>/api/billing/webhook` for `checkout.session.completed`,
   `customer.subscription.created`, `customer.subscription.updated`,
   `customer.subscription.deleted`, `charge.refunded`, and
   `charge.dispute.created`. Put its signing secret in `STRIPE_WEBHOOK_SECRET`.
5. Redeploy so the new variables take effect.

Live Stripe keys and live webhook events are rejected by design.

## Structure

- `app/`: Next.js App Router pages, components, API routes, and plain CSS.
  - `app/(app)/`: signed-in pages (For You, book, player, library, plans, settings).
  - `app/api/`: server routes for book content, the library, and Stripe billing.
  - `app/lib/`: shared book, search, access, library, and billing logic.
- `tests/`: Node test runner suites for auth, books, billing, and the library.
- `firestore.rules`: denies all direct client access; data goes through server routes.
- `public/assets/`: byte-for-byte copies of the supplied image assets.
- `index.html`, `style.css`, and `assets/`: unchanged starter references.
- `.env.example`: Firebase browser configuration and Stripe server-only
  test-mode variables; copy to `.env.local`.

Next.js, React, Firebase, Firebase Admin, and Stripe are runtime dependencies.
TypeScript, ESLint, and Next.js lint rules provide development checks. Versions
are pinned in `package.json` and resolved in `package-lock.json`. Roboto is
self-hosted by `next/font/google`; builds need network access to download it.
Testimonials and numerical claims on the homepage are supplied internship
reference content, not live analytics.

The sections below document each build stage in order.

## Local authentication without a Firebase account

Use Node 24 (`nvm use`) and install dependencies with `npm ci`. No Google login,
Firebase project, billing, or production credentials are required for this mode.

In terminal 1:

```sh
npm run emulators
```

In terminal 2:

```sh
npm run dev:local
```

Open http://localhost:3000 (or the port printed by Next). Emulator UI is at
http://127.0.0.1:4000. Use test credentials only. Register with email/password,
log out and log back in, or choose Guest login. Successful sign-in goes to
`/for-you`; this stage displays account status, with book content coming later.
Firebase's SDK restores the local session on reload. Guest accounts use native
anonymous authentication. No application database or protected server resource
is introduced in this stage; client auth state is not a server authorization guard.

The emulator binds only to 127.0.0.1:9099 and uses project `demo-summarist`.
Emulator accounts are temporary and reset when the emulator restarts. They are
not production accounts and will not migrate to live Firebase. If stale sessions
remain after an emulator reset, log out and sign in again.

`npm run dev` and `npm run build` use the mode set in `.env.local`;
auth remains disabled when `NEXT_PUBLIC_AUTH_MODE` is unset or unknown. Emulator mode also
refuses non-loopback browser hosts and never falls back to a live Firebase API.
To test an optimized local auth build, use `npm run build:local` then `npm start`.
The emulator commands override live mode and never use live configuration.
Server authorization and database access rules must be added before protected data is introduced.

Local auth regression checks (start the emulator before the second command):

```sh
npm run test:auth-config
npm run test:auth-emulator
```

The gRPC 1.x override in package.json resolves an advisory in Firebase's bundled
Firestore dependency; this app currently imports only Firebase App and Auth.


## Live Firebase Authentication

Copy `.env.example` to `.env.local`, set `NEXT_PUBLIC_AUTH_MODE=firebase`, and fill
in the Firebase Web app configuration for your project. `.env.local` is ignored
by git. Restart Next after changing these values; public environment variables
are embedded at build time. Set the same variables in the deployment environment
before building a hosted release. Analytics is not initialized.

In Firebase Console → Authentication → Sign-in method, enable **Email/Password**
and **Anonymous** (for Guest login). Under Authentication → Settings → Authorized
domains, add your local/hosted hostname as needed. Local emulator accounts do not
transfer to the live project. Live tests create actual Firebase Auth users.

`npm run dev` uses live mode when configured; `npm run dev:local` always uses the
loopback-only demo emulator. Different Firebase app names isolate their sessions.
Missing configuration, unknown mode, or an emulator/live mismatch fails closed.
There is no automatic fallback from one mode to the other.

## Stage 4 app layout

The `(app)` route group shares a desktop sidebar, header, content area, and native
mobile navigation dialog across `/for-you`, `/library`, and `/settings`. It does
not wrap the homepage; future sales pages should stay outside this group too.
Navigation reflects the active route, closes after route changes or Escape, and
returns focus after dismissal. Mobile Login closes navigation before opening
the shared authentication dialog. The existing auth provider remains at the root.

Book search is visibly disabled until its later functional stage. Library and
Settings are labelled route scaffolds, with no saved books, subscription records,
or account-setting actions yet. `/for-you` now begins Stage 5 with the API-backed Selected Book section. No new dependency is required.


## Avoid stale local preview servers

Use `npm run dev` for day-to-day work on port 3000. For a production preview,
stop any running `npm start` process, run `npm run build`, then run `npm start`
(on port 3001). Always restart the production preview after rebuilding, switching
branches, or moving routes: a running production server retains the route
manifest from its startup build. Separate ports also prevent `localhost` and
`127.0.0.1` from accidentally reaching different servers on IPv6 and IPv4.
Next.js already isolates development output in `.next/dev`; no custom cache
or authentication workaround is needed.


## Stage 5: Selected Book

`/for-you` fetches the public selected-book catalog on the server with a 10-second
request timeout and no persistent cache. The response is validated and reduced
to the fields the card needs. The API currently returns an array; the loader also
accepts the single-object shape described by the brief. Loading uses a Suspense
skeleton; empty and error responses have a retry control, and broken covers have
a text fallback. Only the supplied Firebase Storage image bucket is allowed.

The card is visible without login, matching the reference public catalog. No
private user data or subscription entitlement is read here. Book-detail navigation
and the actual audio duration remain deferred until their respective later stages.
Recommended and Suggested Books are implemented in the sections below.

Run `npm run test:books` for parsing, media validation, and upstream-state checks.


### Recommended Books

The Recommended For You row reads `getBooks?status=recommended` independently
from Selected Book, with its own Suspense skeleton and retry/empty/error states.
It preserves API order and validates unique IDs, rating range, boolean premium
flags, and the same restricted cover source. Cards show cover, title, author,
subtitle, rating, and a Premium pill only when `subscriptionRequired` is true.
The horizontal row supports touch scrolling and keyboard arrow scrolling when
focused; it enters the tab order only when its content overflows.

Cover failures use the same reusable fallback as Selected Book. Card navigation
and durations remain deferred with the book-detail and audio-player stages.
`npm run test:books` covers selected, recommended, and suggested response states.


### Suggested Books

Suggested Books reads `getBooks?status=suggested` independently and reuses the
shared `book-list.tsx` renderer and `book-cover.tsx` fallback. Each list has its
own loading, empty, error/retry states, scroll position, and section-prefixed
card IDs. API order, rating validation, premium flags, and media restrictions
are preserved. Suggested covers are lazy-loaded. No durations or book-detail
navigation are introduced in this step.

## Stage 6: Book Details

`/book/[id]` uses the existing app shell and a bounded, uncached public book API
loader. Route IDs are validated before fetching; response IDs, cover origins,
ratings, counts, descriptions, tags, and premium flags fail closed on malformed
data. Missing books use the route's not-found view; transient failures offer retry.
The client receives display fields and a validated audio URL for duration metadata, excluding summaries.
For You cards link to details with prefetch disabled to avoid fetching an entire
catalog's details in advance. The layout includes cover, title, author, subtitle,
rating count, key ideas, format, topics, book description, and author biography.
Read/Listen authentication and free/premium destination routing are implemented;
duration, player implementation, checkout, and optional library persistence remain deferred.
`npm run test:books` covers both catalog and detail loaders.

Book Details now provides Read/Listen actions. Signed-out actions open the shared
modal; successful authentication returns to the same validated local book route.
Session restoration disables actions. Authentication/configuration errors block
progress, and a signed-in user is never assumed to have a premium subscription.
Signed-in actions route free books to `/player/[id]` and premium books to
`/choose-plan`. Those routes provide explicit future-stage destination views,
without summary/audio content or payment controls. The player destination also
checks the restored session and premium flag when opened directly. No verified
subscription source exists yet, so login alone never unlocks premium books.
These are UI gates only, not server authorization for the public upstream API.

## Stage 7: Reader and Player

`/player/[id]` displays plain-text summaries with preserved paragraph breaks and
four text sizes. Listen links use `?mode=listen` to focus the audio region without
autoplay. The native audio element powers custom play/pause, ±10-second skip,
keyboard-accessible seeking, elapsed/total duration, speed selection, and retry.
Playback is scoped to this route and stops when its audio element is unmounted.
Session restoration, auth errors, signed-out users, and premium books fail closed
before mounting the content loader. Content requests are bounded and cancelled
on unmount; responses revalidate ID, premium status, and the restricted audio
bucket. Missing text/audio and request/media failures have explicit states.
These remain client UI gates over a public upstream API, not server authorization.
Premium entitlement verification remains deferred. Catalog and detail duration badges
load restricted audio metadata when visible, with an unavailable fallback.
`npm run test:books` includes content parsing and loader failure coverage.

## Stage 8: Search

The app header searches public books by title or author through
`getBooksByAuthorOrTitle`, debounced by 300 ms. Empty input makes no request;
queries are trimmed, bounded to 200 characters, and URL-encoded. Requests time out
after 10 seconds and are aborted on query change/unmount; stale responses cannot
replace the current results. The dropdown provides a loading skeleton, empty
message, error/retry, restricted cover fallback, and links to book details with
prefetch disabled. Only validated ID/title/author/cover fields enter search state.
Arrow Down moves to the first result, Tab traverses links, and Escape, outside
click, focus leaving the component, or navigation dismisses results. Search resets
on route changes. The home and choose-plan pages omit search; choose-plan also
omits the sidebar per the brief. The sidebar Search item remains unavailable.
`npm run test:books` includes search parsing, query validation/encoding, and failure
coverage. Explicit TypeScript import extensions are enabled for Node-native tests.

## Stage 9: Plans and test checkout

Plans offer monthly Premium ($9.99 USD) and annual Premium Plus ($59.99 USD),
with identical catalog access. Annual checkout offers a seven-day trial only when
no prior subscription trial exists for that Stripe customer. Registered Firebase
accounts are required; anonymous and emulator identities fail closed. Checkout
uses hosted Stripe TEST mode only, server-selected price IDs and an exact APP_URL
origin. The sales page preserves plan selection through login and cancellation.

Server routes under `/api/billing` verify Firebase ID tokens with revocation
checks before accessing user-scoped billing state. Newly tracked billing records
live in server-only `billingCustomers` and `billingEvents`; there is no historical
app billing data to backfill. Firestore deny-all browser rules protect these
collections. A Firestore lease serializes checkout; stable Stripe idempotency
keys recover lost create responses. Settings uses Stripe's customer portal.
Subscription reads reconcile current Stripe state rather than trusting a success
redirect; only allowlisted active/trialing subscriptions unlock premium content.
Premium content is loaded through `/api/books/[id]/content`, with independent
server identity/entitlement checks. The upstream source remains public.

Webhook raw bodies must pass Stripe signature verification and test-mode checks
before writes. Event IDs deduplicate transactionally. Full-refund/dispute events
persist a fail-closed billing block requiring owner review; other subscription
events cannot clear that block. Stripe subscription state is read on demand, so
cancellation/payment failures are reflected without trusting event ordering.
This conservative policy revokes all catalog entitlement for a customer with a
full refund/dispute; partial refunds do not automatically revoke access.

Local setup requires APP_URL, Stripe test key and prices, webhook signing secret,
and GOOGLE_APPLICATION_CREDENTIALS pointing outside the repository. Never commit
service-account JSON or secret keys. Forward Stripe events with the Stripe CLI to
`/api/billing/webhook`; configure the sandbox customer portal before testing it.
No production deployment or real charge is part of this stage.

## Stage 10: Settings

Settings now has a signed-out illustration and login action returning to
`/settings`, plus a guest-account explanation. Registered users see their email
and verified Basic/Premium/Premium Plus plan with a readable subscription status.
Basic accounts can upgrade through `/choose-plan`; existing subscriptions retain
billing-portal management and a manual status refresh. Authentication restoration
and subscription loading use skeletons. Verification failures show retry rather
than presenting an unverified Basic plan as current. Portal creation requires an
available registered session, uses a bounded request and exact Stripe portal
origin, and prevents duplicate clicks. No billing APIs or entitlement policies
were changed in this stage.

## Stage 11: Optional features

Authentication includes Firebase Google popup sign-in and a Forgot password mode
using Firebase's hosted reset-email flow. Both preserve the existing modal and
allowlisted return paths. Reset confirmation does not disclose whether an account
exists. Firebase owns provider abuse throttling and recovery email delivery;
configuration and SDK failures block the operation rather than bypassing it.
Enable **Google** in Firebase Authentication → Sign-in method, select a support
email, and ensure the website hostname is an authorized domain. Popup cancellation
and blocked popups have explicit messages. Existing email/password users should
use their original sign-in method if Firebase reports a provider conflict. No
custom OAuth callback, email service, or new dependency was added.

Book details supports adding/removing a title in My Library. `/library` lists
saved and finished books separately. A summary becomes finished on the native
audio element's `ended` event; finishing does not automatically save it. Failed
completion writes offer retry. Saved and finished flags are independent and writes
are idempotent merges, so finishing preserves a concurrently changed saved flag.
Saved/finished tracking begins in this stage; there is no historical data to
backfill. Text reading alone does not mark a book finished, matching the brief.

`/api/library` verifies a live Firebase ID token (including live anonymous guests)
and reads/writes only `libraries/{verified uid}/books/{validated book id}`.
Metadata comes from the validated book loader, never client-submitted fields.
Mutations check the configured APP_URL origin first. All guards and storage
failures fail closed; direct browser Firestore access remains denied. The existing
Admin credentials and Firestore setup used by billing are required; this does not
change billing eligibility for guests. Guest libraries belong to their anonymous
identity and do not transfer automatically to a registered account. Emulator-only
auth mode does not connect to live library storage. Library reads use bounded 100-record cursor pages, consumed by the client
under one cancellable request deadline. Removing an unfinished title deletes its
record; finished records retain their completion flag.

The homepage benefit headings cycle their active colour using CSS, with motion
disabled for `prefers-reduced-motion`. No timer, animation dependency or layout
shift is introduced.

Focused optional-feature checks: `npm run test:library`, `npm run typecheck`,
and `npm run lint`. Project-wide final verification follows this implementation.
