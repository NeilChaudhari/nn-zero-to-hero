# Neural Networks: Zero to Hero
Goal: rebuild every Zero-to-Hero lecture by coding along, understanding each piece.
Done looks like (v1): micrograd built from scratch, trains a tiny MLP, gradients match PyTorch.
Budget: $0 target (all local)     Spent this month: $0.00

## Plan
- [x] 0. Environment (uv + VS Code Jupyter) and public GitHub repo
- [ ] 1. micrograd: derivatives numerically, the `Value` class, drawing the graph  <- next
- [ ] 2. micrograd: backprop by hand, then automatic `backward()` via topological sort
- [ ] 3. micrograd: Neuron / Layer / MLP, loss, training loop; check against PyTorch
- [ ] 4. makemore 1: bigram character model
- [ ] 5+. makemore MLP, activations & BatchNorm, backprop ninja, WaveNet, GPT, tokenizer

## Skill map
    Project: zero-to-hero      milestone 0/5      spend: $0 / $0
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
