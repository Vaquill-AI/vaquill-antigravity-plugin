---
name: us-law-research
description: >-
  Find and read US statutes, regulations, constitutions, court rules, agency
  guidance and court opinions with the Vaquill AI tools. Use when an answer
  depends on what US law says, in one state, several states or federally.
---

# Researching US law

Answer only from text a tool returned. Search returns nearest matches even when
nothing is on point, so a returned row is not proof that it answers the question.

## Pick the starting tool

| You have | Call |
| --- | --- |
| A statute or regulation citation | `resolve_statute_citation` (`resolve_statute_citations_batch` for many) |
| A case citation such as `410 U.S. 113` | `resolve_case_citations` |
| A topic in statutes or regulations | `search_us_statutes` |
| A topic in court opinions | `search_us_cases` |
| A question about what is covered | `list_statutes_coverage` (free) |

## Statutes and regulations

1. Scope every search. Pass `state` (a two-letter code, a list, or `federal`) and
   `corpusType` when you know them.
2. Read `noGoodMatch` first. `true` means say that nothing on point was found.
3. Take `act_id` from a result. Never assemble one by hand.
4. Check the citation and jurisdiction of every row you rely on.
5. Fetch the text with `get_us_statute_section_text` before quoting. A search
   excerpt is a preview and can start mid-section. For the US Code, ask for
   `format: "content"` to get the operative text without the editorial notes.
6. Report currency from `goodLawStatus`. Only `good_law` affirms it. `unknown`
   asserts nothing.
7. Cite `sourceUrl` or `externalUrl`. If it is null, give the citation without a
   link and do not substitute another website.

## Past versions and changes

- `asOf` on `get_us_statute_section_text` returns text for a past date. If
  `asOf.isBounded` is true, say that no change was observed, not that none happened.
- `get_section_changes` and the `changedSince` search filter report changes we
  observed. Those dates are not effective dates.

## Case law

- Search is keyword matching, so use the words a court would write.
- Read the opinion with `get_us_opinion` before stating what it held.
- Before relying on a case, call `get_case_treatment`. It is an automated signal,
  not legal advice, and a green status covers only the citing decisions checked.

## Cost

Calls use Vaquill AI credits. `get_pricing` and `get_credit_balance` show the
current prices and what is left.

## Reporting

Give each point with its citation and source link. Say what you could not find.
This is research data, not legal advice.
