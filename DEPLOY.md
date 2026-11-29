# Deploy và phát hành

Cập nhật 29/11/2026, sau khi phát hành 0.6.0. Đọc trước khi phát hành `certainty-scan` hoặc chuyển repo sang chủ khác. Mọi dữ kiện dưới đây đã kiểm ngày 20/10, 21/10 hoặc 29/11/2026, trừ chỗ ghi "chưa kiểm".

Chuẩn chung: tài liệu "Hướng dẫn deploy và tổ chức repo trên GitHub" (Ops Portal, kệ Standards; nguồn `content/md-docs/standards/huong-dan-deploy.md` trong `naucodehq/naucode-portal`).

## Repo

| | |
| --- | --- |
| Vị trí | `github.com/naucodehq/certainty-scan`, công khai, nhánh mặc định `main` |
| Org | `naucodehq`. Chưa gắn team nào (`gh api repos/naucodehq/certainty-scan/teams` trả rỗng) |
| Vị trí cũ | `github.com/2ngnhan/certainty-scan`, GitHub tự chuyển hướng về đây |
| Trạng thái | Đã chuyển sang `naucodehq` ngày 20/10/2026 |
| Bản clone ở máy BOD | `~/dev/certainty-scan`, remote `origin` đã trỏ `naucodehq/certainty-scan` |

## Đích deploy

Không có server nào. "Deploy" ở đây là phát hành ra một trong các đích sau:

| Đích | Là gì | Đi tới đó bằng cách nào |
| --- | --- | --- |
| Gói npm `certainty-scan` | CLI (`npx certainty-scan`) | `npm publish` bằng tay, từ tài khoản npm của maintainer (`2ngnhan`, maintainer duy nhất). Không có CI nào publish. |
| Bản lưu trên Zenodo | Bản phát hành được lưu trữ, DOI `10.5281/zenodo.24650500` (bản 0.6.0, mới nhất), `10.5281/zenodo.22026189` (bản 0.5.1), DOI khái niệm `10.5281/zenodo.22026188` (mọi phiên bản) | Một GitHub **release** trên repo này bắn webhook Zenodo; Zenodo lưu tag đó và đúc DOI phiên bản mới dưới DOI khái niệm. Metadata lấy từ `.zenodo.json` (có file này thì Zenodo bỏ qua `CITATION.cff`); số phiên bản lấy từ tag. |
| Trang tài liệu `certainty.naucode.io` | Trang giới thiệu và tài liệu | KHÔNG thuộc repo này. Do Worker `certainty-audit` phục vụ (tài sản tĩnh, deploy bằng `cf` trong job `deploy` của `.github/workflows/ci.yml` ở repo riêng tư `naucodehq/certainty-audit`). GitHub Pages của repo đó đã tắt từ 20/10/2026. Sửa trang thì làm ở repo đó và đọc `DEPLOY.md` của nó. |

Trạng thái ngày 29/11/2026: npm có `0.5.0`, `0.5.1` và `0.6.0` (`latest` là `0.6.0`, publish từ commit `17f9334`). Release và tag mới nhất là `v0.6.0`; Zenodo đã lưu bản này với DOI `10.5281/zenodo.24650500`. `CITATION.cff` ghi `version: 0.6.0` và `date-released: 2026-11-29`; trường `doi` trong đó, cùng badge README và `docs/paper-block.md`, vẫn trỏ DOI bản 0.5.1 (xem "Việc còn lại").

## Một lần deploy diễn ra thế nào

- Push hoặc PR vào `main`: `.github/workflows/ci.yml` chạy `npm ci && npm test` trên Node 18, 20, 22. Không phát hành gì. Commit mang `[skip ci]` thì không chạy.
- Ngoài CI không có gì nghe push vào `main`: không GitHub Pages, không Workers Builds, không deployment nào; check run trên `main` chỉ đến từ GitHub Actions. Webhook Zenodo chỉ nghe sự kiện `release`.
- Phát hành gồm các bước tay, đúng thứ tự:
  0. **Kiểm Zenodo** (bắt buộc sau mỗi lần chuyển org hoặc đổi tài khoản Zenodo): vào zenodo.org, Settings, tab GitHub, bấm Sync now, đợi khoảng một phút rồi tải lại trang. Repo phải nằm trong "Enabled Repositories" với công tắc bật. Zenodo nhận repo theo GitHub repo id `1340454284`, không theo tên, và vẫn hiện tên cũ `2ngnhan/certainty-scan` (kiểm 29/11/2026): mở mục đó, đường dẫn phải kết thúc bằng `/repository/1340454284`. Không thấy repo thì xem quyền third-party access ở mục "Khi chuyển repo sang org khác". Chưa bật thì DỪNG: chưa `npm publish`, chưa tạo GitHub release, vì release sẽ không được lưu và không có DOI mới. Phía GitHub chỉ cho thấy webhook còn đó, không cho biết Zenodo có nhận hay không.
  1. Đổi phiên bản bằng `npm version X.Y.Z --no-git-tag-version` (đổi cả `package.json` lẫn `package-lock.json`), rồi sửa `version` và `date-released` trong `CITATION.cff` thành ngày phát hành thật. Rà `.zenodo.json` (mô tả, phiên bản công cụ đo, liên kết) cùng lúc với `CITATION.cff`: hai file phải nói cùng một điều. Commit, push, chờ CI xanh.
  2. `npm publish` từ một bản checkout sạch của đúng commit đó. Publish trước release vì `.zenodo.json` khai bản Zenodo trùng với gói npm. `npm publish` đòi 2FA: npm in một link `npmjs.com/auth/cli/...`, maintainer duyệt trên web. Sau dòng `+ certainty-scan@X.Y.Z`, registry mất khoảng một phút mới hiện bản mới (`npm view` vẫn trả bản cũ trong lúc đó); chờ bản mới hiện rồi mới sang bước 3.
  3. `git tag vX.Y.Z && git push origin vX.Y.Z`, rồi `gh release create vX.Y.Z -R naucodehq/certainty-scan`. Release (không phải tag) mới bắn Zenodo.

## Deploy tay và dev ở máy

Dev ở máy:

```bash
npm ci
npm test
node src/cli.js --help          # lệnh: init, sync, unseal, next, validate
node src/cli.js init            # sinh certainty.config.yaml, mẫu mặc định source: linear
node src/cli.js sync            # đọc tracker theo config, sinh certainty-report.html
```

Thử không cần khoá: trong `certainty.config.yaml` đặt `source: github`, mở `github.repo` là một repo công khai, rồi comment hoặc xoá dòng `apiKey: ${LINEAR_API_KEY}` (hoặc cả khối `linear:`) và để dòng `token: ${GITHUB_TOKEN}` ở trạng thái comment nếu không có biến đó. Lý do: `loadConfig` (`src/config.js`) bung `${VAR}` trên toàn bộ file, nên mọi `${VAR}` còn mở đều bắt buộc phải có, kể cả trong khối của source không dùng; thiếu thì `sync` báo `Missing env var: ...`.

File sinh ra (`certainty.config.yaml`, `certainty-report.*`, `certainty-data.json`, `.certainty-history.json`, file nghiên cứu) đã nằm trong `.gitignore`, đừng commit.

Phát hành (sau khi qua bước 0 và bước 1 ở trên):

```bash
npm ci
npm test                         # phải xanh
npm pack --dry-run               # kiểm danh sách file: src, examples, LICENSE, NOTICE, README.md
npm publish                      # cần `npm login` bằng tài khoản maintainer của gói
git tag vX.Y.Z && git push origin vX.Y.Z
gh release create vX.Y.Z -R naucodehq/certainty-scan --verify-tag --title "vX.Y.Z" --notes "..."
```

## Kiểm sau deploy

- `npm view certainty-scan version` ra phiên bản mới; `npx certainty-scan@<phiên bản> --help` chạy được.
- `npm view certainty-scan repository.url` trỏ `naucodehq/certainty-scan` (đúng từ 0.6.0; metadata của 0.5.x vẫn ghi `2ngnhan`).
- Zenodo: khoảng một phút sau release, trang repo trên Zenodo (Settings, GitHub, bấm vào repo) liệt kê tag mới kèm DOI; `curl https://zenodo.org/api/records/<số trong DOI>` phải trả `conceptdoi` là `10.5281/zenodo.22026188`.
- Webhook: `gh api repos/naucodehq/certainty-scan/hooks/<id>/deliveries` cho thấy GitHub gửi ba sự kiện `release` (`created`, `released`, `published`). Zenodo nhận sự kiện đầu (202) và có thể trả 409 cho sự kiện trùng: bình thường, đã gặp ở 0.6.0.
- CI trên `main` xanh: `gh run list -R naucodehq/certainty-scan --branch main --limit 1`.

## Rollback

- npm: không ghi đè được một phiên bản. Phát hành bản vá mới, rồi `npm deprecate certainty-scan@<bản hỏng> "<lý do>"`. `npm unpublish` chỉ chạy trong 72 giờ và làm hỏng ai đang ghim bản đó; tránh.
- Zenodo: DOI là vĩnh viễn. Phát hành một release đã sửa; đừng tìm cách xoá bản lưu.
- GitHub release: `gh release delete vX.Y.Z` chỉ xoá trang release, không xoá bản lưu trên Zenodo.
- Không bao giờ đổi DOI đã công bố trong `CITATION.cff`, `README.md`, `docs/paper-block.md`.

## Secret và biến (chỉ TÊN)

- Secret và biến của GitHub Actions: không có (`gh secret list`, `gh variable list` đều rỗng). CI không cần.
- npm: đăng nhập npm của maintainer trên máy publish. Không có `NPM_TOKEN` trong repo.
- Zenodo: một webhook của repo (sự kiện `release`) mà URL mang access token của Zenodo. Không chép URL đó vào file, log hay chat.
- Biến môi trường CLI đọc từ người dùng (ghi trong README và mẫu config): `LINEAR_API_KEY`, `JIRA_API_TOKEN`, `NOTION_API_KEY`, `GITHUB_TOKEN`. Không phải secret của việc deploy.

## Khi chuyển repo sang org khác

- Chuỗi `naucodehq/certainty-scan` viết cứng ở: `package.json` (repository, homepage, bugs), `CITATION.cff`, `docs/paper-block.md`, `src/report.js`, `src/config.js`, `src/actions.js`. Sửa hết trong một commit.
- Webhook Zenodo đi theo repo, nhưng tích hợp GitHub của Zenodo gắn với tài khoản đã bật nó (`2ngnhan`) và là một OAuth App. Org mới phải cấp quyền cho app đó, nếu không Zenodo không thấy repo nào của org dù tài khoản là admin: trên GitHub vào Settings, Applications, Authorized OAuth Apps, Zenodo, bấm Grant cạnh đúng org (chủ org bấm là có hiệu lực; muốn thu hồi thì vào Third-party access trong cài đặt của org). Rồi bấm Sync now trên Zenodo và làm bước 0. Bấm Sync now khi org chưa cấp quyền thì repo biến khỏi danh sách đã bật; cấp quyền rồi Sync lại thì nó hiện lại, vẫn bật.
- Metadata npm chỉ đổi ở lần `npm publish` sau.
- Repo trang tài liệu `naucodehq/certainty-audit` link về repo này: sửa link bên đó.
- Không tạo repo trùng tên ở đường cũ: GitHub ngừng chuyển hướng ngay, mà link cũ còn trong metadata npm và bản lưu trên Zenodo.

Lần chuyển ngày 20/10/2026 (`2ngnhan` sang `naucodehq`), đã xong:

- [x] Đường dẫn `2ngnhan/certainty-scan` viết cứng đã đổi sang `naucodehq/certainty-scan` ở các file liệt kê trên.
- [x] Clone `~/dev/certainty-scan` đã trỏ `naucodehq/certainty-scan` (kiểm 21/10/2026). Clone ở máy khác thì chạy `git remote set-url origin https://github.com/naucodehq/certainty-scan.git`.
- [x] Repo trang tài liệu nay là `naucodehq/certainty-audit` (riêng tư); link về repo này đã đổi sang `naucodehq` ngày 20/10/2026.
- [x] Zenodo OAuth App được cấp quyền trên org `naucodehq` ngày 29/11/2026; repo vẫn bật trên Zenodo và đã lưu 0.6.0.
- [x] Metadata npm trỏ `naucodehq` từ bản 0.6.0.

Xong khi phát hành 0.6.0 (commit `17f9334`, 29/11/2026):

- [x] `CITATION.cff`: `date-released: 2026-11-29`.
- [x] Chú thích research mode trong `researchConfigBlock` (`src/config.js`) đã bỏ link `certainty.naucode.io/pilot-vi/` (trả 404). Trang pilot bị gỡ khỏi site công khai có chủ đích ngày 19/08/2026 (commit `7210b1c` bên `naucodehq/certainty-audit`): đừng thêm lại link đó, và đừng thêm `pilot-vi` vào `SITE_FILES` bên đó vì thư mục không còn, build sẽ ném lỗi.

## Việc còn lại

- [ ] DOI trích dẫn: `CITATION.cff` (`doi`), badge trong `README.md` và bảng trong `docs/paper-block.md` vẫn trỏ DOI bản 0.5.1 (`10.5281/zenodo.22026189`). Chưa quyết giữ nguyên (nếu bài nghiên cứu trích đúng bản 0.5.1), ghi DOI bản 0.6.0 (`10.5281/zenodo.24650500`) hay chuyển sang DOI khái niệm. Đọc quy tắc "không đổi DOI đã công bố" ở mục Rollback trước khi sửa.
- [ ] Gói npm chỉ có một maintainer là tài khoản cá nhân `2ngnhan`: cân nhắc thêm maintainer thứ hai hoặc chuyển sang npm org.
- [ ] Repo chưa gắn team trong org `naucodehq`.
