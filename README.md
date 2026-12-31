# Thư Viện Thầy Cô MCP Server

[![Remote MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-0F766E?style=flat-square)](https://mcp.thuvienthayco.com/mcp)
[![Auth](https://img.shields.io/badge/Auth-OAuth%202.1%20%2B%20PKCE-2563EB?style=flat-square)](https://mcp.thuvienthayco.com/.well-known/oauth-authorization-server)
[![Tools](https://img.shields.io/badge/Tools-48%20Tools%20%2B%203%20Prompts-1D4ED8?style=flat-square)](#tool-catalog--danh-mục-công-cụ)
[![Website](https://img.shields.io/badge/Web-thuvienthayco.com-059669?style=flat-square)](https://thuvienthayco.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-gray?style=flat-square)](LICENSE)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-brixtonpham-thuvienthayco-mcp-3f076f6f/badge.svg)](https://www.tensorblock.co/mcp/servers/github-brixtonpham-thuvienthayco-mcp-3f076f6f)


**English** · **Tiếng Việt**

Remote Model Context Protocol (MCP) server for [**Thư Viện Thầy Cô**](https://thuvienthayco.com) — connecting Vietnamese K-12 teachers and learners directly to GDPT 2018 textbooks, KNTT & Global Success textbook solutions (Grades 1–12), CV 5512 lesson plan kits, CV 7991 / TT 27 exam kits, SKKN writing workflows, a Socratic AI tutor, spaced-repetition study notebooks, and structured IELTS / JLPT / TOPIK / HSK exam prep.

Máy chủ MCP từ xa (Remote MCP) chính thức của [**Thư Viện Thầy Cô**](https://thuvienthayco.com) — giúp giáo viên và học sinh Việt Nam tra cứu trực tiếp lời giải SGK/SBT (Kết nối tri thức, Global Success lớp 1–12), soạn giáo án CV 5512, soạn đề kiểm tra CV 7991 / TT 27, viết SKKN, học cùng gia sư Socrates, quản lý vở ôn tập ngắt quãng và luyện thi IELTS / JLPT / TOPIK / HSK ngay trong Claude, ChatGPT, Cursor hoặc VS Code.

---

## Remote Endpoint & Discovery

| Field | Value |
| --- | --- |
| **Remote MCP URL** | `https://mcp.thuvienthayco.com/mcp` |
| **Transport** | Streamable HTTP (stateless JSON responses) |
| **Authentication** | OAuth 2.1 + PKCE (`S256`), Dynamic Client Registration (`/register`), Client ID Metadata Document (CIMD) |
| **OAuth Metadata (RFC 8414)** | `https://mcp.thuvienthayco.com/.well-known/oauth-authorization-server` |
| **Protected Resource Metadata (RFC 9728)** | `https://mcp.thuvienthayco.com/.well-known/oauth-protected-resource/mcp` |
| **Setup Guide (Tiếng Việt)** | [thuvienthayco.com/ket-noi-claude](https://thuvienthayco.com/ket-noi-claude) |

> No local installation or API key copy-pasting is required. Clients authenticate through standard OAuth 2.1 consent on `thuvienthayco.com`.

---

## Quick Setup / Hướng dẫn kết nối

### Claude.ai & Claude Desktop

1. Open **Settings → Connectors** (Cài đặt → Trình kết nối).
2. Click **Add custom connector** (Thêm trình kết nối tùy chỉnh).
3. Enter the Remote MCP server URL:
   ```text
   https://mcp.thuvienthayco.com/mcp
   ```
4. Click **Connect** and sign in with your [thuvienthayco.com](https://thuvienthayco.com) account on the OAuth consent screen.

### ChatGPT

1. Open **Settings → Apps & Connectors** (or **Connectors** in Developer Mode).
2. Add a new remote MCP connector with URL:
   ```text
   https://mcp.thuvienthayco.com/mcp
   ```
3. Complete the OAuth 2.1 sign-in flow when prompted.

### Cursor

Add the server to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):

```json
{
  "mcpServers": {
    "thuvienthayco": {
      "url": "https://mcp.thuvienthayco.com/mcp"
    }
  }
}
```

Restart Cursor or reload MCP servers, then authorize via the browser prompt.

### VS Code

Add the server to `.vscode/mcp.json`:

```json
{
  "servers": {
    "thuvienthayco": {
      "type": "http",
      "url": "https://mcp.thuvienthayco.com/mcp"
    }
  }
}
```

Open the MCP server entry in VS Code and follow the OAuth sign-in prompt.

---

## Tool Catalog / Danh mục công cụ

The server exposes **48 tools** and **3 guided prompts** organized across 9 functional areas.

### 1. Giải SGK & SBT — KNTT 1–12 & Global Success (4 tools)

| Tool | Title | Description |
| --- | --- | --- |
| `find_solved_lessons` | Tìm bài tập SGK, SBT | Search solved textbook and workbook lessons (Grades 1–12, KNTT, Global Success) by grade, subject, series, or keyword. |
| `get_lesson_solutions` | Xem lời giải một bài học | Retrieve exercises, reasoning, and key concepts for a lesson (full worked solutions for verified teacher accounts; guided problem framing for learners). |
| `find_textbooks` | Tìm sách giáo khoa | List GDPT 2018 textbooks by grade and subject with `textbook_id` for outlines and lesson planning. |
| `get_textbook_outline` | Mục lục sách giáo khoa | Get chapters, lessons, printed page numbers, `lesson_id`, and direct reader links on `thuvienthayco.com`. |

### 2. Thư viện Tài liệu & Pháp quy — Education Library (2 tools)

| Tool | Title | Description |
| --- | --- | --- |
| `search_library` | Tìm trong thư viện | Search the free library on `thuvienthayco.com` for Ministry circulars, dispatches (Thông tư, Công văn), review outlines, and textbooks. |
| `get_library_document` | Đọc tài liệu thư viện | Read text previews of education regulations, circulars, and study outlines by document slug. |

### 3. Giáo án CV 5512, Đề kiểm tra CV 7991 / TT 27 & SKKN (6 tools)

| Tool | Title | Description |
| --- | --- | --- |
| `get_lesson_plan_kit` | Soạn giáo án theo CV 5512 | Load CV 5512 lesson plan structure, competency objectives, activities, and real textbook lesson content/exercises. |
| `get_exam_kit` | Soạn đề kiểm tra (CV 7991, TT 27) | Load exam matrix, specification table, question distribution, and scoring guidelines for CV 7991 (secondary/high school) or TT 27 (primary). |
| `get_skkn_kit` | Viết sáng kiến kinh nghiệm (SKKN) | Load the SKKN drafting workflow (problem statement, baseline reality, solutions, measured outcomes) and guide index. |
| `find_skkn_topics` | Gợi ý đề tài SKKN | Browse current-year SKKN topic ideas by school level and subject with problem framing and measurement ideas. |
| `get_skkn_guide_chapter` | Đọc cẩm nang SKKN | Read chapters of the provincial-level SKKN handbook (Chapters 1–2 free; Chapters 3–6 for paid plans). |
| `luu_tai_lieu` | Lưu tài liệu và tải .docx | Save a drafted lesson plan, exam paper, or SKKN to your `thuvienthayco.com` account and get a link to review and export `.docx`. |

### 4. Học cùng AI — Socratic Tutor (6 tools)

| Tool | Title | Description |
| --- | --- | --- |
| `hoc_cung_ai` | Học cùng AI | Open a textbook/workbook exercise in an interactive Socratic classroom with figures, progressive hints, and answer checks. |
| `hoc_bai_bat_ki` | Học bài bất kì | Start a Socratic study session for any problem or question provided by the learner (typed or from an image) in any subject or language. |
| `goi_y` | Gợi ý bậc tiếp theo | Unlock the next hint rung one step at a time (Problem → Approach → Concept → Steps → Final Answer after an attempt). |
| `kiem_tra_bai` | Kiểm tra câu trả lời | Check a learner's answer for the active exercise or follow-up similar exercise and record attempt history. |
| `ghi_tien_do` | Ghi tiến độ học | Record learner questions, reflections, confidence rating (1–3), or tutor evaluation for open-ended responses. |
| `tien_do_hoc_tap` | Tiến độ học tập | Review learning progress: completed exercises, independent solves, similar-problem mastery, and recent sessions. |

### 5. Vở học tập & Ôn tập ngắt quãng — Spaced Repetition Notebooks (9 tools)

| Tool | Title | Description |
| --- | --- | --- |
| `tao_vo` | Tạo vở | Create a study notebook by subject, chapter, or target exam date so reviews ramp up before test day. |
| `vo_cua_em` | Vở của người học | View notebooks, mistake logs, study plans, and confidence calibration (high-confidence mistakes). |
| `ghi_chu` | Ghi chú vào vở | Save learner-written notes, formulas, or text summaries into a notebook. |
| `them_the` | Thêm thẻ ôn | Add Q&A review cards or mistake cards into a notebook for scheduled spaced repetition. |
| `on_tap_hom_nay` | Gợi ý bài ôn hôm nay | Fetch the next interleaved batch of due review cards across all notebooks and mistake logs. |
| `tra_loi_the` | Trả lời thẻ ôn | Grade a review card response with confidence level and schedule the next review interval. |
| `tao_du_an` | Lập lộ trình ôn luyện | Create a goal-oriented study plan with a deadline and milestones. |
| `ghi_nhat_ky_du_an` | Ghi nhật ký lộ trình | Log progress updates, plan adjustments, or end-of-plan reflections for a study plan. |
| `xoa_trong_vo` | Xoá trong vở | Permanently delete a notebook, note, review card, or study plan after learner confirmation. |

### 6. Luyện thi IELTS Writing & Speaking (8 tools)

| Tool | Title | Description |
| --- | --- | --- |
| `ielts_bat_dau` | Bắt đầu luyện IELTS Writing & Speaking | Set target IELTS band, exam date, baseline level, and study motivation. |
| `ielts_de` | Lấy đề luyện IELTS Writing / Speaking | Generate a topic-based practice prompt for Writing (`w1`, `w2`) or Speaking (`s1`, `s2`, `s3`). |
| `ielts_nop` | Nộp bài IELTS Writing / Speaking | Submit a written essay or speaking transcript for rubric-based diagnostic feedback. |
| `ielts_ghi_danh_gia` | Ghi chẩn đoán bài luyện | Record criterion-level band diagnostics and calibration for a submitted IELTS practice task. |
| `ielts_luu_tu` | Lưu từ vào vở Từ vựng | Save selected English words/phrases with meanings and learner-written sentences to the Vocabulary notebook. |
| `ielts_bai_mau` | Xem bài tham khảo IELTS | Unlock annotated reference responses (Writing Task 2, Speaking Part 2) after submitting an attempt. |
| `ielts_tu_vung` | Từ vựng IELTS theo chủ đề | Browse topic-based IELTS vocabulary with definitions, collocations, and examples, and save chosen entries. |
| `ielts_tien_do` | Tiến độ luyện IELTS | Track band progression by criterion, bottleneck areas, days until exam, and due vocabulary cards. |

### 7. Ngoại ngữ (Anh, Nhật, Hàn, Trung) & Luyện thi JLPT / TOPIK / HSK (9 tools)

| Tool | Title | Description |
| --- | --- | --- |
| `ngoai_ngu_bat_dau` | Bắt đầu học ngoại ngữ | Save a language learning profile (English, Japanese, Korean, Chinese) with goals, level, daily minutes, and correction style. |
| `ngoai_ngu_hom_nay` | Hôm nay học ngoại ngữ gì | Start today's ready-made session: due flashcards, recurring error patterns, and a focused task sized to daily minutes. |
| `ngoai_ngu_luu` | Lưu lỗi và từ vào Sổ ngoại ngữ | Save recurring errors and chosen vocabulary into the language notebook for spaced-repetition review. |
| `thi_bat_dau` | Bắt đầu luyện thi JLPT, TOPIK, HSK | Set exam goals for JLPT, TOPIK / TOPIK Speaking / EPS-TOPIK, or HSK and inspect exam structure. |
| `thi_dang_bai` | Cách ra đề luyện JLPT, TOPIK, HSK | Load format specifications for crafting an original practice section matching the exam blueprint. |
| `thi_de` | Mở đề luyện thi | Open an interactive practice exam paper on the exam desk with server-side answer keys. |
| `thi_nop` | Nộp bài luyện thi | Submit objective answers for immediate server grading or submit writing/speaking responses for rubric grading. |
| `thi_ghi_ket_qua` | Ghi kết quả bài luyện thi | Record criterion score ranges and evidence quotes for a graded writing or speaking submission. |
| `thi_tien_do` | Tiến độ luyện thi JLPT, TOPIK, HSK | Track normalized score progress (0–100 scale), limiting criteria, countdown, and due review cards. |

### 8. Lộ trình Luyện thi có Cấu trúc — Structured Study Paths (2 tools)

| Tool | Title | Description |
| --- | --- | --- |
| `lo_trinh_bai` | Học một bài lộ trình | Load a structured lesson from study paths on `thuvienthayco.com` (IELTS, TOEIC, VSTEP, HSK, JLPT, TOPIK, communicative English, middle/high school English). |
| `lo_trinh_cham` | Kiểm tra câu trả lời bài lộ trình | Check practice answers server-side and mark the lesson complete on `thuvienthayco.com` once mastery reaches 80%+. |

### 9. Tài khoản & Góp ý — Account & Feedback (2 tools)

| Tool | Title | Description |
| --- | --- | --- |
| `my_account` | Tài khoản của tôi | Check the connected `thuvienthayco.com` account tier and remaining daily kit allowance. |
| `gop_y` | Gửi góp ý cho Thư Viện Thầy Cô | Submit user feedback or issue reports about any tool directly to the Thư Viện Thầy Cô team. |

### Built-in Prompts (3 prompts)

| Prompt | Description |
| --- | --- |
| `soan_giao_an` | Guided workflow for drafting a CV 5512 lesson plan aligned to a GDPT 2018 textbook lesson. |
| `soan_de_kiem_tra` | Guided workflow for building an exam matrix, specification table, questions, and answer key (CV 7991 / provincial guidelines). |
| `viet_skkn` | Guided workflow for drafting an experience initiative (SKKN) grounded in real classroom data. |

---

## Links & Support / Liên kết & Hỗ trợ

- **Website:** [https://thuvienthayco.com](https://thuvienthayco.com)
- **MCP Setup Guide:** [https://thuvienthayco.com/ket-noi-claude](https://thuvienthayco.com/ket-noi-claude)
- **Giải SGK & SBT:** [https://thuvienthayco.com/giai-sgk](https://thuvienthayco.com/giai-sgk)
- **Thư viện Tài liệu:** [https://thuvienthayco.com/thu-vien](https://thuvienthayco.com/thu-vien)
- **Support Email:** [support@thuvienthayco.com](mailto:support@thuvienthayco.com)

---

## License

Documentation and registry metadata in this repository are licensed under the [MIT License](LICENSE). The hosted service at `https://mcp.thuvienthayco.com/mcp` is operated by [Thư Viện Thầy Cô](https://thuvienthayco.com).
