# Bài làm Ngày 27 · FinOps

Họ tên: Nguyễn Hoàng Văn Tiến Mạnh

Mã sinh viên: 2A202603717

## Bài 1 · Unit economics

1. B tốn $0.0005/call, bằng 1/20 A ($0.0100/call). Mỗi ticket agent giải quyết được tốn $0.6486 ở B, gấp 3,93 lần A ($0.1652). Chuyển người xử lý chiếm $45/$45.40, tức 99,1% tổng phí của B.
2. Hòa vốn ở $0.08509/lần chuyển người. Với phí chuyển là `h`, giải `(3.20 + 8h)/92 = (0.40 + 30h)/70`. Chạy lại với mức phí này cho cùng kết quả $0.04218/ticket giải quyết được.
3. Requests served và số token đo khối lượng xử lý. B có call rẻ hơn nhưng cần 400 call và 30 lần chuyển người để giải quyết 70 ticket. A cần 300 call và 8 lần chuyển người, giải quyết được 92 ticket.

## Bài 2 · Visibility & attribution

1. Trong phần chi phí prod đã gán tenant, acme đứng đầu với $0.1320 (40,8%). Còn $0.0270 (8,3%) thuộc nhóm `(untagged)`. Nếu ít nhất $0.0160 trong nhóm này thuộc lawfirm và acme giữ nguyên, lawfirm có thể bắt kịp hoặc vượt acme.
2. Gateway tự gắn `user_id` từ danh tính đã xác thực (kể cả tài khoản dịch vụ), `feature` từ cấu hình route và `model` từ model thực tế được gọi. Kiểm tra cấu hình route trước khi triển khai để request hợp lệ có đủ tag mà client không phải tự khai. Mẫu hiện có 5,8% chi phí prod thiếu ít nhất một tag bắt buộc.
3. Bắt đầu bằng showback để tenant đối soát phần chi phí đã gán trước khi thu phí. Rủi ro là tenant thấy báo cáo nhưng chưa có động lực giảm mức sử dụng vì chưa chịu phí trực tiếp.

## Bài 3 · Routing & cascade theo Pareto

1. Gate 90% chọn ngưỡng 0,6, giải quyết 90,5% ticket với $0.00199/ticket giải quyết được, tiết kiệm 75,6% so với Sonnet ($0.00819).
2. Với $1.50/lần chuyển người, ngưỡng tối ưu trong cascade tăng lên 1,0. Số ticket chuyển người giảm từ 95 ở ngưỡng 0,6 xuống 17, kéo chi phí mỗi ticket giải quyết được từ $0.15945 xuống $0.03454. Gọi thẳng Sonnet vẫn rẻ hơn ở $0.03413 với cùng 17 ticket chuyển người.
3. Trong dải ngưỡng đã quét với phí chuyển người bằng 0, cascade đắt hơn Sonnet ở 1,0 ($0.00860 so với $0.00819). Cả 1.000 ticket đều trả phí Haiku lẫn Sonnet, còn tỷ lệ giải quyết giống baseline (98,3%).
4. Kiểm trên ticket thực tế đã gắn nhãn theo nhóm độ khó và loại tác vụ. Đo độ tin cậy của confidence, tỷ lệ giải quyết, chi phí chuyển người, p95 latency và p95 TTFT trước khi triển khai.

## Bài 4 · Prompt caching

1. Với Sonnet, hit rate hòa vốn là 20,8% ở TTL 5 phút và 51,3% ở TTL 1 giờ. Chọn 1 giờ khi lượng truy cập lặp sau phút thứ 5 đủ bù phí ghi cao hơn. Nếu TTL 5 phút đạt 80% hit, TTL 1 giờ cần vượt 87,7% hit để rẻ hơn.
2. Order ID đổi ngay đầu prompt làm khóa prefix đổi và cache phải ghi lại với hệ số 1,25× ở TTL 5 phút. Chạy 10 request cho 2 hit khi đưa ID lên đầu (hai ID lặp), so với 9 hit khi đưa phần ổn định lên đầu.
3. Khi hit rate là 80%, output tốn $0.005 trên tổng $0.01004/request, tức 49,8%. Có thể giảm độ dài output bằng định dạng trả lời gọn và kiểm tra lại chất lượng.
4. (Tuỳ chọn) Chưa đo TTFT trên llama.cpp. Mô phỏng offline cho hit rate 90% khi prefix ổn định đứng đầu và 20% khi order ID đứng đầu.

## Bài 5 · Semantic-cache trap

1. Tại ngưỡng 0,85, có 7 hit sai trên 8 hit (87,5%). Ví dụ khách hỏi đơn #48291 có thể nhận trạng thái của đơn #48213 và thấy thông tin của đơn khác.
2. Ngưỡng 0,95 cho 0 hit trên 16 cặp. Nó loại cả hit đúng mà ngưỡng 0,85 giữ được, nên không tiết kiệm lần gọi model nào trên tập này.
3. Entity guard đưa số hit sai từ 7 về 0 tại ngưỡng 0,85, giữ 1 hit đúng. Nó có thể bỏ sót thay đổi phủ định, ngày viết bằng chữ hoặc cách đảo vai trò của hai mã khi tập entity vẫn giống nhau.
4. Nếu chỉ điểm paraphrase tăng, bẫy nhẹ đi vì thêm hit đúng hoặc có thể siết ngưỡng. Nếu điểm near-miss cũng tăng và vẫn chồng lấn với paraphrase, hit sai vẫn có thể xảy ra. Chưa đo Gemini vì môi trường thiếu `GEMINI_API_KEY`.

## Bài 6 · Log sampling

1. Từ 50.000 xuống 8.538 log, giảm 5,86 lần. Có 567 trace thuộc diện giữ toàn bộ, chiếm 5.670 log và đã đủ để mức giảm thấp hơn 10 lần. Policy giữ đủ 98/98 ERROR. Với 1 triệu log/ngày, phí ước tính giảm từ $2.10 còn $0.36/ngày.
2. Cùng một bucket giữ các log cùng cấp của một trace nhất quán. Trace lọt vào mẫu DEBUG cũng có INFO đi kèm để dựng lại luồng xử lý.
3. Head sampling quyết định khi request bắt đầu. Nó có thể bỏ trace cuối cùng vượt 10 giây hoặc tốn hơn $1 vì chưa biết tổng latency và chi phí.
4. Giữ nguyên nhóm trace bắt buộc. Với trace thường, chia mẫu theo feature và cấp quota cố định cho từng nhóm, lấy một phần nhỏ trong quota để giữ đủ cả INFO và DEBUG.

## Bài 7 · Cut-validation gate

1. Haiku-only rẻ nhất ($0.00049/ticket giải quyết được, giảm 94%) nhưng eval 81,8% thấp hơn sàn 90% và giảm 10,2 điểm phần trăm so với baseline, vượt mức cho phép 2 điểm.
2. Scale-to-zero giảm 17% chi phí nhưng p95 TTFT là 8.900 ms (SLO 800 ms) và p95 latency là 9.400 ms (SLO 4.000 ms). Có thể chuyển request sang endpoint dự phòng đang nóng trong lúc replica khởi động. Đo lại p95 và cộng phí fallback để kiểm tra khoản tiết kiệm.
3. Đặt order ID lên đầu làm cost tăng từ $0.00819 lên $0.00910/ticket giải quyết được (+11%). Gate yêu cầu tiết kiệm thực tế để tránh triển khai một cấu hình làm tăng chi phí dù eval và latency vẫn đạt.
4. Gắn gate vào CI trước khi đổi cấu hình router và chạy lại với số liệu canary trước khi mở rộng. Chỉ chủ hệ thống và người phụ trách SLO cùng duyệt ngoại lệ có thời hạn, có lý do và điều kiện rollback. Trong 4 ứng viên, chỉ cascade ngưỡng 0,6 PASS (eval 90,5%, p95 latency 3.900 ms, p95 TTFT 700 ms, giảm 76% chi phí).
