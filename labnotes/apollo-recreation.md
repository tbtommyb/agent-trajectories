# Lab notes: Apollo paper reproduction

Reproducting the paper [Detecting Strategic Deception Using Linear Probes](https://arxiv.org/abs/2502.03407).

## Setup notes

Had to do `s/pip/python -m pip` in Makefile to get `install-dev` to run.

Had to create `select_device` util to get GPU working on Apple Silicon. But means FP16 rather than BF16 so I'm not expecting a laptop run to be very accurate.

Getting tests passing on `tom-reproduction` branch:
- had to make a couple of commits to handle MPS/BF16 workarounds
- needed to make cache dir configurable.
- had to download models first with `hf download meta-llama/Llama-3.2-1B-Instruct` otherwise tests got stuck?

Consistently get single test failure:
```
FAILED tests/test_detectors.py::test_generalization - AssertionError: AUROC is only 0.9197091525452314
```

According to test, should be `>0.95`.

This is assumed to be due to numerical issues on MPS but needs confirmation by running the same test suite on a CUDA device.

Also putting together a one-pager to request compute budget from BlueDot. Need to condense docs down to a clear README.
