<!--
Filed: 2026-12-30
Origin: Claude Code, executing research/claude-code-instruction-source-intake-2026-12-30.md
in full — STEP 0 (inventory and extraction), STEP 1 (assessment, three sessions of
five, five and three works), STEP 2 (integration), STEP 3 (ledgers, rulings sheet,
assembly, this report). Nothing pushed. No renovation begun.
-->

# Source-intake report — the arrivals of 30 December 2026

## 1. What was done

Fourteen files arrived in `corpus/retrieved/` on 30 December 2026, the first
arrivals since the Phase 6 close of 29 September. **Fourteen were expected and
fourteen were found**, with nothing unexpected and nothing missing. All fourteen were
identified from their own title pages, classed, text-extracted, read, assessed, and
entered into the provenance chain.

**The boundaries held.** No `draft.md`, no `spine.md`, no `CLAUDE.md`, no `brief.md`
and no `outline.md` was edited; `git diff --stat 3da2aa4 HEAD` over those paths is
empty. Nothing under `research/review-2026-12-28/` was read into the provenance
chain. Every change is a `sources.md` entry, a memo Revisions entry marked PENDING
HUMAN REVIEW, a `critiques.md` objection, a rulings-sheet row, or a ledger line.
**`tools/assemble.py` confirms the manuscript unchanged at 123,801 words, 295
endnotes and 156 flags (TRANS. CLAUDE 72, BRIDGE 21, GAP 48, RE-CHECK AT PRESS 15) —
exactly the figures the instruction specifies.**

## 2. Files inventoried and classed (STEP 0)

| # | Work | Class | Disposition |
|---|---|---|---|
| 1 | Stasavage, *States of Credit* (Princeton, 2011) | (a) on ledger, now arrived — paginated copy | IN REPO; **copy of record**, superseding the EPUB |
| 2 | Henneman, *Royal Taxation in Fourteenth-Century France*, **vol. i** (1971) | (a) | IN REPO; **vol. ii row stays OPEN and is promoted** |
| 3 | Vaughan, *Charles the Bold* (1973) | (a) | IN REPO; ***Philip the Good* row stays OPEN** |
| 4 | Mallett, *Mercenaries and Their Masters* | (a) | IN REPO; **edition corrected — Pen & Sword 2009, not 1974** |
| 5 | Mueller, *The Venetian Money Market* (1997) | (a) | IN REPO; **no single page offset** |
| 6 | Dollinger, *The German Hansa* (1970) | (a) | IN REPO; image-only, OCR'd |
| 7 | Muir, *Mad Blood Stirring* (1993) | (a) | IN REPO |
| 8 | Pistor, *The Code of Capital* (2019) | (a) | IN REPO |
| 9 | Davis (ed.), *The Paston Letters: A Selection in Modern Spelling* (1963) | (b) a different edition | IN REPO; **Parts I–II row stays OPEN and is sharpened** |
| 10–11 | Chastellain, *Œuvres*, tomes 4 and 5 (Kervyn, 1864) | (a) | IN REPO; image-only, OCR'd; **closes the "tome IV or V" row** |
| 12 | Anderson, *Lineages of the Absolutist State* (1974) | (a) | IN REPO; **no row existed anywhere — created at T2** |
| 13 | Oman, *Art of War in the Middle Ages* (Routledge Revivals) | (c) unlisted arrival | IN REPO at T3; **VOLUME I ONLY** |
| 14 | Crouch, *Post-Democracy* (Polity, 2004) | (e) assessed from an incomplete copy | IN REPO; **the complete text; closes the open row** |

**Four STEP 0.3 findings changed what the run could do**, and three of them correct
the instruction's own expectations.

1. **Oman is volume I (378–1278), not the volume the project needs.** By his own
   Preface, printed p. v, the six sections he added in 1923 — "the origin of cannon
   and gunpowder, the Wars of the Mongols and Ottoman Turks in Europe, and the
   military history of the Italian Condottieri and the Swiss", continuing "the tale
   of Western warfare down to the year 1485" — are in volume II. **The arrival closes
   no flag.**
2. **Mallett and Oman carry printed-page anchors, so both are pinnable to printed
   pages.** The instruction's precaution — "EPUB — no printed page; re-pin at the
   printed edition before press" — is not needed and was not applied. Mallett's
   anchors were verified twice against his own index and his own "the letter I quote
   on p. 101".
3. **Mueller has no single offset.** It drifts from PDF − 23 to PDF − 13 across the
   volume in at least nine steps, so the printed number is read off each page block's
   last line and never computed. The rule is written at the head of the sidecar and
   in every entry.
4. **Chastellain tome III pp. 200 and 216–17, which the Phase 6 report listed as
   "not in the sidecar", ARE in it and legible** at PDF = printed + 10; the offset had
   been applied in the wrong direction. That Phase 6 item is closable by arithmetic
   rather than by retrieval.

**Extraction.** All fourteen into `corpus/retrieved/source-library/text-2026-12-30/`
(gitignored). Nine by `pdftotext`; two by EPUB unzip and a local HTML stripper
preserving the page anchors (no `pandoc` on this machine); three by OCR. **The OCR
route had to change: `ocrmypdf -l fra`, which the September run used and this
instruction specifies, failed with `OSError: [Errno 28] No space left on device` — it
rasterises the whole document before writing, and the machine had 9.1 GB free against
a 517-page scan at 301 dpi. The three image-only works were OCR'd page-at-a-time with
`pdftoppm -r 200 -gray -png` into `tesseract`, which holds one image at a time and
completed on the same disk.** Recorded for the next run.

**OCR quality and page offsets, all verified rather than assumed.** Anderson
**− 0** (verified at printed 37, 100, 400); Crouch **− 13** (6, 16, 17, 21); Davis
**− 23** (1, 100); Dollinger **− 20** (verified at six pages **and against the
book's own index**); Henneman **− 19** (100, 300); Muir **− 28** (1, 100); Pistor
**− 17** (1, 132, 205); Stasavage **− 15** (1–3); Vaughan **− 16** (100, 400);
Chastellain t4 **− 8** and t5 **− 11**, each established on an unbroken consecutive
run. **Three scan or OCR defects recorded: Dollinger reads ü as "ii" and ö as "é", so
no German or Scandinavian proper name is quotable from that sidecar uncorrected;
Chastellain's running heads misread "1" as "4" in the hundreds, so every pin must be
confirmed against its neighbours; and Chastellain tome 5 contains a duplicated leaf at
PDF 451/453.** Muir's Introduction is scrambled in word order by the scan at printed
p. xix, and Crouch's printed p. 41 is soft enough that every quotation from it was
hand-corrected against sense.

## 3. Assessments written (STEP 1)

Thirteen files in `research/assessments-2026-12-30/`, in three sessions of five, five
and three, with `retrieval-master.md` carrying the session boundaries: **Stasavage,
Henneman, Vaughan-CharlesTheBold, Mallett, Mueller** (session 1); **Dollinger, Muir,
Pistor, Davis-1963, Chastellain-t4-t5** (session 2); **Anderson, Oman,
Crouch-verification** (session 3).

## 4. Pins verified — match and mismatch counts

**Stasavage: ten loci in the manuscript, opened at the printed page.** **Nine MATCH;
one MISMATCH; nothing NOT FOUND. Four verbatim quotations checked; four verbatim
MATCH.** Every chapter-level pin the drafts carried from the unpaginated EPUB resolves
to the right chapter, so the September reading was sound — what it could not do was
pin. *The mismatch:* the Coda's "before 1500 no territorial state in Europe had a
funded debt at all" is wrong by his own Table 2.1, which dates Castile to 1489;
Chapter 10 states the same fact correctly. *Two precision points:* the "weakest of
the Habsburg kings" is I.A.A. Thompson's (1982), reported at his p. 148; and ch12's
second Cortes quotation is truncated mid-clause without an ellipsis.

**Davis 1963: six pins.** **Three MATCH in full (letters 7, 15, 87); one MATCH with a
correction (the Gresham petition — date and thousand confirmed, "fortified manor
house" wrong); two NOT FOUND in this selection** (the Duke of Norfolk's "princypall
rewle and governance" proclamation, Gairdner no. 173; the Ledham "frunture and
forslet" petition, no. 179), both of which stay on Gairdner and are marked RE-SOURCE
OR CUT. One figure understated (Caister's dead are two and named). Two personal names
supplied (John Jermyn the sheriff; Robert Ledham's spelling). **No MISMATCH of sense
anywhere: where Davis prints the document, ch08 reads it correctly. Orthography:
nothing verified and nothing verifiable — this edition modernises.**

**Crouch: six pins.** **Four MATCH verbatim; two re-pinned** — the subcontracting
spiral is printed p. 41, not pamphlet PDF 17, and "endogenous to the problem of the
power of the corporate elite" is printed p. 110, not PDF 34. No quotation is
misattributed and no words are wrong; the draft's own "printed pagination to be
confirmed before press" caveat is discharged.

**Chastellain: a nil finding on the verification the run was sent to do.** No draft
citation falls in 1461–70 — every Chastellain pin in the manuscript is to tome III,
tome VII or tome II — so nothing required checking and nothing was wrong.

## 5. Entries added, by chapter (STEP 2)

In the instructed order, **plus ch07 as an additional unit outside it** (four arrivals
bear on it, and its §V note asks for exactly the re-pin the paginated Stasavage
supplies).

| Chapter | sources.md | memo Revisions | critiques.md |
|---|---|---|---|
| **ch10** | 10 entries | Revisions 49 | **Objections 13 and 14** |
| **ch04** | 5 entries | Revisions 18 | — |
| **ch08** | 3 entries | Revisions 16 | — |
| **ch12** | 3 entries | Revisions 33 | — |
| **ch03** | 3 entries | one entry | — |
| **ch11** | 2 entries | one entry | cross-referenced to ch10 Obj. 14 |
| **ch01** | 3 entries | one entry | — |
| **ch06** | 3 entries | one entry | — |
| **coda** | 2 entries | one entry | — |
| **appendix-a** | — | one entry (3 proposals, 1 refusal) | — |
| **appendix-c** | — | one entry | — |
| **ch07** (additional) | 5 entries | one entry | — |

## 6. Flags marked, by chapter

**CLOSABLE AT RENOVATION — six.** ch10 §VI's [GAP: Heimpel at source, or cut at
assembly] (replaced by Rochefort's lecture, Vaughan p. 205); ch04 §II's [GAP: Mallett]
(the anatomy at pp. 82–86 — the Mallett & Hale half stays open); ch04 §VI's [GAP: the
yield series and the estimo]; ch08 §IV's [GAP: Muir's *Mad Blood Stirring*]; ch01
§II's in-text [PENDING VERIFICATION] on Anderson's p. 37; ch01 §II's Hansa dating
parenthesis (which becomes a note).

**DISCHARGED outright — five**, these being notes that asked for the printed page and
now have it: ch10 §III's and ch04 §VI's [NOTE] that nothing is quoted from Stasavage;
ch07 §V's note to the same effect; ch08's Pistor retrieval entry; ch12 §VIII's
"printed pagination to be confirmed before press".

**REWORDED rather than closed — one.** ch04 §II's [GAP: the 1380 lifetime condotta]:
Mallett carries no such contract but a life pension of 2,000 florins.

**RE-SOURCE OR CUT — three.** The Oman-dependent characterisation of Bean's evidence
(ch06 §VII, ch10 §VII, ch06/critiques.md — one claim in three places); and ch08's two
Paston quotations not in the Davis selection.

**Left OPEN and said so — three.** ch03 §II's [GAP: Vaughan, *Philip the Good*];
ch11 §VII's [GAP — Part B: Chastellain t. III, the Alençon judgment]; and a new want,
a witness for the War of the Public Weal.

**NEW FLAGS OPENED — two.** ch04 §VI's Stasavage/Mueller collision (both authorities
cited within a few lines, one on cheap Venetian borrowing into the eighteenth century
and the other on three centuries of arrears on the same fund); and the 1458 *recette
de l'artillerie*, added to ch10's P43-h watchlist because Vaughan does not corroborate
it — not a contradiction, his volume opening in 1467, but no independent narrative
witness exists in corpus.

## 7. What an assessment claimed that could not be found at the pin

Recorded as the instruction requires, and the honest list is short.

- **Oman closes nothing.** Bean's Normandy figure at Oman II p. 226, Bean's
  compagnies payroll at II p. 432, and Howard's ch. 1 n. 6 citing ii. 384 are all in
  volume II. **The drafts' thrice-repeated characterisation of Bean's French evidence
  as "a sentence and a figure taken from Oman" still rests on a reconstruction from
  Bean's footnote sequence.** Of all the unverified attributions in the manuscript
  this is the one that is also a published judgement on a named scholar's evidence
  base, and it should carry its provisionality visibly.
- **Henneman cannot replace the Hoffman carrier.** ch10 §III's Charles V sentence is
  volume ii's material; the December arrival ends at 19 September 1356.
- **Vaughan does not corroborate the *recette de l'artillerie*.** No occurrence
  anywhere in the volume.
- **"Burgundy built the apparatus and lost the continuous political centre" is the
  book's own and not Vaughan's.** His narrative ends with the corpse at printed p. 432
  and the bibliography begins at p. 433: there is no concluding chapter and no
  structural verdict.
- **"Split by a halberd" is not in Vaughan**, and his pp. 158 and 432 disagree on the
  duke's age, so neither may be cited for it.
- **The Grandson clause "did not give the Burgundians time to make much use of their
  artillery" is not Vaughan's.**
- **Two Paston quotations are not in Davis's selection**, as above.
- **The War of the Public Weal is not in Chastellain**, on Kervyn's own note.

## 8. For Roderick — per work

### Stasavage, *States of Credit* (Princeton, 2011) — T2, the paginated Princeton PDF
**Confirms** the tax-not-credit settlement at Table 2.1 (printed p. 31) and the
three-state control right (p. 59, his variable being assemblies that *directly
administered debt*); **corrects** the Coda's "before 1500" to "before Castile in 1489"
and attributes the "weakest of the Habsburg kings" to I.A.A. Thompson (1982);
**adds — and this is the largest single contribution of the intake — the MECHANISM of
ornamental failure that spine §8(g)(2) asserts without a cause**: printed p. 160 makes
it the information cost borne by constituents in controlling representatives, with the
Cortes/Uganda comparison he draws himself, and printed p. 161 names what saved the
British Parliament from the Castilian fate — modern party organisation and "a very
active print news culture". **Contradicts** at printed pp. 157–58, where cheap credit
is what let small sovereigns survive the rise in military costs; **this reaches spine
§8(i) Decision 10** (the ratchet as "scale, and the end of the small sovereign") and
stops there. Negative finding: "artillery", "cannon" and "gunpowder" return zero hits
in the whole book, so he is a witness against a *scale* mechanism and not against the
artillery one. **Draft integration recommended — and it is the most urgent of the
fourteen, because nine paraphrases become pinned citations in the chapters carrying
the book's most exposed claim.**

### Henneman, *Royal Taxation in Fourteenth-Century France*, vol. i (Princeton, 1971) — T2
**Confirms**, heavily: war subsidy receipts never equalled ordinary revenues before
1356 (p. 309), sales taxes never exceeded 2½ per cent before late 1347 (p. 308), and
**the Estates General were never consenting bodies** — the crown "did not call central
assemblies of Estates for the purpose of obtaining consent" (p. 326), they were
vehicles "for counsel rather than consent" (p. 327). **That is the strongest external
support in corpus for spine §8(i) Decision 12's revision of §8(a): the settlement of
1439–51 abolished no working right of consent.** **Corrects** nothing in the drafts.
**Adds** the answer to the instruction's question — every component of the 1439–51
architecture had a fourteenth-century ancestor that failed, including the élus, which
began in the 1340s as the taxpayers' *own* locally chosen collectors. **Contradicts**:
his engine of fiscal permanence is catastrophe and ransom — "Thus the capture of John
II ultimately served the cause of royal absolutism" (p. 307), and "An extended period
of manifest emergency would only serve the cause of royal taxing power at the expense
of the Estates" (p. 328). **This reaches spine §8(a) and Decision 12** and stops there.
**Draft integration recommended for the CONFIRMS; the contradiction needs your ruling
first, and ch10/critiques.md Objection 2 should be rebuilt in his form rather than
Curry's, because the chapter's answer is better against him.**

### Vaughan, *Charles the Bold* (Longman, 1973) — T2
**Confirms** the ordinance sequence as to labelling and place, and Liège 1468 as the
chain's last link performed in full and performed as *subordination* (p. 24).
**Corrects** four details in ch10 §VI: 1,250 lances not 1,200; drill is 1473's not
1471's; the roll-call is 1472's and the uniform 1471's; Lausanne is undated.
**Adds** Rochefort's lecture — which closes the Heimpel GAP with a contemporary
voice — the Franco-Swiss subsidy in full terms (p. 292), and the companies never at
full strength in 1472 (p. 212). **Contradicts** nothing. **Three negative findings
matter: no *recette de l'artillerie*; no concluding chapter, so the "apparatus without
a centre" verdict is yours and not his; and ch03's gap stays open, Vaughan having
declined to excerpt la Marche.** **Draft integration recommended for the four
corrections.**

### Mallett, *Mercenaries and Their Masters* (Pen & Sword, 2009; first published 1974) — T2
**Confirms** ch04's outline of the condotta in every particular. **Corrects** the
edition (2009, not 1974), the "1380 lifetime condotta" (a life pension of 2,000
florins), the fresco (Uccello's of 1436, "a piece of Medici inspired propaganda"), the
*lanze spezzate*'s origin, and the project's own shorthand — the option period is the
*ad beneplacitum* or *di rispetto*, not "aspetto". **Adds** the contract specifying
separate wartime and peacetime establishments, common in Venice from the early 1440s;
Florence forced into permanence by insolvency in 1454 with Alessandro Sforza's letter;
and his diagnosis that "the Italian states of the fifteenth century lacked at first
both the administrative machinery and the fiscal resources" (p. 101). **Contradicts
ch04's one stated analytical point**: domestication came from the *collapse* of market
competition, not its operation, pay halving from twenty florins to about ten and
converging across states. **No spine ruling reached, but it touches CLAUDE.md §6's
condottieri-fiscal-independence disanalogy, which may want narrowing — rulings-sheet
row (vvvv), yours.** **Draft integration recommended; this is the work ch04 was
written around the absence of.**

### Mueller, *The Venetian Money Market* (Johns Hopkins, 1997) — T2
**Confirms** Lane's surviving superlative from the Procurators' accounts (p. 461).
**Corrects** Luzzatto pre-emptively (41 per cent, not 107). **Adds** the whole of
ch04 §VI's missing evidentiary base — the estimo existing by 1207, the Loan Office
1224–52, the monte "at the latest by 1262", the price series, and the arrears record
— **and, the largest item, that Venice made the tax turn in 1463 with the *decima* and
its creditors partly reversed it in 1482 (p. 466), which is a documented reversal of a
tax settlement and therefore the sharpest available contrast with the French one.**
**Contradicts** nothing in the spine, but **opens a collision inside ch04 §VI's own
paragraph** between Stasavage's cheap eighteenth-century Venetian borrowing and three
centuries of arrears on the same fund; both are true of different instruments and the
section must say "on each successive fund". **Draft integration recommended.**

### Dollinger, *The German Hansa* (Macmillan, 1970) — T2
**Confirms** ch01 §II's sixty-word dating parenthesis in every clause, which can now
become a note. **Corrects** nothing. **Adds** the Stralsund consent clause of 1370 —
the Danish council promising not to elect a successor to Valdemar IV "without the
consent of the confederated towns", **invoked in 1375 and won** — and, for ch04, "the
Hansa had no administrative apparatus of its own" (p. 92), which is this book's
mechanism stated negatively about the most formidable non-state power in northern
Europe. **Contradicts** nothing; one caution for the comparative register — the Hansa
was never subordinated, it declined. **Draft integration recommended.**

### Muir, *Mad Blood Stirring* (Johns Hopkins, 1993) — T2
**Confirms** the date of Giovedì Grasso 1511 against Muir's own looser Introduction.
**Corrects** the superlative (three words missing), the place of Savorgnan's death,
and the degree of direction attributed to him. **Adds** the rising at page level and,
for ch10, an armed intermediary holding the Council of Ten's own artillery and telling
the governor "I don't know anything about it, you're mistaken" (pp. 7–8).
**Contradicts** nothing — **and the *signorie* claim stands here in a far harder form
than "tolerance": the Villach killing was performed under an assassination contract
with the Council of Ten (p. 137).** **Draft integration recommended.**

### Pistor, *The Code of Capital* (Princeton, 2019) — T2
**Confirms** the p. 132 quotation verbatim and ch08 §VI's existing disanalogy, which
is now her own conclusion. **Corrects** the location of "the empire of law" (chapter
1, printed p. 1; the passage at p. 7). **Adds** the four attributes — priority,
durability, universality, convertibility (p. 3) — of which "universality, which
extends them in space" gives ch12's platform claim a jurisprudential name.
**Contradicts** nothing, and **settles the question put to her against the rival
reading: lawyers code, the law ranks, the state backs.** Two things flagged rather
than quoted: her object is a *profession*, which spine §8(c)'s instruments do not fit;
and her own feudal paragraph (p. 205) is resemblance without mechanism. **Draft
integration recommended for the pins.**

### Davis (ed.), *The Paston Letters: A Selection in Modern Spelling* (OUP, 1963) — T1, with the edition caveat
A verification, not an assessment. **Confirms** three pins in full. **Corrects** the
chapter's opening sentence (Margaret Paston was in a town house, not the manor), the
Caister dead (two, named), and "Ledeham" to "Ledham". **Adds** the price of a royal
letter of favour to a sheriff — a noble — the sheriff's own account of standing, and
the Payling mechanism with a name, a date and the right instrument, Robert Ledham's
*supersedeas* of 1453 against an indictment that included John Paston.
**Contradicts** nothing. **Draft integration recommended for the corrections only;
not for orthography, which this edition cannot carry.**

### Chastellain, *Œuvres*, tomes 4 and 5 (Kervyn de Lettenhove, 1864) — T1
**Confirms** nothing (no draft citation falls in 1461–70). **Corrects** this run's own
instruction in two places: **tome 5 does carry a comet, of 1468, which Chastellain
observed himself and then read retrospectively onto the destruction of Liège** — so
the re-dating rule Appendix C built on the 1456 comet is a habit of the same author
and not a single specimen; and **the War of the Public Weal is absent from the
chronicle on Kervyn's own note of "une lacune considérable".** **Adds** the Somme
redemption as a fiscal act — the imposition laid on Paris, the king who "pratiqua à
tous lez argent, et bien estrangement… car passoit règle", the Burgundian lords
wishing it deferred a hundred years for "gast du povre peuple et servitude de leurs
personnes", and the lord of Croy bought with the county of Guines, published at Paris
by trumpet. **Contradicts** nothing. **Draft integration recommended for ch10 §V.**

### Anderson, *Lineages of the Absolutist State* (NLB, 1974) — T2
**Confirms** — uncomfortably — the whole chain in one sentence of 1974 at printed
p. 87, so **he joins Finer and Bean on the predecessor list and ch10's Objection 6
must name him**; and he **settles ch01 §II's [PENDING VERIFICATION] in the chapter's
favour**, the phrases being his own at pp. 37–38 with the sentence's footnote going to
Engels and not to Strayer & Munro. **Corrects** nothing, but **must itself be
corrected whenever cited: p. 87 carries "the taille royale of 1439", the
permanent-taille tradition Major destroyed and Decision 12 retired.** **Adds** the
early English demilitarisation of the nobility (p. 125), Cromwell's refused
standing-army scheme of 1536–7 (p. 121 n. 11), and p. 38's universalist obverse, which
is the strongest warrant in corpus for CLAUDE.md §1's institutional-universalism
claim. **Contradicts: the hardest objection of the intake, because it accepts the
centralisation and denies the subordination** — absolutism as "a redeployed and
recharged apparatus of feudal domination… the new political carapace of a threatened
nobility" which "was never dislodged from its command of political power", and the
taille itself "granted by the French aristocracy". **This reaches CLAUDE.md §2 and its
29 September gloss, spine §8(i) Decisions 14 and 15, and spine §8(g)(3) on absorption
by alliance.** It stops there. **Draft integration recommended for the ch01
settlement and the ch11 additions; the objection needs your ruling.**

### Oman, *A History of the Art of War in the Middle Ages*, vol. I (Routledge Revivals) — T3
**Confirms** nothing; **corrects** nothing; **contradicts** nothing — three nil
findings, the chapters not reaching back before 1278. **Adds**, at T3 and as period
baseline only, the numerator of spine §2's comparison: eleven months before Paris in
886, "many months" before Antioch, Acre begun "as a blockade and nothing more", and
his own admission that the *mangón* "is difficult to aim". **Draft integration NOT
recommended beyond a footnote. The arrival's significance is negative: it closes no
flag and it promotes the want of volume II.**

### Crouch, *Post-Democracy* (Polity, 2004) — T3, the complete text
Not re-assessed. **Four pins MATCH verbatim; two re-pinned** from pamphlet PDF pages
to printed pp. 41 and 110. **The open row's stated purpose is discharged: the parabola
is at printed p. 5**, with his own disclaimer that it is not "a return full circle…
because, as well as moving in the opposite direction, we are located at a different
point in historical time" — a non-cyclical return claim from the named predecessor,
solving the problem spine §3's pendulum solves. **ch12's claim to originality against
him is verified at the page** (p. 32 is the exit option in his own words), and p. 41
gives the chapter its best line: "Government becomes a kind of institutional idiot".
**Contradicts** nothing. **Draft integration recommended for the re-pins.**

## 9. What is now most urgent

1. **Henneman vol. ii** — ch10 §III cannot be re-pinned without it.
2. **Oman vol. II** — three PENDING VERIFICATION items in two chapters, one of them a
   published judgement on a named scholar.
3. **Davis, Parts I–II** — the orthography of every Paston quotation, plus two
   documents not in the selection.
4. **Vaughan, *Philip the Good***, and beside it the new and better row, **la Marche,
   *L'estat de la maison du duc Charles de Bourgogne* (1474)**.
5. **A witness for the War of the Public Weal, 1465.**

## 10. What was not done, and why

**No renovation was begun**, per the instruction's closing paragraph. No draft
sentence was changed anywhere: every correction above is a proposal recorded in a
memo under PENDING HUMAN REVIEW, a `critiques.md` objection, or a rulings-sheet row
awaiting your ruling. **Nothing was pushed.** `research/master-status.md` was not
regenerated, the instruction's STEP 3 asking only for the assembly run and its flag
count, which match. **Four matters are explicitly yours and are flagged as such:**
CLAUDE.md §6's condottieri disanalogy (row (vvvv)); the parabola as a figure (row
(iiiii)); print's second job in Stasavage beside ruling §8(h)(p) (row (jjjjj)); and
whether ch10 §III may tell the élus story (row (kkkkk)). **And two contradictions
reach spine rulings and were stopped at the page**, written up at full strength in
`ch10/critiques.md` as Objections 13 (Henneman) and 14 (Anderson).

---

*Report filed 2026-12-30. Every pin in it was opened at the page. The assessment files
were the map and never the authority.*
