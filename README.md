# agent-loop-sandbox

Target repository for the agent-loop PoC: the toy app an AI coding agent fixes bugs in. The PoC's
GitHub App can push `agent/*` branches and open pull requests here, and has no access to any other
repository. The platform and its design live in
[agent-loop](https://github.com/agentlooptest-glitch/agent-loop).

Changes reach `main` only through a pull request whose `pre-commit` check passes; GitHub rulesets
enforce it.

## Set up

```
python -m venv .venv
.venv/Scripts/python -m pip install -r requirements-dev.txt   # bin/ instead of Scripts/ on Linux and macOS
.venv/Scripts/pre-commit install
```

Every commit then runs [.pre-commit-config.yaml](.pre-commit-config.yaml): file hygiene, gitleaks,
ruff format, pylint ([.pylintrc](.pylintrc)), bandit, terraform fmt and pytest. CI runs the same
config with `pre-commit run --all-files`.

## Run the tests

```
python -m pytest
```
