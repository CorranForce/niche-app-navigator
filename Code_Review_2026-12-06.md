# Code review 2026-12-06

## Summary

Niche App Navigator turns a business niche into pain points, three micro-SaaS concepts, pricing tiers, and a 72-hour release plan. Signed-in users save reports. Paddle bills Solo, Pro, and Studio. An owner dashboard and an OAuth MCP server sit on top.

Stack: TanStack Start on Vite, React 19, Tailwind 4, Supabase with row level security, Paddle Billing, and the Lovable AI gateway. CI uses Bun. Production deploys to Vercel.

Commit reviewed: `1d9a82b325df615aab0e164741ccddaf0eca36a5` on `main` ("Fixed 2 security findings", 10 Sep 2026). The repo is public. No LICENSE file is present.

Counts: 1 Critical, 4 High, 8 Medium, 5 Low.

Auth on server functions, Paddle signature checks, and the signed checkout token are in good shape. The open issues are the unpatched server framework, committed client env files, billing races, and public copy that does not match the plan code.

## Findings

| Severity | Where | Issue | Fix |
| --- | --- | --- | --- |
| Critical | bun.lock:659 | `@tanstack/start-server-core` is 1.169.17. `package-lock.json:4172` pins 1.169.21. `package.json:62` allows `@tanstack/react-start` 1.168.32. All of those sit inside GHSA-qx66-fv34-fjm8, unauthenticated reflected XSS in TanStack Start server-function responses (vulnerable through 1.169.38 and 1.168.59). CI runs `bun install --frozen-lockfile`, so the older Bun pin is what the build uses. Also flagged by White-Hat. | Upgrade `@tanstack/react-start` and `@tanstack/start-server-core` past the patched releases. Refresh `bun.lock` and `package-lock.json` together. Rerun `npm audit`. |
| High | .env:2 | `.env`, `.env.development`, and `.env.production` are tracked. `.gitignore` does not ignore them. `.env` lines 1 to 6 hold a Supabase project id, a Supabase URL, and a Supabase publishable key. `.env.development:1` holds a Paddle sandbox client token. `.env.production:1` holds a Paddle live client token. `supabase/config.toml:1` repeats the project id (an identifier, not a key). Values are omitted here. Also flagged by White-Hat. | Ignore `.env` and every env variant except `.env.example`. Remove the three env files from the index in a new commit. Leave published history as it is. Rotate the publishable key and both client tokens. |
| High | src/lib/webhook-apply.server.ts:235 | `markPastDueFromFailedPayment` sets `past_due` whenever the row is `active` or `trialing`. It never compares `occurredAt` with the stored `updated_at`. A delayed failed-payment event can cut off a customer who already paid. `refreshPeriodFromTransaction` at line 252 writes `updated_at` as the processing clock, so a later real event can look stale and be dropped. | Use `shouldApplyEvent` in both paths. Store the event time, not the processing time. Skip the write when the incoming event is older. |
| High | src/lib/reports.functions.ts:29 | The monthly cap and the 45 second cooldown are read, then the model is called, then a row is inserted. Parallel calls all see the same count and the same last timestamp, so they all spend Lovable AI credits. | Reserve one generation slot in the database before calling the model. Release the slot if generation fails. Keep the model call inside that reservation. |
| High | bun.lock:1359 | `npm audit --package-lock-only` reports 7 critical, 10 high, and 7 moderate. Besides the TanStack XSS chain, the install still has `seroval` 1.5.6 (through 1.6.10, including deserializer DoS), `zod` 4.4.3 at bun.lock:1521 (below 4.6.6), `vite` 8.2.0 at bun.lock:1487 (through 8.2.2), `undici` 7.29.0 at bun.lock:1459 (through 7.30.0), `shell-quote` 1.10.0 at bun.lock:1371 (critical `quote()` injection), and `nanoid` 3.3.16 at bun.lock:1199. `bun.lock` and `package-lock.json` disagree, and CI follows Bun. Also flagged by White-Hat. | Apply the open Dependabot upgrades. Move `zod` to at least 4.6.6. Keep a single lockfile, or update both in the same change, then rerun the audit. |
| Medium | src/lib/paddle-ips.server.ts:49 | The webhook allowlist reads the first `X-Forwarded-For` hop, which a client can spoof. Missing IPs, IPv6, and a failed IP-list fetch are all allowed through (`checkPaddleSourceIp`, lines 66 to 76). The Paddle signature is still required, so this is a weak second control, not the main one. | Trust only the platform client IP. If the IP is missing or the Paddle list cannot be loaded, reject the request or drop the allowlist and rely on the signature. |
| Medium | .env.example:27 | The sample file documents `CHECKOUT_TOKEN_SECRET`. The signer reads `CHECKOUT_SIGNING_SECRET` at `src/lib/checkout-token.server.ts:30`. A deploy that follows the example fails closed at checkout. | Rename the example variable to `CHECKOUT_SIGNING_SECRET`. |
| Medium | src/routes/faq.tsx:9 | The FAQ promises a free plan with 5 reports a month. `src/routes/index.tsx:61` offers a $0 plan in JSON-LD. `src/lib/plan-limits.ts:11` has no free plan. `none` allows 0 reports. Solo allows 10. README.md still describes Free, Pro, and Studio. | Make the FAQ, landing offers, and README match Solo, Pro, and Studio, or add the free tier the copy describes. |
| Medium | src/routes/auth.lazy.tsx:66 | Email and password sign-in never calls `ensureAccount`. Invite claims run only inside `ensureAccount` (`src/lib/account.functions.ts:60`). `inviteTeammate` inserts a row and does not send mail (`src/lib/teams.functions.ts:106`). An invited person who uses email and password never joins the Studio workspace. | Call `ensureAccount` after every successful sign-in. Send the invite email from `inviteTeammate`. |
| Medium | src/lib/payments.functions.ts:14 | `resolvePaddlePrice` is a public server function. It calls the Paddle gateway with the server API key and returns a price id. Any caller can probe sandbox or live prices. | Require `requireSupabaseAuth`, and only resolve price ids that exist in the billing catalog. |
| Medium | supabase/migrations/20260806210904_68568979-53fa-4b27-977e-a2c1b03e0873.sql:20 | `authenticated` can insert, update, and delete `reports` when `user_id` is the caller. `team_id` is not checked. Plan limits and the payment gate live only in `generateReport`. A signed-in user can write report rows directly and can attach a known team id to their own report. This does not expose the AI key. | Revoke direct writes, or add a check that `team_id` is null or a team the caller owns. Enforce the monthly cap in the database. |
| Medium | .github/workflows/rollback.yml:37 | `workflow_dispatch` places `inputs.deployment_url` inside a shell command that also holds the Vercel token. A value with shell metacharacters runs as code. Also flagged by White-Hat. | Pass the URL in an environment variable. Accept only a Vercel hostname. |
| Medium | LICENSE (missing) | There is no LICENSE file. Ruleset `Pro-Main` is active, but its branch include list is empty. Its rules block deletion and force-push and turn on Copilot review. They do not require a human review or the CI checks. Also flagged by White-Hat. | Add a LICENSE. Require `ci.yml` and one approving review on `main`. Point the ruleset at `main`. |
| Low | README.md:65 | The README says Vite 7. `package.json:106` depends on Vite 8. | Update the stack line to Vite 8. |
| Low | src/lib/reports.functions.ts:115 | A model or gateway failure is returned to the browser as `Report generation failed: ` plus the upstream message. | Log the detail on the server. Return a fixed sentence to the client. |
| Low | src/routes/api/public/auth-event.ts:48 | Same-origin is `Origin` or `Referer` host equals `Host`. A non-browser client can set both and write `auth_events`. `src/routes/api/public/system-event.ts:31` is the same pattern. Payloads are small and write-only. There is no rate limit. | Rate limit both routes. Keep rejecting cross-origin browser calls. |
| Low | .github/workflows/ci.yml:21 | Workflows pin `actions/checkout@v4`, `upload-artifact@v4`, and `codeql-action@v3` while Dependabot has newer majors open. `codeql.yml:16` and `codeql.yml:17` both set `security-events`. YAML keeps the last value. Also flagged by White-Hat. | Merge the action bumps. Leave a single `security-events: write` entry. |
| Low | src/lib/__tests__/billing-lifecycle.test.ts:106 | Seven unit files live under `src/lib/__tests__`. The billing test only checks that the source contains the function name. `webhook-integrity.test.ts` covers `shouldApplyEvent` and does not call `markPastDueFromFailedPayment`. No test covers the generation race, invite claim, or RLS. | Add tests that a late payment failure does not override a newer active row, and that two parallel generations cannot both pass the cap. |

## Prior audit

`fix.md` is on branch `cursor/add-fix-md-audit-9a20`, pull request 39, commit `7cbafb2` (24 Nov 2026 UTC). It is not on `main`. Status against this commit:

- Still open. Committed `.env`, `.env.development`, and `.env.production`, and `.gitignore` still does not list them. Also flagged by White-Hat.
- Still open. TanStack Start reflected XSS and the rest of the npm audit. The audit is now 7 critical, 10 high, and 7 moderate. Also flagged by White-Hat.
- Still open. No LICENSE file. `main` still does not require a review or the CI status checks. Copilot review and a deletion and force-push block exist on ruleset `Pro-Main`, and that ruleset does not name `main`. Also flagged by White-Hat.
- Still true, not a defect. README, `.env.example`, and CI exist. `.env.example:8` leaves `SUPABASE_SERVICE_ROLE_KEY` empty. Also flagged by White-Hat.
- New since that list. Webhook ordering bugs, the generation race, the checkout secret name mismatch, the free-plan copy, the invite claim gap, the price proxy, the report write policy, and the rollback shell input.

## Quick wins

- Ignore the tracked env files, drop them from the index, and rotate the publishable key and both Paddle client tokens.
- Upgrade the TanStack Start line past GHSA-qx66-fv34-fjm8 and align `bun.lock` with `package-lock.json`.
- Rename `CHECKOUT_TOKEN_SECRET` in `.env.example` to `CHECKOUT_SIGNING_SECRET`.
- Call `ensureAccount` after email sign-in.
- Rewrite the FAQ and the landing offers so they match Solo, Pro, and Studio.
- Add a LICENSE and require CI plus one review on `main`.
- Pass the rollback URL through an environment variable and allow only a Vercel hostname.

## White-Hat Security

Source: White-Hat Security pass, Dec 6, 2026 (read-only).

Public. HEAD 1d9a82b (Sep 10, 2026). No commits since the Nov 23 rotation flag. npm audit: 7 critical, 10 high, 7 moderate.

- Critical. Still open. package-lock.json and bun.lock (@tanstack/react-start, start-server-core, shell-quote, cross-spawn, seroval). TanStack Start has an unauthenticated reflected XSS in server-function responses.
  - Fix: upgrade @tanstack/react-start and related packages past the patched versions, then rerun npm audit.

- High. Still open. .env:1-6, .env.development:1, .env.production:1, .env.example:14. The keys flagged on Nov 23 are still in the tree and in history (commits f23e994 and 4c29939). Types: Supabase project id, URL and publishable key, Paddle client tokens (test and live). .gitignore has no env rule.
  - Fix: confirm rotation in the Supabase and Paddle dashboards. Rotation cannot be verified from code. Add rules to .gitignore that block every .env file except .env.example, remove the files, purge history, and blank the token in .env.example.

- Medium. New. .github/workflows/rollback.yml:36-39. The deployment_url input is pasted into a shell step next to VERCEL_TOKEN, which allows script injection by anyone who can run the workflow.
  - Fix: pass the input through an env var and quote it, and validate it against a vercel.app URL pattern.
- Medium. New. .github/workflows/deploy-preview.yml:79-86. A pull_request job builds PR code and holds the Supabase service-role key and webhook secrets.
  - Fix: move secret steps to a protected environment with required reviewers, or run them only on main.
- Medium. New. .github/workflows/ci.yml:21-98, deploy-preview.yml and deploy-vercel.yml. Third-party actions are pinned to tags, and bun and vercel use latest.
  - Fix: pin each action to a commit SHA and pin bun and the vercel CLI to versions.
- Medium. Still open. main has no required review or status checks.
  - Fix: protect main and require CI and CodeQL to pass.

- Low. New. scripts/check-function-grants.mjs:37. The script turns off TLS verification for the database connection.
  - Fix: use the Supabase CA certificate instead of disabling verification.
- Low. New. No CSP or security headers were found in src or config.
  - Fix: add CSP, X-Frame-Options and HSTS headers in the server entry or vercel.json.
- Low. New. supabase migrations (has_role and is_team_member). EXECUTE is revoked from authenticated, but authenticated RLS policies call them. This fails closed, so access may break rather than leak.
  - Fix: test these policies as a signed-in user and grant EXECUTE only where the policy needs it.
- Fixed. .env.example:8. SUPABASE_SERVICE_ROLE_KEY is now empty.
