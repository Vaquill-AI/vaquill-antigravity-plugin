---
name: verify-citations
description: >-
  Check US statute, regulation, court rule and case citations, and the language
  quoted from them, against the source text. Use when asked to verify, cite-check
  or proofread citations in a file, document, code comment or pasted text.
---

# Verifying citations

1. Collect every citation in the text, with the sentence it supports and any
   quoted language. `extract_statute_citations` helps with statutes.
2. Statutes and regulations: resolve them together with
   `resolve_statute_citations_batch`. Check `matchLevel`: when present, the
   returned section is not the exact unit cited.
3. Cases: resolve with `resolve_case_citations`. `ambiguous` lists candidates;
   do not pick one silently.
4. For quoted language, fetch the text (`get_us_statute_section_text` or
   `get_us_opinion`) and compare it word for word. Never compare against a
   search excerpt.
5. Check currency: `goodLawStatus` for statutes, `get_case_treatment` for cases.

Report a table: citation as written, what it resolved to, current status, and
whether the quotation matches.

List separately:

- Citations that did not resolve. Say "did not resolve", not "does not exist".
- Repealed, superseded or negatively treated authority.
- Quotations that differ, showing both versions.

Do not correct a citation silently. Show the difference and let the user decide.
