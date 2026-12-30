---
title: Source-intake report D — the fourth arrivals of 30 December 2026
date: 2026-12-30
instruction: research/claude-code-instruction-source-intake-2026-12-30-d.md
runs_before: research/intake-report-2026-12-30.md (A); -b.md (B); -c.md (C, commit 27ae56e)
status: PENDING HUMAN REVIEW
---

# Source-intake report D — the fourth arrivals of 30 December 2026

## 1. What was done

Twelve files arrived in `corpus/retrieved/` after run C's report (27ae56e): the ten the
instruction names at 17:11–17:15 UTC, and two more at 17:18–17:19 UTC — **Oman, *Art of War*
vol. II, and la Marche's *Mémoires* t. IV — which are items 2 and 4 of every critical-path
list of the day.** Nothing missing; the two unexpected arrivals were taken into the run as a
third STEP 1 session, with their questions drawn from their ledger rows. All twelve were
identified from their own title pages, classed, text-extracted (Ágoston image-only and OCR'd
in full; two EPUBs with printed-page anchors; nine text layers or IA OCR), read at the chapters
the instruction named, assessed in the September form, and entered into the provenance chain.

**The boundaries held.** No `draft.md`, `spine.md`, `CLAUDE.md`, `brief.md` or `outline.md`
was edited and `research/review-2026-12-28/` is untouched: `git diff --stat 27ae56e HEAD --
'*/draft.md' spine.md CLAUDE.md '*/brief.md' outline.md 'research/review-2026-12-28/*'` is
empty. **`tools/assemble.py` confirms the manuscript unchanged at 123,801 words, 295
endnotes and 156 flags (TRANS. CLAUDE 72, BRIDGE 21, GAP 48, RE-CHECK AT PRESS 15).** Every
change is a `sources.md` entry, a memo Revisions entry marked PENDING HUMAN REVIEW, a
`critiques.md` objection or Revisions item, a rulings-sheet row, or a ledger line. Nothing
was pushed. No renovation was begun.

**Four findings stand out.** (i) **The day's two top critical-path items are closed, and the
closure verifies the manuscript rather than correcting it**: Oman II p. 226 ("sixty
successful siege-operations in a year and four days") and p. 432 (the twenty compagnies) are
exactly the "sentence and a figure taken from Oman" that ch06 §VII and ch10 §VII attribute to
Bean, and the RE-SOURCE OR CUT flag carried since the December intake closes. (ii) **One draft
sentence is wrong at source through its secondary carrier**: ch10 §V's "more than 300 carts of
guns" (DeVries 1998: 138) misreads la Marche iv. 90, which gives *three hundred pieces* and
*more than two thousand carts* — RE-SOURCE to the T1, not cut; the chapter gains its one
primary source for the Burgundian establishment. (iii) **Three items reach doctrine and are
stopped**: Henneman 1999's 1440 against Decision 12's 1451; Ágoston's Safavid sentence
(artillery not needed "in a country that lacked fortified towns") against CLAUDE.md §2's
first term — the mechanism's unstated scope condition; and the Avignon fisc (Rollo-Koster)
against §2's third term, forcing "a fisc without a sword" in place of any "no fisc". With
Bonney–Ormrod's periodisation (consolidated with Parker and Henneman at ch10 Objection 15,
as instructed) that is four. (iv) **A register fact every chapter must obey**: in the
Bonney–Ormrod typology the "fiscal state" is credit-defined and reached by Britain alone;
the artillery state is a *tax state*. The Coda already says "tax chain"; ch06 §VI says
"fiscal state" twice and should not.

## 2. Files inventoried and classed (STEP 0)

| # | Work | Class | Disposition |
|---|---|---|---|
| 1 | Bonney (ed.), *The Rise of the Fiscal State in Europe* (OUP, 1999) | (a) row 106 Bonney limb | IN REPO; printed = PDF − 11 |
| 2 | Ágoston, *Guns for the Sultan* (CUP, 2005) | (a) row 162 | IN REPO; **image-only, OCR'd in full**; printed = PDF − 20 on the OCR'd copy |
| 3 | Curry & Hughes (eds), *Arms, Armies and Fortifications* (Boydell, 1994) — EPUB | (c) **NEW ROW** | IN REPO; page-per-file, 1994 pagination; **the Curry concession is NOT here (Curry 2010: 187–88)** |
| 4 | Burne, *The Agincourt War* (1956; Frontline 2014) — EPUB | (a) row 204 Burne limb | IN REPO; **2014 pagination; T3** |
| 5 | Febvre & Martin, *The Coming of the Book* (NLB, 1976) | (a) row 163 limb | IN REPO; **printed = PDF + 1** |
| 6 | Guéhenno, *The End of the Nation-State* (Minnesota, 1995) | (a) row 193 | IN REPO; printed = PDF − 15; **T3; not engaged** |
| 7 | Rollo-Koster, *Avignon and Its Papacy* (**Rowman & Littlefield**, 2015) | (a) row 54 | IN REPO; printed = PDF − 16 |
| 8 | Lubkin, *A Renaissance Court* (California, 1994) | (a) row 76 | IN REPO; **offset −25 before the plates, −41 after** |
| 9 | Wickham, *Sleepwalking into a New World* (Princeton, 2015) | (a) row 51 Wickham limb | IN REPO; printed = PDF − 12; **does not close the ch01 Interregnum GAP** |
| 10 | Brady, Oberman & Tracy (eds), *Handbook of European History*, **vol. 1** (Brill, 1994) | (a) row 78 | IN REPO; printed = PDF − 26; **no Blickle chapter**; vol. 2 OPEN |
| 11 | Oman, *Art of War in the Middle Ages*, 2nd edn, **vol. II** (Methuen, 1924) — unlisted | (a) run-A row; critical path item 2 | IN REPO; **offset NOT constant — STEP 0's −26 wrong; anchors recorded** |
| 12 | La Marche, *Mémoires*, ed. Beaune & d'Arbaumont, **t. IV** (SHF, 1888) — unlisted | (a) run-B new row, la Marche limb; critical path item 4 | IN REPO; arabic = PDF − 172, roman = PDF − 12; **T1** |

Sidecar text for all twelve in `corpus/retrieved/source-library/text-2026-12-30-d/`
(gitignored), each headed with identification, edition, offset rule and text-quality notes
(STEP 0 commit 9063625).

## 3. Assessments written (STEP 1)

Twelve, in `research/assessments-2026-12-30-d/`, in the September form, in three sessions
of no more than five with `retrieval-master.md` as memory between them: session 1 — Bonney
(0c31922), Ágoston (ba12a4d), Curry & Hughes (c90e5f9), Burne (59d4516), Febvre & Martin
(2e66c24); session 2 — Rollo-Koster (0c187eb), Lubkin (ff8ea98), Wickham (a2fe779),
Brady–Oberman (e65da19), Guéhenno (735ea0e); session 3 — la Marche t. IV (66dacd0), Oman II
(1c64835). Session notes at 5df716c, 0dd8b41, 3f63141. **Every pin was opened at the page;
for Oman II every pin was read at the printed running head after the STEP 0 offset proved
wrong.**

## 4. Pins verified — match and mismatch counts

**Oman II — the three dependencies carried on trust since September. Three VERIFIED**: Bean's
Normandy figure at p. 226; Bean's compagnies page at p. 432 (no payroll sum there); Howard's
"ii. 384" = the Agincourt page. **Formigny (pp. 400–402): six particulars, six MATCH** ch06
(4,500 total; Kyriell 2,500 "at most"; 600 lances = 3,000; two culverins enfilading, seized by
the archers; Richemont 1,200; 3,774 dead). **Castillon (pp. 403–404): four MATCH, one
VARIANCE** — Talbot "mortally wounded by a cannon-ball" is the older tradition against the
Introduction's documented axe.

**Burne — eleven dates opened. Eight MATCH** (Rouen 16/19 Oct 1449; Kyriell 15 March 1450 +
1,800; Formigny 15 April; Caen 5 June + three weeks; Bordeaux 30 June 1451; Talbot landed 17
Oct 1452; Castillon 17 July 1453; Talbot's death by the axe). **Three VARIANCES, none
adopted**: Honfleur "January 1450" v. 18 Feb (Blondel stands); Cherbourg 11 v. 12 Aug (one
day); **Bordeaux 1453 "10 Oct" v. draft 19 Oct (Escouchy) v. Vale 20 Oct — three dates,
RE-CHECK AT PRESS.**

**La Marche iv. 87–91 — one dependency. MISREAD AT SOURCE**: DeVries's "300 carts" is la
Marche's 300 *pieces*; the carts are "plus de deux mille". Five further particulars of the
*Estat* recorded (>20,000 combatants; artillery >60,000 livres a year; a gentleman per
bombard; 400 carts of tents; winter war).

**Bonney — Henneman's settlement sequence: seven particulars, seven MATCH ch10 §III** (1439
grant; 1440 Praguerie; 1445 companies; 1.8m lt by 1460; taille 1.055m; domain 50,000; 1483
cut to 1.5m). **One (b)**: continuous collection dated from 1440 (p. 118) against Decision
12's 1451. **One REGISTER**: ch10 §III's taille "4,400,000" v. Henneman's revenue "3.9 million
in 1481" — different quantities.

**Ágoston — ch11 §IV's five 2014 pins against the 2005 book**: two CONFIRMED in data (the
sequence; "military devolution"); **two are the article's formulations not the book's** (the
Tophane superlative, 2014: 101; "military devolution", 2014: 121–3); **one RE-CHECK** (2014:
109 "but one element" — the book, pp. 65–66, is less sceptical); the 1484 figure (7,841) is
not in the book.

**Febvre & Martin — ch11 §V's four print figures**: the 20 million CONFIRMED as their product
(30,000–35,000 editions × assumed run of 500, p. 248); "longbow-priced" TRUE OF THE PRESS,
NOT THE TYPE (pp. 109–110); "250–280 towns" v. F&M 236 (p. 186) and "27,500 incunabula" v.
F&M 30,000–35,000 — variances recorded, different objects.

**Lubkin — ch04 §III's six particulars: five MATCH, one MISMATCH** (the accession: 22 March,
p. 19, v. the draft's 25 March — (b); RE-CHECK AT PRESS).

**Rollo-Koster — ch02 §II's one question (polemic or fact): ANSWERED, polemic (pp. 2, 23,
44).** Ch02 §III's "could not pay for force": TRUE; its basis (the 1192 census) SUPERSEDED for
1350 by a fisc of 228,000–481,000 fl. a year (p. 155) that broke on one war (p. 88).

**Curry & Hughes — the Introduction's Curry quotation: NOT IN THE VOLUME; Curry 2010: 187–88
verified in repo.** Smith's technology chapter MATCHES ch06 §II's hedges (trunnions and
carriages "after 1453").

**Handbook — one misprint recorded ("Castillon (27 July 1453)", Chevalier p. 373); no draft
carries it.** Wickham and Guéhenno: nothing to verify against the drafts (neither is cited).

## 5. Entries added, by chapter (STEP 2)

Ten units, one commit each, in the instruction's order, plus one correction commit
(7b68a60, three ledger row numbers transposed in the entries fixed):

- **ch10** (5c93b34) — sources: Bonney (typology; Henneman; Ormrod; comparative revenues in
  six units), Handbook (Chevalier, Mallett, Tracy, Loades, Press), Oman II, la Marche t. IV;
  Ágoston, Curry & Hughes, Rollo-Koster, Lubkin cross-referenced. Memo Revisions 52.
  Critiques **Objection 15 (Bonney–Ormrod + Parker + Henneman consolidated — reaches
  CLAUDE.md §1 claim 2 and Decision 12; the 1440/1451 (b); STOPPED)**; Revisions 29–34.
- **ch11** (17f62ae) — sources: Ágoston 2005 (full entry; Tables 2.1–2.2; pin corrections),
  Febvre & Martin (full entry), Kafadar, Loades, Ormrod. Memo Revisions (intake D).
  Critiques **Objection 7 (Ágoston's fisc-first cases — reaches CLAUDE.md §2's first term
  and its scope condition; STOPPED)**; Revisions 16–18.
- **ch06** (1951fce) — sources: Oman II (the "VOLUME I ONLY" governing fact lifted; offset
  warning), Curry & Hughes (Smith, Curry, Ormrod, Kenyon, Ayton), Burne; Ágoston p. 28 and
  the Handbook misprint. Memo Revisions (intake D). Critiques Revisions 15–20.
- **ch02** (2130224) — sources: Rollo-Koster (full entry), Partner, Tracy p. 566, Guéhenno p.
  47. Memo Revisions (intake D). Critiques **Objection 7 (the universalism had a fisc —
  reaches CLAUDE.md §2's third term; STOPPED)**; Revisions 1–3.
- **ch04** (3af6d63) — sources: Lubkin (full entry), Mallett (Handbook), Hocquet. Memo
  Revisions 20. Critiques Revisions 1–3.
- **ch01** (18f9070) — sources: Wickham (full entry), Guéhenno (recorded, not engaged),
  Loades. Memo Revisions (intake D). Critiques Revisions 1–3.
- **ch07** (159b640) — sources: Handbook (Robisheaux, Press, Chevalier, Loades), Isenmann,
  Ágoston p. 23. Memo Revisions (intake D). Critiques Revisions 8–10.
- **ch00-intro** (df16de6) — pointer entries (six works). Memo Revisions (intake D).
  Critiques Intake D items 6–9.
- **coda** (6b375b3) — pointer entries (six works). Memo Revisions (intake D). Critiques
  Intake D items 1–5.
- **appendix-a** (151062c) — memo: Guéhenno §V sentence proposed; eleven refusals recorded;
  appendix.md (REVIEWED) not edited.

## 6. Flags marked, by chapter

- **ch10** — §V la Marche sentence **RE-SOURCE (not cut), CLOSABLE AT RENOVATION** with the
  corrected reading (Neuss half STAYS on the watchlist); §VII "sentence and figure from Oman"
  **RE-SOURCE OR CUT CLOSES → CLOSABLE**; §III 4.4m/3.9m REGISTER; §III tax settlement
  CONFIRMED (carriers to add); §II "royal" STANDS with the Italian limb RECORDED; §V Burgundy
  STRENGTHENED to T1; §VII Chevalier p. 382 ADD; §V (5b) England CORROBORATED; **Decision 12
  (b) RECORDED and STOPPED.**
- **ch11** — §V totals [GAP] **CLOSABLE on the F&M half** (Eisenstein half OPEN); §V
  "longbow-priced" CLAUSE PROPOSED; §V 1538/1557 STRENGTHENED with comparators; §V town and
  edition counts VARIANCES; §IV three Ágoston 2014 pins RE-REGISTERED, one **RE-CHECK** (2014:
  109); §IV sequence CONFIRMED, Table 2.2 ADDED; §IV disanalogy **reaches §2, STOPPED**.
- **ch06** — §VII Oman **RE-SOURCE OR CUT CLOSES**; §VI "fiscal state" **REGISTER CORRECTION
  PROPOSED** (tax state); §II 1465 carriages STANDS (Smith; Ágoston variance); §V census
  STRENGTHENED (Curry 1994: 60); §VI 17 July STANDS (Handbook misprint); §I/§VI Talbot's axe
  STANDS (Oman's cannon-ball the older tradition); §VII Bordeaux 1453 **RE-CHECK AT PRESS**
  (three dates); Cherbourg 12 Aug STANDS.
- **ch02** — §II polemic CONFIRMED (a name may enter); §III "could not pay for force"
  **REGISTER CORRECTION PROPOSED — "a fisc without a sword"**, borders §2, STOPPED; §III
  Partner/Monte ADD; Haec Sancta [GAP] UNCHANGED.
- **ch04** — §III "25 March" **(b) RE-CHECK AT PRESS**; §III non-investiture CONFIRMED;
  "Legitimacy followed force" STRENGTHENED (p. 74); Mallett & Hale [GAP] UNCHANGED.
- **ch01** — §II Interregnum [GAP] **UNCHANGED, OPEN** (Wickham does not close it); §II premise
  STRENGTHENED; Mafia image [ANALOGY-ONLY].
- **ch07** — §VI "shaped, not prevented" CORROBORATED (Robisheaux); §V Empire STRENGTHENED
  (Press; Isenmann); §VI Praguerie CONFIRMED; the intake C RE-SOURCE OR CUT on the two 1525
  sentences UNCHANGED.
- **ch00-intro** — §IV Rengger [GAP] UNCHANGED; §I axe STANDS; §IV Curry pin STANDS (2010);
  §II mechanism sentence — **two doctrine touches RECORDED, not edited** (walls; the fisc);
  §IV REGISTER CHANGE (intake B) gains a third author.
- **coda** — §I tax settlement CONFIRMED (carriers to add); §I Empire and Burgundy
  STRENGTHENED; §I enabling conditions — walls RECORDED; §V §8(g) ADD (Chevalier pp.
  382–383); Castile CORROBORATED; intake A MISMATCH UNCHANGED.

## 7. What an assessment claimed that could not be found at the pin

Every assessment pin was re-opened during STEP 2; **none of the assessments' own pins
failed.** One STEP 0 claim failed: **Oman II's offset "−26"** — the scan's plates make the
offset vary; every Oman pin in the assessment, the ledger and the sources entries was
re-read at the printed running head and the anchors are recorded in all three. Five items
in the manuscript's existing apparatus were found to be other than the apparatus says:

1. **"more than 300 carts of guns" (DeVries 1998: 138)** — la Marche iv. 90 says 300 pieces,
   2,000+ carts. **RE-SOURCE (row (pppppp)).**
2. **"25 March 1450" (ch04 §III; memo)** — Lubkin p. 19: 22 March. **(b); RE-CHECK AT PRESS
   (row (ssssss)).**
3. **Ágoston 2014: 101 and 121–3** — the article's formulations, not the book's; **2014: 109**
   to be re-checked against the article (row (yyyyyy)).
4. **"fiscal state" (ch06 §VI)** — a term of art the chapter's fiscal authority reserves for
   another stage (row (qqqqqq)).
5. **The Introduction's Curry concession** — correctly pinned to Curry 2010, not to the 1994
   volume; nothing to change, recorded so no one looks for it there.

And one item long carried as a reconstruction was found exactly where the manuscript said:
**Bean's "sentence and figure" at Oman II pp. 226 and 432 (row (rrrrrr)).**

## 8. For Roderick — per work

### Bonney (ed.), *The Rise of the Fiscal State in Europe* (OUP, 1999) — T2
**Headline:** the typology makes the artillery state a *tax state* and reserves "fiscal
state" for Britain's credit stage (pp. 14–15) — a register correction for ch06 §VI, nowhere
else. Henneman's chapter carries ch10 §III's settlement at T2 in his own figures (1.8m lt by
1460; taille 1.055m; domain 50,000; borrowing "abandoned when regular taxes met royal needs",
p. 120) and **still dates continuous taille collection from 1440 (p. 118), after Major** —
**reaches Decision 12; stopped.** Ormrod p. 33 is the England counter-case from the
authority. Item 8's comparative revenues answered in six currencies. **Reaches CLAUDE.md §1
claim 2's window as Parker did (consolidated at ch10 Objection 15); stopped.**

### Ágoston, *Guns for the Sultan* (CUP, 2005) — T2
**Headline:** ch11 §IV's reversed sequence is the author's own (pp. 20, 22–23, 28, 178) and
Table 2.2 supplies the artillery payroll the section lacked. Three 2014 pins are the
article's not the book's; 2014: 109 to re-check. **P. 59 — artillery not "essential for
monopolizing the means of organized violence … in a country that lacked fortified towns" —
states the mechanism's scope condition from outside: reaches CLAUDE.md §2; stopped** (ch11
Objection 7, answered GOOD: the condition is Ágoston's own).

### Curry & Hughes (eds), *Arms, Armies and Fortifications* (Boydell, 1994) — T2
**Headline:** the Curry concession the Introduction carries is **not here** — it is Curry
2010: 187–88, verified. What is here is Smith's technology audit (trunnions "after 1453";
Mons Meg 1449; the bastion lag), Curry's own 1994 words for the 1449–50 collapse ("private
fortifications … betrayed"), and Ormrod's "loss of political will" (p. 94) as the English
half of ch06 §VI's asymmetry. **No ruling touched.**

### Burne, *The Agincourt War* (1956; 2014) — T3
**Headline:** dates MATCH at eight points; Talbot's death by the axe is Burne's too (the 1860
exhumation). Three variances, none adopted; **Bordeaux 1453 now has three dates in the file
(19, 20, 10 October) — RE-CHECK AT PRESS.** **No ruling touched.**

### Febvre & Martin, *The Coming of the Book* (NLB, 1976) — T2
**Headline:** ch11 §V's totals GAP closes on this half — the 20 million is their arithmetic
(30,000–35,000 editions × assumed run of 500, p. 248) and should be stated so. "Longbow-
priced" is true of the press (9–20 livres) and not of the type (pp. 109–110); the
disanalogy is stronger for the distinction. France licensed in 1563; England's 1538 is early;
Venice's Stationers 1548, London 1557, Paris c. 1570 (p. 141). **No ruling touched.**

### Rollo-Koster, *Avignon and Its Papacy* (Rowman & Littlefield, 2015) — T2
**Headline:** ch02 item 3 answered — the "capture" was Petrarchan polemic; §II stands. **And
the Avignon papacy had a fisc of a kingdom's size (228,000–481,000 fl. a year, p. 155) that
broke on one Italian war (p. 88): "could not pay for force" stands, "no fisc" does not. The
disanalogy becomes "a fisc without a sword" — reaches CLAUDE.md §2's third term ("at campaign
tempo"); stopped** (ch02 Objection 7, answered GOOD; row (uuuuuu) for the register).

### Lubkin, *A Renaissance Court* (California, 1994) — T2 (light)
**Headline:** ch04 §III confirmed — the two roots, Frederick's refusal, the 200,000-ducat bids,
and the ambassador's "investiture more solid than if it had been written on a table of
adamantine" (p. 74). **Accession 22 March 1450 (p. 19) against the draft's 25 March — (b),
RE-CHECK AT PRESS; Ianziti/Ilardi to adjudicate.** "Most credible standing army in Europe"
recorded at ch10 as the Italian limb. **No ruling touched.**

### Wickham, *Sleepwalking into a New World* (Princeton, 2015) — T2
**Headline:** anchors ch01 §II's premise (an order formed before anyone knew it was one, pp.
20, 203–205) and **does not close the Interregnum GAP** — scope ends c. 1150; Jones stays the
carrier. The Mafia image is [ANALOGY-ONLY] and is yours. Pairs with ch10 §I's Louppy sentence
if "did not know" is kept apart from "could not avoid". **No ruling touched.**

### Brady, Oberman & Tracy (eds), *Handbook of European History*, vol. 1 (Brill, 1994) — T2 synthesis
**Headline:** the specialists' one-sentence judgements — **Chevalier p. 382 is the sentence
ch10 §VII has been paraphrasing** ("the double monopoly of armed force and taxation …
without checks"; consent "once and for all"); Tracy p. 564 (French consent "not for
taxation"); Mallett pp. 536–541 (the Italian standing forces); Loades pp. 409–410; Press p.
447 (the Common Penny's failure); Robisheaux pp. 99–102 (Blickle assessed). **No Blickle
chapter; vol. 2 OPEN.** One misprint ("27 July 1453"). **No ruling touched.**

### Guéhenno, *The End of the Nation-State* (Minnesota, 1995; *La fin de la démocratie*, 1993) — T3
**Headline:** Rengger's foil; one medieval sentence (p. 55); Bull never cited; **not engaged**
anywhere in the chapters; one Appendix A §V sentence proposed. **The French title's thesis
bears on spine §8(g) — noted, not proposed (row (zzzzzz)).**

### Oman, *A History of the Art of War in the Middle Ages*, 2nd edn, vol. II (Methuen, 1924) — T3 / T2 baseline
**Headline:** **both pins the project carried on trust are at the page** — p. 226 (the sixty
sieges in 369 days) and p. 432 (the compagnies) — and **the ch06/ch10 §VII RE-SOURCE OR CUT
closes**. Howard's ii. 384 is Agincourt. Formigny and Castillon match ch06; Talbot's
"cannon-ball" (p. 404) is the older tradition and the Introduction's axe stands. Granson pp.
265–267 is the Swiss baseline. **STEP 0's offset was wrong; anchors recorded.** **No ruling
touched.**

### La Marche, *Mémoires*, t. IV — the *Estat de la maison* (SHF, 1888) — T1
**Headline:** **DeVries misread iv. 90** — three hundred *pieces* "dont il se peut ayder en
bataille", more than two thousand carts for the artillery alone, hacquebuts and culverins
"sans nombre"; ch10 §V's sentence is RE-SOURCED to the T1 and improved, not cut. The
artillery as a fiscal establishment at more than 60,000 livres a year (pp. 89–90), a
gentleman per bombard, winter war (p. 91). **Tomes I–III still OPEN** (Montlhéry, Conflans,
Neuss, Nancy). **No ruling touched.**

## 9. What is now most urgent

1. **Four doctrine decisions, none a retrieval**: Decision 12's 1451 against Henneman 1999's
   1440 (ch10 Objection 15); §1 claim 2's window against the fiscal historians' periodisation
   (same entry); **§2's scope condition — walls — from Ágoston p. 59 (ch11 Objection 7)**;
   **§2's "at campaign tempo" made load-bearing by Avignon (ch02 Objection 7; row (uuuuuu))**.
   With Anderson (A), Hicks (B) and Berman (C), §2 now has six items awaiting one sitting.
2. **One RE-SOURCE that improves the book** — the la Marche sentence (row (pppppp)) — and
   **one register sweep** — "fiscal state" → tax state at ch06 §VI (row (qqqqqq)).
3. **The critical path has moved for the first time today**: Oman II and la Marche t. IV are
   in. **Henneman vol. ii** is lightened by Henneman 1999 but still top; **Watts whole**, Davis,
   Vaughan and la Marche tt. I–III follow.
4. **Two dates to adjudicate at press**: Bordeaux 1453 (three dates); Sforza's accession
   (22 v. 25 March; Ianziti/Ilardi).
5. **Ágoston 2014: 109** — re-check the article against the book's pp. 65–66.

## 10. What was not done, and why

**No renovation was begun**, per the instruction's closing paragraph. No draft sentence was
changed anywhere; every correction is a proposal in a memo under PENDING HUMAN REVIEW, a
`critiques.md` objection or item, or a rulings-sheet row. **Nothing was pushed.** The dossier
table's status cells in `retrieval-master.md` were not edited in place; the flips are in
prose under "Rows CLOSED by intake D", as runs A–C recorded theirs. **Guéhenno was not
engaged** beyond the one Appendix A sentence the instruction allows; appendix.md (REVIEWED)
was not edited. **Rollo-Koster ch. 7 (the Schism) and la Marche's *Notice biographique* on
Montlhéry/Conflans were located and not read** — outside the questions asked. The Ágoston
OCR mangles Turkish diacritics; every Ottoman term is to be checked against the page image
before it is quoted. The memos were not expanded toward their word targets; that is the
post-retrieval upgrade pass. **Four matters are explicitly yours and are flagged as such:**
the Decision 12 date (ch10 Objection 15); the scope condition on CLAUDE.md §2 (ch11
Objection 7); "a fisc without a sword" (ch02 Objection 7; row (uuuuuu)); and whether
Guéhenno's thesis is named against §8(g) (row (zzzzzz)).

## Across all four runs of 30 December — every item that reached a spine ruling or CLAUDE.md §1–2, grouped by the ruling it reaches

*The rows of Rulings Sheet IV, so the day's work can be ruled on in one sitting. Every
contradiction was stopped at the page; register rows record decisions, not resolutions.
Where an item reaches more than one ruling it is listed under the first and
cross-referenced.*

### CLAUDE.md §2 — the causal chain itself

1. **Anderson pp. 37–38, 159 (A)** — the nobility "never dislodged from its command of
   political power": the centralisation happened and the subordination did not. Also
   Decisions 14, 15, §8(g)(3). ch10/critiques.md Objection 14. **Stopped.** Reinforced by
   **Zmora p. 66 (B)** (ch10 Revisions 25) and, at T3, **Kendall p. 351 (C)** (ch10 Revisions
   28) — neither reaches independently.
2. **Hicks p. 212 (B)** — no decline in noble military manpower before 1607; the militia
   captured. Also Decision 8, §8(g)(3). ch03 Objection 9; ch11 Objection 6. **Third limb
   unanswered. Stopped.**
3. **Berman pp. 24–25, 44–45, 115, 553 (C)** — a rival religious-legal chain for the same
   subordination; no fiscal cause. ch08 Objection 6. **The Acts of 1533–34 the unanswered
   residue. Stopped.**
4. **Ágoston 2005 p. 59 (D)** — artillery not "essential for monopolizing the means of
   organized violence … in a country that lacked fortified towns": the chain's first term
   presupposes armed intermediaries behind walls, and neither §2 nor the Introduction's
   mechanism sentence says so. Also §1 claim 2 ("technology-specific"). ch11 Objection 7
   (answered GOOD — the condition is his). **Stopped.**
5. **Rollo-Koster pp. 88, 150–159 (D)** — the Avignon papacy had a kingdom-sized fisc and no
   sword it could pay at campaign tempo: §2's third-term gloss "at campaign tempo" becomes
   load-bearing; "no fisc" of the universalisms is withdrawn for "a fisc without a sword".
   ch02 Objection 7 (answered GOOD). **Stopped; register at row (uuuuuu).**
6. **Row (kkkkk) (A)** — the élus story against §2's "armed intermediaries" and Decision 14.
   Borders.
7. **Brunner pp. 92–93 (C)** and **Johnson pp. 8, 269, 272 (C)** — the same shape in a German
   key; law made in common. **Answered through Decision 14's gloss and row (b); reach no new
   ruling.** ch08 Objections 7, 8.

### CLAUDE.md §1 claim 2 — the 1440–1500 window

8. **Parker pp. 154, 156 (B)** — the step-change is 1520–1660. ch06 Objection 10 (answered
   GOOD: consecutive windows). Borders the window; reaches no ruling of itself.
9. **Bonney–Ormrod pp. 14–15, 47, 133, 150 (D)** — the fourth, system-changing stage is
   credit, after 1520, Britain's alone; 1439–51 France a precocious tax state. **Consolidated
   with Parker and Henneman at ch10 Objection 15 (answered GOOD). Reaches the window;
   stopped.** Register consequence at row (qqqqqq).

### Spine §8(a) hinge/ratchet and §8(i) Decision 12 (hinge 1451; tax settlement)

10. **Henneman vol. i (A)** — the fourteenth-century escape from the necessity test dated to
    1356. ch10 Objection 13. **Stopped.** Limb (iii) now supplied at T2 by Henneman 1999 pp.
    112–117 (D).
11. **Henneman 1999 p. 118 (D)** — continuous taille collection "henceforth without
    consulting the Estates further" from 1440, after Major and citing him: **Decision 12's
    1451 is the revisionist's date and must be stated as such.** ch10 Objection 15, (b) with
    sides named. **Stopped.**
12. **Tracy p. 564 (D)** — French consent "not for taxation": Decision 12's "no working
    Estates General" as a constitutional fact. **Confirms; reaches nothing new.**

### Spine §8(i) Decision 10 — the ratchet

13. **Stasavage p. 158 (A)** — cheap credit let small sovereigns survive rising military
    costs. ch10/critiques.md; row recorded. **Chevalier p. 383 (D)** — "an arms race ruinous to
    the princes" — confirms the ratchet from the French side; reaches nothing new.

### Spine §8(i) Decision 8 (England, "fisc without permanence") and §8(g)(3)

14. **Hicks (B)** — item 2 above. **Anderson (A)** — item 1 above. **Zmora p. 66 (B)** —
    item 1's reinforcement. **Ormrod 1999 p. 33 and Ormrod 1994 p. 94 (D)** — the tax-state
    prototype abandoned in 1453; "loss of political will" — **confirm Decision 8 from the
    authority; reach nothing new.**

### Spine §8(g) — ornamental democracy (the second claim)

15. **Row (zzzzzz) (D)** — Guéhenno's *La fin de la démocratie* thesis: the nation-state's end
    as the end of democracy. **Borders §8(g); noted, not proposed.** **Chevalier pp. 382–383
    (D)** — the taille's moral limit — offered to the Coda §V as the first settlement's
    legitimating condition; serves §8(g), reaches nothing.

### Spine §8(h) rows and §6 disanalogies — bordering, no ruling reached

16. **Row (vvvv) (A)** — Mallett and §6's condottieri disanalogy, proposed for narrowing.
17. **Row (iiiii) (A)** — Crouch's parabola beside the pendulum, §8(g)(6) and the one-metaphor
    rule.
18. **Row (jjjjj) (A)** — print's second job in Stasavage beside §8(h)(p); **row (tttttt) (D)**
    applies (p) with the press/type refinement.
19. **Row (ttttt) (B)** — the administrative-capacity clarification applies Decision 14's
    gloss.
20. **Row (yyyyy) (B)** — Stern's tempo caution borders §2's falsifiability rule.
21. **Row (nnnnnn) and Wight pp. 25, 43–44 (C)** — states-systems end in universal empire;
    borders §1 claim 3's vocabulary and the Introduction's failure conditions.
22. **Row (oooooo) and Wight pp. 26–29 (C)** — supports §1 claim 1; applies row (b).
23. **Jansen pp. 4, 133, 217–218 (C)** — applies row (b); row (eeeeee).
24. **Blickle pp. 181–182, 190 (C)** — contradicts two ch07 sentences at the register of claim;
    reaches no ruling; row (iiiiii).

### Nil findings on rulings, by run

Vale, Allmand, Ross, McKelvie, Bratton, Stern, Tierney, Aksan, Watts (B); Ullmann, Najemy,
Caferro, Castor, Mallett & Hale (C); **Curry & Hughes, Burne, Febvre & Martin, Lubkin,
Wickham, the Handbook (beyond Tracy's and Chevalier's confirmations), Oman II, la Marche t.
IV (D).**

**The day's rulings, consolidated: CLAUDE.md §2 is reached directly by five items (Anderson,
Hicks, Berman, Ágoston, Rollo-Koster) and bordered by three; §1 claim 2's window by two
(Parker, Bonney–Ormrod); Decision 12 by two (Henneman 1971, Henneman 1999 — the second the
sharper, because it post-dates Major); Decision 10 by one (Stasavage); Decision 8/§8(g)(3) by
three with two confirmations; §8(g) bordered by one. Of the mechanism objections, three carry
an honest unanswered limb (Hicks's third limb; Berman's Acts of 1533–34; Henneman 1999's 1440
against Major) and two are answered from the objector's own text (Ágoston's walls;
Rollo-Koster's Innocent VI).**

---

*Report filed 2026-12-30, fourth run. Every pin in it was opened at the page; the Oman II
pins at the printed running head. The assessment files were the map and never the
authority.*
