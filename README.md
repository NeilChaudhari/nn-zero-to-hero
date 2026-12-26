# Neural Networks: Zero to Hero — my notebooks

Coding along with Andrej Karpathy's [Zero to Hero](https://karpathy.ai/zero-to-hero.html) lectures.

| # | Lecture | Folder |
|---|---------|--------|
| 1 | [micrograd: intro to neural nets & backprop](https://www.youtube.com/watch?v=VMj-3S1tku0) | `01_micrograd/` |
| 2 | [makemore part 1: bigram language model](https://www.youtube.com/watch?v=PaCmpygFfXo) | `02_makemore/` |
| 3 | [makemore part 2: MLP](https://www.youtube.com/watch?v=TCH_1BHY58I) | `03_makemore_mlp/` |
| 4 | [makemore part 3: activations & gradients, BatchNorm](https://www.youtube.com/watch?v=P6sfmUTpUmc) | `04_makemore_batchnorm/` |

## Setup
```bash
uv sync                      # creates .venv with pinned versions
brew install graphviz        # system binary for drawing computation graphs
```
Open a notebook in VS Code and pick the `.venv` kernel.

## Working offline
Videos, Karpathy's reference repos, datasets, papers and cached GPT-2 weights live in `offline/` (gitignored, local only).
See [`offline/README.md`](offline/README.md) for which video, notebook and dataset goes with each lecture, and fixes for offline problems.
