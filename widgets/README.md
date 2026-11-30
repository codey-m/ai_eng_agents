# Engineering AI Systems and Agents widgets

The interactive widgets in the Engineering AI Systems and Agents courses on MIT Learn. The courses load each widget from
this folder through GitHub Pages, so every link below opens the exact page learners see inside
the lesson.

## 6.S978.1x From Foundation Models to AI Systems

| Widget | Where | What it shows |
| --- | --- | --- |
| [Moxie’s paper digest](https://codey-m.github.io/ai_eng_agents/widgets/widget-moxie-digest.html) | Unit 2, Lec. 6: System designs and their assumptions | Reviewing an agent that counts its readers' votes |

## Review tips

- Most widgets are one self-contained HTML file with no network requests, so a downloaded copy works too. A widget that needs a library (a 3D view, for example) loads it from `lib/` on this site, so review it from its link above.
- In the course each widget sits in a column about 880 pixels wide. Narrow the browser window to that width to see the layout learners get.

## How this folder works

Nothing here is edited by hand. Each widget is developed in the course repository, and that
repository's `docs/publish_widgets.py` copies it here and rewrites this README. A push to `main`
updates the live widget a minute or two later, with no course import. The repository name is part
of every widget address, so it must never change.
