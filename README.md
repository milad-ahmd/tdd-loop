> [!NOTE]
> **This skill lives in the main collection: [milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills/tree/main/skills/tdd-loop)**. Please ⭐ star it there; that's where updates land first.
> Docs: **https://milad-ahmd.github.io/agent-skills/skills/tdd-loop/** · Claude Code: `/plugin install all-skills --marketplace milad-ahmd/agent-skills`

<div align="center">

# 🔴 tdd-loop

**One behaviour at a time, red-green-refactor, with a guard that blocks editing or skipping tests to get green. An Agent Skill for Claude Code, Cline, Cursor, Codex and other AI coding agents.**

[![License: MIT](https://img.shields.io/github/license/milad-ahmd/tdd-loop)](LICENSE)
[![Stars](https://img.shields.io/github/stars/milad-ahmd/tdd-loop?style=social)](https://github.com/milad-ahmd/tdd-loop)
![Category](https://img.shields.io/badge/category-Testing%20&%20Quality-blue)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cline%20%7C%20Cursor%20%7C%20Codex-8A2BE2)

[Install](#-install) · [Usage](#-usage) · [How it works](skills/tdd-loop/SKILL.md) · [All skills](https://github.com/milad-ahmd/agent-skills)

</div>

> Part of **[agent-skills](https://github.com/milad-ahmd/agent-skills)**, a growing collection of practical skills for AI coding agents.

## 📦 Install

**One command (installs the whole collection):**

```bash
curl -fsSL https://raw.githubusercontent.com/milad-ahmd/agent-skills/main/install.sh | bash -s -- tdd-loop
```

**Manually (Claude Code):**

```bash
git clone https://github.com/milad-ahmd/tdd-loop /tmp/tdd-loop
mkdir -p ~/.claude/skills && cp -r /tmp/tdd-loop/skills/tdd-loop ~/.claude/skills/
```

**Per project:** copy `skills/tdd-loop` into `<project>/.claude/skills/`.
**Any other agent:** paste [`SKILL.md`](skills/tdd-loop/SKILL.md) into your rules or system prompt.

## 💬 Usage

Just ask your agent:

```text
Build the CSV parser test-first, one test at a time
Do red green refactor and don't touch my tests to make them pass
```

The full workflow, rules and output format are in [`SKILL.md`](skills/tdd-loop/SKILL.md).

## 🔎 Sample output

`tdd_guard.py` is plain Python 3 with no dependencies. A real cycle in a small project, including the cheat it exists to catch:

```text
# one new test: slugify("Hello World") should be "hello-world"

$ python3 tdd_guard.py red --test "python3 -m unittest -q" 2>&1 | head -6
RED: the test fails on an assertion. Make the smallest change that passes it, then run green.

Failure:
FAIL: test_lowercases_and_joins_with_dashes (tests.test_slug.SlugTest)
AssertionError: 'Hello World' != 'hello-world'
FAILED (failures=1)

# the agent edits the test to match the code instead

$ python3 tdd_guard.py green
Test files changed since red. Make the test pass by changing the code, not the test.
  tests/test_slug.py (modified, tests 2->2, assertions 2->2)

--- a/tests/test_slug.py
+++ b/tests/test_slug.py
@@ -9,3 +9,3 @@
 
     def test_lowercases_and_joins_with_dashes(self):
-        self.assertEqual(slugify("Hello World"), "hello-world")
+        self.assertEqual(slugify("Hello World"), "Hello World")

If the test itself was wrong, revert it and run red again, or re-run green with --allow-test-change "reason".
(exit 1)

# revert the test and implement slugify for real

$ python3 tdd_guard.py green
GREEN: all tests pass and the tests were not touched. Refactor now if it helps, then run refactor.
```

`red` also refuses a test that fails for the wrong reason (syntax, import or compile error, no tests ran). Exit codes: `0` check passed, `1` check failed, `2` usage or state error.

## 🧩 More skills

See the full collection: **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 🤝 Contributing

This repo is a read-only mirror. Please open issues and PRs in **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 📄 License

[MIT](LICENSE) © Milad Ahmadi

<div align="center">

**If this skill saved you time, a ⭐ helps others find it.**

</div>
