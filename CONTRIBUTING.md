# Contributing

Start with [README.md](README.md) and [AGENTS.md](AGENTS.md). Keep module changes minimal, mock-tested, and backwards-compatible for `infra-requests`.

## Before You Start

1. Branch from `main` and keep changes scoped to one outcome.
2. Keep `AGENTS.md`, `CLAUDE.md`, and `GEMINI.md` byte-identical when updating agent instructions.
3. Run local verification before opening a pull request:
   - `tofu fmt -check -recursive`
   - `make check` (runs `tofu validate`, `tflint`, and mock-provider `tofu test` per module)
4. Verify diffs and commit messages contain zero credentials, developer home paths, internal hostnames, RFC 1918 literals, personal emails, or AI attribution trailers.
5. Land all changes through a pull request; never push directly to `main`.
