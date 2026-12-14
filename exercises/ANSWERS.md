# Bài làm Ngày 27 · FinOps

Họ tên: Nguyễn Bá Quang
Mã sinh viên: 2A202603555

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. Haiku rẻ hơn 20 lần mỗi call ($0.0005 so với $0.0100), nhưng đắt gấp 3.93 lần mỗi ticket agent giải quyết được ($0.6486 so với $0.1652). B chuyển 30/100 ticket sang người, tốn $45 trong tổng $45.40, tức 99.1%.
2. Gọi chi phí mỗi lần chuyển sang người là `h` USD. Với 100 ticket mỗi cấu hình, A có $3.20 chi phí model và tool, B có $0.40. Giải `(3.20 + 8h)/92 = (0.40 + 30h)/70` được `h ≈ 0.0851` USD mỗi lần. Cao hơn mức này thì A rẻ hơn trên mỗi ticket agent giải quyết được.
3. Request và token đo khối lượng xử lý. Số call có thể tăng vì retry, còn giá mỗi token có thể giảm dù agent giải quyết được ít ticket hơn và cần người xử lý nhiều hơn. Cost per resolved ticket tính toàn bộ chi phí vào kết quả đạt được.

## Bài 2 · Visibility & attribution

1. Trong dữ liệu prod, `acme` đứng đầu nhóm có tenant, $0.1320 (40.8%), tiếp theo là `lawfirm` với $0.1160 (35.8%). Có $0.0270 (8.3%) chưa quy được về tenant. Nếu toàn bộ khoản này thuộc `lawfirm`, tenant đó sẽ lên đầu với $0.1430. Riêng tỷ lệ spend thiếu tag bắt buộc là 5.8%.
2. Gateway lấy `user_id` từ phiên xác thực hoặc định danh service account, `feature` từ route đã đăng ký và `model` từ quyết định của router. Chỉ chuyển tiếp call prod sau khi điền và kiểm tra đủ ba trường, để client hợp lệ không phải tự gửi tag.
3. Bắt đầu bằng showback để các tenant đối soát trước khi tính phí. Rủi ro là các nhóm có thể trì hoãn tối ưu vì báo cáo chưa ảnh hưởng trực tiếp đến ngân sách.

## Bài 3 · Routing & cascade theo Pareto

1. Gate 90% chọn ngưỡng 0.6, đạt resolution 90.5%. Chi phí là $0.00199/ticket giải quyết được so với $0.00819 của Sonnet, tiết kiệm 75.6%.
2. Với $1.50 cho mỗi ticket phải chuyển sang người, ngưỡng tốt nhất trong các điểm cascade đã quét là 1.0, đạt 98.3% với $0.03454/ticket, so với $0.15945 ở ngưỡng 0.6. Số ticket chưa giải quyết giảm từ 95 xuống 17. Gọi thẳng Sonnet vẫn rẻ hơn ở cùng resolution ($0.03413) vì bỏ được call Haiku.
3. Khi chưa tính chi phí chuyển sang người, chỉ ngưỡng 1.0 đắt hơn baseline trong lưới đã quét ($0.00860 so với $0.00819). Cả 1,000 ticket đều gọi Sonnet sau khi đã gọi Haiku, nên resolution giữ ở 98.3% và chi phí tăng 5%.
4. Dùng ticket production đã gắn nhãn để kiểm tra độ hiệu chuẩn confidence, resolution theo loại ticket và tenant, chi phí retry/chuyển sang người, p95 latency và TTFT. Xác nhận lại trên canary có điều kiện rollback trước khi mở rộng lưu lượng.

## Bài 4 · Prompt caching

1. Với Sonnet, hit rate hoà vốn là 20.8% cho TTL 5 phút và 51.3% cho TTL 1 giờ. Chọn TTL 1 giờ khi phần hit tăng thêm bù được write premium cao hơn. Ví dụ, nếu TTL 5 phút đạt 80% hit thì TTL 1 giờ cần vượt khoảng 87.7% để rẻ hơn ở cùng khối lượng.
2. Mã đơn nằm trong cache key. Mỗi mã mới làm cả prefix miss và phải ghi lại với hệ số 1.25× ở TTL 5 phút. Mô phỏng có 2/10 hit nhờ mã lặp, so với 9/10 hit khi đặt phần ổn định lên đầu. Với mã luôn mới, hit rate bằng 0.
3. Output tốn $0.00500 trên $0.01004 mỗi request, tức 49.8% với hit rate 80%. Có thể giảm output bằng định dạng ngắn hơn hoặc giới hạn độ dài, rồi kiểm tra lại resolution trên tập eval.
4. (Tuỳ chọn) Chưa chạy benchmark llama.cpp. Số liệu 9/10 và 2/10 ở trên là hit rate mô phỏng, chưa có phép đo TTFT.

## Bài 5 · Semantic-cache trap

1. Ở 0.85, 7 trong 8 hit trả sai đáp án (87.5%). Khách có thể nhận trạng thái giao hàng hoặc thông tin hoàn tiền của đơn khác, dẫn đến xử lý nhầm và có thể lộ dữ liệu.
2. Ở 0.95, kết quả là 0 hit trên 16 cặp, kể cả paraphrase đúng. Ở 0.85, entity guard chặn cả 7 false hit và vẫn giữ 1 true hit.
3. So tập từ chứa chữ số không bắt được phủ định, ngày viết bằng chữ hoặc việc hoán đổi vai trò của cùng hai mã đơn, ví dụ đổi đơn A123 sang B456 và đổi B456 sang A123.
4. (Tuỳ chọn) Chưa đo bằng Gemini vì môi trường chưa có API key. Paraphrase có điểm cao hơn có thể làm tăng true hit. Rủi ro near-miss còn phụ thuộc vào việc điểm của các cặp khác đáp án có vượt cùng ngưỡng hay không.

## Bài 6 · Log sampling

1. Giữ 8,538/50,000 log, giảm 5.86 lần về volume và giữ đủ 98/98 ERROR. Ở quy mô 1 triệu log/ngày, chi phí ước tính giảm từ $2.10 xuống $0.36/ngày. Policy giữ nguyên mọi log của trace lỗi, chậm hoặc đắt, đồng thời vẫn giữ 10% INFO và 1% DEBUG trong nhóm bình thường. Tỷ lệ trace thuộc các nhóm đó giới hạn mức giảm trên bộ dữ liệu này.
2. Cùng bucket giúp giữ các bước cùng mức log của một trace một cách nhất quán. Nhóm 1% có cả INFO và DEBUG nên có thể nối các bước để tìm nguyên nhân. Lấy mẫu từng log độc lập dễ làm mất các bước liền kề.
3. Head sampling quyết định lúc request bắt đầu, khi chưa có tổng latency, chi phí hay lỗi ở cuối chuỗi. Trace bị bỏ lúc đầu có thể gặp retry, timeout hoặc nhiều model call rồi vượt ngưỡng mà không còn log để điều tra.
4. Giữ policy mặc định, tạm chọn một tỷ lệ trace DEBUG cao hơn cho feature cần điều tra, giới hạn số trace giữ mỗi giờ và đặt thời điểm tự hết hạn. Theo dõi mức ingest để giữ trong ngân sách.

## Bài 7 · Cut-validation gate

1. Haiku-only rẻ nhất với $0.00049/ticket, giảm khoảng 94% so với baseline $0.00819. Eval 81.8% thấp hơn sàn 90% và giảm 10.2 điểm phần trăm so với baseline, vượt mức cho phép 2 điểm. Chỉ cascade 0.6 PASS, với eval 90.5%, p95 latency 3,900 ms, p95 TTFT 700 ms và chi phí giảm khoảng 76%.
2. Giữ một replica ấm trong khung giờ đêm vẫn còn request, chỉ scale về 0 trong khoảng không có lưu lượng dự kiến và khởi động sẵn trước giờ có traffic. Đo lại cost và p95 TTFT trên canary để xác nhận vẫn tiết kiệm và đạt SLO 800 ms. Lần chạy hiện tại có p95 TTFT 8,900 ms.
3. Gate chỉ chấp nhận khoản tiết kiệm thực. Layout order ID đầu prompt giữ eval 92.0% và qua SLO, nhưng cost tăng từ $0.00819 lên $0.00910/ticket (+11%), nên trả `no_savings`.
4. Chạy trong CI trước khi merge thay đổi router, prompt hoặc hạ tầng, rồi chạy lại với số liệu canary trước khi mở rộng rollout. Override cần phê duyệt của người chịu trách nhiệm SLO và chủ ngân sách, kèm lý do, thời hạn và phương án rollback.
