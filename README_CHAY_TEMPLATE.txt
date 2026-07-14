# Hướng dẫn chạy template

Folder này đã để `baseURL = ""` theo yêu cầu để dễ push sang account/repo khác.

Chạy local tạm thời:

```powershell
hugo server -D --baseURL "http://localhost:1313/aws/" --disableFastRender --ignoreCache --cleanDestinationDir
```

Khi deploy GitHub Pages, hãy sửa `baseURL` theo repo thật, ví dụ:

```toml
baseURL = "https://<username>.github.io/<repo-name>/"
```

Nếu đổi tên repo khác `aws`, cần thay `/aws/images/...` trong content hoặc chạy local/deploy theo base path tương ứng.
