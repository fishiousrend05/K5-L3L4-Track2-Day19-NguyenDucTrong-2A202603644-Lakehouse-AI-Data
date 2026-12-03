# Báo cáo cá nhân — Lab 19

Đổi tên thành MSSV_HoTen.md. Thay hướng dẫn bằng phần trình bày của bạn; không dùng AI viết thay báo cáo hoặc tạo kết quả.

## 1. Thông tin

- Họ và tên: Nguyễn Đức Trọng
- MSSV:2A202603644
- Lớp:L3A
- Repo bài nộp:https://github.com/fishiousrend05/K5-L3L4-Track2-Day19-NguyenDucTrong-2A202603644-Lakehouse-AI-Data
- Commit được nộp: feat: finalize
- Python, hệ điều hành và phiên bản dependency thực tế:
Python 3.11.9, Windows 11, numpy 2.0.2, pytest 8.4.2.
## 2. Tóm tắt cách làm

-hoàn thiện TODO 1–7 trong lab/src/template.py, đạt CP1–CP5 và S1.
Bốn kỹ thuật chínhu:
Run manifest: ghi ra file JSON số snapshot đang dùng, kèm model, dimension, prompt, index. Sau này đọc file đó là biết chính xác lúc ấy hệ thống dùng dữ liệu nào.
Time travel: read_rows(snapshot_id=...) đọc lại phiên bản cũ nhưng không đổi con trỏ snapshot hiện tại.
Xóa logic và xóa vật lý: logical_delete chỉ ẩn dòng ở snapshot mới. Phải chạy expire_snapshots rồi remove_orphan_files thì file mới bị xóa khỏi đĩa.
Re-embed theo hash: khóa (chunk_hash, model_id, dimension) có rồi thì bỏ qua, chưa có mới gọi embed.
Phân vùng (M5): dùng bucket theo depot và truncate theo region để bỏ qua file trước khi đọc.
Giới hạn mô phỏng, bắt buộc phải có:
Engine dùng JSON/JSONL, không phải bảng Iceberg thật; DuckDB hay Spark không mở được.
Embedder sinh vector từ hash, không có ý nghĩa ngữ nghĩa như model Qwen thật.
File puffin/dv-*.json chỉ là JSON mô phỏng deletion vector, không phải file Puffin chuẩn.
## 3. Kết quả và bằng chứng

Dẫn đến code `../../lab/src/template.py` và log đã tạo trong `../../lab/results`. Không thay hướng dẫn bằng số mẫu của đề nếu chưa chạy ra kết quả đó.

### M1 — Time Travel và Run Manifest

Kết quả: 2/2 test đạt. run_manifest.json ghim snapshot_id = 1001 (đây là snap_v1). Đọc snap_v1 thì chunk CHUNK-COD-01A ghi phí COD 1.5%; đọc bản mới nhất thì ghi 2.0%. Sau khi đọc bản cũ, current_snapshot_id vẫn là snap_v2.
Bằng chứng thêm: ../../lab/results/run_manifest.json.
Ý giải thích:
Tình huống: trợ lý trả lời sai chính sách COD, cần biết hôm đó nó đã đọc dữ liệu nào.
Manifest cho biết snapshot nào, model nào, dimension bao nhiêu, nên tái hiện lại được.
Vì sao đọc bản cũ không làm bảng quay lại: hàm đọc không ghi metadata mới. Muốn quay lại thật phải gọi rollback_to_snapshot, và lệnh đó tạo một commit riêng

### M2 — Direct Path và Catalog

Kết quả: 1/1 test đạt. Đọc trực tiếp qua DirectPathTableReader được 8 dòng; write_rows bị chặn bằng PermissionError. Ghi qua catalog thì bảng có 9 dòng và snapshot mới lớn hơn snapshot cũ.
Ý giải thích: đọc thẳng file metadata thì chỉ đọc được. Muốn ghi phải đi qua catalog, vì catalog giữ con trỏ tới metadata mới nhất. Mỗi lần commit, catalog kiểm tra phiên bản trước (compare-and-swap) rồi mới thay file bằng os.replace, nhờ vậy hai người cùng ghi không ghi đè lên nhau.

### M3 — Delete-But-Still-There

Pha	Bản mới nhất có chunk?	Đọc được snapshot cũ?	File còn trên đĩa?
Sau logical_delete	Không	Có	Có
Sau expire_snapshots(keep_last=1)	Không	Không (KeyError)	Có
Sau remove_orphan_files()	Không	Không	Không
Kết quả: 2/2 test đạt; removed_orphan_files có ít nhất 1 file.
Ý giải thích: mỗi bước chỉ gỡ một lớp tham chiếu. Expire chỉ xóa snapshot khỏi metadata; file chỉ bị xóa khi không còn snapshot nào trỏ tới. Hệ quả thực tế: với yêu cầu xóa vĩnh viễn (dữ liệu khách hàng, chunk bị thu hồi pháp lý), chạy DELETE thôi là chưa đủ

### M4 — Hash-Keyed Incremental Re-Embed

Lượt	Đầu vào	Số lần gọi embed	Tổng số hàng vector
1	corpus v1, 64d	8	8
2	corpus v2, 64d	2	10
3	corpus v2, 128d	8	18
Kết quả: 2/2 test đạt; có cả vector 64d và 128d.
Ý giải thích:
Lượt 2 chỉ gọi 2 lần vì chỉ 2 chunk của POL-COD-01 đổi nội dung, hash đổi theo.
Lượt 3 gọi lại cả 8 lần vì dimension nằm trong khóa, nên khóa 128d chưa tồn tại.
Giữ lại các hàng cũ thì có thể chuyển dần sang 128d và quay lại 64d nếu cần

### M5 — Partition Pruning

Kết quả: 1/1 test đạt. Có 4 file (mỗi bưu cục một file), quét 1 file, bỏ qua 3 file, trả về CHUNK-COD-01A và CHUNK-COD-01B.
Ý giải thích: mỗi file có tóm tắt phân vùng (bucket của depot, 2 ký tự đầu của region) ghi trong manifest. Khi lọc HN-CG và HN, engine loại những file chắc chắn không khớp mà không cần mở ra. Nêu thêm giới hạn: bucket trong lab dùng MD5, không giống hàm bucket thật của Iceberg.

### Stretch S1: v2→v3 (tùy chọn, +5)

Kết quả: 2/2 test stretch đạt, log ở ../../lab/results/pytest-stretch.txt. Sau nâng cấp, bảng có format version 3. Snapshot v2 có 8 dòng, snapshot v3 có 7 dòng (đã xóa CHUNK-SLA-04B), các dòng đều có _row_id, và có file puffin/dv-*.json.
Ý giải thích: ở v3, engine không ghi lại file dữ liệu mà ghi một file phụ liệt kê _row_id bị xóa. So sánh với cách xóa ở v2 trong M3.

## 4. Quyết định kỹ thuật

-M4 Khởi tạo output = list(existing_embeddings) thay vì danh sách rỗng. Đánh đổi: tốn thêm bộ nhớ nhưng chuyển dimension an toàn và rollback được.

-M3  chunk thu hồi trong một commit riêng để quan sát được file vật lý.

## 5. Khó khăn và cách xử lý

của PowerShell 5.1 ghi log dạng UTF-16, nên phải dùng Out-File -Encoding utf8

## 6. Tự đánh giá và sử dụng AI

Đối chiếu từng CP với docs/RUBRIC.md, nêu phần chưa đạt. Ghi công cụ AI, mục đích sử dụng và việc bạn đã tự kiểm chứng.

## 7. Tài liệu tham khảo

Liệt kê nguồn và phần tham khảo, hoặc ghi không dùng nguồn ngoài.
