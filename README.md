# N-R8-1 public fixture (`dagger-nr81-fixture`)

Minimal public fixture for **N-R8-1** (real public GitHub pinned subdirectory
install probe). It is a monorepo with subdirectory workspaces so that
`dagger install github.com/<owner>/<repo>/team-b/.dagger/modules/team-b-facade@<shaB>`
exercises `sourceSubpath` and `currentModule.gitRef`.

Layout:

- `team-c/` — leaf workspace (`toolchain` provider: one scratch `Container`
  with `/marker.txt`). Its `cfacade` module opens this workspace from its own
  pinned Git ref and resolves `dag+container://toolchain/ctr`.
- `team-b/` — middle workspace. `builder` takes a `Container` setting wired to
  `dag://cfacade/container`; `cfacade` is pinned to `team-c` at `<SHA_C>`.
  `team-b-facade` is the only module installed by a consumer; it opens this
  workspace from its own pinned Git ref and resolves:
  - `dag+file://builder/binary` (File)
  - `dag+directory://builder/marker-dir` (Directory)
  - `dag+container://cfacade/container` (Container)
- `legacy-ws/` — **independent** legacy `dagger.json` workspace settings
  control (string / list / bool / >2^53 integer). It is not part of the
  subdirectory install assertions.

No secrets, no absolute paths, no `file://` / `git+file://` sources.
`dagger.lock` is intentionally not committed: pinned inline `@<sha>` sources do
not require a lock entry (see `.agents/memory/.../spikes/N-R8-1/DESIGN.md`).

Note: `team-b/dagger.toml` contains a `<SHA_C>` placeholder. The publishing
plan (`PLAN.md`) replaces it with the real `team-c` commit SHA before creating
the final commit that consumers pin with `@<SHA_B>`.
