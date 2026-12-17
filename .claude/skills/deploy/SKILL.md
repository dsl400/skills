---
name: deploy
description: Use when deploying the skills of this repository to the hosts of .env.
---

```lnl
START:
  DO    read the hosts of ./.env
  DO    on each host, find over ssh the folders of the skills of this repository in ~/.claude/skills, ~/.codex/skills and the .claude/skills of each project
  DO    copy ./<name>/skills/<name>/ with tar over ssh into each found folder whose SKILL.md holds the same metadata.source
  SAY   each updated folder per host and the error of each other host
  END
```
