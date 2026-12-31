---
name: ponytail-help
description: >
  Quick reference for ponytail levels, skills and commands. One-shot display.
  Use for "ponytail help", "how do I use ponytail".
---

# Ponytail Help

Display this reference card when invoked. One-shot, do NOT change mode,
write flag files, or persist anything.

## Levels

| Level | Type | What change |
|-------|-----|-------------|
| **Lite** | `/skill ponytail lite` | Build what was asked, name the smaller option in one line. |
| **Full** | `/skill ponytail` | The smallest complete change, a check where the logic needs one, and a reply that names what was skipped and any risk. Default. |
| **Ultra** | `/skill ponytail ultra` | Also questions the request and pushes back before building. |

Level sticks until changed or the chat ends.

## Skills

Type `/skill` and the name, for example `/skill ponytail-review the last commit`.
ai also reads a skill when your words call for it.

| Skill | What it does |
|-------|--------------|
| **ponytail** | Lazy mode itself: least new code, clear replies that name skipped work and risks. |
| **ponytail-review** | Quality review of a diff: bugs, security, load, missing tests, speed, what to cut. Each finding says what goes wrong and how to fix it. |
| **ponytail-audit** | The same quality review for the whole repo, ranked. |
| **ponytail-debt** | Harvest `shortcut:` comments into a tracked ledger. |
| **ponytail-gain** | Measured-impact scoreboard: less code, less cost, more speed. |
| **ponytail-task-to-pr** | A task in, a reviewed GitHub PR out: code, PR, then review rounds until nothing is left. Runs only when you call it. |
| **ponytail-help** | This card. |

## Deactivate

Say "stop ponytail" or "normal mode". Resume anytime with "ponytail".

## Install, update, remove

In a terminal:

```
ai library browse kind=skill
ai library install kind=skill id=ponytail version=<x.y.z> confirm=ponytail@<x.y.z>
ai library remove kind=skill name=ponytail
```

In Tesseract: Library, then Skills.

## More

Ported to ai from Ponytail by DietrichGebert (MIT):
https://github.com/DietrichGebert/ponytail
