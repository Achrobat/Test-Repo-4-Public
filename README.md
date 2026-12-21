# Single caller test

Each synthetic PR runs only `.github/workflows/ci.yml` via `pull_request`. The router checks both workflow directories and the single changed file, runs a build stub and evaluates labels from the pinned Achrobat library. PNGs also run lossless compression and pixel verification. No checkout of PR code, write-back, inherited secrets, team lookups, privileged label handling, review refresh or merge queue. The older comparison helpers here are unused.
