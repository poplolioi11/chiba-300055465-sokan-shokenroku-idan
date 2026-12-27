# 《桑韓鏘鏗錄醫譚》三冊（寬延元年刊，千葉大學附屬圖書館亥鼻分館，國書 300055465） / Sōkan shōkenroku idan — Medical Dialogues and Literary Exchanges with the Joseon Embassy to Japan (1748)

**0.2.2 定點補校**　[補校表](ERRATA.md)　·　[逐項紀錄](errata.json)　·　[前版](https://doi.org/10.5281/zenodo.25465202)

本版由 AI 參照原圖補校 1 處。前版裁定保留在原校訂紀錄，請併讀補校表。未經真人全文複核。

This release updates the locations listed in the errata after targeted AI image review. The previous review history is preserved. No human verification has been performed.

寬延元年（1748），朝鮮通信使訪日時，兩地醫者與文人如何透過漢字交談？千葉大學藏《桑韓鏘鏗錄醫譚》三冊收錄這次往來的書信、筆談與唱和。上冊目次列出參與者和醫談題目，下冊可讀到溫泉、小兒養育等問答。研究者可以對照署名、書信和答語，追查同一話題在交流中的用字。

三冊 72 幅均可定位原圖，提供逐欄本、漢文閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份 AI 讀稿回圖後另作定點補校，未經人工審定。疑讀另標，未經人工全文校訂。

Sōkan shōkenroku idan records exchanges between Japanese scholars and members of the 1748 Joseon embassy to Japan. The three volumes at Chiba University preserve letters, conversations in written Chinese and exchanged poems. A list of participants and topics in the first volume leads to medical dialogues in the third, including questions about hot springs and childcare. Names and signatures link the correspondence to the exchanges.

All 72 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.2** · [本版下載](https://github.com/poplolioi11/chiba-300055465-sokan-shokenroku-idan/releases/tag/v0.2.2) · [書誌](https://kokusho.nijl.ac.jp/biblio/300055465) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300055465/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300055465-sokan-shokenroku-idan)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

- 上冊自 003 扉頁起，009 有人名目次，011 左面和 012 右面為醫談目次。卷上、卷中、卷下正文分別見 012 左、026 左、051 左。057 左起醫譚，069 有刊記與跋。
- 舊版 0.2.1 按原圖修正 10 幅的 13 處重複頓點和 1 處重複返點。校記依 fromVersion、toVersion 分輪，先查 0.1.0 → 0.2.0，再查 0.2.0 → 0.2.1。後一輪為定點回查。
- 053R03 的「⿱般車」以表意文字描述序列記一個上般下車的字。三個碼位對應一個字位，暫未定讀。金問、活答等小框在閱讀本中合寫於圓括號。
- 070 和 071 為同一開的兩次拍攝。逐欄本及原圖索引保留兩幅，閱讀本略去 071。011 左的醫談目次依上下段分讀，痼積接在瘰癧之後。013R06 兩個方框、015L01 一個方框為原刻空框，在 TEI 以 g 標出，未計入未辨。

〖 〗為暫讀，□ 為未辨或原刻方框。逐欄本以〔 〕標小字與訓點，以｜隔雙行。閱讀本保留可辨的句讀及夾注，省去旁訓，不補現代標點。 共 1142 個轉錄單位。例「006R01」是第六幅右面第一欄。各面從右向左。PDF 旁列段首欄號，分段只供檢索。雙行小字及人名目次的細注按右、左順序合讀，置圓括號內。細部請核對逐欄本及原圖。

In 053R03 the three-character sequence ⿱般車 describes one unresolved glyph. The upper, middle and lower volumes begin at 012 L, 026 L and 051 L. The medical dialogues begin at 057 L. The repeated photograph at 071 is omitted from the reading text and PDF. The empty squares in 013R06 and 015L01 are printed marks, excluded from the count of illegible characters.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 3560 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。獨立於括號外的返點仍在逐欄本，可按欄內字元直接定位。

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 243 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 240 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the source image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。起點從零起算，定位字串不含〖〗。 [初錄版](../v0.1.0/README.md)

## Methods

<p>兩份獨立 AI 讀稿分開封存，逐幅對照原圖，保留校記與疑讀。逐欄本標示小字、旁訓和可辨句讀。目次保留分段與雙行小注。書眉和印記另見幅註。</p><p>Two independent AI readings were checked against the scans. Decisions and uncertainties are recorded. The column text marks small print, glosses and visible punctuation. The reading edition follows the registers of the medical contents list. Frame notes describe marginalia and seals.</p>

## Notes

<p>本次另據原圖訂正 13 處重複頓點及 1 處重複返點。千葉大學藏 81582–81584。館目題「桑韓鏘鏗録医譚」，扉頁大題「桑韓鏘鏗錄」。第 070、071 幅為同一開的兩次拍攝。逐欄本保留兩幅，閱讀本以第 070 幅為主。原圖不隨附。僅供歷史研究。</p><p>Chiba University Library, Inohana Branch, 81582–81584. This patch removes thirteen duplicated punctuation marks and one repeated reading mark. Source DOI 10.20730/300055465. The catalogue title includes the medical section. Frames 070 and 071 show the same opening. Both remain in the column edition and only 070 is read in sequence. No source scans are distributed. For historical research.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《桑韓鏘鏗錄醫譚》三冊（寬延元年刊，千葉大學附屬圖書館亥鼻分館，國書 300055465） / Sōkan shōkenroku idan — Medical Dialogues and Literary Exchanges with the Joseon Embassy to Japan (1748)*. v0.2.2. GitHub. https://github.com/poplolioi11/chiba-300055465-sokan-shokenroku-idan/releases/tag/v0.2.2

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300055465-sokan-shokenroku-idan/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version URL and column ID to report a correction. See [rights](LICENSE.md).
