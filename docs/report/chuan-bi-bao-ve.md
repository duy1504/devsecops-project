# Chuẩn bị bảo vệ (tài liệu ôn tập, không đưa vào báo cáo Word)

Tách từ Phụ lục B ngày 30/11/2026. Kịch bản demo nằm ở `phu-luc-b-kich-ban-demo.md`.

## 1. Chuẩn bị

### Một ngày trước

- [ ] `bash scripts/preflight.sh` → phải ĐẠT (33 mục: công cụ, cụm, policy, AWS, fixture, credential).
- [ ] Kiểm lại fixture TC03 còn Critical theo DB Trivy hiện tại (lệnh trong `demo/commands.md`). DB thay đổi theo thời gian.
- [ ] Tập chạy toàn bộ kịch bản một lượt và bấm giờ.
- [ ] Quay video dự phòng của toàn bộ phần chạy trực tiếp. Chuẩn bị sẵn các thư mục bằng chứng (`docs/evidence/`) để mở khi mạng hoặc cloud gặp sự cố.
- [ ] Không nâng cấp công cụ, không sửa policy sát giờ demo.

### 30 phút trước

```bash
# Windows: mở Docker Desktop; chờ cụm kind lên
aws sso login --profile devsecops
bash scripts/refresh-lab-credentials.sh   # credential verifier chỉ sống ≤ 1 giờ → làm SÁT giờ
bash scripts/demo.sh check
bash scripts/demo.sh tc01                 # chạy thử: Pod Running, /version trả 6.17.0
```

Mở sẵn trên trình duyệt:
1. Sơ đồ Hình 3.1.
2. Run thành công mới nhất trên `main` (tab Actions), có đủ ba job `verify`, `policy-test`, `publish`.
3. Run TC02 ([44134429165](https://github.com/duy1504/devsecops-project/actions/runs/44134429165)) và TC03 ([44135534522](https://github.com/duy1504/devsecops-project/actions/runs/44135534522)).
4. ECR console: repository `podinfo`, image `sha-…` mới nhất cùng chữ ký đi kèm.

Mở hai terminal WSL tại thư mục repo, cỡ chữ lớn: T1 cho các ca admission, T2 cho truy vết và lệnh phụ.

## 2. Câu hỏi bảo vệ dự kiến

| Câu hỏi | Trả lời (kèm bằng chứng của đồ án) |
|---|---|
| SBOM khác báo cáo lỗ hổng thế nào? | SBOM là danh mục thành phần (1032 component của podinfo). Scanner đối chiếu danh mục đó với dữ liệu advisory để ra báo cáo lỗ hổng. SBOM không đổi theo thời gian; báo cáo lỗ hổng thì đổi khi có CVE mới, nên có thể quét lại từ SBOM mà không cần build lại |
| Vì sao vừa quét vừa ký? | Quét đánh giá rủi ro đã biết tại một thời điểm. Ký ràng buộc nội dung (digest) với danh tính phát hành. Quét trả lời "có lỗ hổng không", ký trả lời "có đúng image đã quét, do pipeline phát hành không". Thiếu một trong hai thì không đủ |
| ECR có tự chặn image Critical không? | Không. ECR Managed Signing ký mọi image push vào repo khớp filter. Gate trong CI quyết định có push hay không (TC03: không có artifact phát hành). Chỉ role publisher mới push được, và role chỉ assume được từ nhánh `main` |
| Vì sao triển khai bằng digest? | Digest cố định chính xác nội dung đã quét, đã ký và đã xác minh; tag có thể bị trỏ sang image khác. Policy 1 từ chối tag (TC07) và digest không đủ 64 hex |
| Image có chữ ký nhưng độc hại thì sao? | Vẫn có thể được nhận nếu pipeline hoặc role publisher bị lạm dụng, vì chữ ký chứng minh ai phát hành chứ không chứng minh nội dung lành tính (bài học SolarWinds). Biện pháp: bảo vệ CI và IAM (branch protection, OIDC chỉ `main`, ghim action theo SHA), và hướng phát triển là kiểm attestation kết quả quét ở admission |
| Verifier lỗi thì sao? | Fail-closed: Pod mới bị từ chối (TC09, khoảng 0,3 s). Cái giá là tính sẵn sàng; trên kind còn phụ thuộc credential 1 giờ. Trên EKS sẽ dùng IRSA/Pod Identity để credential tự làm mới |
| Thu hồi profile thì Pod cũ có dừng không? | Không. Admission chỉ kiểm yêu cầu mới. Cần cơ chế rà soát riêng: dùng truy vết để tìm Pod chạy digest bị ảnh hưởng (hướng phát triển 4) |
| Đi vòng CI bằng `kubectl` được không? | Vẫn gặp admission: TC04 và TC05 chính là mô phỏng điều này. Nhưng cần hạn chế quyền push, quyền sửa policy và namespace ngoại lệ: deployer không đọc được Secret, không exec, không sửa policy (TC10) |
| Vì sao không dùng Cosign? | Đề tài dùng AWS Signer và ECR Managed Signing, vốn tạo chữ ký định dạng Notation (Notary Project). Cosign thuộc hệ sinh thái Sigstore, có định dạng và cách xác minh khác |
| Vì sao phải tự build extension? | Bản phát hành chính thức `v1.1` có 6 CVE Critical và upstream sắp lưu trữ. Đồ án áp chính gate 0 Critical cho extension, và vá thêm hai lỗi phát hiện khi chạy: không xác thực được token của Kyverno 1.19, và ghi bearer token vào log |
| Vì sao dùng Kyverno 1.19 mà không nâng lên 1.20? | Extension tích hợp qua `ClusterPolicy`, đã bị đánh dấu deprecated. Nâng cấp đòi hỏi kiểm lại tương thích. 1.19 vẫn được vá CVE nghiêm trọng tới khi 1.21 phát hành. Policy 1 đã viết bằng CEL để sẵn sàng chuyển đổi |
| Chi phí bảo mật bao nhiêu? | Các bước quét dưới 10 s trong job `verify` (trung bình 105,5 s); chờ ký khoảng 2 s; xác minh chữ ký thêm 1,5–2 s cho mỗi Pod (Chương 5 mục 5.4) |
