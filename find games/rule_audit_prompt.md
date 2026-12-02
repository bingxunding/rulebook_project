# Rulebook audit process and reusable prompt

This round used `protocol_frozen.md`, batches of audit assignments, and follow-up instructions for specific questions. The prompt below consolidates those materials into a reusable version. The wording used at the time varied across game assignments. The three search queries come from the frozen protocol and were also saved in the original cases.

## What the audit team did

1. Python generated the candidate queues from the CSV. Reviewers received each assigned candidate's BGG ID, name, and queue position and reviewed only the assigned games.
2. Reviewers used fixed search queries to locate the publisher's or designer's product page, then followed links to the English base-game rules, components, and FAQ. The protocol limited each query to its first ten results. The team did not retain full search-result snapshots for every candidate.
3. Reviewers downloaded available original PDFs, counted physical pages and extracted text with `pypdf`, and computed the SHA-256 of each original with `hashlib`. They rendered image-only pages, board diagrams, score sheets, and card faces as needed. When verification was possible only in the browser's PDF viewer, reviewers saved the browser view or evidence extracted from it. They used search snippets solely to locate sources.
4. Reviewers recorded evidence or gaps for each item in the audit JSON. Python read that JSON, validated the required fields and constraints for `pass` records, and applied the results in the original queue order.

## Reusable prompt for one game

```text
You are a rule auditor for the Rulebook + LLM project. Review only the candidate supplied by Python.
- Game name [GAME_NAME]
- BGG ID [BGG_ID]
- Group and queue position [GROUP, POSITION]
- Review date [YYYY-MM-DD]

Leave game recommendations, queue changes, and final selection decisions to the rest of the process. Base your decision only on original materials you found, opened, and inspected.

1. Collect sources
Run these three queries and save the search terms and links to the evidence you use.
"[GAME_NAME]" official rules English PDF
"[GAME_NAME]" publisher rulebook
"[GAME_NAME]" official components cards FAQ
Look for a publisher or designer page in the first ten visible results for each query. Follow official links for rules, components, FAQs, and errata. Verify that the game and edition match the BGG ID. Use the English base-game edition linked from the current official product or download page. If multiple complete English base-game files are available, choose the most recent explicitly dated file. When dates are identical or all are missing, choose by lexicographic URL order. You may use a CDN or file host linked from the official website. Exclude older editions, retailer mirrors, quick-reference sheets, and unofficial PDFs.

2. Verify the original files and rules
Open the original PDF. If you can download it, use a tool to count its physical pages and compute the SHA-256 of the original bytes. If the PDF is available only in the browser, save the browser view or evidence extracted from it. Count the physical pages from the PDF itself, without relying on printed page numbers, preview images, or search snippets. The complete original rules and required PDF supplements must total 1–9 physical pages. Count every page, including covers, ads, variants, and pages in other languages. Use the files in full. Link and archive required HTML FAQs or errata separately and exclude them from the PDF page count. Exclude optional expansions from this base-game review.

For each of the six categories below, cite a verifiable page, section, or diagram.
- setup — Initialization, player configuration, resources, and starting state.
- actions — Turn order, legal actions, and how they change the game state.
- terminal — Conditions that end the game.
- scoring — Scoring, victory and defeat, and any tiebreakers specified by the rules.
- special_rules — Exceptions, edge cases, and required supplemental rules.
- components — Data, quantities, and effects for all components that affect the mechanics. Examples include every rules-relevant card's effect and copy count, the complete board layout, and any scoring tables. Verify the complete data beyond any aggregate counts, partial examples, or references to a component. You may use data shown in full in an authoritative diagram or derived exactly from authoritative material. Explain any derivation.
Inspect the relevant diagrams or images when the material depends on them. Base the rule evidence on what the official material specifies. Record any conventions the implementation requires, such as taking the first player as an external parameter, separately from the official rule evidence.

3. Write the audit record
Return one JSON object keyed by the BGG ID as a string, with the record for this game as its value. Include at least bgg_id (an integer), name, queue_position, review_date, queries, and status. If a source is available, also include source_page_url, source_identity, and edition. Use one of these status values.
- pass — The source, page count, and coverage in all six categories have been verified.
- reject_pages — The verified total PDF page count exceeds the limit.
- reject_access — The bounded search is complete and you could not verify an accessible, authoritative set of complete rules. Limit the finding to the search you performed.
- reject_incomplete — You inspected the material and found that required rules or component data were missing.
- reject_identity — The files cannot be matched to the candidate game or required edition.
- pending — The review is unfinished, for example because a required original file has yet to be obtained. Keep the record pending until the evidence supports a decision.

Give every rejection a nonempty reason and record the supporting source or evidence gap. For pending records, state what still needs verification. For pass records, include the following.
- source_identity, edition, and source_page_url.
- pdf_docs — One entry per required original PDF, with url, pages (a positive integer), verification (downloaded or browser), and evidence. For downloaded files, include the actual computed sha256 as 64 hexadecimal characters. Use a hash only when you have computed it from the original file.
- required_html — Use [] if there are no required HTML resources. Otherwise, include url, evidence, and archive_evidence for each one.
- coverage — Use the six English keys above, each with a value of the form {"complete": true, "evidence": "Verified page or section and specific supporting evidence"}. Set complete to true only after verifying that category. Provide specific evidence for every completed category.
- review_notes — Record any implementation conventions or ambiguities that require human review.

Return valid JSON with verified URLs, page counts, and evidence. Record any tool or access limitations you encountered.
```

## How to use the prompt with the existing script

Run this command from the directory containing `select_games.py` and `bgg_games.csv`.

```sh
python3 select_games.py --out-dir audit_run --export-inputs audit_inputs
```

If a missing audit prevents the script from filling a quota, check `blocked` in `audit_run/selection_result.json`. Look up the relevant ID in `audit_run/candidate_queues.json` for the game's name and queue position. Have a reviewer use the prompt above. Check the source, page count, and evidence manually, then merge the new record into `audit_inputs/audit_records.json` by BGG ID, preserving the other records. Run the following command.

```sh
python3 select_games.py --reviews audit_inputs/audit_records.json --out-dir audit_run
```

`--reviews` reads the full audit mapping, so merge a one-game response into the existing file. The CLI validates the record format and constraints, including all six coverage flags, nonempty evidence, integer page counts and their total, and URL and hash formats. Downloading the PDFs and judging whether the evidence establishes complete rules remain with the reviewer. The code supports optional local verification of original-file hashes. The default CLI run leaves that check disabled.

## Two original cases

- Kahuna (BGG 394, position 196 in the medium group) received `pass`. The original PDF has six physical pages. Page 2 shows 12 islands, 24 cards, and the complete map of island connections. Pages 3 and 4 document actions, end conditions, and scoring.
- Splendor Duel (BGG 364073, position 135 in the medium group) received `reject_incomplete`. The original PDF has seven physical pages. The rules and official component gallery were inspected, but the full set of costs, points, crowns, bonuses, effects, and copy counts for all 67 Jewel cards could not be obtained. The page count met the limit. An overall pass also required complete component data.

To revisit an individual record, run `python3 select_games.py --explain 394 --out-dir audit_example` or replace `394` with `364073`. The same CSV and audit JSON reproduce the selection. A new web search and review of the rules may yield different evidence or decisions. For future candidates, archive the prompt version, search results, original files, and audit decision.
