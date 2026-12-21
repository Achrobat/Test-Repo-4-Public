# Admin approval test

The test caller delegates one Label Test job to [router.yml](.github/workflows/router.yml). It runs the original Achrobat evaluator and config at `f39a560ad874465d9bc43fd448b237f45fe2c809` with GitHub API reads only. It validates team access separately against the author. Only an approved review can satisfy the protected label.

No secrets, PR checkout, review requests or label writes. Missing team access fails closed. This branch tests the decision job before enabling any automatic review refresh.
