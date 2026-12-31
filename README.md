# Ponytail for ai

A port of [Ponytail](https://github.com/DietrichGebert/ponytail) by DietrichGebert, under the MIT licence.

Ponytail makes ai work like a lazy senior developer. ai writes the smallest change that fully solves your task. Its reply
names what it skipped and any risk you should know.

This is a skill set: seven texts that ai reads when you ask for them. It holds no program, and it sends nothing anywhere
by itself. What ai reads goes to the model that your chat runs on.

## Install

You need ai 1.0.3 or later. Tested with ai 1.0.3 on Linux. In a terminal:

```
ai library install kind=skill id=ponytail version=1.0.0 confirm=ponytail@1.0.0
```

ai checks the signature of the package before it installs it. To see what is listed first, run
`ai library browse kind=skill`.

In Tesseract: open **Library**, then **Skills**. Press **Browse skills**, or **Show the listed skills** if you have some
already. Type `ponytail@1.0.0` in the field of the entry and press **Install**.

You can also install the file from the releases of this repository. This way skips the check of the signature, and ai says
so. ai shows what is in the file and asks you to type `ponytail@1.0.0 unsigned`:

```
ai skill import -from https://github.com/tensorwire/mod-ponytail/releases/download/v1.0.0/ponytail-1.0.0.tar
```

## Use it

Start a new chat after the install, because a chat reads the skills when it starts. In the chat, type:

```
/skill ponytail
```

Then give your task. `/skill ponytail lite` and `/skill ponytail ultra` pick another level. Say "stop ponytail" to end it.

| Skill | What it does |
|---|---|
| `ponytail` | The way of working: the least new code, and a reply that names skipped work and risks. |
| `ponytail-review` | Reviews a change: bugs, security, load, missing tests, speed, and what to cut. It changes no code. |
| `ponytail-audit` | The same review for a whole repository. It changes no code. |
| `ponytail-debt` | Lists every `shortcut:` comment in your code. |
| `ponytail-gain` | Shows the savings that the author of Ponytail measured with another program. They are not measured with ai or on your code. |
| `ponytail-task-to-pr` | Takes a task to a reviewed GitHub pull request. It pushes a branch and posts on GitHub. It needs `git`, and `gh` signed in. |
| `ponytail-help` | A short card of the levels and skills. |

## Remove

```
ai library remove kind=skill name=ponytail
```

In Tesseract: **Library**, **Skills**, then **Remove** beside the name. Press **Remove** again to confirm.

## Credit and licence

This is a port of [Ponytail](https://github.com/DietrichGebert/ponytail) by DietrichGebert. The skills are that author's
work, under the MIT licence in [LICENSE](LICENSE). The port starts from upstream commit
`c01848810e995f356b91dfcf5d1d24fa8c5dda67`. Tensorwire is not affiliated with the author.

What the port changes: it keeps the seven skills and leaves out the hooks, the commands and the installers for other
programs. The skills name ai's own commands, such as `/skill ponytail-review`.

## Make the package yourself

Run this in a clone of this repository, on Linux or a Mac. It writes `ponytail-1.0.0.tar` with the same bytes as the
release:

```
git checkout v1.0.0
ai skill bundle -dir . -name ponytail -version 1.0.0 -source github.com/tensorwire/mod-ponytail@$(git rev-parse HEAD) -licence MIT -out "$PWD/ponytail-1.0.0.tar"
```
