# Week11 · API Design Patterns

Bài tập về nhà buổi 11–12: phân tích một API công khai, liệt kê các pattern
nó dùng và chỉ ra ít nhất một anti-pattern.

## 1. API được chọn

**GitHub REST API** — `https://api.github.com`, version qua header
`X-GitHub-Api-Version` (bản `2022-11-28` vẫn chạy; tài liệu hiện tại dùng
`2026-03-10`). API công khai, không cần token cho dữ liệu public, giới hạn
60 request/giờ mỗi IP. Chọn API này vì nó có đủ cả CRUD, phân trang, quan hệ
tài nguyên, tác vụ nền (GitHub Actions) và webhook — gần như ánh xạ toàn bộ
các pattern trong bài giảng.

## 2. Cách khảo sát

Gọi thật các endpoint ngày 2026-12-06 bằng `curl`/PowerShell, không dùng token,
rồi đối chiếu với tài liệu chính thức. Ví dụ:

```bash
curl -s -D - -o NUL \
  -H "Accept: application/vnd.github+json" \
  "https://api.github.com/repos/octocat/Hello-World/issues?state=all&per_page=2"
```

Kết quả quan sát được:

- `200 OK`, `Link: <...&after=Y3Vyc29y...&page=2>; rel="next"` — danh sách issue
  trả cả cursor `after` lẫn số trang.
- `ETag: W/"..."`; gửi lại `If-None-Match` đúng ETag nhận `304 Not Modified`.
- `x-ratelimit-limit: 60`, `x-ratelimit-remaining` giảm sau mỗi lần gọi.
- `per_page=1000` bị hạ còn 100 mà **không** trả lỗi (Link chỉ còn `per_page=100`).
- Endpoint `commits` và `search/issues` chỉ trả link `page=...`, không có cursor.

## 3. Các pattern GitHub REST API đang dùng

| Nhóm | Pattern (theo bài giảng) | Biểu hiện ở GitHub REST |
|---|---|---|
| CRUD lõi | Standard methods | `GET/POST/PATCH/DELETE /repos/{owner}/{repo}/issues...`; `PUT` thay thế toàn bộ (ví dụ thay cả tập label) |
| CRUD lõi | Partial update | `PATCH /repos/{owner}/{repo}/issues/{issue_number}` chỉ gửi field cần đổi |
| CRUD lõi | Custom methods | `PUT /repos/{owner}/{repo}/pulls/{pull_number}/merge`, `POST /repos/{owner}/{repo}/merges`, `POST /markdown` |
| Truy vấn | Filtering | `?state=open&labels=bug&sort=updated&direction=desc&since=...` |
| Truy vấn | Pagination | `page` + `per_page` + header `Link`; một số endpoint có cursor `after`/`before` (issues), số khác chỉ `page` (commits, search) |
| Truy vấn | Batch | REST **không** có batch; GraphQL là lối thay thế; conditional request giảm số lần gọi |
| Quan hệ | Cross references | Giữ id/URL thay vì nhúng cả object: `user`, `repository_url`, `comments_url`… |
| Quan hệ | Nested resources | `/repos/{owner}/{repo}/issues/{issue_number}/comments` |
| Quan hệ | Association resources | `PUT /repos/{owner}/{repo}/collaborators/{username}` kèm `permission`; `PUT /orgs/{org}/teams/{team_slug}/memberships/{username}` kèm `role` |
| Bất đồng bộ | Long-running operation | `POST .../actions/workflows/{workflow_id}/dispatches` trả `workflow_run_id` + `run_url`; client poll `GET .../actions/runs/{run_id}` |
| Bất đồng bộ | Rerunnable jobs | Workflow là spec + `schedule` cron; mỗi lần chạy là một run; `POST .../runs/{run_id}/rerun`, `.../rerun-failed-jobs` |
| Sự kiện | Webhook | Repo hooks; mỗi delivery có `X-GitHub-Delivery`, ký `X-Hub-Signature-256`; có redelivery; giao at-least-once |
| Bền vững | Idempotency | `GET/PUT/DELETE` idempotent theo HTTP; `POST` tạo issue/pull **không** có `Idempotency-Key` |
| Bền vững | Retry/backoff | Tôn trọng `Retry-After` và `x-ratelimit-reset`; exponential backoff + jitter; chờ ≥1 giây giữa các request ghi |
| Bền vững | Conditional request (bổ sung) | `ETag`/`If-None-Match` → `304`, không tính vào rate limit; `Last-Modified` tương tự |

### 3.1 CRUD và truy vấn

**Standard methods** áp dụng nhất quán trên collection/tài nguyên: `POST
/repos/{owner}/{repo}/issues` tạo, `GET` đọc, `PATCH` sửa, `DELETE` đóng/xóa.
Ý nghĩa `PUT` = thay thế toàn bộ cũng được giữ: `PUT
/repos/{owner}/{repo}/issues/{issue_number}/labels` thay **cả tập** label, còn
`POST` cùng path chỉ **thêm** label, `DELETE .../labels/{name}` bỏ một label.
Đây là chỗ dễ nhầm nhưng vẫn đúng ngữ nghĩa HTTP.

**Custom methods** dùng cho hành động không phải đọc–ghi thuần, có ngữ cảnh
tài nguyên: merge pull request, tạo merge commit, render markdown. GitHub đặt
động từ trong path và dùng `POST`/`PUT` trên sub-resource thay vì nhét
`?action=...` vào query — đúng khuyến nghị của bài giảng.

**Filtering + pagination** là cặp mặc định khi đọc tập lớn. GitHub dùng query
param cho lọc (`state`, `labels`, `sort`, `direction`, `since`, `head`), không
tạo endpoint riêng cho từng biến thể. Response phân trang kèm `Link` với
`rel="next"`, `rel="last"`; `per_page` tối đa 100. Điểm đáng chú ý: issue list
hiện trả thêm cursor `after`/`before`, nhưng commits và search thì không — tức
cursor chưa phủ toàn bộ API.

**Batch** không tồn tại trong REST: muốn đọc 50 issue phải gọi 50 lần. GitHub
bù bằng GraphQL (một query nhiều tài nguyên) và bằng conditional request
(304 không tốn rate limit). Với client chỉ dùng REST, đây là giới hạn thật.

### 3.2 Quan hệ tài nguyên

- **Nested resource** dùng khi quan hệ thật sự cha–con:
  `/repos/{owner}/{repo}/issues/{issue_number}/comments`.
- **Association resource** xuất hiện khi bản thân liên kết có metadata:
  collaborator có `permission` (`pull`, `triage`, `push`, `maintain`,
  `admin`); team membership có `role` (`member`/`maintainer`). Thay đổi quyền
  là `PUT` lên chính membership, không phải xóa rồi tạo lại liên kết.
- **Cross reference**: response issue nhúng một `user` snapshot (19 trường)
  kèm `user.url`. Cách này tiện hiển thị nhưng dữ liệu có thể cũ; URL mới là
  nguồn chuẩn. Đúng trade-off “id thuần vs nhúng có chọn lọc” trong bài.

### 3.3 Tác vụ nền, sự kiện và bền vững

**Long-running operation**: dispatch workflow trả ngay `workflow_run_id` và
`run_url`; client poll `GET /repos/{owner}/{repo}/actions/runs/{run_id}` cho
tới khi `status`/`conclusion` hoàn tất. `POST .../runs/{run_id}/cancel` trả
`202 Accepted`. Đây là pattern operation khá đầy đủ: có id, có trạng thái, có
lịch sử attempt (`.../attempts/{attempt_number}`).

**Rerunnable job**: workflow đóng vai tài nguyên cấu hình lâu dài (`spec` +
`schedule` cron + `state`), mỗi execution là một run. Client bật/tắt workflow,
kích hoạt theo lịch hoặc dispatch thủ công, và chạy lại đúng run đã có — thay
vì định nghĩa lại job mỗi lần.

**Webhook**: đăng ký hook trên repo; mỗi sự kiện gửi kèm `X-GitHub-Delivery`
(mã của **lần giao**, không phải mã sự kiện) và chữ ký HMAC
`X-Hub-Signature-256`. GitHub giao at-least-once, có retry và có endpoint
redeliver; receiver phải xác thực chữ ký, lưu delivery id để chống xử lý trùng
và không giả định thứ tự sự kiện.

**Retry/backoff**: tài liệu GitHub yêu cầu dừng khi gặp rate limit, chờ theo
`Retry-After` hoặc `x-ratelimit-reset`, nếu không có thì chờ ít nhất một phút
rồi backoff tăng dần; không gọi song song ồ ạt và nên chờ ≥1 giây giữa các
request ghi. Đây chính là “retry có luật”, không phải retry mù.

**Idempotency**: `GET`, `PUT`, `DELETE` idempotent theo HTTP. `POST` tạo issue
thì không: nếu request timeout sau khi server đã tạo, client gửi lại có thể
sinh issue thứ hai. Trong phạm vi khảo sát, GitHub REST không công bố header
`Idempotency-Key` cho các endpoint tạo tài nguyên, nên client phải tự chống
trùng (ví dụ tìm issue trùng trước khi tạo).

## 4. Anti-pattern

| Anti-pattern | Bằng chứng | Hệ quả |
|---|---|---|
| **Không có field mask** (thiếu Partial Retrieval) | `GET /repos/octocat/Hello-World/issues/1` trả 33 trường; object `user` lồng bên trong có 19 trường, phần lớn là URL | Payload lớn, cache kém, client phải tự bỏ field; REST không cho chọn field, phải chuyển sang GraphQL |
| **Không có batch** | REST không có endpoint nhận nhiều thao tác; đọc N tài nguyên = N request | N+1 request, dễ chạm rate limit; GraphQL/conditional request chỉ giảm chứ không thay thế batch |
| **Offset pagination vẫn là mặc định ở nhiều endpoint** | `commits` và `search/issues` chỉ trả `page=...`; issue mới có thêm `after` | Dữ liệu thay đổi liên tục → lệch trang, trùng/sót item; tài liệu GitHub cũng cảnh báo `sort=updated` làm item đổi vị trí |
| **Hierarchy quá sâu** | `/repos/{owner}/{repo}/actions/runs/{run_id}/attempts/{attempt_number}/jobs` | Khó đọc, khó tài liệu hóa, tăng phụ thuộc cấu trúc; nên dùng URL con do response trả về thay vì tự ghép path |
| **`per_page` vượt 100 bị hạ âm thầm** | Gọi `per_page=1000` nhận 200 và link `per_page=100` | Client tưởng đã lấy đủ 1000, bỏ qua phân trang → thiếu dữ liệu mà không có lỗi |
| **Thiếu idempotency key cho POST** | Không có header chuẩn cho tạo issue/pull; retry sau timeout có thể tạo bản ghi trùng | Phải tự dedupe phía client; bài học idempotency key của bài giảng chưa được API áp dụng đầy đủ |

Hai anti-pattern rõ nhất theo quan điểm bài giảng là **thiếu field mask** và
**offset pagination mặc định**: cùng một endpoint vừa trả quá nhiều dữ liệu,
vừa dễ lệch trang khi tập dữ liệu thay đổi.

## 5. Kết luận

GitHub REST API là ví dụ tốt cho phần lớn pattern của buổi 11–12: phương thức
chuẩn, custom method có ngữ cảnh, nested/association resource, operation dài
có id để poll, workflow như rerunnable job, webhook có delivery id và chữ ký,
retry theo `Retry-After`/backoff. Phần yếu nằm ở hiệu quả truy vấn: không có
field mask, không có batch, pagination không đồng nhất (cursor chỉ ở một số
endpoint), và thiếu idempotency key cho `POST`.

Bài học: không có API nào dùng đủ mọi pattern một cách hoàn hảo. Chọn pattern
theo ngữ nghĩa thao tác và ràng buộc vận hành, chấp nhận trade-off, và đo lại
(payload, số request, độ lệch trang) thay vì mặc định pattern nào cũng tốt.

## Tài liệu tham khảo

- [GitHub REST API — best practices](https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api)
- [GitHub REST API — pagination](https://docs.github.com/en/rest/using-the-rest-api/using-pagination-in-the-rest-api)
- [GitHub Actions — workflows](https://docs.github.com/en/rest/actions/workflows)
- [GitHub Actions — workflow runs](https://docs.github.com/en/rest/actions/workflow-runs)
- JJ Geewax, *API Design Patterns* (Manning, 2021) — cấu trúc Pattern / Motivation / Trade-offs.
