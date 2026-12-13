# Security audit — December 2026

## Scope

This review covered npm dependency advisories and package provenance, GitHub
Actions configuration, the Next.js request surface, response headers, public
environment variables, and the Sanity integration. No secrets or live
environment files were read.

## Remediation

| Package | Before | After | Reason |
| --- | --- | --- | --- |
| `next` | 16.4.2 | 16.5.1 | Includes fixes beyond the advisories affecting `<=16.4.4`. |
| `eslint-config-next` | 16.4.2 | 16.5.1 | Kept aligned with Next.js. |
| `react` | 19.3.0 | 19.3.1 | Updated to the requested patched React release. |
| `react-dom` | 19.3.0 | 19.3.1 | Kept aligned with React; the peer dependency requires `^19.3.1`. |
| `sanity` | 5.29.0 | 5.31.2 | Latest verified release in the existing major line. |
| `next-sanity` | 13.3.4 | 13.5.2 | Latest verified release in the existing major line. |

The selected Next.js, React, Sanity, and next-sanity releases publish npm
provenance attestations. `npm audit fix --force` was not used. A non-forced,
within-range audit remediation also updated compatible transitive packages,
including `cross-spawn`, `tar`, DOMPurify, and `ws`.

## Findings

- The baseline production audit reported 25 findings: 1 critical, 5 high, and
  19 moderate. It included the known Next.js `16.4.2` advisory range. The
  Next.js project advisory list documents the affected cache, image, and
  response-handling issues. See
  [the official advisory list](https://github.com/vercel/next.js/security/advisories).
- After the targeted upgrades and non-forced remediation, the production audit
  reports 21 findings: 3 high and 18 moderate. The remaining findings are all
  in the Sanity CLI dependency subtree (`@sanity/cli` and related tooling),
  including `adm-zip`, `css-what`, `js-yaml`, `minimatch`, `tar`, and `uuid`.
  npm does not provide a safe non-breaking remediation for that subtree; its
  forced proposal downgrades Sanity to 5.14.1. That downgrade was rejected.
- The Studio's current Sanity client is read-only and uses no token. The only
  exposed `NEXT_PUBLIC_` values are the project ID and dataset, which are
  intentionally public identifiers. There are no application API routes or
  Server Actions in this repository.
- Server-side Sanity queries now import a server-only client boundary, reducing
  the chance of a future client component importing the data client.
- Global security headers now provide a CSP, clickjacking protection, HSTS,
  MIME-sniffing protection, a restrictive permissions policy, and a referrer
  policy. The CSP permits only the Sanity endpoints required by the Studio and
  image CDN. It retains `'unsafe-inline'` for scripts and styles because this
  static-header CSP is compatible with the current Next.js and Sanity Studio
  runtime; moving to nonce-based CSP would make the site dynamically rendered.
- The CI workflow had floating action tags and inherited default token
  permissions. It now uses immutable, reviewed action commits, `contents: read`
  permissions, and disables persisted checkout credentials.

## Supply-chain review

GitHub documented the 2025 Shai-Hulud npm worm, which spread through
compromised maintainer accounts and malicious post-install scripts. See
[GitHub's npm supply-chain update](https://github.blog/security/supply-chain-security/our-plan-for-a-more-secure-npm-supply-chain/).
Dependencies were installed with lifecycle scripts blocked during remediation.
The only blocked package lifecycle scripts were the expected install scripts
from `esbuild` and `unrs-resolver`; no project lifecycle scripts or suspicious
scripts were found. The lockfile remains committed and CI uses `npm ci`.

## Remaining actions

- Track a Sanity upstream release that removes the vulnerable CLI subtree, then
  re-run the audit before adopting it.
- Consider a nonce-based CSP only if the performance trade-off of dynamic
  rendering is acceptable.
- Keep npm publishing credentials out of CI; if publishing is added later, use
  npm Trusted Publishing (OIDC) rather than long-lived tokens.

## Validation

Executed with Node `22.23.4` and npm `12.2.1`:

| Check | Result |
| --- | --- |
| `npm ci` | Passed; the package manager blocked the reviewed `esbuild` and `unrs-resolver` install scripts. |
| `npm run lint` | Passed. |
| `npm run typecheck` | Passed. |
| `npm run build` | Passed on Next.js 16.5.1. It emitted an existing `@sanity/image-url` default-export deprecation warning. |
| Served response headers | Passed; a local production server returned every configured CSP and hardening header. |
| `npm audit` | Completed with 21 remaining upstream Sanity CLI findings (3 high, 18 moderate). |
| `npm audit --omit=dev` | Same 21 findings; the affected Sanity CLI packages are production dependencies of the bundled Studio. |
