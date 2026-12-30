# Best CV Skills

Public agent skills for building a career record and applying for jobs with it, from [Best CV](https://best-cv.dektiv.com).

A career record is the full, factual account of your working life: roles, projects, achievements, skills and education. Best CV uses it as the source when it checks how well you match a job and when it tailors a CV for that role. The better the record, the better the tailored CV.

The skills in this repository guide an AI assistant through gathering that material with you, and through using it: reviewing the record for gaps, critiquing a CV for a job, answering application questions, and checking that a CV says only what you have said is true. They work with a plain CV as well as a Best CV career record.

## Skills

| Skill | What it does |
| --- | --- |
| [career-record](skills/career-record/SKILL.md) | Builds a complete career record with you, role by role and project by project, from your old CVs, notes and memory. |
| [career-record-review](skills/career-record-review/SKILL.md) | Finds the thin places in your career record and asks you STAR questions to fill them, with draft answers that leave a blank for every fact you have not given. |
| [recruiter-critique](skills/recruiter-critique/SKILL.md) | Reads your CV for one job the way a sceptical recruiter does, and gives the reasons they would pass with a next step for each. |
| [application-answers](skills/application-answers/SKILL.md) | Writes or polishes answers to application form questions from your own record, within the form's limits. |
| [cv-truth-check](skills/cv-truth-check/SKILL.md) | Checks every line of a CV or cover letter against your own source material and marks it supported, overstated or unsupported. |

## Using a skill

Each skill is a folder under `skills/` with a `SKILL.md` and the reference files it reads. To use one with an AI assistant that supports agent skills, copy the whole folder into the assistant's skills folder (for Claude Code, `~/.claude/skills/`), or upload it as a skill where your assistant allows that. Then ask, for example, "help me build my career record for Best CV" or "check this CV against my career record".

The skills link to each other with relative paths, so keep the folders side by side.

When a career record is done, paste each of its four sections into the matching field on the Career record page in Best CV, or upload the file there and press Parse. Experience, Skills and Education are written in the career record structure, XML-like tags such as `<role>` and `<project>` that tell Best CV's models where each job starts and which results belong to which project; [structure.md](skills/career-record/references/structure.md) lists them. That file is generated from Best CV's code, so it is not edited here.

## Licence

MIT. See [LICENSE](LICENSE).
