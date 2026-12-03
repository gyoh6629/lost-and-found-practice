---
name: code-quality-check
description: Run pytest, flake8, and Lizard after implementation and before opening a PR; report the results in the PR verification format without changing code.
---

# Code Quality Check

Use this skill to check completed source-code changes before a pull request. Do not modify source code, configuration, or tests while using it.

## Procedure

From the repository root, run these commands in order:

```shell
python -m pytest
python -m flake8 .
python -m lizard src -C 10 -a 5 -w
```

- If a command cannot run, including because its module is unavailable, stop immediately and show its error output unchanged.
- If pytest reports `no tests ran`, record `테스트 없음` and continue with the remaining commands.
- For each reported violation or warning, identify the file and line, rule or metric, and a one-line remediation suggestion.
- If the user asks to fix issues, make the requested fixes, then repeat all three commands from the beginning and report the new results.

## Report format

Use the command output verbatim for result counts.

```markdown
### 어떻게 확인했나요
- 테스트 : `python -m pytest` → N passed, N failed
- 코딩 표준 : `python -m flake8 .` → 위반 N건 (`.flake8` 기준)
- 복잡도 : `python -m lizard src -C 10 -a 5 -w` → 경고 N건

### 고칠 것
| 파일:줄 | 규칙 | 고치는 방법 |
|---|---|---|
```
