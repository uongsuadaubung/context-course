# Khóa học Context

Khóa học Context hướng dẫn **kỹ thuật ngữ cảnh (context engineering)** cho tác nhân AI hỗ trợ lập trình — cách cung cấp đúng kiến thức, công cụ và cấu trúc để tác nhân làm việc hiệu quả. Nội dung bao gồm toàn bộ hệ sinh thái kỹ thuật ngữ cảnh: **skill, MCP, plugin, tác nhân con**, và cả cách tự xây dựng một tác nhân từ đầu.

Bạn có thể [theo dõi tổ chức Context Course trên Hugging Face](https://huggingface.co/organizations/context-course/share/BcsYJAxCofWDZncivkBzafSjAcuAxOMWua) miễn phí.

| Học phần | Chủ đề | Mô tả |
| ---- | ----- | ----------- |
| 0 | Chào mừng và làm quen | Thiết lập công cụ, tham gia cộng đồng và chuẩn bị kiến thức cần thiết. |
| 1 | Skill: kiến thức có thể tái sử dụng | Học cách viết, sử dụng và chia sẻ skill để tác nhân chuyên sâu hơn trong từng nhiệm vụ. |
| 2 | MCP: Model Context Protocol | Xây dựng MCP server để tác nhân truy cập công cụ và dữ liệu bên ngoài. |
| 3 | Plugin: đóng gói để phân phối | Đóng gói skill và MCP server thành plugin hoạt động trên nhiều nền tảng tác nhân. |
| 4 | Tác nhân con: quy trình nhiều tác nhân | Điều phối các tác nhân chuyên biệt cho công việc phức tạp. |
| 5 | Hook: quan sát và kiểm soát vòng đời | Ghi nhật ký, chặn hoặc tự động hóa các bước của tác nhân, rồi trực quan hóa bằng Gradio. |
| 6 | Bổ sung: Nano Harness | Tự xây dựng một tác nhân tối giản để hiểu cách hoạt động bên trong. |

## Kiến thức cần có

- Kiến thức Python và dòng lệnh cơ bản
- Tài khoản Hugging Face ([đăng ký tại đây](https://hf.co/join))
- Một tác nhân lập trình: Claude Code, Codex hoặc giải pháp mã nguồn mở

## Tác nhân tham chiếu

Các ví dụ trong phiên bản này sử dụng xuyên suốt ba tác nhân:

- **Claude Code** — lệnh `claude` trong terminal
- **Codex** — CLI `codex` của OpenAI
- **OpenCode** — từ [opencode.ai](https://opencode.ai)

Các khái niệm cũng áp dụng được nếu bạn dùng Cursor hoặc GitHub Copilot, nhưng khóa học không hướng dẫn từng bước quy trình MCP và tiện ích mở rộng của hai công cụ đó.

## Bắt đầu nhanh

1. Mở bài [Chào mừng đến với Khóa học Context](units/vi/unit0/introduction.mdx).
2. Chọn và cài đặt một tác nhân lập trình theo hướng dẫn trong bài.
3. Mục lục và toàn bộ trang bài học tiếng Việt nằm trong `units/vi/_toctree.yml` và `units/vi/`.

Các bộ câu hỏi dùng cho hệ thống quiz cũng có bản tiếng Việt trong `quiz/data/vi/`.

## Trang tài liệu

GitHub Actions tự build tài liệu tiếng Anh và tiếng Việt rồi đăng lên GitHub Pages sau mỗi lần push lên `main`. Trang tiếng Việt: <https://uongsuadaubung.github.io/context-course/>.

## Chứng chỉ

| Chứng chỉ | Điều kiện |
| :---------- | :----------- |
| **Nền tảng Context** | Đạt yêu cầu các bài trắc nghiệm Học phần 1 và 2 |
| **Kỹ thuật Context** | Hoàn thành tất cả bài trắc nghiệm và dự án thực hành |

## Đóng góp

Chúng tôi hoan nghênh đóng góp!

- Phát hiện lỗi? [Tạo issue](https://github.com/huggingface/context-course/issues/new)
- Muốn cải thiện nội dung? [Gửi pull request](https://github.com/huggingface/context-course/pulls)
- Muốn bổ sung học phần? [Tạo issue để thảo luận](https://github.com/huggingface/context-course/issues/new)

## Trích dẫn khóa học

```bibtex
@misc{context-course,
  author = {Burtenshaw, Ben},
  title = {The Context Course: Context Engineering for Code Agents},
  year = {2025},
  howpublished = {\url{https://github.com/huggingface/context-course}},
  note = {GitHub repository},
}
```
