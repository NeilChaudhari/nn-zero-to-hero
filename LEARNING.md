# Neural Networks: Zero to Hero
Goal: rebuild every Zero-to-Hero lecture by coding along, understanding each piece.
Done looks like (v1, done): micrograd built from scratch, trains a tiny MLP, gradients match PyTorch.
Done looks like (v2, done): bigram model built two ways (counts and a neural net) that reach the same loss and sample name-like strings.
Done looks like (v3, done): an MLP over several characters of context beats the bigram model's loss on held-out names.
Done looks like (v4): a deeper MLP with BatchNorm trains with healthy activations and gradients, checked with diagnostic plots.
Budget: $0 target (all local)     Spent this month: $0.00

## Plan
- [x] 0. Environment (uv + VS Code Jupyter) and public GitHub repo
- [x] 1. micrograd: derivatives numerically, the `Value` class, drawing the graph
- [x] 2. micrograd: backprop by hand, then automatic `backward()` via topological sort
- [x] 3. micrograd: Neuron / Layer / MLP, loss, training loop; check against PyTorch
- [x] 4. makemore 1: load `names.txt`, count bigrams (dict, then a 27x27 tensor `N`), plot `N`
- [x] 5. makemore 1: sample names from the counts; measure quality with average negative log-likelihood; add smoothing
- [x] 6. makemore 1: same bigram as a neural net (one-hot -> `W` -> softmax), train by gradient descent, match the count model's loss
- [x] 7. makemore 2: build the dataset (3 characters of context -> next character), embedding table `C`, hidden tanh layer, output logits
- [x] 8. makemore 2: `F.cross_entropy`, minibatch training, finding a good learning rate
- [x] 9. makemore 2: train/dev/test splits, tune layer and embedding sizes, plot the embeddings, sample names, beat the bigram loss
- [ ] 10. makemore 3: fix the initial loss (logits too confident) and the saturated tanh units; scale the weight init (Kaiming)  <- next
- [ ] 11. makemore 3: batch normalization: normalize, scale and shift, running mean/std for inference
- [ ] 12. makemore 3: rebuild it as `Linear` / `BatchNorm1d` / `Tanh` modules, go deeper, plot activation, gradient and update-to-data statistics
- [ ] 13+. backprop ninja, WaveNet, GPT, tokenizer

## Skill map
    Project: zero-to-hero      milestone 10/13    spend: $0 / $0
    -----------------------------------------------------------------
    Reproducibility          [████░░░░░░]  2/5  <- current focus
    Models & cost            [██░░░░░░░░]  1/5
    Directing coding agents  [████░░░░░░]  2/5
    Training & evaluation    [██░░░░░░░░]  1/5
    Verification & debugging [████░░░░░░]  2/5
    -----------------------------------------------------------------

## Decisions
- 2026-12-14: Env manager. Options: uv, conda, venv+pip. Chose uv: lockfile gives exact reproducibility, already installed, fast.
- 2026-12-14: Editor. Options: VS Code Jupyter, JupyterLab. Chose VS Code: one editor for notebooks + .py + Claude Code.
- 2026-12-14: Scope. Whole Zero-to-Hero series in one repo, one folder per lecture, one shared env (torch included up front).
- 2026-12-14: Python 3.12 pinned (newest version with solid torch support).
- 2026-12-17: makemore goes in the same repo as `02_makemore/`, same env (torch, matplotlib already pinned). `names.txt` is committed next to the notebook (~230 KB) so the notebook runs after a clone.
- 2026-12-25: makemore part 2 goes in `03_makemore_mlp/`, with its own copy of `names.txt` so each lecture folder runs by itself.
- 2026-12-26: makemore part 3 goes in `04_makemore_batchnorm/`, same layout as part 2 (stub notebook plus its own `names.txt`).

## Builder's lessons
- Never trust bare `python3`/`pip`: check which interpreter you're actually using (`which python3`). Here it was PlatformIO's private Python.
- A lockfile + `.gitignore`d venv = the environment is code, not a folder you copy around.
- Renaming/moving a project breaks its venv (absolute paths inside). Fix: `rm -rf .venv && uv sync`.
- VS Code only auto-finds `.venv` inside the opened workspace folder; `.vscode/settings.json` pins it.

## Concepts learned
- Kernel: the Python process that runs notebook cells; it must be the project's `.venv` or imports fail.

## Spend log
- 2026-12-14: setup - $0.00

## Debug log
- 2026-12-15: `No module named 'matplotlib'` -> notebook was on conda `base` kernel, and folder rename (micrograd -> karpathy) broke .venv. Rebuilt venv, pinned interpreter, selected `.venv` kernel.

## Open questions
- Commit notebook outputs (nice rendering on GitHub) or strip them (cleaner diffs)? Currently: keep outputs.
