<p align="center">
  <img src="./apps/desktop/src-tauri/icons/icon.png" width="120" height="120" alt="ClaudePrism" />
</p>

<h1 align="center">ClaudePrism</h1>

<p align="center">
  Không gian làm việc viết lách khoa học ưu tiên ngoại tuyến, được hỗ trợ bởi Claude.<br/>
  LaTeX + Python + 100+ kỹ năng khoa học — chạy trực tiếp trên máy tính để bàn.
</p>

<p align="center">
  <a href="./README.md">English</a> ·
  <a href="./README.ko.md">한국어</a> ·
  <a href="./README.ja.md">日本語</a> ·
  <a href="./README.zh-CN.md">简体中文</a> ·
  <a href="./README.vi.md">Tiếng Việt</a>
</p>

<p align="center">
  <img src="./assets/demo/main.webp" alt="Demo ClaudePrism" width="800" />
</p>

<p align="center">
  <a href="https://claudeprism.delibae.dev?utm_source=github&utm_medium=readme&utm_campaign=launch_v054">
    <img src="https://img.shields.io/badge/Website-claudeprism.dev-blue?style=flat-square&logo=googlechrome&logoColor=white" alt="Website" />
  </a>&nbsp;
  <a href="https://github.com/delibae/claude-prism/releases/latest/download/ClaudePrism-macOS.dmg">
    <img src="https://img.shields.io/badge/Tải_về-macOS_(Apple_Silicon)-black?style=for-the-badge&logo=apple&logoColor=white" alt="Tải về cho macOS" />
  </a>&nbsp;
  <a href="https://github.com/delibae/claude-prism/releases/latest/download/ClaudePrism-Windows-setup.exe">
    <img src="https://img.shields.io/badge/Tải_về-Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Tải về cho Windows" />
  </a>&nbsp;
  <a href="https://github.com/delibae/claude-prism/releases/latest/download/ClaudePrism-Linux.deb">
    <img src="https://img.shields.io/badge/Tải_về-Linux_(deb)-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Tải về cho Linux" />
  </a>
</p>
<p align="center">
  <a href="https://github.com/delibae/claude-prism/releases">
    <img src="https://img.shields.io/github/v/release/delibae/claude-prism?style=flat-square&label=Phiên%20bản%20mới%20nhất&color=green" alt="Phiên bản mới nhất" />
  </a>
</p>

---

## Tại sao chọn ClaudePrism?

[OpenAI Prism](https://openai.com/prism/) là một không gian làm việc LaTeX trên đám mây — bạn phải tải toàn bộ tệp và dữ liệu lên máy chủ của OpenAI để sử dụng.

ClaudePrism là lựa chọn thay thế **ưu tiên lưu trữ cục bộ** — các tệp của bạn được lưu trên ổ đĩa, biên dịch ngoại tuyến và chỉnh sửa trực tiếp trên máy. Các tính năng AI yêu cầu gửi nội dung đến Anthropic API để xử lý (xem [chính sách sử dụng dữ liệu](https://code.claude.com/docs/en/data-usage)).

| | OpenAI Prism | ClaudePrism |
|---|:---:|:---:|
| Mô hình AI | GPT-5.2 | **Claude Opus / Sonnet / Haiku** |
| Môi trường chạy | Trình duyệt (đám mây) | **Ứng dụng desktop gốc (Tauri 2 + Rust)** |
| LaTeX | Biên dịch trên đám mây | **Tectonic (nhúng sẵn, ngoại tuyến)** |
| Môi trường Python | — | **uv + venv tích hợp — thiết lập Python khoa học chỉ một cú nhấp** |
| Kỹ năng khoa học | — | **100+ kỹ năng theo lĩnh vực (tin sinh học, tin hóa học, ML, ...)** |
| Bắt đầu | Cần tạo tài khoản | **Cài xong là dùng — thư viện mẫu + trình hướng dẫn dự án** |
| Quản lý phiên bản | — | **Lịch sử dựa trên Git với nhãn & diff** |
| Mã nguồn | Độc quyền | **Mã nguồn mở (MIT)** |

### Dữ liệu & Quyền riêng tư

ClaudePrism lưu trữ và biên dịch tài liệu của bạn cục bộ — không có gì được tải lên máy chủ từ xa để lưu trữ. Tuy nhiên, khi bạn sử dụng các tính năng AI, **các câu lệnh và nội dung tệp mà Claude đọc sẽ được gửi đến Anthropic API để xử lý**, giống như bất kỳ công cụ LLM đám mây nào. Xem [chính sách sử dụng dữ liệu Claude Code](https://code.claude.com/docs/en/data-usage) để biết chính sách lưu giữ và các tùy chọn từ chối.

---

## Tính năng

### Môi trường Python (uv)
ClaudePrism tích hợp [uv](https://docs.astral.sh/uv/) — trình quản lý gói Python nhanh — trực tiếp vào ứng dụng. Một cú nhấp để cài uv, một cú nhấp để tạo môi trường ảo cấp dự án. Claude Code tự động sử dụng `.venv` khi chạy mã Python, vì vậy bạn có thể tạo biểu đồ, chạy script phân tích và xử lý dữ liệu mà không cần rời khỏi trình soạn thảo.

<p align="center">
  <img src="./assets/demo/python.webp" alt="Môi trường Python" width="600" />
</p>

### 100+ Kỹ năng Khoa học
Khám phá và cài đặt các kỹ năng theo lĩnh vực từ [K-Dense Scientific Skills](https://github.com/K-Dense-AI/claude-scientific-skills) — các câu lệnh và cấu hình công cụ được tuyển chọn kỹ lưỡng, giúp Claude có kiến thức chuyên sâu trong các lĩnh vực chuyên biệt:

| Lĩnh vực | Kỹ năng |
|--------|--------|
| **Tin sinh học & Bộ gen học** | Scanpy, BioPython, PyDESeq2, PySAM, gget, AnnData, ... |
| **Tin hóa học & Khám phá thuốc** | RDKit, DeepChem, DiffDock, PubChem, ChEMBL, ... |
| **Phân tích dữ liệu & Trực quan hóa** | Matplotlib, Seaborn, Plotly, Polars, scikit-learn, ... |
| **Học máy & AI** | PyTorch Lightning, Transformers, SHAP, UMAP, PyMC, ... |
| **Nghiên cứu lâm sàng** | ClinicalTrials.gov, ClinVar, DrugBank, FDA, ... |
| **Truyền thông khoa học** | Tổng quan tài liệu, Viết đề tài, Quản lý trích dẫn, ... |
| **Đa omics & Sinh học hệ thống** | scvi-tools, COBRApy, Reactome, Bioservices, ... |
| **Và nhiều hơn** | Khoa học vật liệu, Tự động hóa phòng thí nghiệm, Proteomics, Vật lý, ... |

Kỹ năng được cài đặt toàn cục (`~/.claude/skills/`) hoặc theo từng dự án, và Claude tự động tải chúng khi cần.

<p align="center">
  <img src="./assets/demo/scientific.webp" alt="Kỹ năng khoa học" width="700" />
</p>

### Bắt đầu nhanh với Thư viện mẫu & Trình hướng dẫn dự án
Chọn một mẫu (bài báo, luận văn, bài thuyết trình, poster, thư, v.v.), đặt tên, tùy chọn mô tả nội dung bạn đang viết — ClaudePrism sẽ thiết lập dự án và tạo nội dung ban đầu bằng AI. Kéo và thả các tệp tham khảo (PDF, BIB, hình ảnh) và bắt đầu viết ngay lập tức.

<p align="center">
  <img src="./assets/demo/starter.webp" alt="Thư viện mẫu & Trình hướng dẫn dự án" width="700" />
</p>

### Trợ lý AI Claude
Trò chuyện với Claude trực tiếp trong trình soạn thảo. Chọn giữa các mô hình Sonnet, Opus, Haiku với các mức độ suy luận có thể điều chỉnh. Phiên làm việc liên tục, sử dụng công cụ (chỉnh sửa tệp, bash, tìm kiếm) và các lệnh gạch chéo có thể mở rộng.

<p align="center">
  <img src="./assets/demo/claudecommand.webp" alt="Trợ lý AI Claude & Lệnh gạch chéo" width="600" />
</p>

### Lịch sử & Xem xét các thay đổi đề xuất
Mỗi lần lưu tạo ra một ảnh chụp nhanh trong kho Git cục bộ (`.claudeprism/history.git/`). Đánh nhãn các điểm kiểm tra quan trọng, duyệt qua diff giữa hai ảnh chụp nhanh bất kỳ và khôi phục các phiên bản trước. Khi Claude đề xuất chỉnh sửa, các thay đổi xuất hiện trong một bảng chuyên dụng với diff trực quan — chấp nhận hoặc từ chối từng đoạn, hoặc áp dụng/hoàn tác tất cả cùng lúc (`⌘Y` / `⌘N`).

<p align="center">
  <img src="./assets/demo/history.webp" alt="Lịch sử & Thay đổi đề xuất" width="700" />
</p>

### Biên dịch LaTeX ngoại tuyến
Tectonic được nhúng trực tiếp vào ứng dụng. Các gói được tải xuống một lần khi sử dụng lần đầu và lưu vào bộ nhớ đệm cục bộ. Sau đó, biên dịch hoạt động hoàn toàn ngoại tuyến mà không cần cài đặt TeX Live.

### Chụp & Hỏi
Nhấn `⌘X` để vào chế độ chụp, kéo để chọn bất kỳ vùng nào trong PDF — hình ảnh được chụp sẽ được ghim vào trình soạn thảo chat để bạn có thể hỏi Claude về nó ngay lập tức. Rất hữu ích để hỏi về các phương trình, hình, bảng hoặc nhận xét của người phản biện.

<p align="center">
  <img src="./assets/demo/capture_ask.webp" alt="Chụp & Hỏi" width="700" />
</p>

### Xem trước PDF trực tiếp
Kết xuất MuPDF gốc với hỗ trợ SyncTeX — nhấp vào một vị trí trong PDF để nhảy đến dòng nguồn tương ứng. Hỗ trợ thu phóng, chọn văn bản và chụp.

### Trình soạn thảo
CodeMirror 6 với tô sáng cú pháp LaTeX/BibTeX, kiểm tra lỗi theo thời gian thực, tìm & thay thế (regex) và hỗ trợ dự án đa tệp với lưu tự động.

### Thêm nữa
- **Tích hợp Zotero** — Quản lý thư mục và chèn trích dẫn dựa trên OAuth.

<p align="center">
  <img src="./assets/demo/zotero.webp" alt="Tích hợp Zotero" width="300" />
</p>

- **Lệnh gạch chéo** — Tích hợp sẵn (`/review`, `/init`) + các lệnh tùy chỉnh từ `.claude/commands/`.
- **Trình soạn thảo bên ngoài** — Mở dự án trong Cursor, VS Code, Zed hoặc Sublime Text.
- **Giao diện tối / sáng** — Tự động chuyển đổi.

---

## Cài đặt

Tải bản dựng mới nhất từ [GitHub Releases](https://github.com/delibae/claude-prism/releases).

## Đóng góp

Chúng tôi hoan nghênh các đóng góp! Xem [CONTRIBUTING.md](./CONTRIBUTING.md) để biết cách thiết lập môi trường phát triển, kiểm thử và hướng dẫn.

## Lời cảm ơn

Dự án này bắt đầu từ [Open Prism](https://github.com/assistant-ui/open-prism) bởi [assistant-ui](https://github.com/assistant-ui).

## Giấy phép

[MIT](./LICENSE)
