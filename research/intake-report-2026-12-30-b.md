<!--
Filed: 2026-12-30 (afternoon run)
Origin: Claude Code, executing research/claude-code-instruction-source-intake-2026-12-30-b.md
in full — STEP 0 (inventory and extraction), STEP 1 (assessment, three sessions of
five, four and three works), STEP 2 (integration, twelve units), STEP 3 (ledger,
rulings sheet, assembly, this report). Run A (the morning's fourteen arrivals;
research/intake-report-2026-12-30.md) was not redone. Nothing pushed. No renovation
begun.
-->

# Source-intake report B — the second arrivals of 30 December 2026

## 1. What was done

Twelve files arrived in `corpus/retrieved/` on the afternoon of 30 December 2026, after
run A was complete. **Twelve were expected and twelve were found**, with nothing
unexpected and nothing missing. All twelve were identified from their own title pages,
classed, text-extracted (one by page-at-a-time OCR, one from EPUB with printed-page
anchors preserved), read, assessed, and entered into the provenance chain.

**The boundaries held.** No `draft.md`, no `spine.md`, no `CLAUDE.md`, no `brief.md` and
no `outline.md` was edited; `git diff --stat 3ddacf3 HEAD -- '*/draft.md' spine.md
CLAUDE.md '*/brief.md' outline.md` is empty. Nothing under
`research/review-2026-12-28/` was read into the provenance chain. Every change is a
`sources.md` entry, a memo Revisions entry marked PENDING HUMAN REVIEW, a `critiques.md`
objection or Revisions item, a rulings-sheet row, or a ledger line. **`tools/assemble.py`
confirms the manuscript unchanged at 123,801 words, 295 endnotes and 156 flags (TRANS.
CLAUDE 72, BRIDGE 21, GAP 48, RE-CHECK AT PRESS 15) — exactly the figures the
instruction specifies.**

**Three findings stand out.** (i) **Parker's objection — the one the Introduction defers
to Chapters 6 and 10 — is answerable from his own text**: he dates artillery's supremacy
1430–1530 (p. 164), disclaims the state-formation question (p. 4), makes fifteenth-
century artillery his "first" facet (p. 24), and concedes the later-medieval dating
(p. 158). Entered at ch06/critiques.md Objection 10 at full strength and answered.
(ii) **Hicks p. 212 is the intake's one contradiction reaching rulings** — no decline in
noble military manpower before 1607; the magnates officered the militia and billed the
rates — and it reaches CLAUDE.md §2, Decision 8 and §8(g)(3). Entered at ch03 Objection 9
and ch11 Objection 6 and stopped. (iii) **A three-fold misattribution in ch06's apparatus**:
the "Parker… 40 per cent… p. 353" parenthesis is Vauban's figure, via Lynn, in an
anti-Parker essay; Parker's book has no p. 353. Marked RE-SOURCE OR CUT.

## 2. Files inventoried and classed (STEP 0)

| # | Work | Class | Disposition |
|---|---|---|---|
| 1 | Parker, *The Military Revolution* | (a) on ledger, now arrived | IN REPO; **edition corrected — 2nd edn 1996 with the Afterword, not the 1988 first**; image-only, OCR'd; printed = PDF − 22 |
| 2 | Hicks, *Bastard Feudalism* (1995; 2013 Routledge printing) | (a) | IN REPO; printed = PDF − 13 |
| 3 | McKelvie, *The Statutes of Livery* (2020) | (a) | IN REPO; printed = PDF − 13 |
| 4 | Zmora, *State and nobility in early modern Germany* (1997) | (a) | IN REPO; printed = PDF − 14; **the Brunner limb of the row stays OPEN** |
| 5 | Ross, *Edward IV* (California, 1974) | (a) | IN REPO; **no single offset** (plate leaves; segment table at the sidecar head) |
| 6 | Watts, *Henry VI and the Politics of Kingship* | (c) a PARTIAL — chapter 1, pp. 1–12 only | IN REPO as an excerpt; **row marked PARTIAL; whole book stays the want** |
| 7 | Vale, *War and Chivalry* (Georgia, 1981) | (a) | IN REPO; printed = PDF − 14; plate section unreadable |
| 8 | Allmand, *The Hundred Years War* | (a) | IN REPO; **edition corrected — 2001 revised, not 1988**; printed = PDF − 16 |
| 9 | Bratton, *The Stack* (MIT, 2015, first printing) | (a) — the print-paginated copy the September scan was not | IN REPO; **no single offset** (three segments); supersedes the partial scan for citation; **2026 edn row stays OPEN** |
| 10 | Stern, *The Company-State* (OUP, 2011) | (a) | IN REPO; printed = PDF − 15 |
| 11 | Tierney, *Foundations of the Conciliar Theory* | (b) a different edition — **1955 text (1968 reprint), not the 1998 enlarged** | IN REPO; **row re-split: 1955 CLOSED, 1998 OPEN at LOW** |
| 12 | Aksan, *Ottoman Wars 1700–1870* (2007) | (b) — the ledger row said "Aksan (2011)" and named the wrong purpose | IN REPO as Sharman's 2007a; **Aksan 2002 added as a one-figure want** |

Sidecar text for all twelve in `corpus/retrieved/source-library/text-2026-12-30-b/`
(gitignored), each headed by its offset rule and edition caution. The Bratton header was
corrected in-session from a single offset to the three-segment table.

## 3. Assessments written (STEP 1)

Twelve files in `research/assessments-2026-12-30-b/`, in three sessions of five, four and
three, with `retrieval-master.md` carrying the session boundaries: **Parker, Hicks,
McKelvie, Zmora, Ross** (session 1); **Watts-excerpt, Vale, Allmand, Bratton** (session
2); **Stern, Tierney, Aksan** (session 3). The Watts file is a verification record, not
an assessment, there being nothing in the excerpt to assess against the drafts.

## 4. Pins verified — match and mismatch counts

**Bratton: nine loci in ch10, ch11 and ch12, opened at the printed page. Nine MATCH, zero
MISMATCH.** Two precisions: p. 142 opens "In one sense," which the draft drops; ch10 §VIII
removes Bratton's "may be determined to a significant degree by" at p. 119. One pin
occurs twice (pp. 11 and 114). The "[its]" bracket at p. 115 is honest. **Every "[scan
p. N — re-pin]" flag is CLOSABLE AT RENOVATION.** ch02 carries no Bratton pin.

**Allmand: ch06 §§V–VI's dated sequence, eight items. Eight MATCH** (his Formigny "early
April" is loose; the drafts' 15 April is Vale's table). His "composition" (pp. 94, 96)
means the make-up of a retinue, not a negotiated surrender.

**Vale: four dates. Four MATCH** — Castillon 17 July 1453 (p. 141), the town 20 July
(p. 140 n. 58), Formigny 15 April 1450 and Bordeaux 20 October 1453 (table, p. 180).
Talbot's intent: nothing either way; spine §8(e)(4) stands.

**Ross: two draft claims opened. Two MATCH** — ch05 §VI's "not Edward IV" is Ross's own
conclusion (p. 424, 1483 against 1422); ch11 §II's stock-not-flow shape is his diagnosis
of both kings (pp. 386, 422). **One historiographical placement wrong**: Ross is a
qualified Wolffeian (pp. 374, 376), not a Grummitt.

**McKelvie: the 1504 act in ch03 §III — confirmed in every particular** (p. x; lapsed
with the king; licence by oath after 1509, p. 23); the §III enforcement GAP closable with
figures (pp. 46, 51, 74, 77).

**Hicks: no draft pin to verify; the chief gain is a number** (18 per cent, p. 148) **and
the chief loss an objection** (p. 212).

**Zmora: ch08 §III's reframing MATCH in substance (pp. 88, 119); the quoted clause "not
against strangers but with neighbours, relatives and their feudal lords" NOT FOUND in
this monograph as worded** — RE-SOURCE (Zmora 2011) OR MARK AS PARAPHRASE.

**Parker: ch06/critiques.md Revisions 8's "p. 353" NOT FOUND — the book has 288 pages.**
The figure is Lynn's report of Vauban at Rogers (ed.) p. 185. Three-fold misattribution.

**Aksan: Sharman n. 67 at p. 38 MATCH. The "p. 112" EIC comparison in ch11's apparatus
is Sharman's page reporting Aksan 2002: 256 — not this book, not in repo.** Nothing in
the ch11 draft rests on Aksan second-hand.

**Stern: no draft pin. One Sharman attribution corrected**: "a state within a state" is
Wilson's (n. 13), not Stern's (p. viii: "a form of government, a corporation, a
jurisdiction").

**Tierney: the ch02 §II GAP opened. HALF-CLOSABLE** — the theory and the decree's text and
names at p. 6; the events of 1415–17 NOT IN THIS BOOK. The GAP's "or Ullmann" points at
the wrong Ullmann (p. 2 n. 1).

**Watts: six pins, six NOT IN EXCERPT.** Nothing verified, nothing contradicted; the
chapter-to-period mapping (ch. 5 = 1435–45, ch. 6 = 1445–50, p. 12) confirmed; the
McFarlane lineage (p. 10 n. 39) found for the coinage ledger.

## 5. Entries added, by chapter (STEP 2)

In the instructed order, each a separate commit, each `sources.md` carrying "## Intake B
of 30 December 2026 — new entries" and a "Flags this intake touches" list, each memo a
Revisions entry in (a)–(e) form under PENDING HUMAN REVIEW, each `critiques.md` what the
instruction asks:

- **ch03** — Hicks (pp. 148, 147, 20, 206, 136, 120, 212, 211), McKelvie (pp. x, 39, 46,
  51, 74, 77, 23, 26–27, 48, 9), Zmora (pp. 6–7, 8, ix, 142, 23, 30, 122), Stern (pp. 213,
  209, 151, 6, viii). **Objection 9 (Hicks) entered; reaches rulings; stopped.**
- **ch06** — Parker (pp. 164, 8, 24, 159, 4, 158, 12, 165, 16, 43, 156), Vale (pp. 141,
  76, 138, 140, 142, 147, 171, 174, 180), Allmand (pp. 36, 58, 66, 94, 96). **Objection 10
  (Parker) entered and answered from his own text; Revisions 11 marks the "p. 353"
  parenthesis RE-SOURCE OR CUT.**
- **ch10** — Parker (pp. 159, 12, 43, 156), Zmora (pp. 66, 129, 142), Vale (pp. 142,
  147), Allmand (pp. 58, 96, 104 index), Aksan (p. 57), Stern (p. 213). **Revisions 25:
  Anderson's Objection 14 reinforced from Franconia; no new ruling.** Revisions 50.
- **ch05** — Watts excerpt (PARTIAL; pp. 7, 9, 10 n. 39, 12), Ross (pp. 424, 371, 421,
  422, 423), Hicks (pp. 167, 211), McKelvie (p. 3). Revisions 22; critiques 7–8.
- **ch08** — Hicks (pp. 119, 120), McKelvie (pp. 9, 48), Ross (pp. 389, 398, 410–11),
  Zmora (pp. 88, 119, 8, 23, 122, ix). Revisions 17; critiques 12–14; **the §III GAP
  HALF-CLOSED with one clause RE-SOURCE OR MARK AS PARAPHRASE.**
- **ch11** — Ross (pp. 374, 376, 381, 385, 386, 422), Hicks (pp. 212, 211), McKelvie
  (pp. x, 23, 26–27, 74, 77), Aksan (pp. 12, 38, 39, 49, 55, 56, 57, 72, 7, 53, 180, 239),
  Bratton (pp. 109, 111, 143, 316, 327), Parker (pp. 8, 63). **Objection 6 (Hicks)
  entered; reaches rulings; stopped.** Critiques 12–15.
- **ch12** — Bratton (pp. 11, 114, 121, 115, 142, 143, 316, 327, 66, 109), Stern (pp. 22,
  213, 151, 209, viii), Aksan (p. 239). Revisions 34; critiques 23–25.
- **ch02** — Tierney (pp. 2, 3, 4–5, 6, 11, 13, 14, 240, 245, 247), Bratton (pp. 109,
  115, optional). Critiques 1–3 under the new heading; **the §II GAP HALF-CLOSABLE.**
- **ch07** — Ross (pp. 377, 439–42), Allmand (pp. 58, 40), Watts (the ch. 6 pin recorded
  as unverified). Critiques 5.
- **ch09** — Watts (pp. 7, 9, 10 n. 39), Ross (pp. 421, 423), Tierney (pp. 11, 5 n. 1),
  Aksan (p. 180). Critiques 1–3 under the new heading.
- **ch00-intro** — Parker (pp. 4, 24, 158, 159, 164) as pointer entries; Vale (no change).
  Critiques item 5: the §IV deferral may become an answer; Roderick's.
- **appendix-a, -b, -c** — Bratton entry upgraded to printed pins and Stern proposed as the
  early-modernist diagnosis; the Part II historiography refused for appendix-a; Zmora
  pins for the Empire row and Aksan for the Ottoman ending (appendix-b, no row text
  entered); Dalrymple 1761 (Parker p. 160) as the timetable caveat's epigraph
  (appendix-c, no indicator changed).

## 6. Flags marked, by chapter

- **ch03** — §I/§II McFarlane GAPs HALF-CLOSED (McKelvie p. 3 as T2 carrier; BIHR text
  still wanted); §III enforcement GAP CLOSABLE AT RENOVATION; §II Zmora GAP CLOSABLE as
  narrative; the Kaminsky sentence CORRECTION PROPOSED.
- **ch06** — critiques Revisions 8's "p. 353" parenthesis RE-SOURCE OR CUT; §VI "chivalry…
  dying" REGISTER CORRECTION PROPOSED; §VI Talbot conjecture UNCHANGED (§8(e)(4)); §VII
  reversal limb STRENGTHENED (Siena, Metz).
- **ch10** — §III tax-not-credit: a third category (*Finanzstaat*) to acknowledge; §VII
  Tilly answer STRENGTHENED; Objection 14 REINFORCED; the administrative-capacity
  clarification OWED (Parker p. 156 / Decision 14's gloss).
- **ch05** — §II Watts GAP UNCHANGED, row PARTIAL; §I McFarlane GAP UNCHANGED for the
  verbatim; §VI "not Edward IV" CONFIRMED AT THE PAGE; the vacuum question a third framing.
- **ch08** — §III Brunner/Zmora GAP HALF-CLOSED, one clause RE-SOURCE OR MARK AS
  PARAPHRASE; "legal institution" HEDGE PROPOSED; "private war" note proposed; Paston
  pins UNCHANGED (Davis I–II).
- **ch11** — §II Wolffe/Ross sentence CORRECTION PROPOSED; §II "[BOOK'S ARGUMENT (c)]"
  stock-and-flow flag stands with its English half now carried at T2; §IV close CONFIRMED
  and ADDITION PROPOSED; §VII Bratton re-pin CLOSABLE AT RENOVATION; the Sharman
  apparatus "p. 112" CORRECTED; Objection 6 ENTERED.
- **ch12** — §IV "[scan pp. 22, 150, 145…]" and "[scan pp. 164–65]" CLOSABLE AT
  RENOVATION; p. 143 PROPOSED; §V ledger sentence CONFIRMED (Stern p. 22); Revisions 12's
  acquisition note SUPERSEDED; 2026 edition OPEN.
- **ch02** — §II GAP HALF-CLOSABLE; "territorial powers' interests" CLAUSE PROPOSED;
  "constitutional experiment" GUARDED; Objection 1 STRENGTHENED.
- **ch07** — §I "(Watts, ch. 6)" UNCHANGED, mapping confirmed, text unverified; a
  use-rule for §§V–VI.
- **ch09** — §II Watts pins and the coinage credit UNVERIFIED; lineage note PROPOSED.
- **ch00-intro** — §IV deferral REGISTER CHANGE PROPOSED; §I Talbot UNCHANGED.

## 7. What an assessment claimed that could not be found at the pin

Every pin in the assessments was re-opened at the page during STEP 2; **none of the
assessments' own pins failed.** Six items in the manuscript's existing apparatus could
not be found where the apparatus puts them, and all six are marked:

1. **Parker "p. 353"** (ch06/critiques.md Revisions 8) — no such page; the figure is Lynn's
   at Rogers (ed.) p. 185, arguing against Parker. **RE-SOURCE OR CUT (row (mmmmm)).**
2. **Zmora's "not against strangers but with neighbours, relatives and their feudal lords"**
   (ch08 §III) — not in *State and nobility* as worded. **RE-SOURCE OR MARK AS PARAPHRASE
   (row (qqqqq)).**
3. **"Aksan… p. 112"** (ch11 memo and sources, the September Sharman entry) — Sharman's
   page; the figure is Aksan 2002: 256, not in repo. **CORRECTED in sources.md; recorded
   in the memo (row (ppppp)).**
4. **Watts ch. 5, p. 123 and p. 127; "artificial king"; the ch. 6 characterisation** (ch05,
   ch07, ch09) — not in the excerpt. **UNVERIFIED, not wrong; whole book wanted.**
5. **The events of 1415–17** (ch02 §II, "deposed and outlasted the claimants") — not in
   Tierney 1955. **GAP stays for the events; omission over invention.**
6. **"A state within a state" as Stern's** (Sharman, carried in ch03/ch12 apparatus) —
   Wilson's. **CORRECTED (row (wwwww)).**

## 8. For Roderick — per work

### Parker, *The Military Revolution* (2nd edn 1996, with the Afterword) — T2
**Headline:** the objection the Introduction defers is answerable from his text. He dates
the window 1430–1530 with Bernaldez as witness (p. 164 — the pin for spine §2), disclaims
the state question (p. 4), makes fifteenth-century artillery his first facet (p. 24),
calls Rogers "elegant and convincing" (p. 158). **Also:** Tilly "too simplistic" (p. 159)
for ch10 §VII; Siena extinguished by fortification it could not afford (p. 12); Metz 1552
as the counter-case (p. 165); Vauban's 600 demolished strongholds (p. 43); Spain's
18-to-49-per-cent credit (p. 63); Dalrymple 1761 (p. 160). **Owed:** the
administrative-capacity clarification (p. 156 against ch10 §III) — Decision 14's gloss
reconciles. **Yours:** whether the Introduction answers or defers (row (uuuuu)). **The
"p. 353" misattribution is the intake's cautionary tale** (row (mmmmm)).

### Hicks, *Bastard Feudalism* (1995) — T2, RIVAL on one point
**Headline:** the disanalogy gets its number (Stafford of Grafton, 18 per cent, p. 148)
and the book gets its most serious objection — **no decline in noble military manpower
before 1607 (p. 212)**; the magnates officered the militia and billed the rates. **Reaches
CLAUDE.md §2 and its gloss, Decision 8, §8(g)(3). Entered at ch03 Objection 9 and ch11
Objection 6, steelmanned, answered on two limbs (decisive force, not manpower; the Lord
Lieutenant's commission as dependence), UNANSWERED on the third (the book has no account
of the English intermediaries 1540–1640). Stopped. Yours.** Also: maintenance defined
(p. 119); the vacuum dissolved (p. 167); no Tudor testimony to magnate decline (p. 211 —
row (xxxxx)).

### McKelvie, *The Statutes of Livery* (2020) — T2
**Headline:** ch03 §III's enforcement GAP closes with figures, in the chapter's favour
(pp. 46, 51, 74, 77); the 1504 act confirmed in every particular; the licence survived
the statute by oath (p. 23). **Bulmer (pp. 26–27)** — Henry VIII's staged outburst that
none of his servants "should hang on another mannes sleue" — is the best single scene
the intake produced for ch03 and ch11. McFarlane's proposition carried at T2 (p. 3)
until the BIHR text arrives.

### Zmora, *State and nobility in early modern Germany* (1997) — T2
**Headline:** the German pillar's pin (p. 142) and the Empire's hundred-year lag as a
dated narrative (1495, the Common Penny, 1567); Brunner's legality claim hedged (p. 8);
"private war" as Schwendi's 1570s coinage (p. 122). **For you:** the *Finanzstaat* passage
(p. 66) — the nobility entering the fisc as creditors and officers — is Anderson's
Objection 14 from a second polity by a non-Marxist; it reaches the rulings Anderson
reaches and no new one. **The ch08 quoted clause is not in this book** (row (qqqqq)).

### Ross, *Edward IV* (1974) — T2
**Headline:** ch05 §VI's "not Edward IV" is Ross's conclusion (p. 424); ch11's
stock-not-flow is his diagnosis of both kings (pp. 386, 422) — Decision 8 has a Yorkist
carrier. Payling's mechanism worked in Yorkist England (Debenham and Bodrugan, pp.
410–11). **Correction:** Ross is a qualified Wolffeian, not a Grummitt (row (ooooo)).
**Caution:** his Appendices IV–V grade the 1469–71 evidence "very doubtful" (ch07).

### Watts, *Henry VI* — EXCERPT (ch. 1 only) — T2, PARTIAL
**Headline:** verifies nothing. Six pins, six NOT IN EXCERPT. The mapping is right; the
load-bearing quotations in ch05, ch07 and ch09 remain unchecked at the page. **The whole
book is now the single most consequential retrieval for Part II** (Cambridge Core alumni
access, as the row says). The coinage ledger gains the McFarlane lineage (p. 10 n. 39 —
row (zzzzz)).

### Vale, *War and Chivalry* (1981) — T2
**Headline:** the French-side pin for Castillon — the entrenched artillery camp "normal
practice by the 1440s" (p. 141), "no field guns were used" — and the siege ledger
(pp. 138, 140–41) with Curry's "preparations not bombardment" given its legal reason.
Dates MATCH. **Register:** Vale's book exists to deny that chivalry was "dying" in 1453
(pp. 171, 174) — row (nnnnn). The Talbot conjecture stays exactly as §8(e)(4) rules.
Also: "rank no longer conferred automatic command" (p. 147) for ch10's Major reply.

### Allmand, *The Hundred Years War* (2001 revised edn) — T2/T3 boundary
**Headline:** eight dated items MATCH; the organised-system thesis in the textbook's
words (p. 58) with firepower paired to "legitimate and effective rule"; Lalaing killed by
a gun in Talbot's month (p. 66) for ch06 §VI. Never sole support for a contested claim.

### Bratton, *The Stack* (2015, print-paginated) — T2
**Headline:** nine pins, nine MATCH; every re-pin flag CLOSABLE AT RENOVATION; the
council misdescribed him and the drafts have him right (pp. 11, 114, 143, 316). **p. 143
— state pushback "not… extrinsic" to the stack — is the sentence ch12 §IV should add;
p. 327 the cleanest pin for "the space this book's wager fills".** Two restorations owed
("In one sense", p. 142; "may be determined to a significant degree by", p. 119). The
Address layer (p. 66) is the nearest Bratton concept to the legibility stack and is not
yet in the manuscript. ch11 §VII duplicates ch12 §IV. Row (sssss). 2026 edition still
wanted.

### Stern, *The Company-State* (2011) — T2
**Headline:** ch03's disanalogy gets its historical control and ch12's wager condition 3
its precedent — **for absorption, not escape, at a century's tempo** (charter forfeitable
1693, p. 151; tribute 1767 and statute 1773–1858, p. 209; the fall "after, not before,
the financial revolution", p. 213). ch12 §V's ledger sentence confirmed at p. 22. **Yours:**
whether the tempo caution enters ch12/Appendix C without softening a date (row (yyyyy)).
Sharman's "a state within a state" is Wilson's (row (wwwww)). Proposed for appendix-a as
the early-modernist diagnosis (pp. 8–9).

### Tierney, *Foundations of the Conciliar Theory* (1955 text) — T2
**Headline:** ch02 §II's GAP half-closes — the decree's text and both names at p. 6; the
events of 1415–17 not here. **Constance was a Worms** (p. 247) — Objection 1's answer
goes from argued to evidenced. p. 240 is §IV's three-body problem in medieval form.
**Guard:** his thesis refutes the Figgis derivation (pp. 11–13, 245); the renovation must
not drift into it. The file is not the 1998 edition the filename claims. Row (rrrrr).

### Aksan, *Ottoman Wars 1700–1870* (2007 = Sharman's 2007a) — T2
**Headline:** ch11 §IV's direction — "ran the sequence in reverse and ended in
devolution" — confirmed at the page by the historian least disposed to confirm it
(pp. 12, 39, 49, 55–57, 72); nothing in the draft rests on her second-hand. **Addition:**
the Ottoman re-consolidation — centre-paid militia tenfold 1683–1769, the Nizamiye by
1848 (pp. 57, 7) — the mechanism ran late, not never (row (vvvvv)). The apparatus's
"p. 112" is Sharman's page for Aksan 2002 (row (ppppp)). p. 180 for the §8(g) wager.

## 9. What is now most urgent

1. **Watts, whole** — three chapters' load-bearing pins and a coinage credit unverified;
   the route is free (Cambridge Core alumni).
2. **Run A's top four unchanged** — Henneman vol. ii; Oman vol. II; Davis Parts I–II;
   Vaughan *Philip the Good* / la Marche.
3. **Griffiths** (ch05 §II's GAP still names it) and **Hoyle / Grummitt at the page**
   (ch11 §II's dispute sentence).
4. **Zmora 2011** — one ch08 quotation hangs on it.
5. **The Hicks objection** — not a retrieval but a decision: it is the one item in both
   runs' second intake that reaches CLAUDE.md §2, and the third limb is unanswered.

## 10. What was not done, and why

**No renovation was begun**, per the instruction's closing paragraph. No draft sentence
was changed anywhere: every correction above is a proposal recorded in a memo under
PENDING HUMAN REVIEW, a `critiques.md` objection or item, or a rulings-sheet row awaiting
your ruling. **Nothing was pushed.** `research/master-status.md` was not regenerated, the
instruction's STEP 3 asking only for the assembly run and its flag count, which match.
Appendix B's Empire and Ottoman rows were pinned in its memo but **no row text was
entered**, per the December intake's rule that rows are entered once confirmed at their
sidecar. The memos were not expanded toward their word targets; that is the
post-retrieval upgrade pass, not intake. **Six matters are explicitly yours and are
flagged as such:** the Introduction's deferral (row (uuuuu)); the Ottoman ending (row
(vvvvv)); Stern's tempo caution against the failure conditions (row (yyyyy)); the
chivalry clause (row (nnnnn)); the administrative-capacity clarification (row (ttttt));
and **the Hicks contradiction, written up at full strength at ch03/critiques.md Objection
9 and ch11/critiques.md Objection 6 and stopped at the page.**

## Across both runs of 30 December — every item that reached a spine ruling or CLAUDE.md §1–2

*Listed so the day's work can be ruled on in one sitting. Contradictions were stopped at
the page in every case; register rows record decisions, not resolutions.*

**Run A (the morning's fourteen; research/intake-report-2026-12-30.md):**

1. **Stasavage p. 158** (cheap credit let small sovereigns survive rising military costs)
   → **spine §8(i) Decision 10** (the ratchet). ch10/critiques.md; row recorded there.
2. **Henneman vol. i** (the fourteenth-century fiscal precedents) → **spine §8(a)** (the
   hinge/ratchet) and **Decision 12**. ch10/critiques.md Objection 13. Stopped.
3. **Anderson pp. 37–38, 159** (the nobility "never dislodged from its command of political
   power") → **CLAUDE.md §2 and its gloss, Decisions 14 and 15, §8(g)(3)**.
   ch10/critiques.md Objection 14. Stopped.
4. **Row (vvvv)** — Mallett and **CLAUDE.md §6**'s condottieri disanalogy, proposed for
   narrowing.
5. **Row (iiiii)** — Crouch's parabola as a figure beside the pendulum, **§8(g)(6)** and
   the one-metaphor rule.
6. **Row (jjjjj)** — print's second job in Stasavage beside **§8(h)(p)**.
7. **Row (kkkkk)** — the élus story against **CLAUDE.md §2's "armed intermediaries"** and
   **Decision 14**.

**Run B (the afternoon's twelve; this report):**

8. **Hicks p. 212** (no decline in noble military manpower before 1607; the militia
   captured) → **CLAUDE.md §2 and its 29 September gloss, spine §8(i) Decision 8, spine
   §8(g)(3)**. ch03/critiques.md Objection 9; ch11/critiques.md Objection 6. **The third
   limb of the answer is unanswered. Stopped.**
9. **Zmora p. 66** (the *Finanzstaat*'s "plutocratic elite of office-holding families") —
   **reinforces item 3 from a second polity**; reaches the same rulings and no new one.
   ch10/critiques.md Revisions 25.
10. **Row (ttttt)** — the administrative-capacity clarification **applies Decision 14's
    gloss**; reaches no new ruling.
11. **Row (yyyyy)** — Stern's tempo caution **borders CLAUDE.md §2's falsifiability rule**
    (the caution may not soften a failure condition); reaches no ruling.
12. **Parker, Vale, Allmand, Ross, McKelvie, Bratton, Stern, Tierney, Aksan, Watts:
    none.** Each recorded as a nil finding on rulings in its chapter memo.

---

*Report filed 2026-12-30, afternoon run. Every pin in it was opened at the page. The
assessment files were the map and never the authority.*
