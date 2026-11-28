# GPU integration testing

This branch collects candidate fixes for hardware testing. It is not GPU-validated.
Each candidate has its own commit so it can be tested or reverted separately.

## Included changes

- Upstream #100: descriptor-copy test portability (both source commits combined).
- Upstream #104: shared submission lock for journal tests; does not fix #105's guard flakes.
- Upstream #96: broader per-lane shader fallback. This is approximate, and the upstream
  review questions coverage of branches represented only by `Structured::wide`.
- Upstream #108: partial host waves receive the compute group's tail; includes a
  hardware regression test and translator cache-version bump.
- The earlier CPU parser fix (#107) and diagnostics logging fix (#82) are retained.

Source PRs: https://github.com/DoubleGhosty/cool_fox/pull/100,
https://github.com/DoubleGhosty/cool_fox/pull/104,
https://github.com/DoubleGhosty/cool_fox/pull/96,
https://github.com/DoubleGhosty/cool_fox/pull/108.

## Windows hardware checks

Use a supported D3D12 card; the partial-wave regression specifically requires
32-lane waves and the DXIL validator. Do not force WARP for hardware validation.
For Windows 10, follow the Agility SDK setup in the README first.

```powershell
cargo test --locked -p victory-shader -p victory-gpu --lib -- --nocapture
cargo test --locked -p victory-shader --lib partial_host_waves_cover_every_thread_once -- --ignored --nocapture
```

Confirm the second command actually runs one test. Some other GPU tests return
early without a usable device. #100 also skips byte comparisons when two directly
created descriptors differ, so a pass alone does not prove copying works on that driver.
Repeat the full GPU suite to exercise #104's shared-state isolation; retain failures
from #105 rather than treating them as fixed or disabling those tests.

## Gameplay checks

Build with `cargo build --release --locked -p victory`. Compare the same save,
scene, settings and driver against the baseline. Use separate cache directories
for comparisons; preserve existing caches and saves.

- #96: test world loading with both cold and warm caches, and record translation
  refusals, crashes and visible regressions. Cold-cache watchdog failures remain
  possible; the unrelated watchdog patch from #84 is not included.
- #108: compare horizontal shadow stripes on characters; other edge artifacts
  are not claimed fixed. Captured-frame replay can help isolate this change.
- Run a longer gameplay session and record frame times, RAM/VRAM usage and device loss.

Record the commit SHA, GPU, driver, OS, settings, scene, duration, test output and
before/after screenshots. Keep this PR draft until hardware results are reviewed.

## Local validation

On macOS: `cargo test --locked -p victory-shader --lib`: 216 passed, 0 failed,
2 ignored. Windows-only tests, D3D12 execution and gameplay have not been run here.
