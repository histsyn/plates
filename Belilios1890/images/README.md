# Belilios1890 — plate manifest and the §6B read-back log

All leaves fetched 1 Dec 2026 from the hkintexts image series (`fetch_leaf.py`,
each with its `.ocrboxes.json`). Every production plate below was eye-read
**at its final bytes** (2 Dec 2026, the session that ships it) before any
publish step (§6B hard gate). The painter is `Belilios1890/paint_plates.py`;
each plate's box data is `<stem>.boxes.json` (the painter's own phrase + unit +
count). Box granularity = the quoted words: single printed lines on horizontal
type (the drawn box is re-seated on the line's own ink band, so an OCR
rectangle sitting a line low still paints the right line), and on the vertical
Chinese columns the box frames exactly the quoted run of characters (6), never
a whole column.

Two corrections after the first gate run, each re-entering the gate on the
re-made bytes (md5 before/after recorded):

1. **cm1893_cost box 1 was one line short.** The first paint covered six of
   the passage's seven printed lines and stopped above "port." — the closing
   word of the quote ("… either by private or public support.") sat outside
   the frame. The painter's entry list now carries OCR box 560 (the "port."
   line); the box closes on the quoted line. md5
   `839c70fcafb3680579f04641bd9f040a` → `5991928ea67908b4285412754781c66b`.
2. **co129_naming's frame cut the load-bearing line.** The first delivered
   file's bottom edge ran through ""The Belilios Public School."" — the
   naming sentence the plate exists for. The re-paint seats the frame on the
   line's own band (a pixel probe confirms: the six quoted lines carry the
   amber fill, the line above and "His Excellency said—" below stay paper).
   md5 `52e4e2835aa7bf83bebdc757194ed130` → `ef1aafcc99f1b44a748f8d2d3443d9e6`.

| # | file | what it shows | viewer link | boxes (painter's data) | gate |
|---|---|---|---|---|---|
| 1 | `gaz1891_first_report_hl.jpg` | *Hongkong Government Gazette*, 11 April 1891, G.N. 160 — Inspector of Schools' First Annual Report: "This School was opened on March 1st, 1890, for the purpose of providing an ordinary middle class English education for the daughters of European, Indian and Chinese residents in this Colony." and "In the first month 34 pupils were enrolled, and at the end of December there were 45 children in regular attendance, shewing a net increase of 11" | https://hkintexts.histsyn.com/image-page/1538845 | 2 boxes，框2行、框2行 | **PASS** |
| 2 | `gn1890_wn382_hl.jpg` | *Gazette*, 13 September 1890, G.N. 382 — "GOVERNMENT NOTIFICATION.—No. 382." and "It is hereby notified that Miss M. E. WARD, having been appointed by the Right Honourable the Secretary of State for the Colonies to be Head Mistress of the Government Central School for Girls, vice Miss Mann, resigned, has arrived in the Colony and assumed her duties from 1st instant." | https://hkintexts.histsyn.com/image-page/1538219 | 2 boxes，框1行、框3行 | **PASS** |
| 3 | `gaz1894_rename_hl.jpg` | *Gazette*, 1894 — Inspector of Schools' report for 1893, §13: "The inconvenient and insufficient accommodation which has hitherto restrained the development of this School, has been rectified at the close of the year by the opening of the new building erected by the Honourable E. R. Belilios on the site of the former Government Central School. In future reports this School will be referred to as the Belilios Public School." | https://hkintexts.histsyn.com/image-page/1542428 | 1 box，框4行 | **PASS** |
| 4 | `gaz1930_pairing_hl.jpg` | *Gazette*, 24 October 1930, G.N. 654 — the rule-9 pairing instrument: the English fee line "Belilios Public School … $48" above, and in the Chinese 計開 table the two boxed columns 「庇理羅士學校」 and 「每年四十八圓」 (one document carrying both languages) | https://hkintexts.histsyn.com/image-page/1472189 | 3 boxes，框1行、框6字、框6字 | **PASS** |
| 5 | `co129_naming_hl.jpg` | CO 129/260, printed folio 475 (image 3742111) — the Governor's inauguration speech: "accommodates over 600 children. Mr. Belilios has generously erected it on ground provided, with equal generosity, by the Government and which he desires to hand over to the unrestricted control of the Government, under the name of “The Belilios Public School.”" | https://hkintexts.histsyn.com/image-page/3742111 | 1 box，框6行 | **PASS** |
| 6 | `cm1893_cost_hl.jpg` | *China Mail*, 18 December 1893, p. 3 — the cost passage: "has given a site to the Committee of the Medical College valued at least $15,000, and has pledged himself to erect a College thereon at a cost of $30,000 if the maintenance of that building can be guaranteed either by private or public support." and "in regard to that project … This building has cost $30,000." | https://hkintexts.histsyn.com/image-page/1209418 | 2 boxes，框7行、框5行 | **PASS** |

Eye-read log (§6B), each at its final delivered bytes, 2 Dec 2026:

- Plate 1 — box 1 encloses exactly the two lines of the opening sentence
  (read word by word through "… residents in this Colony."); the section
  heading above and "The staff consisted of:—" below stay outside. Box 2
  encloses exactly the two lines of the enrolment sentence ("34 pupils …
  March to December inclusive."); "3. A Teacher of Chinese." above and "The
  average attendance in March was 27" below stay outside. PASS.
- Plate 2 — box 1 encloses the single header line "GOVERNMENT NOTIFICATION.—
  No. 382."; box 2 encloses exactly the three lines of the notification
  (… "vice Miss Mann, resigned … from 1st instant."), with "By Command,"
  below and the header's frame above staying outside. PASS.
- Plate 3 — the one box encloses exactly the four lines of §13's closing
  sentence, ending on "reports this School will be referred to as the
  *Belilios Public School*." (the pivot sentence fully inside); the
  paragraph above and the next paragraph's opening stay outside. PASS.
- Plate 4 — three boxes, read in one frame: the English fee line
  "Belilios Public School … $48" boxed between "Central British School …
  $60" and "Vernacular Middle School … $48"; the Chinese column
  「庇理羅士學校」 boxed character by character (6 of 6, the neighbouring
  漢文中學校 and 九龍英童學校 columns outside); the fee column
  「每年四十八圓」 boxed character by character (6 of 6, 每年四十八圓 of the
  next school outside). PASS.
- Plate 5 — the one box encloses exactly the six lines of the speech
  passage, closing on ""The Belilios Public School.""; the line above
  ("… cellency the acceptability of the building, which") and "His
  Excellency said—Ladies and gentlemen," below stay outside (pixel probe:
  quoted lines amber, neighbours paper). PASS.
- Plate 6 — box 1 encloses the seven printed lines of the first quotation
  (the seventh line "port. I do not wish to make any promise" carries the
  quote's closing word "support."; line granularity is the unit); box 2
  encloses the five lines ending on "This building has cost $30,000.",
  with "Nov. for the last fifty years the community" below staying outside.
  PASS.

Portrait rule: no portrait plate of the subject is claimed by this thread's
notes; the single-image slot in the Facebook post takes plate 4 (the 1930
bilingual pairing — the onomastic centrepiece: English fee line ↔ 「庇理羅士
學校　每年四十八圓」).

Credits: all six plates are crops of public-domain scans served by the
hkintexts image series (HK Government Gazette; CO 129 via Gale; *China Mail*
1893), viewer links as tabled; access date 2026-12-01.
