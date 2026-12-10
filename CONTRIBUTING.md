# Contributing to CF-Workers-CheckSocks5

Thanks for your interest in contributing. This is a small, single-file
project: the whole worker lives in `_worker.js`, there is no build step
and no `package.json`. Please keep changes focused and easy to review.

## How to contribute

1. Fork the repository and create a branch from `main`
   (e.g. `fix/resolve-timeout` or `feat/http2-check`).
2. Make one logical change per pull request and describe what it does
   and why in the PR description.
3. If you change detection behaviour, say which proxy type it affects
   (`socks5` / `http` / `https` / `turn` / `sstp`) and how you tested it.
4. Update `README.md` when a user-facing behaviour, API parameter,
   environment variable or limit changes.

## Testing

There is no test suite. Before opening a PR, verify your change by
deploying to your own Cloudflare Workers dev subdomain (or
`wrangler dev`) and running at least:

- a single check: `GET /check?proxy=socks5://<your-own-test-proxy>:1080`
- a resolve: `GET /resolve?proxyip=<your-own-test-target>`

Do not test against proxies you do not own or have no permission to
use, and never put real proxy usernames or passwords in an issue, a PR
or a commit.

## Reporting issues

Please include:

- the proxy type and a redacted target (host and port only, no
  credentials), e.g. `socks5://proxy.example.com:1080`;
- the request you made and the response you got (`success`, `error`);
- what you expected to happen.

## Style

- Keep `_worker.js` dependency-free (Cloudflare Workers runtime only).
- Keep timeouts and limits in the existing constants near the top of
  the file (`CHECK_TIMEOUT_MS`, `CONNECT_TIMEOUT_MS`,
  `READ_TIMEOUT_MS`, `MAX_RESPONSE_BYTES`, `RESOLVE_BATCH_LIMIT`)
  instead of scattering magic numbers.
- Match the existing code style; short comments in English or Chinese
  are both fine.

## Licence

This project is released under the GNU General Public License v3.0.
By contributing, you agree that your contribution is licensed under
the same licence (`LICENSE`).

## Attribution

This repository is a fork in the lineage of cmliu's
CF-Workers-CheckSocks5 family of Workers proxy-checking tools (see
"开源代码引用" in `README.md`). When borrowing behaviour from the
upstream projects, keep the existing attribution intact.
