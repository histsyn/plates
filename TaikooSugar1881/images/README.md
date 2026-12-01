# TaikooSugar1881 — plate manifest and the §6B read-back log

All gated leaves fetched 1 Dec 2026 through the archive admin session
(`_csrf` login → cookie jar → `image-page/{id}` → `/img/<uuid>`; the image
series is login-gated to scripted requests). Every production plate was read
back **at its final bytes** by the session model's own eyes before any publish
step (§6B hard gate): the native eye read a per-plate composite (plain crop
above, painted crop below) and the orange-border pixel groups were counted
against `boxes.json`. The painter is `/tmp/opencode/paint_taikoo.py` (wraps
`tools/scan_highlights.py` machinery); each plate's box data is
`<stem>.boxes.json` (phrase + unit + count). Box granularity = the quoted
words: lines seated on the page's ink bands for horizontal type, the
column fragment for vertical type — never a whole column as such.

| # | file | what it shows | viewer link | boxes (painter's data) | gate |
|---|---|---|---|---|---|
| 1 | `plate_gaz_1890_landsale_en_hl.jpg` | 《香港政府憲報》1890-09-27（印刷頁983）賣地告示 CONDITIONS 第6條首兩行：「The Purchaser of the Lot shall pay to the Taikoo Sugar Refining Company within three days」「of the day of sale the sum of Two thousand Dollars ($2,000) for the Buildings belonging to the」——第三行 "Company now standing upon the said Lot." 在框外 | https://hkintexts.histsyn.com/image-page/1538293 | 2 boxes, 2 lines (1+1行) | **PASS** |
| 2 | `plate_gaz_1890_landsale_zh_hl.jpg` | 同則告示中文欄（印刷頁986；索引標題 "Page 969" = 內部頁碼異文）直排條文「屬太古糖局屋宇之用」——期內官方中文形 太古糖局 之 rule-9 配對見證；鄰欄（五、七條）在框外 | https://hkintexts.histsyn.com/image-page/1538296 | 1 box, 9 characters（直排欄依字距成框） | **PASS** |
| 3 | `plate_gaz_1883_jury_hl.jpg` | 《憲報特號》1883-02-28（印刷頁141）陪審員名冊：「Assistant, Taikoo Sugar Refinery Co., Quarry Bay.」整行；鄰行 "Sailmaker, Praya Central." 與 "Civil Engineer, Queen's Road." 在框外 | https://hkintexts.histsyn.com/image-page/1519185 | 1 box, 1 line | **PASS** |
| 4 | `plate_gaz_1905_tm_hl.jpg` | 《憲報》1905-12-08（印刷頁1796）第813號通告三行：「Notice is hereby given that the TAIKOO SUGAR REFINING COMPANY, LIMITED, a limited company」「Hongkong and elsewhere, the chief office of the said company being situate at 8 Billiter Square,」「in this Colony of their Mark No. 144 of 1905, as applied to Sugar, golden syrup molasses, and sugar」 | https://hkintexts.histsyn.com/image-page/1563427 | 3 boxes, 3 lines (1+1+1行) | **PASS** |
| 5 | `plate_gaz_1936_tram_hl.jpg` | 《憲報》1936-11-27（No. 926）電車停站附表三行：「King's Road at Taikoo Sugar Refinery.」「King's Road, at Taikoo Club.」「King's Road, at Taikoo Dockyard West Entrance.」——Quarry Bay School 行依筆記 §3 A6 意圖留在框外（學校屬船塢） | https://hkintexts.histsyn.com/image-page/1507971 | 3 boxes, 3 lines (1+1+1行) | **PASS** |
| 6 | `plate_gaz_1941_syrup_hl.jpg` | 《憲報》1941 糧食管制令最高價格表（Sugar—Continued 欄）：「Taikoo Golden Syrup :」欄題，下接 1 lb. tins／2 tins／7 tins 各行 | https://hkintexts.histsyn.com/image-page/1534644 | 1 box, 1 line | **PASS** |

## Eye-read log (§6B), native eye at final bytes (2026-12-01)

- Plate 1 — the two frames sit exactly on the first two lines of clause 6;
  the clause's third line and conditions 5/7 are outside. The external
  reader (out-of-band transcript) had mixed this page with a neighbouring
  sale notice — the native eye at the box coordinates settled it. PASS.
- Plate 2 — the single frame encloses the full vertical fragment
  「屬太古糖局屋宇之用」 (9 characters). First paint collapsed the vertical
  box to one character (the seat step is line-oriented); repainted with raw
  OCR coordinates and re-read. The printed page number is 986. PASS.
- Plate 3 — first paint seated one line low (the external read caught the
  frame on Doyle Patrick's line); repainted with raw OCR coordinates; the
  native read of the verify crop shows the frame exactly on
  「Assistant, Taikoo Sugar Refinery Co., Quarry Bay.」. PASS.
- Plate 4 — three frames on the company line, the Billiter Square line and
  the Mark No. 144 line. **The header reads "8TH DECEMBER, 1905"** — the
  OCR layer's "STI" was a misread of 8TH; the C2/K2 date conflict is
  resolved by scan (issue 8 Dec, notice signed 6 Dec). PASS.
- Plate 5 — three frames on the Refinery / Club / Dockyard lines; the
  School line intentionally outside (A6). PASS.
- Plate 6 — the frame on the rubric line 「Taikoo Golden Syrup :」; the tin
  rows below outside. PASS.

Pixel verification: burnt-orange frame samples counted on every delivered
file (5923 / 241→812 / 1255 / 8583 / 1274 / 815 at step-sampling) — all far
above the no-frame floor.

Hosted copies: `histsyn.github.io/plates/TaikooSugar1881/images/` (commit
recorded after push); md5 listed in the thread's push record.
