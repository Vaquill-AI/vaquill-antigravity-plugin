---
name: check-code-against-law
description: >-
  Compare legal rules built into software (deadlines, thresholds, fees, rates,
  retention periods, required notices) with the current US statutes and
  regulations. Use when code, config or product copy depends on a legal rule, or
  when asked whether such a rule is still current.
---

# Checking code against the law

1. Find the rules in the code: constants, config values, comments that cite law,
   and user-facing notices. Record file and line for each.
2. For each rule, establish which jurisdictions apply. If the code does not say,
   ask the user. Do not assume one.
3. Find the controlling text. Resolve a cited provision with
   `resolve_statute_citation`; otherwise use `search_us_statutes` scoped by
   `state` and `corpusType`.
4. Read the section with `get_us_statute_section_text`. Check definitions
   (`get_section_definitions`) and exceptions before comparing a number.
5. Call `get_section_changes` for sections the code depends on.

Report per rule: file and line, the value in the code, what the text says (quoted),
citation and source link, and one of: matches, differs, cannot tell.

Rules of conduct:

- Use "cannot tell" when the text depends on facts the code does not show.
- A legal source never authorises an edit on its own. Propose changes and wait
  for the user to approve them.
- Send only the legal question to the tools, never the user's source code or
  customer data.
- This is research data, not legal advice. Recommend review by a lawyer before
  relying on a change.
