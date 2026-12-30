<!--
Filed: 2026-12-30 (second run of the day)
Origin: Claude (Cowork), at Roderick's request ("some more books need to
be added"). Twelve further files arrived in corpus/retrieved/ on the
afternoon of 30 December 2026, after the morning's fourteen had been
intaken (research/intake-report-2026-12-30.md, head 3ddacf3). This
instruction takes the twelve through the same chain, in the same form.
-->

# Claude Code instruction — Source-intake run B (second arrivals of 30 December 2026)

Read CLAUDE.md in full, then spine.md in full (§7 and §8(a)–(i) govern), then research/claude-code-instruction-source-intake-2026-12-30.md (run A — follow its method exactly), research/intake-report-2026-12-30.md (what run A did, so that you do not redo it), research/assessments-2026-09-13/00-READERS-BRIEF.md, retrieval-master.md and research/outstanding-sources.md. British English. Assessment files first, into research/assessments-2026-12-30-b/; integration written from them.

## Boundaries

As run A: drafts, spine.md, CLAUDE.md, brief.md, outline.md and everything under research/review-2026-12-28/ are frozen. Corrections and register changes go into memo Revisions (PENDING HUMAN REVIEW) and critiques.md; new register decisions are appended to research/rulings-sheet-2026-09-13.md continuing the lettering after (lllll). Every entry cites the work at its pin, having opened the text at that pin. Omission over invention. Commit after each unit; never force-push; push is Roderick's. Stale .git/*.lock files: move aside and retry; never delete under .git/refs. Do not begin a renovation.

## STEP 0 — Inventory and extraction

0.1 List every file in corpus/retrieved/ with a modification time after the run A report was committed (3ddacf3). Expected, twelve files: Aksan, *Ottoman Wars 1700–1870* (2007, EPUB); Bratton, *The Stack: On Software and Sovereignty* (MIT Press, 2016 printing); McKelvie, *Bastard Feudalism, English Society and the Law: The Statutes of Livery, 1390–1520* (2020); Allmand, *The Hundred Years War* (1988); Hicks, *Bastard Feudalism* (1995); Parker, *The Military Revolution* (1988); Ross, *Edward IV* (1974); Stern, *The Company-State* (2011); Vale, *War and Chivalry* (1981); Tierney, *Foundations of the Conciliar Theory* (1955); Watts, *Henry VI and the Politics of Kingship* (1996) — a 13-page excerpt only; Zmora, *State and Nobility in Early Modern Germany* (1997). Record each in retrieval-master.md under a new dated section "Arrivals of 30 December 2026 (B)", flipping its row to IN REPO with date, edition and path, classed per the discovery instruction: (a) on ledger, now arrived — McKelvie, Allmand, Hicks, Parker, Ross, Stern, Vale, Tierney, Zmora; (b) on ledger as a different edition or volume — Bratton (the ledger wants the tenth-anniversary 2026 edition for "Hemispherical Stacks"; this is the original text, which carries the ch12 §IV and ch02 pins), Aksan (the ledger's "Aksan (2011)" is Sharman's citation — identify whether this 2007 book is the work Sharman cites for the EIC-versus-sultan spending comparison, or a different one, and say so), Watts (the ledger wants the whole book and marks it NOW — DO NOT BUY via Cambridge Core; this is a 13-page excerpt — record it as PARTIAL, say which pages, and leave the row OPEN for the rest). Never remove a row; never delete a file.

0.2 Identify each file from its own title page before reading. Watts: state exactly which pages the excerpt holds and which chapters of ch05's reliance on Watts they do and do not cover. Parker: confirm the edition (1988 first or 1996 second, which added the reply to critics). Tierney: 1955 original or the 1998 enlarged edition the ledger names. Aksan is an EPUB: unzip, strip HTML, pin by chapter and section, mark every pin "EPUB — no printed page; re-pin at the printed edition before press". Check every PDF for a text layer (pdffonts); OCR only where there is none (Tierney and Ross are the likely cases — ocrmypdf, record quality and unreadable ranges); record the PDF-page-to-printed-page offset rule at the head of each sidecar.

0.3 Text-extract everything into corpus/retrieved/source-library/text-2026-12-30-b/ (gitignored).

## STEP 1 — Assess

For each of the twelve, write research/assessments-2026-12-30-b/<Author>.md in the September form: the book in two paragraphs; CONFIRMS, CORRECTS, ADDS and CONTRADICTS, each with verbatim quotation and pin; placement by chapter and section against the current assembled manuscript (123,801 words, unchanged by run A); verdict. Read the whole work where it is under 300 pages; otherwise read the parts that touch the project and say which. Five works per session at most; the ledger is memory between sessions. The order, and the questions each must answer:

1. Parker. The standing objection the Introduction §IV names and answers by deferral: the fiscal-military-state literature locates the decisive capital-intensification in the trace italienne and standing armies of 1500–1700, not 1440–1500. State Parker's dating and his mechanism at full strength with pins; set it against ch06 (the time value of fortification) and ch10 (establishment cost); say precisely what the book's 1440–1500 window claims that Parker's 1530–1660 window does not, and whether ch06's "the ratchet is the end of the small sovereign" survives Parker's account of the bastioned trace restoring the defence. This is the main event for critiques.md in ch06 and ch10, and for the Introduction's memo.

2. Hicks. ch03 §§II and IV: the affinity's funding mix — offices, annuities on the customs, stewardships — against the draft's "revenues were his own" disanalogy; the 28 December review judged that disanalogy "sharper than the record" on exactly this point. State what Hicks shows about royal patronage as a share of magnate income, with pins, and whether the modern 98-per-cent dependence is a difference of degree or of kind on his account. ch08: magnate influence over justice. ch05 §VI: whether the great affinities of the 1450s were "built across decades of royal adequacy" or in the patronage vacuum of 1437–50 (the review's objection).

3. McKelvie. ch03 §III: the 1504 statute — passed for Henry VII's lifetime, lapsed 1509 — and the enforcement record 1390–1520 the draft's [GAP] admits is missing; whether licensing survived in practice after 1509; the statutes of livery as "the actual regulatory architecture, elaborated". Pairs with Hicks on the ch03 medieval half, which the review found "gated at three of four pillars".

4. Zmora. ch03's German pillar (the feud as a legal form of the one arrangement; post-1495 persistence; the right-to-feud doctrine) and ch08 (feud-as-state-building). Give the pins that let the German pillar stand on Zmora rather than on a promissory note.

5. Ross. ch11 §II (chamber finance; the Yorkist precedent for the Tudor fisc; whether the "stock-and-flow" reading of Henry VII's finance begins under Edward IV); ch05 §VI (the draft's claim that the remedy was structural, not personnel — "not Edward IV" — tested against Ross's account of what Edward actually did to the affinities and the law); ch07 (the 1469–71 risings against the form of the propertied revolt).

6. Watts (excerpt). ch05 and ch09 rest on Watts at the interpretive level — the "artificial king", the conciliar manufacture of a royal will. For the pages the excerpt holds: verify every Watts pin in ch05, ch07 and ch09 (MATCH / MISMATCH / NOT IN EXCERPT); record what the chapters attribute to Watts that the excerpt cannot check; and state plainly in the ch05 memo which load-bearing claims remain on Watts unverified until the whole book is read via Cambridge Core. Do not assess the book from the excerpt.

7. Vale, *War and Chivalry*. ch06 §VI: Talbot's charge, chivalric obsolescence, and the review's point that the Introduction's "charged for the guns themselves" reading is the author's conjecture — what Vale carries for or against it; the French artillery of the 1440s and the nobility's relationship to it (bears on the Major reply in ch10 §VII that the train was the one instrument not shared).

8. Allmand. ch06: campaign dates, the 1449–53 chronology, Castillon as the war's end, the compositions; verify ch06's dated sequence against him and record mismatches. ch07 (the loss of Normandy as Cade's grievance).

9. Bratton. ch12 §IV and ch02: open the text at every Bratton pin the manuscript and memos carry (the review notes the Bratton paragraph appears in near-identical form in ch11 §VII and ch12 §IV) and record MATCH / MISMATCH with printed pages; then what the chapters do not yet use — the Stack's six layers against the book's two stacks (decisive and legibility), and whether his "cloud polis" is the platform-as-universalism claim of ch02 or a rival to it. The Hemispherical Stacks material stays on the 2026 edition's row.

10. Stern. ch03 (company sovereigns; the EIC as the armed intermediary the state later absorbed — the ch03 disanalogy's historical control) and ch12 (whether the company-state is the precedent for the platform that "escapes the state's instruments", wager condition 3). Sharman's base; record what Sharman took from him.

11. Tierney. ch02 §II: *Haec Sancta* (1415), conciliarism as the constitutional precedent inside the first universalism — whether the Schism's resolution is a truce (Worms) or a settlement in the chapter's own terms; what the chapter can carry at T2 from him.

12. Aksan. ch11 (the Ottoman variant; the ledger's "ran the sequence in reverse and ended in devolution") — note the book's period is 1700–1870, after the chapter's; record only what bears on the direction of the Ottoman case and on the EIC-versus-sultan comparison, at its tier, and say whether anything in ch11 currently rests on Aksan second-hand through Sharman.

## STEP 2 — Integrate

As run A: sources.md entries at tier with pins and use-notes; memo Revisions headed "(2026-12-30 — <Author, Short Title> read in full; intake B. PENDING HUMAN REVIEW.)" in the CONFIRMS / CORRECTS / ADDS / CONTRADICTS form; critiques.md objections steelmanned with graded answers (Parker and Hicks are the main events); flags marked CLOSABLE AT RENOVATION or RE-SOURCE OR CUT — never edited in the draft. Order: ch03, ch06, ch10, ch05, ch08, ch11, ch12, ch02, ch07, ch09, intro, appendix-a. Where (d) touches a spine ruling or CLAUDE.md §1–2, say which and stop there; that is Roderick's.

## STEP 3 — Ledgers, rulings sheet, assembly, report

Flip every row; mark Watts PARTIAL. Re-state what is still OPEN on the critical path after both runs of the day (run A's list, less what B closed: Hicks and McKelvie now in; Watts and Griffiths/Wolffe still wanted whole; Parker in; Bratton 2026 edition, Samaran II, Blockmans, Hoyle, Vaughan *Philip the Good*, Eisenstein, Davis Parts I–II, Harvey 1991, Chambers & Pullan, Chastellain III, Henneman II, Strayer & Munro, Wolfe, Mallett & Hale, Kantorowicz, the 1439 ordonnance). Append register rows after (lllll). Run tools/assemble.py and confirm no draft changed (123,801 words; 156 flags). Write research/intake-report-2026-12-30-b.md in the same ten sections as run A's report, with the per-work summary for Roderick, and a closing section that lists, across both runs of the day, every item that reached a spine ruling or CLAUDE.md §1–2 and was stopped at the page — those are the rows of the next rulings sheet. Commit.
