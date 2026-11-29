# Phụ lục B. Kịch bản demo

> Thời lượng 12–15 phút. Lệnh chạy trực tiếp dùng `scripts/demo.sh` trên WSL: một lệnh cho mỗi ca, không phải gõ account, region hay digest, và mặc định che account ID trên màn hình. Lệnh cho TC02/TC03 (mở PR từ nhánh demo) nằm ở `demo/commands.md`.
>
> Kịch bản đã được chạy thử ngày 28/11/2026: cả 6 lệnh `demo.sh` (`check`, `tc01`, `tc04`, `tc05`, `tc06`, `trace`) cho kết quả đúng mong đợi, mỗi lệnh 1,7–4,6 s. Đầu ra lưu ở `docs/evidence/demo-rehearsal/20261128T064116Z/`.

## B.1. Kịch bản

*Bảng B.1. Kịch bản demo.*

| Thời gian | Phần | Thao tác | Lời dẫn chính |
|---|---|---|---|
| 0:00–1:30 | Bài toán | Mở Hình 3.1 | Image "chạy được" chưa chắc đáng tin. Bốn tình huống của đề cương. Hai lớp kiểm soát: CI chặn trước khi phát hành, admission chặn trước khi chạy; chữ ký số nối hai lớp |
| 1:30–4:30 | Pipeline thành công | Tab Actions: run trên `main` | Đồ thị job: `verify` không có quyền AWS; `publish` chỉ chạy trên `main` qua OIDC, không có access key. Job summary: test, Gitleaks, SBOM, Trivy, gate 0 Critical. Artifact `security-reports`: SBOM CycloneDX, báo cáo Trivy. Log `publish`: kiểm checksum + image ID (image được push chính là image đã quét), push tag `sha-…`, "Signed by expected profile". Artifact `release`: `release.json` |
| | | ECR console | Tag `sha-<commit>-run-<id>-<attempt>`, tag IMMUTABLE. Chữ ký Notation là artifact riêng trỏ vào digest, do ECR Managed Signing tạo khoảng 2 s sau khi push. Pipeline không có lệnh ký nào |
| 4:30–6:30 | Triển khai hợp lệ | T1: `bash scripts/demo.sh tc01` | Pod chạy bằng digest, không phải tag. Hai policy đã nhận Pod này: đúng nguồn, chữ ký hợp lệ của đúng profile. `/version` trả 6.17.0 / commit upstream. `release.json` nối commit, run, SBOM, báo cáo CVE |
| 6:30–8:00 | TC02, TC03 (đã chạy) | Mở run TC02, TC03 | TC02: chuỗi `DEMO_SECRET_` giả, Gitleaks chặn sau 29 s, chưa build gì. Push Protection của GitHub không chặn chuỗi này, nên gate riêng là cần thiết. TC03: `alpine:3.14.0`, gate báo 4 Critical, exit 1, không có artifact phát hành |
| 8:00–11:00 | TC04, TC05 (chạy trực tiếp) | T1: `bash scripts/demo.sh tc04` | Cùng repository, đúng digest, nên Policy 1 cho qua. Policy 2 từ chối vì `no signature is associated`. Image này được push trước khi bật ký, nên chưa bao giờ có chữ ký |
| | | T1: `bash scripts/demo.sh tc05` | Image podinfo gốc của tác giả trên ghcr.io, digest thật, nội dung lành tính, nhưng sai nguồn nên Policy 1 từ chối. Cả Policy 2 cũng không có trust policy cho registry này |
| | *(nếu còn giờ)* | T1: `bash scripts/demo.sh tc06` | Có chữ ký hợp lệ về mật mã, nhưng của profile B, nên bị từ chối vì `Signature publisher doesn't match any trusted identities` |
| 11:00–13:00 | Truy vết | T2: `bash scripts/demo.sh trace` | Từ Pod: digest → tag trên ECR chứa commit và run → chữ ký của đúng profile → run, commit, SBOM. Không cần cơ sở dữ liệu riêng |
| 13:00–15:00 | Kết luận | Slide giới hạn và hướng phát triển | 10/10 ca đạt. Giới hạn: ECR ký mọi image push vào repo nên niềm tin dựa vào phân quyền; chữ ký không chứng minh nội dung lành tính; SBOM chưa được ký; admission không gỡ Pod đã chạy. Hướng phát triển quan trọng nhất: ký attestation cho kết quả quét và kiểm ở admission |

**Nếu bị hỏi về fail-closed (TC09):** không chạy trực tiếp, vì tắt extension sẽ chặn mọi Pod mới trong lúc demo. Mở bằng chứng `docs/evidence/spike/policy2-kind/` và Chương 5 mục 5.3.5: Pod hợp lệ bị chặn sau khoảng 0,3 s khi extension tắt, bật lại thì được nhận. Nếu còn thời gian và hội đồng muốn xem tận mắt:

```bash
kubectl -n kyverno-notation-aws scale deploy/kyverno-notation-aws --replicas=0
bash scripts/demo.sh tc04     # bị chặn vì không kết nối được verifier, không phải vì thiếu chữ ký
kubectl -n kyverno-notation-aws scale deploy/kyverno-notation-aws --replicas=1
kubectl -n kyverno-notation-aws rollout status deploy/kyverno-notation-aws
```

## B.2. Khi có sự cố

*Bảng B.2. Xử lý sự cố khi demo.*

| Sự cố | Xử lý |
|---|---|
| TC04/TC06 bị từ chối nhưng thông báo là lỗi kết nối hoặc credential, không phải lý do chữ ký | Credential verifier hết hạn: `bash scripts/refresh-lab-credentials.sh`, chạy lại. Giải thích: đây chính là hành vi fail-closed |
| Mất mạng, AWS hoặc GitHub không truy cập được | Chuyển sang video dự phòng và bằng chứng gốc trong `docs/evidence/` (có thời điểm UTC); nói rõ phần nào không chạy trực tiếp |
| Docker/kind không lên | Tắt Docker Desktop → `wsl --shutdown` → mở lại; nếu không kịp, dùng video |
| `demo.sh tc01` không thấy Pod | Pod bị chặn khi khởi động lại do credential hết hạn: refresh credential; ReplicaSet tự tạo lại Pod |
