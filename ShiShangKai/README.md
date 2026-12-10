# ShiShangKai — images manifest (§6B)

Every plate below was **read by eye at its final bytes** before it was accepted (2026-12-10,
mini box). The read-back verdicts are recorded in the table's "gate" column and in
`research_shi_shang_kai.md` §6. The scans are the hkintexts archive's own leaves; the
viewer links were probed on the origin from an authenticated session (the portal answers 403
to anonymous readers since 2026-12-09 — the TamAchoy freeze), and the gated state is stated
in the paper's captions.

## The production plates

| file | what it shows | image id | viewer link | the highlighted text | printed page |
|---|---|---|---|---|---|
| `plate1_pairing_gaz1880_hl.jpg` | the 1878 anti-kidnapping memorial, *Hong Kong Government Gazette* of **4 February 1880** — the English address lines and, on the same leaf, the Chinese column of the memorial (the rule-9 pairing: one document carries both forms) | 1491155 | https://hkintexts.histsyn.com/image-page/1491155 | "…viz. Lo Lai-ping, **Shi / Shang-kai**, Fung Ming-shán, Tsé Tát-shing and others, of Bonham Strand, No. 3…" · 「具稟人東莞縣駐港客商盧禮屏馮明珊**施笙階**謝達盛等」 | 103 |
| `plate2_farm_1882_col.jpg` | 《循環日報》, 21 February 1882 — the report of the opium-farm grant, in two column segments of the same column | 3810940 | https://hkintexts.histsyn.com/image-page/3810940 | 「承充膏餉，本港鴉片膏餉一欵，已經督憲准給**施笙階尹曉湘**兩人照例承充蓋計周歲輸餉銀**二十一萬圓**」 | p.2707 |
| `plate3_zha_1880_col.jpg` | 《循環日報》, 7 July 1880 — the Government's 札諭 to the Po Leung Kuk gentlemen (column crop) | 3808968 | https://hkintexts.histsyn.com/image-page/3808968 | 「香港保良局紳 盧禮屏 馮明珊**施笙階** 謝達盛等」 | p.735 |
| `plate4_inscription_1878.jpg` | 《香港碑銘彙編》第一冊 p.305 — the Po Leung Kuk's foundation stone (cut 光緒二十二年歲次丙申孟冬穀旦 = 13 November 1896), the 1878 founders' column in two segments | 1338060 | https://hkintexts.histsyn.com/image-page/1338060 | 「光緒戊寅年創設總理：盧賡揚 … 馮普熙 … **施笙階** … 盧芝田」 | 305 |
| `plate5_irish_1880_col.jpg` | 《循環日報》, 20 March 1880 — the Irish famine relief subscription list (column crop) | 3808619 | https://hkintexts.histsyn.com/image-page/3808619 | 「…**施笙階一百圓**…」 | p.386 |
| `plate6_fuklung_1874_col.jpg` | 《循環日報》, 26 May 1874 — the 福隆洋煙店 notice (the notice block; the name is split across two newspaper columns) | 3808269 | https://hkintexts.histsyn.com/image-page/3808269 | 「凡有揭借人家銀兩須要**施笙階**的筆簽名方爲實據；倘未經施笙階親筆簽名雖有圖章亦作廢」 | p.36 |
| `plate7_donation_1885_col.jpg` | 《循環日報》, 6 July 1885 — the Kwangtung flood-relief subscription list (column crop) | 3815017 | https://hkintexts.histsyn.com/image-page/3815017 | 「…**施笙階**現捐銀三十圓…」 | p.6784 |

**Supporting crops (not production plates):** `plate1b_memorial_zh_1880_col.jpg` (the Chinese
memorial column alone), `plate1_pairing_gaz1880.jpg` (an earlier composite, superseded by the
`_hl`), plus the working crops in `crops/`.

## The read-back log (§6B gate)

| plate | gate | note |
|---|---|---|
| 1 | **PASS** | the red box encloses the three English address lines, the amber box the Chinese names column; read natively: 「viz. Lo Lai-ping, **Shi** / **Shang-kai**, Fung Ming-shán, Tsé Tát-shing and / others, of Bonham Strand, No. 3」 and 「具稟人東莞縣駐港客商盧禮屏馮明珊**施笙階**謝達盛等」. The corpus OCR's 「眺港」「謝迷盛」 are scan errors (the scan reads 駐港, 謝達盛) |
| 2 | **PASS** | both panels read: 「…准給**施笙階尹曉湘**兩人照例承充蓋計周歲輸餉銀**二十一萬圓**」 |
| 3 | **PASS** | the column reads 「…各員協助局紳追查…香港保良局紳 盧禮屏 馮明珊 **施笙階** 謝達盛等」 |
| 4 | **PASS** | the stone reads 「光緒戊寅年創設總理：盧賡揚 … 謝達盛 … 馮普熙 … **施笙階** … 盧芝田」; the corpus OCR's 「馮普」 is the stone's 馮普熙 (the 熙 falls in an OCR gap) |
| 5 | **PASS** | 「…圓 **施笙階** 一百圓 陳瑞…」 — the subscription entry and the following donor |
| 6 | **PASS** | the notice block reads 「本店近因夥伴衆多凡 / 有揭借人家銀兩須要施笙 / 階的筆簽名方爲實據倘未 / 經施笙階親筆簽名雖有圖 / 章亦作廢論其餘賬取各家」 with the date column 「同治十三年二月二十七日」 and the imprint 「二十九號 中華印」 |
| 7 | **PASS** | 「…三十員 **施笙階** 現捐銀三十圓…」 — the $30 flood-relief subscription |

**Geometry notes (the session's own corrections).** The viewer OCR boxes do **not** map to the
downloaded scans by the naive `scan/max(points)` factor on these leaves: the Gazette leaf and
the 循環日報 of 1874 carry margins the OCR layer does not cover, so the factor over-shifts the
crop. Every plate here was therefore cropped by eye-located ink and re-read at its final
bytes; the two Chinese newspaper pages whose first crop landed on the wrong column (the
1885 list and the 1880 list) were re-cut from the raw coordinates (`make_plates.py …
--raw`).

## Credits

- **Corpus plates:** Hong Kong Government records and the 《循環日報》, reproduced from the
  hkintexts archive; the viewer link is printed with each plate in the paper's captions.
  No third-party licence applies to the archive's own leaves.
- **The single Facebook image:** `plate4_inscription_1878.jpg` — the Po Leung Kuk's
  foundation stone naming 施笙階 among the 1878 founders; credit inside the post's message.

## md5 (delivered bytes, 2026-12-10)

```
plate1_pairing_gaz1880_hl.jpg   1b32b80df9072a6eefad80d25c81b5e1
plate1b_memorial_zh_1880_col.jpg 47a2179bc193df2fc83f2dec36cf2b82
plate2_farm_1882_col.jpg        db59bb6415e3c57f539892df5c0d1c80
plate3_zha_1880_col.jpg         8309d3b0dee67cb797ce097b78358e93
plate4_inscription_1878.jpg     d61d1b068da9c52b555f06d2a63b6c99
plate5_irish_1880_col.jpg       9ad4607b85dd57d708076a76bea03710
plate6_fuklung_1874_col.jpg     672bbc5f56820c168325941b9055c6b0
plate7_donation_1885_col.jpg    a33ba70518c2c32923a2b46f594e2d75
```

(The md5s above are of the files at the time of writing; the hosted copies are verified
against these values, never by the host's 200.)
