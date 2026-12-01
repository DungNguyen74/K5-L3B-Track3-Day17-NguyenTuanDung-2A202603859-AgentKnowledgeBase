# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Nguyễn Tuấn Dũng · **MSSV:** 2A202603859 · **Provider / model:** `LLM_PROVIDER=openai` (Gemini OpenAI-compatible endpoint), `MODEL_STRONG=MODEL_FAST=gemini-3.1-flash-lite` (wiki, graph và 116 lượt benchmark đầu) / `gemini-flash-lite-latest` (34 lượt cuối sau khi chạm giới hạn RPD miễn phí, cùng phân khúc và mức giá `0.10 / 0.40` USD/1M token).

## 0. Đọc repo (mục 0.1)

1. **Tính công bằng & cộng dồn token (`kb/llm.py`):** Mọi hệ thống trong benchmark đều gọi chung `llm.chat()` và dùng chung `flat_rag.generate()` với cùng `ANSWER_SYSTEM`, cùng model và `max_tokens`; chỉ phần ngữ cảnh đầu vào thay đổi nên chênh lệch accuracy phản ánh đúng chất lượng truy hồi/cấu trúc tri thức. Khi chạy song song qua `llm.imap()`, mỗi thread dùng biến cục bộ `_local = threading.local()` (`Usage` riêng), sau đó trong khối `finally` được gộp an toàn vào `Usage` của thread gọi bằng `_merge(parent, child)` dưới khoá `_lock`.
2. **Metadata của trang trong `data/raw/` (`kb/crawl.py`):** Mỗi file markdown có front-matter gồm `url`, `title`, `section`, `prev`, `next`, `links`, `symbols` (khi đọc bằng `read_page()` bổ sung `slug` và `markdown`). `links` và `next` được dùng cho tool `follow_links` (Part 3) và cạnh `LINKS_TO`/`NEXT` của lớp deterministic trong KG (Part 5); `symbols` tạo node `Symbol`/`Object` cùng cạnh `MENTIONS`/`MEMBER_OF` (Part 5), từ đó suy ra cạnh `RELATED` (Part 5) và làm seed thực thể cho GraphRAG (Part 6).
3. **Các loại câu hỏi trong `data/questions.json` (25 câu):** `single_hop` (13), `multi_hop` (4), `cross_component` (3), `aggregation` (2), `unanswerable` (2) và `conflict` (1). Dự đoán ban đầu: `flat` RAG sẽ yếu ở `conflict` (`q11`), `multi_hop` (`q06`, `q17`, `q18`, `q23`), `cross_component` (`q09`, `q10`, `q14`) và `aggregation` (`q07`, `q21`) do cần tổng hợp hoặc đối chiếu từ nhiều trang/mục khác nhau.

## 1. Khám phá corpus

| Section | Số trang | Section | Số trang |
|---|---:|---|---:|
| `timeline-js` | 24 | `best-practices` | 7 |
| `timeline-react` | 21 | `integrations` | 6 |
| `examples` | 13 | `about` | 5 |
| `features` | 12 | `graph-nexus` | 3 |
| `installing` | 10 | `site` | 1 |
| `basics` | 8 | **Tổng cộng** | **110** |

- **Trang dài nhất / ngắn nhất:** `graph-nexus-timeline-js-api` (41.246 ký tự) / `examples-teammessages` (105 ký tự).
- **Số cặp gần trùng (khác section, Jaccard 5-word shingle ≥ 0,5):** 15 cặp (16 trang gần trùng khi tách từ theo `[a-z0-9]+` trong `compile_wiki`), chủ yếu giữa `timeline-js-*` và `timeline-react-*` (ví dụ `entities` 0,83; `docs` 0,80; `architecture` 0,77; `api` 0,74).
- **Top symbol xuất hiện ở nhiều trang nhất:** `Chart.load` (12 trang), `Chart.layout` (10), `Chart.foreground` (8), `Chart.options` (6), `Chart.setProperties` (6), `Chart.merge` (6), `Graph.neighbours` (6), `Chart.expand` (6).

**Nhận xét:** Corpus gây khó cho chunk-level retrieval ở ba điểm: (i) trùng lặp lớn giữa `timeline-js` và `timeline-react` dễ chiếm cùng lúc nhiều slot trong top-k; (ii) thông tin cho một câu hỏi bị tách ra nhiều trang khác nhau (ví dụ `q17` cần nhãn beta ở `features/aggregate-links` và chính sách beta ở `about/alpha-beta-features`); (iii) tồn tại mâu thuẫn ngầm giữa các trang độc lập (PDF export ở `features/pdf-export` vs `about/security` và `integrations/third-party-libraries`).

## 2. Chunking, BM25, flat RAG

Tổng số chunk sinh ra trên 110 trang: `fixed` = 499 chunk (median 1.200 ký tự, max 1.200) vs `heading` = 808 chunk (median 386 ký tự, max 3.578). So sánh top-6 gold-page recall trên 23 câu có trang gold: **`fixed` = 92,0% (19/23 đủ toàn bộ gold)** vs **`heading` = 93,5% (20/23 đủ toàn bộ gold)**. Bảng 8 câu tiêu biểu:

| Câu hỏi | Loại | Gold page | `fixed` top-6 | `heading` top-6 |
|---|---|---|---:|---:|
| `q01` | single_hop | `integrations-webgl` | 1,00 | 1,00 |
| `q04` | single_hop | `basics-combos`, `basics-layout-basics` | 1,00 | 1,00 |
| `q06` | multi_hop | `features-self-links`, `features-graph-centrality` | 1,00 | 1,00 |
| `q09` | cross_component | `basics-map-mode`, `basics-combos` | 0,50 | 0,50 |
| `q10` | cross_component | `features-3d-view`, `basics-map-mode` | 0,50 | 0,50 |
| `q11` | conflict | `features-pdf-export`, `about-security`, `integrations-third-party-libraries` | 0,67 | **1,00** |
| `q18` | multi_hop | `about-deprecation-process`, `installing-upgrading` | 0,50 | 0,50 |
| `q23` | multi_hop | `about-performance`, `basics-combos`, `basics-layout-basics` | 1,00 | 1,00 |

**Vai trò breadcrumb và tokenizer:** Cắt theo heading tạo các chunk ngắn, tập trung vào một ý (ví dụ mục `## Dependencies` của trang PDF Export chỉ dài 1 câu); tiền tố breadcrumb (`PDF Export > Dependencies`) khôi phục ngữ cảnh trang/mục để BM25 vẫn khớp được từ khoá chủ đề (`pdf`, `export`, `dependencies`) — giúp `q11` đưa đủ 3/3 trang gold vào top-6. `tokenize()` giữ nguyên định danh đầy đủ (`graphnexus.webglsupport`) đồng thời tách theo dấu chấm và `camelCase` (`web`, `gl`, `support`), giúp BM25 khớp tốt cả tên hàm chính xác lẫn cách diễn đạt tự nhiên.

## 3. Agentic loop

Trace 4 câu minh hoạ đủ cả 3 điều kiện dừng của vòng lặp (`max_steps=4`):

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---:|---|---|
| `q01` (single_hop) | 1 | `answer()` | Đủ ngữ cảnh (`sufficient=True`) ngay sau search ban đầu |
| `q07` (aggregation) | 3 | `search("centrality measures direction")` (+2) → `open_page("graph-nexus-features-graph-centrality")` (+1) → `answer()` | Đủ ngữ cảnh (`sufficient=True`) sau khi mở toàn trang centrality |
| `q25` (unanswerable) | 1 | `search("Svelte")` (+0) | Bị kẹt: hành động không thêm bằng chứng mới (`sufficient=False`) |
| `q24` (unanswerable) | 4 | 4 lần `search(...)` về commercial license/pricing (+6) | Hết ngân sách bước `max_steps=4` (`sufficient=False`), từ chối trả lời |

**Chi phí so với `flat`:** Trên toàn 25 câu, `agentic` trung bình **2,2 lời gọi LLM/câu** (so với 1,0 của `flat`), **2.049 / 132 token** (~1,95× input và ~1,90× output so với `flat` 1.051 / 69), latency **13,34s vs 6,20s** (~2,15×), chi phí **\$0.000258/câu vs \$0.000133/câu** (~1,94×). Lợi ích rõ nhất là ở câu cần đọc trọn trang như `q07` (`open_page` kéo đủ mục `betweenness`, nâng điểm từ 0,5 lên 1,0) và `q13` (từ 0,5 lên 1,0).

## 4. Compiled wiki

- **Dòng `CONFLICT:` tìm được** (trích nguyên văn từ `data/wiki/_lint.md`, mục `export` — trong tổng số 10 dòng conflict):
  > `CONFLICT: PDF export "needs no dependency" [graph-nexus-features-pdf-export] vs "PDF export requires the PDFKit library" [graph-nexus-integrations-third-party-libraries].`
- **Kiểm chứng trên trang gốc:**
  - `data/raw/graph-nexus-features-pdf-export.md` (dòng 20): *"None. The PDF writer is built into Nexus, so there is nothing extra to install, import or load with a script tag."*
  - `data/raw/graph-nexus-integrations-third-party-libraries.md` (dòng 25): *"PDF export uses PDFKit and can also use SVG-to-PDFKit."*
  - `data/raw/graph-nexus-about-security.md` (dòng 27): *"Using PDF chart export requires importing PDFKit and optionally SVG-to-PDFKit as third-party plugins."*
  → Mâu thuẫn là **có thật 100%** trên tài liệu gốc.
- **Chi phí index wiki (`out/index_costs.json`):** 132 lời gọi LLM (110 enrich + 22 compile), 188.772 token vào / 34.895 token ra, 564,7s LLM time, **\$0.0328**.

## 5. Knowledge graph

Tổng quy mô đồ thị đầy đủ (110 trang): **814 node**, **3.263 cạnh** (`deterministic`: 1.242; `llm`: 624; `derived`: 1.397).

| Loại node / quan hệ | Số lượng | Lớp | Loại quan hệ | Số lượng | Lớp |
|---|---:|---|---|---:|---|
| Node: `Symbol` / `Page` / `Section` / `Object` | 266 / 110 / 11 / 11 | deterministic | `MENTIONED_IN` / `RELATED` | 839 / 558 | derived |
| Node: `Option` / `Feature` / `Library` / `Method` | 104 / 80 / 51 / 50 | llm | `CONFIGURED_BY` / `PART_OF` / `REQUIRES` | 173 / 169 / 129 | llm |
| Node: `Value` / `Component` / `Mode` / `Event` | 47 / 38 / 30 / 16 | llm | `DEFAULT_IS` / `ALTERNATIVE_TO` | 58 / 32 | llm |
| Cạnh: `MENTIONS` / `LINKS_TO` / `MEMBER_OF` | 434 / 347 / 256 | deterministic | `IGNORES` / `INCOMPATIBLE_WITH` / `REPLACED_BY` | 26 / 24 / 13 | llm |
| Cạnh: `IN_SECTION` / `NEXT` | 110 / 95 | deterministic | | | |

- **Tỉ lệ triple bị loại:** 628 triple thô → giữ 624; sai ontology **0,0%** (0/628), sai evidence **0,6%** (4/628).
- **3 triple hữu ích nhất:**
  1. `PDF chart export -[REQUIRES]-> PDFKit` `[graph-nexus-about-security]` — bắt đúng quan hệ phụ thuộc gây mâu thuẫn ở `q11`.
  2. `3D View -[INCOMPATIBLE_WITH]-> map mode` `[graph-nexus-features-3d-view]` — trả lời trực tiếp câu cross-component `q10`.
  3. `centrality metrics -[IGNORES]-> selfLinks` `[graph-nexus-features-self-links]` — nối trực tiếp chủ đề self links sang bài toán PageRank/centrality ở `q06`.
- **1 triple sai lọt qua bộ lọc và lý do:** `PDF Export -[INCOMPATIBLE_WITH]-> CORS headers` `[graph-nexus-features-pdf-export]` với evidence *"Images from another origin can only be embedded if they are served with CORS headers"*. Triple lọt qua vì `INCOMPATIBLE_WITH` nằm trong `RELATIONS`, kiểu thực thể hợp lệ và trích dẫn khớp nguyên văn (`evidence_ok=True`), nhưng bộ lọc không kiểm tra được **hướng ngữ nghĩa** (thực tế PDF Export *yêu cầu* CORS headers cho ảnh cross-origin chứ không xung đột với nó).

## 6. GraphRAG

- **Phân tích `q11` (mâu thuẫn PDF):** Seed tìm được `ent:pdf export`, `ent:library`, `ent:export`, `ent:nexus` cộng 3 trang BM25. Top-6 trang mà `textualize()` chọn gồm: `graph-nexus`, `graph-nexus-features-pdf-export`, `graph-nexus-basics-architecture`, `graph-nexus-integrations-third-party-libraries`, `graph-nexus-about-security`, `graph-nexus-timeline-react-export`. Cả `graph` và `flat` đều đưa đủ **3/3 trang gold** vào top-6 (chỉ khác 1 trang phụ `timeline-react-export` vs `features-chart-export`).
- **Tác động của hub cut-off (`HUB_DEGREE=40`):** Có hub cut-off, subgraph của `q11` gồm **191 node / 470 cạnh** (chạm 58 trang). Khi bỏ hub cut-off, subgraph phình lên **328 node (+72%) / 959 cạnh (+104%)** vì BFS lan tràn qua các nút bậc cao (`page:graph-nexus`, `page:site`, `obj:Chart`), tăng mạnh chi phí duyệt và rủi ro đẩy các fact nhiễu lên trên khi xếp hạng.

## 7. Benchmark

Bảng tổng hợp từ [out/benchmark.md](out/benchmark.md) (25 câu, 0 lỗi):

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 34% | 0% | 5.02 | 1.0 | 41 / 102 | 0.0000 | 0 |
| flat | 94% | 93% | 6.20 | 1.0 | 1051 / 69 | 0.0001 | 0 |
| agentic | 96% | 92% | 13.34 | 2.2 | 2049 / 132 | 0.0003 | 0 |
| wiki | 60% | 98% | 7.30 | 1.0 | 1207 / 59 | 0.0001 | 0 |
| graph | 72% | 82% | 7.39 | 1.0 | 2637 / 53 | 0.0003 | 0 |
| hybrid | 86% | 98% | 5.39 | 1.0 | 2813 / 57 | 0.0003 | 0 |

Accuracy theo loại câu: `single_hop (n=13)`: flat/agentic **96%**, hybrid 88%, graph 77%, wiki 50%; `multi_hop (n=4)`: flat/agentic **100%**, wiki/hybrid 75%, graph 50%; `cross_component (n=3)`: flat/agentic/hybrid **100%**, wiki/graph 67%; `aggregation (n=2)`: agentic **100%**, flat/graph/hybrid 75%, wiki 25%; `conflict (n=1)`: wiki **100%**, còn lại 50% (closed_book 0%); `unanswerable (n=2)`: mọi hệ thống có retrieval **100%**, closed_book 50%.

1. **Hệ thống thắng ở từng loại câu:** `agentic` đứng đầu tổng thể (96%) và thắng tuyệt đối ở `aggregation` (100% nhờ `open_page` lấy đủ `betweenness` ở `q07`) và `q13` (1,0 vs `flat` 0,5). `flat` đạt 94% và ngang `agentic` trên `single_hop`, `multi_hop`, `cross_component` vì corpus tài liệu API có từ khoá rõ ràng, chunk theo heading + breadcrumb đưa đúng đoạn văn gốc vào top-6. **`wiki` là hệ thống duy nhất đạt 100% ở `conflict` (`q11`)** vì bước biên dịch đã đặt hai trang mâu thuẫn cạnh nhau và viết sẵn dòng `CONFLICT:`; ngược lại `flat`, `agentic`, `graph`, `hybrid` dù có đủ trang vẫn chỉ chọn một phía (0,5). `hybrid` khắc phục đáng kể điểm mù của `graph` (tăng 72% → 86%, cứu `q13`/`q14` từ 0,0 → 1,0).
2. **Gold-page recall có giải thích accuracy không?** **Không hoàn toàn.** Điển hình rõ nhất là `wiki`: đạt **98% gold-page recall** (cao nhất) nhưng accuracy chỉ **60%**, vì quá trình tóm tắt ≤ 10 fact/trang là nén có mất mát — làm rơi chi tiết cụ thể ở `q04` (arrangement combo), `q08` (Leaflet < 1.3.4), `q15` (1500 world units), `q21` (danh sách 5 ngôn ngữ không hỗ trợ), `q22` (`getAggregateInfo()`). Ngoài ra `graph`/`hybrid` đạt recall 1,0 nhưng vẫn đạt 0,0 ở `q03` và `q17` do `textualize()` chỉ lấy 1 chunk BM25 tốt nhất mỗi trang (bỏ sót mục thứ hai trên cùng trang) và 40 dòng graph fact làm loãng ngữ cảnh khiến model chọn từ chối trả lời.
3. **Điểm hoà vốn (break-even):** Chi phí index một lần: `wiki` = \$0.0328, `graph` = \$0.0307.
   - **So với `flat` (\$0.000133/câu):** `wiki` tốn \$0.000143/câu (+0.000010/câu) và `graph` tốn \$0.000285/câu (+0.000152/câu) do nhiều input token hơn. Vì cả hai đều **đắt hơn trên từng câu hỏi**, chúng **không bao giờ hoà vốn** về chi phí truy vấn so với `flat`.
   - **So với `agentic` (\$0.000258/câu):** `wiki` tiết kiệm \$0.000115/câu → hoà vốn chi phí index sau `0.0328 / 0.000115 ≈ 286` câu hỏi, nhưng phải đánh đổi giảm 36 điểm % accuracy; `graph` vẫn đắt hơn `agentic` mỗi câu nên cũng không hoà vốn.
4. **Kiểm tra tay 5 câu của judge & thiên lệch cùng model:** Kiểm tra 5 cặp (`wiki/q11`, `flat/q11`, `agentic/q07`, `graph/q03`, `closed_book/q03`): **đồng ý 4/5 (80%)**. Bất đồng xảy ra ở `closed_book/q03`: câu trả lời chỉ đoán tên layout là `"Force-Directed"` và dùng từ `"organic"` như tính từ mô tả phân bố đồ thị chứ không nêu đúng tên layout `"organic"`, nhưng judge vẫn chấm 1,0 (nên là 0,5). Khi judge dùng cùng model với generator dễ gặp thiên lệch tự ưu tiên văn phong của chính mình (self-preference) và thiên lệch độ dài (verbosity bias; Zheng et al. 2023, Panickssery et al. 2024).
5. **Ý nghĩa thống kê (Bootstrap 95% CI, 1.000 lần lấy mẫu lại từ 25 câu):**
   - `agentic − flat`: +2,0pp, 95% CI `[-4,0; +10,0]pp` (chứa 0 → **chưa có ý nghĩa thống kê**).
   - `flat − hybrid`: +8,0pp, 95% CI `[-4,0; +22,0]pp` (chứa 0 → chưa đủ bằng chứng).
   - `flat − graph`: +22,0pp, 95% CI `[+8,0; +36,0]pp` (**có ý nghĩa**).
   - `flat − wiki`: +34,0pp, 95% CI `[+16,0; +54,0]pp` (**có ý nghĩa**).
   - `hybrid − graph`: +14,0pp, 95% CI `[+4,0; +26,0]pp` (**có ý nghĩa**).
   - `flat − closed_book`: +60,0pp, 95% CI `[+44,0; +74,0]pp` (**có ý nghĩa**).

**Giới hạn của kết quả:** Cỡ mẫu nhỏ (25 câu; đặc biệt `conflict` chỉ có n=1, `aggregation` và `unanswerable` có n=2), đo trên một lần chạy duy nhất, judge dùng cùng họ model với generator, giá token cấu hình trong `.env` (`0.10 / 0.40` USD/1M) mang tính tham khảo cho phân khúc Flash-Lite, và 34 lượt cuối chuyển sang `gemini-flash-lite-latest` cùng phân khúc do giới hạn RPD miễn phí.

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn **flat RAG với heading-chunking + BM25 (kết hợp nhánh agentic cho câu phức tạp)** vì đạt accuracy cao nhất với chi phí thấp nhất."*

Trên tài liệu SDK giàu tên hàm/option, `flat` đã đạt **94%** accuracy với chỉ 1 lời gọi LLM (~1.051 input token, \$0.00013/câu, 0 chi phí index), và chênh lệch +2pp của `agentic` (96%, gấp đôi chi phí/độ trễ) chưa có ý nghĩa thống kê trên 25 câu. `graph` (72%) và `hybrid` (86%) chưa chứng minh được lợi thế trên corpus này vì tiêu tốn ~2,6× input token mà không vượt `flat` ở bất kỳ nhóm câu hỏi nào. Tuy vậy, pipeline `compile_wiki` vẫn rất đáng chạy định kỳ trong CI/CD như một công cụ **kiểm tra mâu thuẫn tài liệu (doc linting)** — như cách nó là hệ thống duy nhất phát hiện mâu thuẫn PDF ở `q11` — thay vì dùng bản tóm tắt để thay thế văn bản gốc lúc trả lời.
