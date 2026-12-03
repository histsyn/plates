# StJosephsCollege1875 — plate manifest and the §6B read-back log

All leaves fetched 3 Dec 2026 from the hkintexts image series (`fetch_leaves.py`,
each with its `.ocrboxes.json`). Every production plate below was eye-read
**at its final bytes** (4 Dec 2026, the session that ships it) before any
publish step (§6B hard gate). The painter is `StJosephsCollege1875/paint_plates.py`;
each plate's box data is `<stem>.boxes.json` (the painter's own phrase + unit +
count). Box granularity = the quoted words: single printed lines on horizontal
type (each box re-seated on the line's own ink band by ink-gap probes), and on
the two vertical Chinese columns the box frames exactly the quoted run of
characters (14 and 5), never a whole column.

Three rounds of correction before the gate passed, each re-entering the gate
on the re-made bytes (md5 recorded in the painter's session log):

1. **Five box edges were re-seated.** The first paint put an edge inside a
   neighbouring line on five plates (gaz1881 bottom clipped the inscription's
   last line; gaz1877 box 2's bottom covered the next line's first 9 px;
   gaz1880 box 1's bottom covered the next line's ascenders; cm1877's top and
   bottom both cut through neighbouring lines; tsw's top cut 3 px off 聖).
   Each was re-seated on the inter-line (or inter-character) gap measured
   from the scan's own ink, and the painter now carries an `override` hook
   for hand-seated edges. bb1918 and dir1882 needed no change (their first
   edges already sat in the gaps) and shipped byte-identical.
2. **Two first-round sources were corpus misfiles** (rejected before
   plating): the Blue Book 1876 education-table scan (`img_2185356`, the file
   behind it holds a Gazette 1881 leaf) and the Directory 1881 page
   (`img_1013616`, near-blank under the entry). The plates were re-sourced to
   `img_1456934` (the Gazette rename leaf) and `img_902217` (the Directory
   1882 entry); both replacements were ink-tested before painting (0.1–0.2 %
   ink under the old boxes vs 10–27 % under the new ones).
3. **The Gazette 1877 leaf's printed folio is 132**, not the image-series
   title's "Page 135" (internal offset) — confirmed by a 3× zoom read of the
   delivered header and by the page's own OCR header box.

| # | file | what it shows | viewer link | boxes (painter's data) | gate |
|---|---|---|---|---|---|
| 1 | `gaz1881_foundation_hl.jpg` | *Hongkong Government Gazette*, 5 November 1881, No. 46, printed folio 968 — the Governor's foundation-stone speech: the mallet/trowel/stone inscription “St. Joseph's College, Hongkong. Foundation stone laid by Sir J. POPE HENNESSY, K.C.M.G., Governor, 3rd November, 1881.” | https://hkintexts.histsyn.com/image-page/1505633 | 1 box，框2行 | **PASS** |
| 2 | `gaz1877_rename_hl.jpg` | *Gazette*, 10 March 1877, printed folio 132 — the Education Annual Report 1876: “St. Saviour's Day School was withdrawn” and “the conductors of St. Saviour's Day School, now St. Joseph's English School, … their decision of declining to receive aid” | https://hkintexts.histsyn.com/image-page/1456934 | 2 boxes，框3行、框2行 | **PASS** |
| 3 | `gaz1880_pairing_hl.jpg` | *Gazette*, 5 May 1880, printed p. 358 — the Inspector's report for 1879: the English column “one of the three new schools (St. Joseph's College) bringing as many as 255 boys under Government inspection” and the Chinese column 「聖約瑟書院有學童二百五十五名」 (one leaf, both languages, the same number) | https://hkintexts.histsyn.com/image-page/1491403 | 2 boxes，框5行、框14字 | **PASS** |
| 4 | `dir1882_entry_hl.jpg` | *Directory & Chronicle* 1882, p. 221 — the schools-section entry: “ST. JOSEPH'S ENGLISH COLLEGE. 聖若瑟英文書院 Sing Yeuk-sut Ying-mun Shu-yum. Glenealy, Caine Road. Director—Rev. Brother Cyprian / Teachers—Bros. Bernard, Anthony, Edmund, Adolphus, John, Julian, Benedict / 210 Foreign, and 40 Chinese pupils” | https://hkintexts.histsyn.com/image-page/902217 | 1 box，框8行 | **PASS** |
| 5 | `bb1918_chapel_hl.jpg` | *Blue Book* 1918, the “RETURN OF CHURCHES, CHAPELS, GRANTS, &c.” table: “St. Joseph's College, Kennedy Road … Under the Charge of the Brothers of the Christian Schools” | https://hkintexts.histsyn.com/image-page/2200544 | 1 box，框2行 | **PASS** |
| 6 | `cm1877_pupils_hl.jpg` | *China Mail*, 16 May 1877 — the Raimondi review: “At the end of last year, the number of pupils frequenting the school was 165, and Bishop Raimondi adds that at the time of writing (April 1877), there were not far short of 200 pupils with five masters.” | https://hkintexts.histsyn.com/image-page/1188475 | 1 box，框6行 | **PASS** |
| 7 | `tsw1882_prizes_hl.jpg` | *tsun-wan* (循環日報), 11 March 1882 — the prize notice column: 「頒給各物與聖若瑟書院各學童」, boxed on the run 聖若瑟書院 (the period witness of the modern Chinese form) | https://hkintexts.histsyn.com/image-page/3811028 | 1 box，框5字 | **PASS** |

Eye-read log (§6B), each at its final delivered bytes, 4 Dec 2026:

- Plate 1 — the header strip reads &ldquo;968 THE HONGKONG GOVERNMENT
  GAZETTE, 5TH NOVEMBER, 1881.&rdquo;; the box encloses exactly the two
  printed lines of the inscription (… &ldquo;Governor, 3rd November,
  1881.&rdquo;), the &ldquo;Mr. DANBY, the architect, then presented&rdquo;
  line above staying outside. Top and bottom edges clean. PASS.
- Plate 2 — box 1 encloses exactly the three lines from &ldquo;at Sai
  Ying-pún …&rdquo; to &ldquo;… for the current year.&rdquo;, with the
  preceding paragraph's line above and &ldquo;9. Experience has shown&rdquo;
  below outside; box 2 encloses exactly the two lines of the &ldquo;now St.
  Joseph's English School&rdquo; sentence (the second line running on to
  &ldquo;… On another point which&rdquo;), with &ldquo;presents an obstacle
  there may be some difficulty&rdquo; below staying outside. Header reads the issue of 10 March 1877,
  printed folio 132 (3× zoom). PASS.
- Plate 3 — box 1 encloses exactly the five printed lines from &ldquo;the
  preceding year. The number of schools un-&rdquo; through &ldquo;… There
  has, there-&rdquo;; the line above (&ldquo;amounting to 9.77 per cent.&rdquo;)
  and &ldquo;fore, been a slight advance&rdquo; below stay outside (the
  reader names the outside &ldquo;f&rdquo; as outside). Box 2 is counted in
  characters: the amber interior covers exactly the 14 characters
  聖約瑟書院有學童二百五十五名 (ink probe: the character above ends 1 px above
  the amber, the character below starts 2 px below it; zero ink straddling
  either edge); the strip reader transcribes the same 14 characters as the
  marked run. Header reads p. 358. PASS.
- Plate 4 — the one box encloses exactly the eight printed lines of the
  entry, from &ldquo;ST. JOSEPH'S ENGLISH COLLEGE&rdquo; through
  &ldquo;210 Foreign, and 40 Chinese pupils&rdquo;; the previous entry's
  last line (&ldquo;… Marianne Winter&rdquo;) and the rule above stay
  outside (ink probe: no straddling band). PASS.
- Plate 5 — the box encloses the two printed lines of the chapel-table row
  (&ldquo;St. Joseph's College, Ken-/nedy Road. … Under the Charge of the
  Brothers / of the Christian Schools.&rdquo;); the row above (ink ends
  813) and the rule/row below (ink from 891) stay outside (ink probe:
  row ink 841–878 inside the box 839–881). Header reads the table's page
  250. PASS.
- Plate 6 — the one box encloses exactly the six printed lines of the
  quotation, from &ldquo;Portuguese. At the end of last year,&rdquo; to
  &ldquo;pupils with five masters.&rdquo;; &ldquo;pean, the greater number
  of them being&rdquo; above and &ldquo;The Reformatory at Sy-ing-poon,
  un-&rdquo; below stay outside (both edges sit in blank inter-line bands).
  PASS.
- Plate 7 — the box encloses exactly the five characters 聖若瑟書院 of the
  column, read top to bottom; the character above (the previous word's
  last character) ends above the amber edge and 各 below starts beneath it
  (ink probe: 4283/4284 and 4523/4527 gaps), the reader reporting the top
  edge clean with 聖 whole and the bottom tight-but-clean. PASS.

Portrait rule: no portrait of any Brother or pupil is claimed by this
thread's notes; the single-image slot in the Facebook post takes plate 3
(the 1880 bilingual pairing — the onomastic centrepiece: the English
&ldquo;255 boys&rdquo; line on the same leaf as 「聖約瑟書院有學童二百五十五名」).

Credits: all seven plates are crops of public-domain scans served by the
hkintexts image series (Hong Kong Government Gazette; *Directory &
Chronicle*; *Blue Book*; *China Mail*; *tsun-wan*), read back through the
public viewer at https://hkintexts.histsyn.com/.
