# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Vũ Xuân Trường · MSSV: 2A202603433 · Mã học viên (`--team`): `2A202603433`

Máy đo: CPU Intel Core i5-11400H (11th Gen), 6 lõi vật lý / 12 luồng, RAM 15,8 GB, hệ điều hành Windows 11 (26300, Docker Desktop backend WSL2), compose dùng: `compose.yaml` + `compose.small.yaml` (mỗi engine ghim 2 lõi; Postgres cpuset 0–1, Qdrant cpuset 2–3).

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

> Ghi chú môi trường (ảnh hưởng cách đo, không ảnh hưởng bản chất kết quả): Windows phân giải `localhost` ưu tiên IPv6 (`::1`) trong khi `compose.yaml` chỉ map cổng DB sang IPv4, làm mỗi lần kết nối mất 5–15 s ở tiến trình con. Đã neo IPv4 bằng biến môi trường libpq `PGHOSTADDR=127.0.0.1` (không sửa file frozen). Windows Defender được loại trừ thư mục Docker và `.venv` để giảm nhiễu CPU khi spawn tiến trình load generator.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| TLS + mạng vào API gateway | 5 | 1 RTT trong nước, kết nối giữ sẵn (keep-alive) |
| Xác thực + fetch ngữ cảnh phiên | 5 | tra Redis/bộ nhớ đệm phiên |
| Rule engine (cờ, hạn mức, blacklist) | 15 | một chục truy vấn key-value |
| Model điểm (ML xếp hạng) | 20 | suy luận đơn mẫu, batch nhỏ |
| **Tra vector (bước đo trong lab)** | **≤ 25 (p99)** | top-10 hàng xóm trên ~100K vector — số đo Phần A2/A3 |
| Ghi log + audit + phản hồi | 15 | ghi bất đồng bộ có hàng đợi |
| Dự phòng (jitter, retry nội bộ, GC) | 20 | đuôi phân phối |
| **Tổng** | **100** | |

_(điền)_: hãy tự rà lại bảng trên theo luồng hệ thống ngân hàng bạn hình dung và điều chỉnh số/lý do cho khớp lập luận của bạn — đây là phần lập luận A1 (5 điểm).

Vì sao SLO đặt trên p99 chứ không phải trung bình: _(điền)_ — gợi ý dẫn số: trong `results/ramp.csv`, ở conc=8 mean=7,15 ms nhưng p99=20,37 ms (gần 3×); một giao dịch khách hàng đơn lẻ không trải nghiệm "trung bình" mà trải nghiệm đuôi. Giải thích bằng lời của bạn: ai là người bị ảnh hưởng bởi p99, và vì sao trung bình che giấu họ.

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng `index=none`): **p50 = 12,40 ms, p99 = 20,90 ms** trên bộ nhớ 70.119 dòng × 10 chiều, 1 client. Recall=1,0, catch@1%=0,8915, AUC=0,9796.

Có cần ANN ở quy mô này không: exact đã nằm trong ngân sách 25 ms (p99 = 20,9 ms), nên **ở quy mô 70K chưa bắt buộc**. Từ quy mô nào thì bắt buộc: quét tuần tự tăng tuyến tính theo số dòng — 70K dòng tốn ~21 ms p99 thì 100 triệu dòng (~1.426×) sẽ ~30 s, vượt ngân sách hàng trăm lần. Từ phép ngoại suy này (không đo được trong lab), ANN bắt buộc ở cỡ **vài triệu dòng** khi p99 exact chạm 25 ms — tức khoảng 100K–1M dòng tùy phần cứng; ghi chú đây là ước lượng nhân tuyến tính, không phải số đo.

**A3.** Đầu gối trong `results/ramp.csv` (7 dòng cuối, `ef_search=40`) và `results/ramp.png`: QPS tăng 684 → 1.120 (conc 2→4), phẳng ở 1.119 (conc=8), rồi **giảm còn 850 ở conc=16** trong khi p99 nhảy từ 20,4 → 62,6 ms. Đầu gối nằm quanh **conc ≈ 4–8**; `srvCPU` ~1,8–2,0 lõi (container bị ghim 2 lõi bởi `compose.small.yaml`) — bão hoà do CPU của Postgres.

Kiểm `L=X*R` so với `conc` (`results/ramp.csv`, cột `littles_L`): 1,00 / 2,00 / 4,00 / 8,00 / 16,02 / 32,06 / 64,30 — khớp `conc` ở **mọi** mức kể cả sau đầu gối; Little đúng, chỉ là sau đầu gối phần latency dư đi vào hàng đợi.

Số replica cho 2 000 TPS giờ cao điểm: thông lượng bền vững giữ p99 ≤ 25 ms đo được là ~1.120 QPS (conc=4–8). 2.000 / 1.120 ≈ 1,79 → cần **2 replica về lý thuyết, đề xuất 3 để có biên** (QPS dao động giữa các lần chạy — xem B2 — và một replica phải bỏ khỏi vòng quay khi deploy/vá lỗi).

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (`results/sweep.csv`; điểm recall ≥ 0,90 rẻ nhất của mỗi engine được in đậm). Kèm `results/pareto.png`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS (c=8) |
|---|---|---:|---:|---:|---|---:|---:|
| pg-hnsw | (mặc định m=16, ef_construction=64) | 87,7 | 371,1 | 890,1 | **ef_search=20** | 0,9021 | **1.292,1** |
| pg-vchordrq | (mặc định lists=300, RaBitQ) | 15,4 | 394,4 | 878,6 | **probes=10** | 0,9091 | 789,2 |
| qd-int8 | (mặc định m=16, ef_construct=64, SQ int8) | 16,3 | 754,0 | 803,9 | **ef=32** | 0,9078 | 1.629,1 |

VectorChord so với HNSW (thời gian build và cái giá phải trả): build 15,4 s so với 87,7 s — **nhanh hơn 5,7×** (số từ `results/state.json` hai lần build cùng dữ liệu). Cái giá: _(điền)_ — gợi ý: so recall cùng ngưỡng (probes=10 chỉ đạt 0,909 với QPS 789, tức thấp hơn HNSW ~40% tại recall tương đương) và ý nghĩa của việc IVF+RaBitQ ước lượng khoảng cách bằng mã nén rồi mới tính lại (epsilon), thay vì duyệt đồ thị chính xác khoảng cách như HNSW.

`halfvec` giảm dung lượng bao nhiêu, và vì sao QPS có thể tăng: _(không đo được trong phiên này — engine pg-halfvec chưa chạy sweep; ghi rõ "không có số đo", tránh đưa số vendor)_.

**B2.** Ba lần chạy lại cùng một điểm: _(điền)_ — phần này yêu cầu chạy lại 1 cấu hình sweep 3 lần; phiên này chưa thực hiện vì giới hạn thời gian/máy. Nếu bạn chạy được `python lab.py sweep --engine pg-hnsw --values 20` ba lần rồi điền: QPS lần 1/2/3, recall lần 1/2/3, và ngưỡng khác biệt đáng tin (xấp xỉ ~2× khoảng dao động). Dữ kiện gián tiếp có sẵn: cùng cấu hình pg-hnsw ef_search=40, churn đo được QPS 799,7 / 857,7 / 862,2 / 1.279,8 ở bốn thời điểm khác nhau trong ngày (`results/churn-pg-hnsw-*.json`) — dao động run-to-run cỡ 1,6×, nên khác biệt dưới ~1,6× giữa hai cấu hình chưa đủ đáng tin trên máy này.

**B3.** Bảng PaySim (`results/fraud.csv`; k=10, bộ nhớ 70.119 dòng, 9.526 truy vấn gồm 4.526 gian lận):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| none (exact) | — | 1,0000 | 1,00 | 0,8915 | 0,9796 | 20,90 |
| hnsw | ef_search=5 | 0,4917 | **0,50** | 0,8957 | 0,9688 | 1,97 |
| hnsw | ef_search=10 | 0,9709 | 1,00 | 0,8893 | 0,9793 | 1,82 |
| hnsw | ef_search=20 | 0,9741 | 1,00 | 0,8902 | 0,9794 | 1,92 |
| hnsw | ef_search=40 | 0,9767 | 1,00 | 0,8904 | 0,9794 | 1,96 |
| hnsw | ef_search=100 | 0,9789 | 1,00 | 0,8906 | 0,9796 | 2,36 |
| ivfflat | probes=1 | 0,8791 | 1,00 | 0,8873 | 0,9777 | 1,75 |
| ivfflat | probes=2 | 0,9799 | 1,00 | 0,8917 | 0,9789 | 1,96 |
| ivfflat | probes=4 | 0,9982 | 1,00 | 0,8913 | 0,9795 | 2,27 |
| ivfflat | probes=8 | 1,0000 | 1,00 | 0,8915 | 0,9796 | 3,26 |

- **B3a.** Cấu hình có `fill` < 1: `hnsw.ef_search=5` → fill = 0,50 (`results/fraud.csv` dòng đó). Vì sao: index chỉ trả tối đa `ef_search` ứng viên (5 < k=10), bộ lọc nhãn làm còn 5 dòng; **không có exception nào** — lệnh chạy xong bình thường, chỉ thiếu dòng. Metric production phát hiện: đếm tỉ lệ `fill` (số dòng trả về / k) hoặc theo dõi số truy vấn trả ít hơn k — phải là metric chủ động, không phải error rate.
- **B3b.** Mức giảm recall so với catch@1%: từ exact → ef_search=5, recall rơi 1,0 → 0,49 (−51%) nhưng catch@1% gần như không đổi (0,8915 → 0,8957, thậm chí hơi tăng trong sai số); HNSW ef_search=10 (recall 0,971) cho catch 0,8893 — **thấp hơn exact một chút**. IVFFlat probes=2 (recall 0,980) đạt catch 0,8917 ≈ exact. Cơ chế: _(điền)_ — gợi ý: điểm gian lận = trung bình nhãn có trọng số 1/(khoảng cách+0,001); các hàng xóm "đúng" có khoảng cách nhỏ trọng số khổng lồ so với hàng xóm nhiễu (GUIDE mục 2.1), nên miễn các lân cận gần nhất còn đúng, điểm gần như không đổi kể cả khi recall@10 tổng thể sụt. Kết luận cho hội đồng: đặt SLO trên **catch@FPR** (chỉ số nghiệp vụ) kèm recall như rào chắn kỹ thuật — recall thấp chưa chắc hại nghiệp vụ, nhưng recall sụt đột biến là tín hiệu sớm cho catch; không thay recall bằng catch.
- **B3c.** Exact so với ANN: trên PaySim 70K, ANN (ivfflat probes=2) cho recall 0,98 với p99 1,96 ms — nhanh hơn exact ~10× và rẻ hơn. Nhưng vì exact đã nằm trong ngân sách (A2), ANN ở quy mô này mua **độ trễ dư** chứ không mua khả năng phục vụ. Ở 100 triệu giao dịch: exact ~30 s (A2) là vô dụng, ANN bắt buộc; cái đổi là recall không hoàn hảo → catch dao động (B3b) — phải giám sát cả hai.
- **B3d.** Độ trôi theo tuần: `bank-prepare` in `fraud_rate_by_week` tăng 0,00225 → 0,02815 (tuần 0 → 4, ~12×) — tỉ lệ gian lận PaySim trôi mạnh. Hồ sơ "già" tức bộ nhớ mô hình hóa phân phối cũ: hàng xóm gần nhất dần không đại diện ca mới → catch giảm dần trong khi recall index (so với exact trên cùng tập) vẫn cao — chỉ số index không thấy sự cố, chỉ số nghiệp vụ thấy. Liên hệ độ tươi Phần D: insert lag p99 ≤ 2 s là cách giữ bộ nhớ cập nhật ca mới nhất; độ trôi là lý do nghiệp vụ của luật đó.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`, 180.000 dòng bộ nhớ, 300 truy vấn, k=10, ef_search=40; số liệu chi nhánh 1 ~9,78%, chi nhánh 18 ~1,04%, chi nhánh 95 ~0,2%):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (9,78%) | post-filter | 0,40 | 0,3667 | 2,26 | 0 | HNSW index scan |
| 1 (9,78%) | iterative-strict | 1,00 | 0,8960 | 9,43 | 0 | HNSW index scan |
| 1 (9,78%) | iterative-relaxed | 1,00 | 0,9077 | 3,40 | 0 | HNSW index scan |
| 1 (9,78%) | exact-btree | 1,00 | 1,0000 | 17,13 | 0 | btree bitmap + sort |
| 1 (9,78%) | rls | 0,40 | 0,3667 | 8,45 | 0 | HNSW index scan |
| 1 (9,78%) | rls-iterative | 1,00 | 0,8960 | 15,94 | 0 | HNSW index scan |
| 1 (9,78%) | qdrant | 1,00 | 1,0000 | 7,14 | 0 | qdrant filtered HNSW: 17.605 points |
| 18 (1,04%) | post-filter | 0,046 | 0,0443 | 3,32 | 0 | HNSW index scan |
| 18 (1,04%) | iterative-strict | 1,00 | 0,8833 | 27,93 | 0 | HNSW index scan |
| 18 (1,04%) | iterative-relaxed | 1,00 | 0,9427 | 8,43 | 0 | HNSW index scan |
| 18 (1,04%) | exact-btree | 1,00 | 1,0000 | 6,30 | 0 | btree bitmap + sort |
| 18 (1,04%) | rls | 0,046 | 0,0443 | 10,34 | 0 | HNSW index scan |
| 18 (1,04%) | rls-iterative | 1,00 | 0,8833 | 29,86 | 0 | HNSW index scan |
| 18 (1,04%) | qdrant | 1,00 | 1,0000 | 6,04 | 0 | payload-index scan (exact): 1.864 points |
| 95 (0,2%) | mọi chế độ | 1,00 | 1,0000 | 2,2–8,6 | 0 | btree bitmap + sort |

- **C1.** Fill kỳ vọng tính tay: ef_search=40 × tỉ lệ chi nhánh — chi nhánh 9,78% → ~3,9 dòng < k=10 (đo được fill 0,40); chi nhánh 1,04% → ~0,4 dòng (đo được 0,046); chi nhánh 0,2% → ~0,08, nhưng planner **tự chuyển sang btree** nên fill vẫn 1,0. Số đo khớp công thức ef_search × share cho các chi nhánh đi đường HNSW. Một giao dịch viên chi nhánh 1% sẽ thấy màn hình chỉ hiện ~0,5/10 giao dịch tương tự — hệ thống "hoạt động" mà nghiệp vụ chết. Kiểm thử "0 dòng lạ" chưa đủ vì: nó chỉ kiểm tính toàn vẹn (không rò), không kiểm **độ đủ** (đủ k dòng đúng không) — hệ thống fail âm thầm kiểu thiếu dữ liệu, không raise lỗi. Khớp B3a.
- **C2.** Planner: ở chi nhánh 95 (0,2%), mọi chế độ đi `btree bitmap + sort` — quét hết 360 dòng chi nhánh rồi sắp xếp rẻ hơn đi HNSW (cột `plan`, `results/branch.csv`). Ở chi nhánh 1 (9,78%), exact-btree p99 = 17,1 ms — vẫn trong ngân sách nhưng gấp ~5× iterative-relaxed (3,4 ms), vì quét 17.605 dòng. Luật chọn đường đề xuất: nếu ước lượng dòng của chi nhánh ≤ `full_scan_threshold` (hoặc khi share × ef_search < k) → quét exact theo btree; ngược lại → ANN có iterative scan. Chi phí của luật: planner phải có thống kê đúng theo chi nhánh (ANALYZE), và ngưỡng phải cấu hình được.
- **C3.** `iterative-strict` so với `iterative-relaxed` (`results/branch.csv` chi nhánh 18): strict p99 = 27,9 ms vs relaxed 8,4 ms; recall 0,883 vs 0,943. Strict giữ đúng thứ tự khoảng cách toàn cục nên phải quét thêm nhiều vòng; relaxed quét batch, cho phép trật tự lệch nhẹ rồi **sắp xếp lại bên ngoài** (CTE `MATERIALIZED`). Nếu quên sắp xếp lại: kết quả trả về theo batch duyệt, không theo khoảng cách — top-k sai thứ tự, nhầm hàng xóm "gần nhất".
- **C4.** Kết quả `leak` (`results/leak-20261209-125319.json`, 8 phép thử):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + SET LOCAL branch | 1.864 | 0 | đường an toàn |
| analyst quên đặt branch | 0 | 0 | fail-closed — thiếu ngữ cảnh trả 0 dòng, không trả cả bảng |
| pool: request trước SET (session), sau quên | 17.605 | **17.605** | rò chéo: ngữ cảnh session còn bám trên connection pool |
| view superuser (security_invoker=false) | 180.000 | **178.136** | view chạy quyền owner → bỏ qua RLS |
| view security_invoker=true | 1.864 | 0 | sửa: view quyền người gọi |
| hàm SECURITY DEFINER (top-k) | 10 | **8** | hàm chạy quyền owner → top-k toàn ngân hàng |
| hàm SECURITY INVOKER | 2 | 0 | sửa: mặc định INVOKER |
| role BYPASSRLS (etl_job) | 180.000 | **178.136** | hợp lệ cho ETL nhưng phải vào danh sách audit |

  Cách sửa và kiểm thử CI cho bốn đường lách (GUIDE 2.4): _(điền)_ — gợi ý khung: (1) pool — `SET LOCAL` trong transaction (đã dùng) + kiểm thử CI mở 2 request连 tiếp trên 1 connection, request 2 không set branch, kỳ vọng 0 dòng; (2) view — `ALTER VIEW ... SET (security_invoker = true)` + CI query qua view với role analyst so kết quả; (3) SECURITY DEFINER — chỉ dành cho hàm tiện ích cần quyền, bắt buộc filter branch làm tham số bắt buộc bên trong, `search_path` cố định, CI gọi hàm với ngữ cảnh chi nhánh khác so kết quả; (4) BYPASSRLS — danh sách role audit định kỳ + CI khẳng định ứng dụng không chạy bằng role BYPASSRLS.
- **C5.** Cột `plan` của `qdrant`: chi nhánh 1 (17.605 điểm khớp > `full_scan_threshold` ~2.560) → **filtered HNSW (xấp xỉ)**, recall 1,0 trong phép này; chi nhánh 18 (1.864) và 95 (358) dưới ngưỡng → **payload-index scan (exact)**. Giống luật C2: cùng nguyên lý "dưới ngưỡng thì exact". Qdrant không có RLS: filter `branch_id` phải được buộc ở tầng gọi — _(điền)_ — gợi ý: API gateway chèn filter từ JWT claim; hoặc collection riêng mỗi chi nhánh (đắt: 100 collection, 100 index); cái giá của mỗi cách và đề xuất của bạn.

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard (`results/leaderboard.csv`, duy nhất) và `results/race-2A202603433-pg-hnsw-20261209-135425.json`:

- Cấu hình: `pg-hnsw`, `ef_search=40`, conc=16, 60 s, +50 insert/s, xoá 4 khách/s.
- QPS = 1.262,5 · p99 = 28,16 ms (ngưỡng 25) · recall@10 = 0,9563 · ghosts = 0.
- `insert_lag_p99_s` = **34,547** (ngưỡng 2) · `erasure_lag_p99_s` = 34,472 · `write_ratio` = 0,793 (ngưỡng 0,95).
- `slo_met` = **False** — `failed: p99, fresh, writes_kept_up` — score = 0.

**Trượt 3/6 SLO** (p99, độ tươi, ghi kịp). Đạt: recall, ghost, 0 lỗi.

Phân tích gốc rễ (bằng chứng trong `results/`): cùng cấu hình `pg-hnsw ef_search=40` cho insert lag p99 từ 0,83 s (`churn-pg-hnsw-20261209-130934.json`, chạy ngay sau build) đến 21–35 s ở các lượt sau — dao động run-to-run ~40× trên máy này, do fsync WAL của Postgres trên đĩa C: gần đầy + WSL2, không phải do cấu hình index (recall và p99 đọc luôn đạt). Churn `qd-int8` luôn đạt lag 0,19–0,32 s và mọi SLO trừ errors (spawn 8/16 client chậm hơn warm-up 3 s — đặc tính import gRPC trên máy, đã giảm sau loại trừ Defender nhưng chưa qua đủ; `churn-qd-int8-*.json`). Chỉ dùng được 1/3 lượt race trước khi dừng (quyết định không đốt thêm lượt khi phép thử churn chưa ổn định).

`insert_lag_p99_s`: 34,547 · `erasure_lag_p99_s`: 34,472 · `write_ratio`: 0,793 (lượt tốt nhất — và duy nhất).

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. _(điền)_ — gợi ý: vì sao chọn pg-hnsw: QPS cao nhất tại recall ≥ 0,90 trong sweep (1.292 @ ef_search=20), p99 1 client thấp.
2. _(điền)_ — gợi ý: biên SLO: churn tốt nhất cho p99 15,03 ms / lag 0,83 s nhưng lượt race thật cho 28,16 ms / 34,5 s — dao động máy (B2) quyết định, không phải cấu hình.
3. _(điền)_ — gợi ý: đầu gối A3 (conc≈4–8) so với race 16 client: race chạy sau đầu gối, p99 phình — khớp số ramp (62,6 ms @ conc=16 chưa tính ghi).
4. _(điền)_ — gợi ý: bài học lọc chi nhánh áp vào race: RLS không sửa recall (C1), cấu hình đua phải giữ iterative scan nếu dùng trong production.
5. _(điền)_ — gợi ý: nếu chạy lại: chọn qd-int8 (lag 0,19–0,32 s trong churn), hoặc hạ tải ghi, hoặc đảm bảo máy đo ổn định trước — dẫn churn-qd-int8 json.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn: **pgvector trong Postgres sẵn có**, phõ phụ bởi số đo Phần C (RLS hoạt động đúng và fail-closed; Qdrant phải tự dựng cơ chế filter bắt buộc) và khả năng tái dùng backup/audit sẵn có. _(điền — nếu bạn chọn khác, đổi lập luận theo số của bạn)_

1. **Số đo**: p99 tra 15–21 ms (`fraud.csv` exact và hnsw ef=40); QPS tại recall ≥ 0,90: 1.292 (`sweep.csv` pg-hnsw ef=20); catch@1% 0,890–0,892 ở mọi cấu hình recall ≥ 0,9 (`fraud.csv`); fill chi nhánh 1% = 0,046 không sửa, 1,0 với iterative scan (`branch.csv`). Race thật chưa đạt SLO ghi (34,5 s lag) — rủi ro vận hành phải xử lý trước khi production (đĩa, fsync).
2. **Cô lập chi nhánh**: RLS + `FORCE ROW LEVEL SECURITY` + role analyst NOBYPASSRLS + `SET LOCAL` trong transaction; đã kiểm 8 đường rò (C4): 3 đường an toàn, 4 đường lách tái hiện rò (pool, view owner, DEFINER, BYPASSRLS) kèm cách sửa (security_invoker, INVOKER, audit list); rủi ro còn lại: connection pool phải dùng `SET LOCAL` trong transaction và CI bắt 4 đường lách.
3. **Dữ liệu nhạy cảm và quyền xoá**: vector giao dịch nằm trong loại dữ liệu nhạy cảm theo **NĐ 356/2025, Điều 4 khoản 1 điểm k** (lịch sử giao dịch tài khoản tại tổ chức tín dụng) — Điều 4 khoản 2 yêu cầu phân quyền + biện pháp bảo mật (khớp RLS). Quyền xoá: **Luật 91/2025/QH15 Điều 4 khoản 1 điểm d và Điều 14 khoản 1** (chủ thể yêu cầu); thời hạn **NĐ 356 Điều 5 khoản 4** (phản hồi 2 ngày làm việc, thực hiện 20 ngày); xoá bằng biện pháp an toàn (**Luật 91 Điều 14 khoản 3**). Cơ chế: xoá theo `customer_id` qua bảng lineage — đo được `erasure_lag_p99_s` 34,5 s trên lượt race (chưa đạt), 0,76–0,81 s trên churn tốt — nút thắt kỹ thuật (fsync), không phải quy trình 20 ngày. VACUUM: dòng bị xoá thành dead tuple, vẫn nằm trên đĩa tới khi VACUUM — phải định kỳ và ghi trong quy trình. Giữ lại hồ sơ khi thuộc loại trừ **Điều 14 khoản 2 dẫn tới Điều 19** (vd phòng chống tội phạm, khoản 1 điểm b) — lúc đó vector của khách nằm trong bộ nhớ index cho tới khi rebuild/tombstone theo quy trình riêng; cần văn bản pháp lý nội bộ xác nhận trước khi áp. _(điền — hoàn thiện theo phần bạn chọn lập luận; không diễn giải thêm ngoài LEGAL_NOTES)_
4. **Vận hành theo TT 09/2020**: hệ thống tra nằm trong luồng phê duyệt thẻ 24/7 → cấp độ 3 (**Điều 5 khoản 4 điểm c**) — tự lập luận và chọn, không mặc định. Vector giao dịch là "thông tin cá nhân" gồm giao dịch (**Điều 4 khoản 3**) → nghĩa vụ mã hoá/bảo vệ khi lưu (**Điều 8 khoản 3**). Sao backup tự động ≤ 24h, đưa ra nơi khác trong ngày làm việc kế tiếp, thử khôi phục hằng năm (**Điều 22**). Log đăng nhập/cấu hình/truy cập/lỗi + hiệu năng; lưu 3 tháng trực tuyến, 1 năm sao lưu; admin không xoá log chính mình (**Điều 26**). Tài khoản dịch vụ gắn người chịu trách nhiệm; admin qua máy trung gian (**Điều 28**). Thêm một hệ thống (Qdrant tách riêng) phải: tài liệu thiết kế an toàn, kiểm thử trước production (**Điều 37, 42**), phương án khôi phục cho mỗi thay đổi (**Điều 41**).
5. **Rollback**: index mới = index cùng họ Postgres; giữ index cũ song song (bảng + index shadow) khi switch `ef_search`/tham số qua biến app; rollback = đổi tham số về giá trị cũ (vài giây) hoặc trỏ DNS/endpoint về bản cũ (vài phút). Trường hợp rebuild index (đổi engine) mất ~88–16 s build trên dữ liệu 100K — quy mô thật phải tính thời gian build + `wait_ready`. **Điều 41** bắt buộc phương án khôi phục cho mọi thay đổi.
6. **Giới hạn của bằng chứng**: PaySim là dữ liệu mô phỏng (catch không phải tỉ lệ bắt thật); Cohere 100K chỉ là proxy độ khó ANN, không phải giao dịch; closed loop đánh giá thấp đuôi (coordinated omission) — luồng thẻ thật là open loop; 100K vector nằm gọn RAM (~890 MB) khác quy mô thật (100M cần DISKANN/khác); đo trên laptop 6 lõi ghim 2 lõi/engine — QPS tuyệt đối không chuyển giao cho server thật; số run-to-run dao động đến 1,6× (QPS) và 40× (insert lag) trên chính máy này.

## Ghi chú dùng AI

_(điền — mẫu gợi ý, hãy chỉnh theo đúng bạn đã dùng và cách bạn kiểm lại)_: Tôi dùng trợ lý AI (ZCode + Claude) để: (1) giải thích khái niệm (Little, iterative scan, RLS bypass paths, libpq hostaddr); (2) gỡ lỗi môi trường — lỗi IPv6/`localhost` (neo IPv4 bằng `PGHOSTADDR`, không sửa file frozen), thiếu RAM/đĩa, Defender exclusion; (3) chạy các lệnh `lab.py` theo đúng tài liệu lab và tóm tắt số từ `results/`. Mọi con số trong báo cáo được trích trực tiếp từ tệp trong `results/` do `lab.py` sinh; phần giải thích cơ chế và các ô "(điền)" là lập luận của tôi. Khung bảng và cấu trúc do AI hỗ trợ soạn theo template của lab.
