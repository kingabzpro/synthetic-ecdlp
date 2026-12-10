# Recovering a key on a toy curve

Three Codex agents used different methods to recover the same secret number, **77**, from a public point on a tiny elliptic curve. Each method passed all 102 cases on that curve. Baby-step giant-step was the fastest in our tests.

![Workflow from the toy curve challenge through three independent solvers, verification, and the notebook](assets/research-workflow.png)

Each agent worked in its own Git worktree. I checked their answers independently, ran all three solvers on the same test cases, and recorded the results and failed attempts in the notebook.

## Try it

Open the [notebook](synthetic-ecdlp.ipynb) in Jupyter and run the cells from top to bottom with Python 3.10 or newer. The notebook has all the code, saved results, and notes on what went wrong during testing.

Every test uses made-up keys on small curves.
