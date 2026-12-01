# agent-loop-sandbox

Target repository for the agent-loop POC. The POC's GitHub App can push `agent/*` branches and open
pull requests here, and has no access to any other repository. The setup that created it is tracked
in [agent-loop](https://github.com/agentlooptest-glitch/agent-loop).

Changes reach `main` only through a reviewed pull request.

## Run the tests

```
python -m pip install -r requirements-dev.txt
python -m pytest
```
