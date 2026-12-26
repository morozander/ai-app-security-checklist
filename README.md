# AI App Security Checklist

A pre-launch security checklist for web apps built with AI coding tools (Cursor, Claude Code, Lovable, Bolt, v0, Copilot and friends).

AI tools are great at making an app *work*. They are much worse at asking **who is allowed to see what**. The same mistakes show up again and again in AI-built apps: secrets shipped to the browser, auth checked only in middleware, database tables that anyone with the public key can read, and LLM features with no cost limits.

Go through this list before real users (and real attackers) arrive. Every item has a short **why**, so you can decide what applies to your app.

> **Severity:** 🔴 fix before launch · 🟠 fix soon after launch · 🟡 good practice

---

## Contents

1. [Secrets and API keys](#1-secrets-and-api-keys)
2. [Authentication](#2-authentication)
3. [Authorization and data access](#3-authorization-and-data-access)
4. [Backend-as-a-service (Supabase, Firebase)](#4-backend-as-a-service-supabase-firebase)
5. [Input handling and injection](#5-input-handling-and-injection)
6. [Data exposure](#6-data-exposure)
7. [LLM and agent features](#7-llm-and-agent-features)
8. [Dependencies and supply chain](#8-dependencies-and-supply-chain)
9. [Infrastructure and configuration](#9-infrastructure-and-configuration)
10. [Abuse, limits and cost](#10-abuse-limits-and-cost)
11. [Monitoring and incident response](#11-monitoring-and-incident-response)
12. [Use this checklist with an AI agent](#use-this-checklist-with-an-ai-agent)

---

## 1. Secrets and API keys

- [ ] 🔴 **No secret keys in client code.** Search the built bundle, not just the source. In Next.js anything prefixed `NEXT_PUBLIC_`, in Vite anything prefixed `VITE_`, ends up in the browser.
  *Why:* AI tools often "fix" a missing env var by moving it to the public prefix. OpenAI, Anthropic, Stripe secret and database keys must only live on the server.
- [ ] 🔴 **No secrets in git history.** Run [gitleaks](https://github.com/gitleaks/gitleaks) or [trufflehog](https://github.com/trufflesecurity/trufflehog) over the whole history, not just the latest commit.
  *Why:* deleting a key in a later commit does not remove it. If a key was ever committed to a public repo, **rotate it**.
- [ ] 🔴 **`.env` files are in `.gitignore`** and only `.env.example` (with fake values) is committed.
- [ ] 🟠 **Keys have the smallest scope possible**: restricted Stripe keys, per-environment keys, spending limits on LLM keys.
- [ ] 🟡 **You know how to rotate every key** and who owns each third-party account.

## 2. Authentication

- [ ] 🔴 **Use a proven auth provider or library** (Auth.js, Better Auth, Clerk, Supabase Auth, Cognito) instead of hand-written password handling.
  *Why:* AI-written auth code commonly gets hashing, token expiry or reset flows subtly wrong.
- [ ] 🔴 **Sessions are in `HttpOnly`, `Secure`, `SameSite` cookies**, not in `localStorage`.
- [ ] 🔴 **Password reset and email verification tokens** are single-use, expire, and can't be guessed.
- [ ] 🟠 **Login, signup and reset endpoints are rate limited.**
- [ ] 🟠 **Admin and other high-privilege accounts require MFA.**
- [ ] 🟡 **Logout and password change invalidate other sessions.**

## 3. Authorization and data access

This is where most AI-built apps fail.

- [ ] 🔴 **Every server endpoint checks the user and their permission**: API routes, Route Handlers, **Server Actions**, GraphQL resolvers, tRPC procedures, and webhooks (by signature, see below).
  *Why:* Server Actions and API routes are public HTTP endpoints. Hiding a button in the UI protects nothing.
- [ ] 🔴 **Middleware is not your only auth check.** In Next.js, do the real check next to the data (Server Components, Server Actions, Route Handlers or the data layer).
  *Why:* middleware can be bypassed or misconfigured with a matcher, and Vercel itself says Proxy/middleware is not an authorization boundary.
- [ ] 🔴 **Every route is covered by the middleware matcher, or checks auth in its own handler.**
  *Why:* the matcher is a list of paths. A route added later outside its pattern (for example a new `/api/v2` folder) silently skips the auth check, and nothing fails or warns. Add a test that lists your routes and fails when one is neither matched nor explicitly marked public.
- [ ] 🔴 **No IDOR on any method:** when a request contains an ID (`GET`, `PATCH`, `PUT` or `DELETE /api/invoices/123`), the server checks that the record belongs to the current user or their organization before reading, changing or deleting it.
  *Why:* AI-generated CRUD code usually does `findById(id)` and returns whatever it finds, and update and delete handlers often skip even that. Scope writes in the query itself (`where id = ? and owner_id = ?`) so a missed check can't touch someone else's row. Check IDs inside the request body too, for example a `PATCH` that moves a record to another `orgId`.
- [ ] 🔴 **Role checks happen on the server**, and the role comes from the session/database, never from the request body or a client-side flag.
- [ ] 🔴 **Paid access is granted only by the payment provider's webhook, handled on the server**, never by the success redirect or a client-side flag.
  *Why:* anyone can open the success URL (for example `/checkout/success?session_id=...`) without paying, and AI-built apps often unlock the plan on that page. Add an end-to-end test that access stays locked until the webhook for a successful payment arrives.
- [ ] 🔴 **Webhooks verify the provider's signature** (for example Stripe's `Stripe-Signature` header) and handle repeats safely.
  *Why:* a webhook endpoint is a public URL, so without a signature check anyone can post a fake "payment succeeded" event. Providers also retry, so the same event can arrive twice: process each event ID only once.
- [ ] 🟠 **Multi-tenant queries are always scoped** by `tenantId`/`orgId`, ideally in one shared data-access layer so nobody can forget it.
- [ ] 🟠 **Test it in CI with two accounts and while logged out:** user A, and a request with no session at all, try to read, update and delete user B's records by ID, and every request must fail with 401, 403 or 404.
  *Why:* broken object-level authorization looks fine in the UI and passes even when the route itself requires login. Only a direct request with someone else's ID shows it. Checks like `if (user && record.ownerId !== user.id)` block the wrong user but let an anonymous request through.

## 4. Backend-as-a-service (Supabase, Firebase)

- [ ] 🔴 **Supabase: Row Level Security is enabled on every table**, with policies that check `auth.uid()`.
  *Why:* the `anon` key is public by design. Without RLS, anyone can read and write the table straight from the browser console.
- [ ] 🔴 **Supabase: the `service_role` key never reaches the client.**
- [ ] 🔴 **Firebase: Firestore/Storage rules are not in test mode** (`allow read, write: if true;`) and check `request.auth`.
- [ ] 🔴 **Storage buckets are private by default**; files are served with signed, short-lived URLs.
- [ ] 🟠 **Test policies as an anonymous user and as a different user**, not only as yourself.

## 5. Input handling and injection

- [ ] 🔴 **Validate all input on the server** with a schema (Zod, Valibot, class-validator). Client-side validation is UX, not security.
- [ ] 🔴 **Database queries are parameterized** (ORM or prepared statements). No string-built SQL, including inside "raw" ORM helpers.
- [ ] 🔴 **No `dangerouslySetInnerHTML` / `v-html` with user or LLM content** unless sanitized with DOMPurify.
- [ ] 🟠 **File uploads check type and size on the server**, are stored outside the web root or in object storage, and are never executed.
- [ ] 🟠 **SSRF:** if the server fetches a URL the user provides (link previews, "import from URL", webhooks), block internal addresses and cloud metadata IPs.
- [ ] 🟡 **Mass assignment:** don't pass `req.body` directly into `create`/`update`; pick allowed fields.

## 6. Data exposure

- [ ] 🔴 **APIs return only the fields the UI needs**, never whole user rows (password hashes, tokens, emails of other users, internal flags).
- [ ] 🔴 **Production errors don't leak stack traces**, SQL, or environment details.
- [ ] 🟠 **Server Components / `getServerSideProps` don't pass secrets or full records to the client** as props.
- [ ] 🟠 **Personal data has a reason to exist**: collect less, and know where it is stored and who can access it.
- [ ] 🟡 **Logs don't contain passwords, tokens or full card/ID numbers.**

## 7. LLM and agent features

- [ ] 🔴 **LLM API calls go through your server**, never directly from the browser with your key.
- [ ] 🔴 **Treat model output as untrusted input.** Don't render it as HTML, run it as code or SQL, or pass it to a shell without validation.
- [ ] 🔴 **Prompt injection is expected.** Any text the model reads (web pages, emails, uploaded files, user messages) may contain instructions. Tools the model can call must only do what *the current user* is allowed to do.
- [ ] 🔴 **Tools and agents have least privilege**: read-only where possible, scoped to the current user's data, and destructive actions need human confirmation.
- [ ] 🟠 **Per-user rate limits and spending caps** on LLM features, plus a `max_tokens` limit on every call.
  *Why:* one script can burn your monthly budget overnight.
- [ ] 🟠 **The system prompt contains no secrets.** Assume users can extract it.
- [ ] 🟠 **Don't send other users' data into a prompt** for the current user (shared context, RAG over all tenants).
- [ ] 🟡 **Log prompts and tool calls** (without sensitive data) so you can investigate abuse, and keep a small eval set for the features that matter.

## 8. Dependencies and supply chain

- [ ] 🔴 **Every package the AI added actually exists and is the one you meant.**
  *Why:* models sometimes invent package names, and attackers register those names ("slopsquatting"). Check the npm/PyPI page, downloads and repository.
- [ ] 🔴 **A lockfile is committed** and CI installs with `npm ci` / `pnpm install --frozen-lockfile`.
- [ ] 🟠 **`npm audit` (or equivalent) is clean of high/critical issues**, and Dependabot or Renovate is on.
- [ ] 🟠 **Framework and runtime are on a supported, patched version** (Next.js, Node.js, your database).
- [ ] 🟡 **Review editor extensions, MCP servers and agent config files** (`.cursor`, `.claude`, `.vscode`) in repos you clone. They can run code when you open the folder.

## 9. Infrastructure and configuration

- [ ] 🔴 **HTTPS everywhere**, with HTTP redirected.
- [ ] 🔴 **Debug modes, admin panels and API docs are off or protected in production** (Swagger, GraphQL introspection/playground, Django/Laravel debug).
- [ ] 🔴 **The database is not reachable from the public internet**, or at least requires TLS and strong, unique credentials.
- [ ] 🟠 **CORS allows only your own origins**, never `*` together with credentials.
- [ ] 🟠 **Security headers are set**: `Content-Security-Policy`, `Strict-Transport-Security`, `X-Content-Type-Options`, `Referrer-Policy`, `frame-ancestors`.
- [ ] 🟠 **Cloud IAM follows least privilege**: no root/owner keys in the app, separate roles per service.
- [ ] 🟠 **Backups exist and you have restored one at least once.**
- [ ] 🟡 **Preview/staging deployments don't use production data or keys**, and aren't publicly indexed.

## 10. Abuse, limits and cost

- [ ] 🔴 **Rate limiting on public endpoints**, especially auth, search, file upload, email sending and anything that calls a paid API.
- [ ] 🟠 **Signup and contact forms have bot protection** so they can't be used to spam emails or SMS through your account.
- [ ] 🟠 **Billing alerts** are set on your cloud, LLM and email/SMS providers.
- [ ] 🟡 **Pagination and size limits** on every list endpoint, so nobody can download your whole database in one request.

## 11. Monitoring and incident response

- [ ] 🟠 **Error monitoring is set up** (Sentry or similar), with alerts that reach a human.
- [ ] 🟠 **Important actions are audit-logged**: logins, role changes, admin actions, data exports.
- [ ] 🟡 **There's a short incident plan**: how to rotate keys, revoke sessions, take the app offline and notify users.
- [ ] 🟡 **A `security.txt` or contact email exists** so people can report vulnerabilities to you.

---

## Use this checklist with an AI agent

You can point Cursor, Claude Code or another agent at this list. Ask it to **report**, not to fix everything at once:

```text
Review this codebase against the checklist in
https://github.com/morozander/ai-app-security-checklist.

For each section, list concrete findings with file paths and line numbers,
rated 🔴 / 🟠 / 🟡 as in the checklist. Mark items you could not verify from
the code (for example dashboard settings) as "needs manual check".
Do not change any code yet.
```

Then fix the 🔴 items one at a time, each with a test, and verify by hand. An agent's review is a good start, not a guarantee.

---

## Contributing

Found a mistake, or a pattern that keeps showing up in AI-built apps? Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Need a hand?

I'm [Oleksandr Morozov](https://github.com/morozander), a senior full-stack engineer. I do pre-launch code and security reviews of AI-built apps, and fix and finish them. Reach me on [Upwork](https://www.upwork.com/freelancers/~01d622d41a28d89c69), [LinkedIn](https://www.linkedin.com/in/alexandr-morozov/) or at [mopoz07@gmail.com](mailto:mopoz07@gmail.com).

## License

[CC BY 4.0](LICENSE): use, share and adapt it, including commercially, with attribution.

This checklist is general guidance, not a guarantee of security or a substitute for a professional review of your specific app.
