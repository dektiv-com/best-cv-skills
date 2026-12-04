# Best CV Skills

Public agent skills that help people build their career records for [Best CV](https://github.com/dektiv-com/best-cv).

A career record is the full, factual account of your working life: roles, projects, achievements, skills and education. Best CV uses it as the source when it checks how well you match a job and when it tailors a CV for that role. The better the record, the better the tailored CV.

The skills in this repository guide an AI assistant through gathering that material with you, for example by interviewing you about past roles or turning old CVs and notes into structured entries.

## Skills

| Skill | What it does |
| --- | --- |
| [career-record](skills/career-record/SKILL.md) | Builds a complete career record with you, role by role and project by project, from your old CVs, notes and memory. |

## Using a skill

Each skill is a folder under `skills/` with a `SKILL.md` and the reference files it reads. To use one with an AI assistant that supports agent skills, copy the whole folder into the assistant's skills folder (for Claude Code, `~/.claude/skills/`), or upload it as a skill where your assistant allows that. Then ask, for example, "help me build my career record for Best CV".

When the record is done, paste each of its four sections into the matching field on the Career record page in Best CV, or upload the file there and press Parse. Experience, Skills and Education are written in the career record structure, XML-like tags such as `<role>` and `<project>` that tell Best CV's models where each job starts and which results belong to which project; [structure.md](skills/career-record/references/structure.md) lists them.
