# Chastellain, *Œuvres*, ed. Kervyn de Lettenhove, tomes 4 and 5 — assessment

**Edition.** Georges Chastellain, *Œuvres*, ed. Joseph Kervyn de Lettenhove
(Brussels, 1863–66), **tome 4 = Chronique 1461–64** and **tome 5 = Chronique
1464–70**. Files: `corpus/retrieved/Chastellain - Oeuvres t4, Chronique
1461-1464 (Kervyn de Lettenhove ed., 1864).pdf` (517 pp.) and `… t5, Chronique
1464-1470 …pdf` (553 pp.). Both are **Google Books scans and were image-only**:
`pdffonts` showed four font rows each, all scan furniture, and `pdftotext`
returned nothing. OCR'd this date, page at a time, with
`pdftoppm -r 200 -gray -png` into `tesseract -l fra --psm 1`.

**Tier: T1** — a contemporary chronicle in a scholarly edition.

**These two tomes close the ledger row of 16 September** that wanted "Kervyn
tome IV or V (1461–1470)". They do **not** touch the tome III row, and do not
pretend to.

## OCR quality and the pagination rule — read before taking any pin

**Body text: good.** Fifteenth-century French comes through legibly, with the
usual period orthography intact (*sy*, *jà-soit-ce*, *doncques*, *povre*).
Recurrent artefacts: **"ÿ" and "y" confusion**, long-s survivals, "œ"
occasionally split, and in the running heads **a systematic misreading of "1" as
"4" in the hundreds place** — printed p. 101 appears as "401", p. 103 as "403",
p. 106 as "406".

**Offsets, each established on a consecutive run rather than from a sample:**
- **tome 4: printed = PDF − 8.** Confirmed on an unbroken twelve-page run (PDF
  104→96, 105→97, 106→98, 107→99, 109→101, 111→103, 112→104, 113→105, 114→106,
  115→107).
- **tome 5: printed = PDF − 11.** Confirmed on an unbroken run (PDF 300→289,
  302→291, 304→293, 305→294, 307→296, 309→298) and at PDF 17→printed 6.

**Because the head numerals are unreliable, the rule recorded for both volumes
is: compute the printed page from the offset, then confirm it against the
neighbouring pages' sequence before citing. A pin from a single page's head is
not sufficient.** Every printed page below is given as "printed ~N" where the
head itself was mangled and the figure rests on the offset.

**One scan defect found and recorded: tome 5 contains a DUPLICATED LEAF.** PDF
451 and PDF 453 carry substantially the same text (the passage beginning "tout
fait à doubter et à craindre, espécialement chacun de ce qu'il aime"). **A pin
in that range must be checked against both images, and the printed sequence in
the 438–444 region is not to be trusted from the sidecar alone.**

---

## 1. The verification asked for — and it is a nil finding

The instruction directs: "verify every existing Chastellain and Burgundian-court
citation in the drafts that falls in 1461–70".

**There are none.** Every Chastellain citation in the manuscript is to **tome
III** (ch05 at t. III p. 178; ch07 and ch11 at t. III p. 481 and 479 n.; ch08 at
t. III pp. 315–16; ch10 at t. III pp. 316, 335; ch12 at iii. 315–16, 444, 446;
the Introduction at iii. 444, 446) or to **tome VII** (ch10's spider ballade,
*Le Lyon rampant*, t. VII p. 207). The Coda refers to tome II. **Not one draft
citation falls in 1461–70, so nothing in these two tomes required checking and
nothing was found wrong.** Recorded as a nil finding rather than left silent.

---

## 2. The astrologers and the comet — the instruction's expectation is WRONG, and this is the find

The instruction says: "Note whether either tome carries the astrologers' term or
the comet (the Introduction and ch12 pin these to t. iii, pp. 117, 387, 444,
446) — **they should not, but say so**."

**They do. Both of them, in different places, and neither is the 1456 material.**

### (a) Tome 5 carries a SECOND COMET, of 1468, with the same retrospective move

Printed ~pp. 438–442 (PDF 449–453), the chapter the volume's own contents list
announces as **CHAPITRE LX: "En ce temps-cy se monstra une comète au ciel,
laquelle se monstra après la my-nuit par une espace de temps"**. The setting
dates it: it appeared "en tandis donc que le roy et le duc gisoient ainsi à
front l'un de l'autre, l'un en son parc clos, et l'autre [vers] Noyon" — while
the king and the duke lay thus facing one another — which is the confrontation
of 1468.

Chastellain reports it as an observer, not a compiler: "**s'apparut alors au ciel
une comète, laquelle, par ce que j'en ai pu apprendre de ceux qui la virent
devant moy, se monstra premièrement sur terre, tantost après la my-nuit**, car
plusieurs, comme il me fut recordé, l'avoient vu par nuit, comme à deux heures,
et aucuns autres après à trois, et entre trois et quatre" [TRANS. CLAUDE: "there
appeared then in the sky a comet which, from what I have been able to learn from
those who saw it before me, showed itself first over the earth soon after
midnight; for several, as was recounted to me, had seen it by night, at about
two o'clock, and some others later at three, and between three and four"]. And
he describes it: "**Ceste comète-icy estoit pasle et non pas de gros corps; mais
avoit une queue de foible clarté… La queue en estoit houssue, en forme d'une
queue de paon**" [TRANS. CLAUDE: "This comet was pale and not of large body, but
had a tail of feeble brightness… Its tail was bushy, in the form of a peacock's
tail"], with his own inference about its altitude from the speed of its passage
"d'Orient en Occident" in three weeks (printed ~p. 439).

**And then the move the book is interested in.** Printed ~p. 440: "**Mais
louenge à Dieu! si ceste comète porta aucune signification sur luy, sy
n'estoit-ce pas en son contraire, mais en haute opération future en brief, et
dont l'influence tournoit sur Liége. Car en ce mesme temps, et avec l'essorse de
ceste comète, Liégeois machinèrent et procurèrent, à quelque instance que ce
fust, leur dernière [ruine].**" [TRANS. CLAUDE: "But praise be to God! if this
comet bore any signification upon him, it was not against him, but toward a high
future operation shortly to come, whose influence turned upon Liège. For at that
same time, and with the impulse of this comet, the Liégeois machinated and
procured, at whosever instance it was, their final [ruin]."]

**Why this matters, and it matters more than the instruction anticipated.** The
Introduction, ch12 §VI and Appendix C's CC-15 use Chastellain's hedged comet of
1456 (t. III, pp. 117, 387) as the specimen of a forecast that survives by
changing its meaning, under what appendix-c/memo.md calls "the re-dating rule".
**Here is the same chronicler performing the same operation twelve years later on
a different comet: the sign is read, retrospectively, onto the destruction of
Liège in October 1468 — an event it had not been used to predict — and read as
favourable to the duke it had seemed to threaten.** That is the re-dating rule's
second instance, in the same hand, and it converts a specimen into a pattern.
**Proposal: the Introduction and ch12 keep the 1456 comet as the specimen
(Decision 27 placed it), and Appendix C's CC-15 gains the 1468 comet as the
corroborating instance, with the pin and the caution about the duplicated leaf.
Nothing is proposed for the Introduction's text, whose Chastellain material
Roderick has reserved.**

### (b) Tome 4 carries a private astrological consultation, commissioned to hedge

Printed ~p. 445 (PDF 453): "Sy avint que **le seigneur de Viteaux, grand à
enfoncer les choses avenir et les faire investiguer par astrologie**, dont il
avoit emprès luy à celle heure un homme très-expert, et venu en devise avecques
luy de ceste matière, **luy interrogea par estroit secret quelle chose il
trouvoit de cestuy voyage que le duc avoit empris, ne quelle fin il y espéroit;
car désiroit fort à en savoir le vray, afin de soy pourvoir et préaviser sur ce,
selon l'exigence du cas.**" [TRANS. CLAUDE: "So it happened that the lord of
Viteaux, great at probing things to come and having them investigated by
astrology — having about him at that hour a most expert man, and having fallen
into conversation with him on this matter — questioned him in strict secrecy as
to what he found concerning this journey the duke had undertaken, and what end
he hoped for in it; for he greatly desired to know the truth of it, **so as to
provide for himself and take precautions accordingly, as the case
required**."]

**This is better material for the book's forecasting theme than any public
prognostic, and it is not in the drafts.** It is a courtier commissioning a
private, secret forecast about his own principal's venture, explicitly in order
to position himself. **Placement: Appendix C's design note on forecasting, or
ch12; one sentence, with the pin. It is an instance of forecasting as decision
support purchased by an interested party, which is the contemporary analogue the
appendix is reaching for.**

---

## 3. The ch10 §V questions — one decisive negative, one strong positive

### (a) THE WAR OF THE PUBLIC WEAL IS NOT IN THE CHRONICLE. Kervyn says so himself.

Printed ~p. 212 (PDF 223), Kervyn's editorial note closing the chapter: "**Nous
devons constater à la fin de ce chapitre une lacune considérable. Elle s'étend
du mois de novembre 1464 au mois de septembre 1466 et comprend toute la guerre
du Bien public et les deux expéditions aux bords de la Meuse, dont le fatal
dénouement fut le sac de Dinant.**" [TRANS. CLAUDE: "We must record at the end of
this chapter a considerable lacuna. It extends from November 1464 to September
1466 and comprises the whole War of the Public Weal and the two expeditions to
the banks of the Meuse, whose fatal outcome was the sack of Dinant."]

**ch10 §V wants "the Public Weal, 1465" and this chronicle has a two-year hole
exactly over it.** The three occurrences of "bien public" in tome 5 are not the
war: one is the formula of lèse-majesté in a royal indictment of the constable
(printed ~p. 112, "contre le bien publicque d'icelui royalme"), one is a
rhetorical question in a remonstrance (printed ~p. 142), and one is Kervyn's own
note. **Recorded so that no later session looks for it here: for the War of the
Public Weal the project still needs Commynes (Calmette tome I) or another
witness, and the row stays open on that episode.** One incidental 1465 datum
does survive, retrospectively: the count of Nevers "eust été pris en son chasteau
de Péronne et mené prisonnier en Béthune longue espace" while the count of
Charolais was at Conflans (printed ~p. 281).

### (b) THE SOMME TOWNS — and Chastellain gives not the recovery but its FINANCING

This is the positive find, and it is squarely on ch10's subject.

**Tome 4, printed ~p. 335 (PDF 343), CHAPITRE XIX: "De l'imposition que le roy
mit à Paris pour le rachat des terres sur Somme."** [TRANS. CLAUDE: "Of the
imposition the king laid on Paris for the redemption of the lands on the
Somme."] The text: "Cecy se faisoit tout comme au commencement de septembre, et
que le roy alors estoit à Paris. Et là entour, **pratiqua à tous lez argent, et
bien estrangement, pour le rachat des terres sur Somme. Dont plusieurs se
dolurent de la manière, car passoit règle**…" [TRANS. CLAUDE: "This was done
about the beginning of September, when the king was then at Paris. And
thereabouts he worked money out of every quarter, and very strangely, for the
redemption of the lands on the Somme. Whereat many complained of the manner, for
it passed all rule."]

**A king raising an extraordinary imposition to buy territory back, in 1463,
inside the artillery years, narrated by a hostile Burgundian witness who says
the method "passed all rule". ch10 §V has the recovery of the Somme towns as an
event; this makes it a fiscal act.**

**With it, two further passages the chapters do not use.**
- **The subjects' verdict**, printed ~p. 395 (PDF 403): the lord of Saveuse and
  "beaucoup d'autres eussent bien voulu que **le rachat fust demouré à faire cent
  ans encore plus avant, car n'y sentoient riens que dommage, traveil de leurs
  subjects, gast du povre peuple et servitude de leurs personnes**" [TRANS.
  CLAUDE: "many others would well have wished that the redemption had been left
  undone a hundred years longer, for they felt in it nothing but harm, the toil
  of their subjects, the wasting of the poor people, and the servitude of their
  own persons"]. **Placement: ch10 §V or ch07 — the fiscal consequence of a
  territorial transaction, stated by those who would pay for it.**
- **The purchase of a Burgundian servant**, printed ~p. 344 (PDF 352): "Le
  seigneur de Croy, dès le couronnement du roy, estoit fait grand-maistre d'hostel
  de France, et depuis en ce nouvel temps-ci, **depuis qu'on parla du rachat des
  terres de Somme, le roy luy donna le comté de Guines perpétuellement, à luy et
  ses hoirs, et en fit publier le don à Paris et ailleurs à son de trompe**"
  [TRANS. CLAUDE: "The lord of Croy, from the king's coronation, was made grand
  master of the household of France; and since this new time, since the redemption
  of the Somme lands was spoken of, the king gave him the county of Guines in
  perpetuity, to him and his heirs, and had the gift published at Paris and
  elsewhere by trumpet"] — with Croy also "grand séneschal de Normandie et
  capitaine de Rouen… gouverneur de Champagne et de toutes les terres sur
  So[mme]". **This is a French king buying the duke of Burgundy's leading
  servant, in public, by trumpet, while negotiating to buy the duke's towns. For
  ch10 §V's reading of Louis XI's reign as the settlement's stress test, it is
  the mechanism working by purchase rather than by force, and it is one
  sentence.**
- And the king's intention stated as a chapter title, printed ~p. 400 (PDF 408),
  **CHAPITRE XLIV: "Comment le roy, après qu'il avoit rachaté les terres
  dessus-dites, tendoit encore à plus haute fin."**

### (c) Péronne 1468 — in tome 5, with the muster figure

Printed ~p. 429 (PDF 440), **CHAPITRE LIX**: "Or estoit le duc Charles parti du
Quesnoy fièrement en armes, et luy-mesme armé de toutes pièces, tirant vers
Péronne, là où il vint et se tint dix ou douze jours, **tant que ses monstres
fussent faites, et que tous ses gens se trouvassent ensemble, qui furent en
nombre environ vingt mille** pris" [TRANS. CLAUDE: "Now duke Charles had set out
from Le Quesnoy proudly in arms, himself armed at all points, making for
Péronne, where he came and stayed ten or twelve days, until his musters were
made and all his people were assembled together, who were about twenty thousand
in number"]. **A muster held for ten or twelve days before the interview, with a
figure — which, per the chapter's own discipline on Burgundian establishments
(and Vaughan's under-strength companies of 1472), is a chronicler's round number
and must be cited as such.**

---

## 4. ch11 — the Burgundian court and the accession of 1467

**Charles the Bold's accession falls inside tome 5's span but inside no passage
this reading found that ch11 needs**, and the lacuna of November 1464 to
September 1466 removes the two years before it. What tome 5 does carry on the
Burgundian side is the Liège material in quantity — 128 occurrences of "Liége",
against 43 in tome 4 — culminating in the destruction of 1468 that the comet
passage glosses. **Placement proposal: ch10 §VI already has Liège 1468 from
Vaughan (the guns confiscated, the walls demolished, the jurisdiction absorbed);
Chastellain is the contemporary Burgundian voice for the same event and would
make it a T1 anchor rather than a T2 report. That is an upgrade available at the
renovation, not a gap closed now.**

**The ch11 [GAP — Part B: Chastellain t. III, the Alençon judgment] is
untouched by these volumes** and stays as it is.

---

## 5. What it CONTRADICTS

**Nothing.** Nil finding, recorded as such. These are chronicle volumes
containing no argument the book engages; the one methodological point — that
Chastellain's prognostic reading is retrospective — the book already makes, and
tome 5 supplies a second instance of it rather than a counter-instance.

---

## 6. Placement summary

- **Rows CLOSED**: "Chastellain, *Œuvres*, Kervyn tome IV or V (1461–1470)"
  (ledger, 16 September) — both tomes now IN REPO, OCR'd, offsets established.
- **ch10 §V — T1, by name.** The Somme redemption's imposition (t4 ~335); the
  subjects' verdict (t4 ~395); Croy bought with Guines (t4 ~344); the king's
  higher end (t4 ~400); Péronne's muster (t5 ~429).
- **ch10 §VI — T1, an available upgrade.** Liège 1468 in the Burgundian voice.
- **appendix-c (CC-15) and ch12 — T1.** The 1468 comet as the re-dating rule's
  second instance (t5 ~438–442, with the duplicated-leaf caution); Viteaux's
  secret consultation (t4 ~445).
- **ch07 — T1, footnote.** The redemption's cost to "le povre peuple" (t4 ~395).
- **Rows that STAY OPEN**: the War of the Public Weal needs another witness —
  this chronicle has a two-year hole over it on its own editor's statement; tome
  III's remaining business; ch11's Alençon gap.

---

## 7. Verdict

**Direction: no. Register: no. Weight: moderate, and the value is concentrated
in two places the instruction did not expect.** The verification this run was
sent to do turned out to be unnecessary — no draft citation falls in 1461–70 —
and the episode ch10 §V most wanted, the War of the Public Weal, is absent from
the chronicle altogether, Kervyn himself recording "une lacune considérable"
from November 1464 to September 1466 that "comprend toute la guerre du Bien
public" (t5 ~p. 212). The single most important thing the author should know is
that **the instruction's expectation about the comet is wrong in a useful
direction: tome 5 carries a second comet, of 1468, which Chastellain observed
himself and then read retrospectively onto the destruction of Liège — "si ceste
comète porta aucune signification sur luy, sy n'estoit-ce pas en son contraire…
et dont l'influence tournoit sur Liége" (t5 ~p. 440)** — so the re-dating rule
that Appendix C built on the 1456 comet is not a specimen but a habit of the
same author, which is a stronger thing to claim. The second is for chapter 10:
**Chastellain turns the recovery of the Somme towns into a fiscal event**, with
a chapter heading on the imposition laid on Paris to pay for it, a king who
"worked money out of every quarter, and very strangely… for it passed all rule",
Burgundian lords wishing the redemption deferred a hundred years because they
felt in it "the wasting of the poor people and the servitude of their own
persons", and the lord of Croy bought with the county of Guines in perpetuity,
published at Paris by trumpet.

---

*Assessment written 2026-12-30 from OCR sidecars made this date. Offsets
established on consecutive runs (t4 = PDF − 8; t5 = PDF − 11) but the running-head
numerals are unreliable and every pin must be confirmed against its neighbours.
Tome 5 contains a duplicated leaf at PDF 451/453. All translations marked
[TRANS. CLAUDE]; the French is given verbatim so that each can be checked.
STATUS: PENDING HUMAN REVIEW.*
