# Writing a career record

Best CV keeps a career record in four fields: Experience, Skills, Education and Other notes. Experience, Skills and Education are written in the career record structure: XML-like tags around the person's own words, so Best CV's models can tell where each role starts, which lines are its header, and which project a result belongs to. Other notes is plain text.

[structure.md](structure.md) is the reference: every element, what it may hold, its attributes and the character limit. It is generated from Best CV's own code, so it says what Best CV accepts when a record is saved. This file says what to write in each element and which questions to ask. A full record of a long career is often 40,000 to 60,000 characters.

Hand the record over as one Markdown document with the four headings `## Experience`, `## Skills`, `## Education` and `## Other notes`. Put the tagged text of the first three in a fenced code block each, so it can be pasted into its field as it is. The whole file can also be uploaded to Best CV and parsed.

## Writing rules

Best CV quotes runs of at least five words from the record, unchanged, as evidence for every line it writes. A quote never runs across two elements. Write so that any sentence, lifted out on its own, is still true and clear.

- One fact per sentence where you can, with its subject named: "The team cut query time from minutes to 3 seconds", not "Cut it to 3 seconds".
- Every number carries its unit, its period and what it is compared with: "+4% checkout conversion against the control group, in October 2025".
- Every result carries a date or period, and its status: shipped, in production, in test, a design or proposal, paused, stopped.
- Say who did what. "Led", "directed", "built", "reviewed" and "the team built" are different claims; use the one that is true.
- Spell out each abbreviation the first time it appears in a role: "Customer Lifetime Value (CLV)".
- Name tools, methods and systems by their real names; Best CV matches them against job descriptions.
- Write what did not work: a stopped project, a result that did not hold, a lesson. It is true, it shows judgement, and interviews ask about it.
- Write more than any one CV needs. Selection is Best CV's job; the record's job is to hold everything true.

## How to write the tags

The rules Best CV checks are in [structure.md](structure.md). Best CV refuses to save a field whose tags break them, and names the line. Beyond those rules:

- Write the text as plain sentences, with no Markdown.
- Leave out an element there is nothing true to put in.
- Indent nested elements by two spaces so the person can read the record.

## Experience`, `## Skills`, `## Education` and `## Other notes`. Put the tagged text of the first three in a fenced code block each, so it can be pasted into its field as it is. The whole file can also be uploaded to Best CV and parsed.

## Writing rules

Best CV quotes runs of at least five words from the record, unchanged, as evidence for every line it writes. A quote never runs across two elements. Write so that any sentence, lifted out on its own, is still true and clear.

- One fact per sentence where you can, with its subject named: "The team cut query time from minutes to 3 seconds", not "Cut it to 3 seconds".
- Every number carries its unit, its period and what it is compared with: "+4% checkout conversion against the control group, in October 2025".
- Every result carries a date or period, and its status: shipped, in production, in test, a design or proposal, paused, stopped.
- Say who did what. "Led", "directed", "built", "reviewed" and "the team built" are different claims; use the one that is true.
- Spell out each abbreviation the first time it appears in a role: "Customer Lifetime Value (CLV)".
- Name tools, methods and systems by their real names; Best CV matches them against job descriptions.
- Write what did not work: a stopped project, a result that did not hold, a lesson. It is true, it shows judgement, and interviews ask about it.
- Write more than any one CV needs. Selection is Best CV's job; the record's job is to hold everything true.

## How to write the tags

- Use only the elements below, each closed with its end tag, such as `<status>Shipped in production.</status>`. Best CV refuses to save a field whose tags break these rules, and names the line.
- Text goes inside the innermost element, never between elements. Write it as plain sentences, with no Markdown and no escaping: "R&D" stays "R&D".
- Attribute values go in double quotes and hold no quote marks or angle brackets: `<project name="Demand forecasting rebuild">`.
- Dates in `start`, `end` and `date` attributes are a year and month, `2024-06`, or a year, `2024`. `end` may be `present`. Leave an attribute out when the person does not know the date.
- Leave out an element there is nothing true to put in. Indent nested elements by two spaces so the person can read the record.

## Experience

Newest role first. One `<role>` per employer or engagement:

```xml
<role>
  <company>Employer, one line on what it does, its market and size.</company>
  <title start="YYYY-MM" end="present">Current title</title>
  <title start="YYYY-MM" end="YYYY-MM">Earlier title at the same employer</title>
  <location>City, country</location>
  <dates start="YYYY-MM" end="present">Mon YYYY to Present</dates>
  <reporting_line>Reports to ...</reporting_line>
  <scope>Team size and shape, locations, budget, what the person owned, and how the remit changed.</scope>
  <project name="Project or area of work">
    ...
  </project>
</role>
```

A role needs `<company>` and at least one `<title>`; write `<dates>` whenever the dates are known. A promotion keeps one `<role>` with one `<title>` per title held, each with its own dates. A short or side role (advisory, contract) can be a role with one project per engagement, or with `<scope>` alone.

Scope questions: how many people, in which roles and places? What budget? What were you accountable for? What changed while you were there?

One `<project>` per project or area of work:

```xml
<project name="Project name">
  <problem>...</problem>
  <contribution>...</contribution>
  <approach>...</approach>
  <results>
    <result>One figure or outcome, with its unit, period and comparison.</result>
    <result>...</result>
  </results>
  <status>...</status>
  <lessons>...</lessons>
</project>
```

A project needs a `name` and at least one element. A smaller project can hold only `<contribution>` and `<status>`. An overview project can hold a `<summary>` of the combined result and sub-projects, one level deep:

```xml
<project name="Pricing optimisation">
  <summary>Two pricing engines that together added ... in 2025 against no-model controls.</summary>
  <project name="Bid optimisation">...</project>
  <project name="Floor optimisation">...</project>
</project>
```

Questions for each element:

- `<problem>`: what was wrong or missing before? How big was it, in numbers? Why did it matter to the business, and when?
- `<contribution>`: what did you personally decide, design, lead or build? Who else did what?
- `<approach>`: what did the team do, in what order, with which tools, methods and systems? What options were tried and dropped?
- `<results>`: what changed, by how much, measured how, against what, and when? Which results are estimates? Is anything still unmeasured? One `<result>` per figure or outcome.
- `<status>`: is it in production, in test, paused, stopped, or a proposal?
- `<lessons>`: where did people disagree, and how was it settled? What went wrong, and what would you do differently? (Leave it out when there is nothing true to say.)

## Skills

Group skills under a few themed `<skill_group>` elements (for example leadership, domain knowledge, methods, tools). Each `<skill>` names the skill in its `name` and says what was done with it and where, so every skill points to evidence in Experience:

```xml
<skill_group name="Theme">
  <skill name="Skill">What, at what scale (Employer, Employer).</skill>
</skill_group>
```

A `<skill>` may also stand on its own, outside a group, and its text may be empty.

Questions: which tools and languages have you used in the last five years? Which methods? Which certificates? Which of these would you want to be asked about in an interview?

## Education

One `<degree>` per degree, then patents, publications, talks and anything else:

```xml
<degree>
  <qualification>Ph.D. in Computer Science</qualification>
  <institution>University</institution>
  <location>City, country</location>
  <dates start="YYYY-MM" end="YYYY-MM">Mon YYYY to Mon YYYY</dates>
  <supervisor>...</supervisor>
  <thesis>...</thesis>
  <focus>...</focus>
  <details>...</details>
</degree>
<patent number="..." year="YYYY">Title, inventors, filing, and what it covers.</patent>
<publication venue="..." year="YYYY">Title, kind of paper, co-authors, and any award.</publication>
<talk event="..." date="YYYY-MM">Title (talk or tutorial).</talk>
<other_qualification>Courses, certificates and the like.</other_qualification>
```

A degree needs `<qualification>` and `<institution>`; every attribute is optional.

## Other notes

Facts that help matching but fit nowhere else: where the person is based, right to work, languages and level, years of experience, domains, and working principles. A principle earns its place only when it rests on something in Experience; write each as the principle followed by the experience it came from.

## Checks before handing over

- Every role has `<company>`, `<title>`, `<location>` and `<dates>`, and a `<scope>`.
- Every current and recent project has `<problem>`, `<contribution>`, `<approach>`, `<results>` with dates and baselines, and `<status>`.
- Every tag is closed, every element sits where structure.md says, and no text sits between elements.
- Every number has a unit, a period and a comparison, or says it is an estimate.
- Every abbreviation is spelled out once per role.
- Every skill names where it was used, and that use appears in Experience.
- Nothing is in the record that the person did not say or approve.
- The four sections together are under the character limit in structure.md.
