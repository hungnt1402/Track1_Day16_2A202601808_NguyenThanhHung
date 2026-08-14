# MEMO PHÂN TÍCH SẢN PHẨM AI

## 🎯 SẢN PHẨM ĐÃ CHỐT: **NOTION**

**Nhóm phân loại:** Nhóm 1 — Truyền thống hóa AI (SaaS truyền thống 2016 → AI-native 2025)

**Người thực hiện:** Nguyễn Thanh Hùng — 2A202601808 & Đỗ Quý Đức — 2A202601628

---

## CP0 — Chọn sản phẩm & khai phá nguồn

### ✅ Kiểm tra 3 tiêu chí chọn sản phẩm

| Tiêu chí | Kết quả | Bằng chứng |
|---|---|---|
| **1. AI đóng vai trò đủ lớn trong trải nghiệm** | ✅ Đạt | Notion 3.0 (18/09/2025) "rebuilt Notion AI from the ground up as Agents" — AI không còn là add-on mà là trục sản phẩm. Changelog 3 tháng gần nhất (5–8/2026) có **9/10 mục là tính năng AI/Agent**. |
| **2. Đủ dữ liệu công khai cho ≥6 cột mốc** | ✅ Vượt xa | Đã dựng được **~40 mốc ứng viên** (xem bảng dưới). Changelog gốc có đánh số version liên tục từ 2016. |
| **3. Use case & JTBD xác định rõ** | ✅ Đạt | JTBD gốc rõ: "gộp 5+ công cụ rời rạc (Word, Excel, PM tool, wiki) vào một nơi". Có điểm gãy JTBD rõ khi chuyển sang Agents — từ *"cho tôi chỗ để tự làm"* → *"làm hộ tôi"*. |

**Lý do chọn Notion thay vì Cursor/Perplexity:** cả 3 đều đủ nguồn, nhưng Notion có **vòng đời dài nhất (2013→2026)** và đi qua **2 lần pivot lớn** (2015 Kyoto rewrite, 2025 Agents). Cursor/Perplexity sinh ra đã AI-native nên thiếu chất liệu để phân tích *sự dịch chuyển* của JTBD — vốn là trọng tâm bài này.

---

### ✅ Nguồn đã tự mở kiểm chứng (yêu cầu ≥3)

| # | Nguồn | Loại | Link | Đã mở? | Có gì dùng được |
|---|---|---|---|---|---|
| 1 | Notion Releases (changelog gốc) | **Primary** | https://www.notion.com/releases | ✅ | Release notes có ngày + số version, phân trang ngược về quá khứ. Xương sống của timeline. |
| 2 | Notion Blog — "Behind the scenes: Notion AI" | **Primary** | https://www.notion.com/blog/behind-the-scenes-notion-ai | ✅ | First-party kể quyết định nội bộ: vì sao chọn phím **space** thay vì `/`, vì sao bật AI mặc định. Vàng cho phần phân tích design decision. |
| 3 | Product Hunt — Notion (25 launches) | **Primary** | https://www.producthunt.com/products/notion | ✅ | Ngày launch + upvote từng sản phẩm → đo được mức độ đón nhận. |
| 4 | Product Hunt — Notion Awards | **Primary** | https://www.producthunt.com/products/notion/awards | ✅ | Golden Kitty theo năm + ranking lịch sử. **Đã dùng để phân xử mâu thuẫn ngày** (xem mục dưới). |
| 5 | Notion 3.0: Agents (18/09/2025) | **Primary** | https://www.notion.com/releases/2025-09-18 | ✅ | Nguyên văn tuyên bố định vị lại sản phẩm. |
| 6 | Notion 2.21: Notion AI cho mọi người (22/02/2023) | **Primary** | https://www.notion.com/releases/2023-02-22 | ✅ | Ngày GA + giá $10/member/tháng + 20 AI responses miễn phí. |
| 7 | Ivan Zhao trên X — thông báo Notion 3.0 | **Primary** | https://x.com/ivanhzhao/status/1968761820241609063 | ✅ | Tweet founder: "the first Knowledge Work Agent in the world". |
| 8 | Wikipedia — Notion (productivity software) | Secondary | https://en.wikipedia.org/wiki/Notion_(productivity_software) | ✅ | Funding, M&A, mốc người dùng — có tham chiếu để lần ngược. |
| 9 | Contrary Research — Notion Business Breakdown | Secondary | https://research.contrary.com/company/notion | ✅ | Doanh thu, pricing tier, cạnh tranh, thị trường. ⚠️ có lỗi ngày (xem dưới). |
| 10 | TechCrunch — Notion launches agents | Secondary | https://techcrunch.com/2025/09/18/notion-launches-agents-for-data-analysis-and-task-automation/ | ✅ | Góc nhìn báo chí độc lập về Agents. |

---

### ⚠️ Mâu thuẫn nguồn đã phát hiện & phân xử

Đây là phần **quan trọng nhất** của CP0 — nếu bê nguyên tổng hợp AI vào memo sẽ sai ngày.

**Mâu thuẫn 1 — Notion 1.0 ra mắt tháng mấy 2016?**
- Nhiều blog thứ cấp (Medium, bullet.so) nói **tháng 3/2016**.
- Wikipedia nói **tháng 8/2016**.
- **Phân xử:** trang Product Hunt Awards ghi rõ *"August 2016: Notion 1.0 Web + Mac App (#1)"*. → **Chốt tháng 8/2016.** Con số "tháng 3" lan truyền sai trên các blog viết lại lẫn nhau.

**Mâu thuẫn 2 — Contrary Research ghi "March 2018: Released Notion 1.0"**
- Sai. Product Hunt xác nhận *"March 2018: Notion 2.0 (#1)"*. → Đó là **2.0**, không phải 1.0.

**Bài học ghi nhận:** các bản tổng hợp thứ cấp (kể cả research firm) chép sai ngày lẫn nhau. Mọi mốc vào timeline Step 1 **bắt buộc** đối chiếu changelog gốc hoặc Product Hunt.

---

### 📋 Danh sách mốc ứng viên thô (~40 mốc)

#### Giai đoạn A — Tiền sử & suýt chết (2013–2016)
| Mốc | Ngày | Nguồn |
|---|---|---|
| Notion Labs thành lập tại San Francisco (Ivan Zhao, Simon Last + đồng sáng lập) | 2013 | Wikipedia / Contrary |
| Akshay Kothari gia nhập làm COO (đã bán Pulse cho LinkedIn ~$90M) | 04/2013 | Contrary |
| Gọi seed ~$2M từ angel | 2013–2015 | Contrary |
| **Khủng hoảng:** tech stack cũ crash liên tục, gần hết tiền, cho nghỉ toàn bộ 4 nhân viên | 2015 | Contrary / Medium |
| Ivan vay mẹ $150K để duy trì | 2015 | Medium (⚠️ cần nguồn mạnh hơn) |
| **Pivot Kyoto:** 2 người sang Nhật, đập codebase viết lại từ đầu | 2015–2016 | Contrary |
| **Notion 1.0 (Web + Mac)** — #1 Product Hunt of the Day/Week/Month | **08/2016** | PH Awards ✅ |
| Golden Kitty Award 2016 | 2016 | PH Awards |

#### Giai đoạn B — Tăng trưởng SaaS truyền thống (2017–2021)
| Mốc | Ngày | Nguồn |
|---|---|---|
| Notion cho iOS — #5 tháng | 09/2017 | PH Awards |
| **Notion 2.0** — #1 Product Hunt tháng, công ty <10 người | 03/2018 | Wikipedia / PH Awards |
| Cán mốc 1 triệu người dùng | 09/2019 | Wikipedia |
| Gọi $50M (Index Ventures), định giá **$2B** | 01/2020 | Wikipedia |
| Bỏ giới hạn 1.000 block cho gói Free → unlimited blocks | 05/2020 | Wikipedia |
| Notion API beta — #2 tháng trên PH | 05/2021 | PH Awards |
| Mua lại Automate.io (tích hợp) | 09/2021 | Wikipedia |
| Gọi $275M (Coatue + Sequoia), định giá **$10B**, 20tr users | 10/2021 | Wikipedia |

#### Giai đoạn C — Bắt đầu chạm AI (2019–2022)
| Mốc | Ngày | Nguồn |
|---|---|---|
| Team đến văn phòng OpenAI xem demo GPT-3, thấy còn nhiều hạn chế | 2019 | Notion Blog ✅ |
| Simon Last nghịch DALL·E, thấy tín hiệu mô hình đang mạnh lên | đầu 2021 | Notion Blog ✅ |
| Mua lại Cron (lịch) | 09/06/2022 | Wikipedia |
| Mua lại Flowdash (workflow automation) | 07/2022 | Contrary |
| **Có early access GPT-4.** Ivan Zhao: *"holy shit, this thing can actually 'think.'"* | thu 2022 | Notion Blog ✅ |
| Ivan + Simon prototype Notion AI trong phòng khách sạn ở company offsite, ở nán lại 3 ngày | cuối 2022 | Notion Blog ✅ |
| **Notion AI ra mắt private alpha** — >2 triệu người vào waitlist; #1 PH Day/Week/Month | **16/11/2022** | PH Awards + Blog ✅ |
| Golden Kitty 2022: Product of the Year + AI + Most Innovative Use of Tech | 2022 | PH Awards |

#### Giai đoạn D — AI thành sản phẩm có giá (2023–2024)
| Mốc | Ngày | Nguồn |
|---|---|---|
| 10 tuần beta thu feedback, thiết kế lại hoàn toàn UI | 11/2022–02/2023 | Notion 2.21 ✅ |
| **Notion 2.21 — Notion AI GA cho mọi người**, $10/member/tháng, 20 lượt free | **22/02/2023** | Changelog ✅ |
| Quyết định thiết kế: dùng phím **space** làm entry point thay vì `/` | 2023 | Notion Blog ✅ |
| Quyết định: bật AI **mặc định** (Enterprise được opt-out) | 2023 | Notion Blog ✅ |
| Notion Projects (Kanban / DB / Calendar view) | 05/2023 | Contrary |
| Notion Q&A — sản phẩm AI thứ hai (hỏi đáp trên workspace) | 11/2023 | Notion Blog ✅ |
| 20+ tính năng enterprise (admin, security, compliance) | 10/2023 | Contrary |
| Golden Kitty 2023: Notion AI — Product of the Year + AI Features | 2023 | PH Awards |
| **Notion Calendar** — app standalone đầu tiên; Launch of the Week | **17–18/01/2024** | Wikipedia + PH |
| Mua lại Skiff (privacy/email) | 09/02/2024 | Wikipedia |
| Notion Sites — #3 ngày trên PH | 25/06/2024 | PH Awards |
| Notion Forms | 2024 | Contrary |
| Golden Kitty 2024: Notion Sites (No Code) + Notion Calendar (Productivity) | 2024 | PH Awards |

#### Giai đoạn E — Chuyển sang Agent (2025–2026)
| Mốc | Ngày | Nguồn |
|---|---|---|
| Notion Faces — #4 ngày trên PH | 10/01/2025 | PH Awards |
| **Notion Mail** — email client dựng trên nền Skiff, "first inbox that thinks like you"; 461 upvote | **15/04/2025** | PH ✅ |
| Lọt Forbes AI 50 | 04/2025 | Wikipedia |
| **AI Meeting Notes** — Launch of Day/Week/Month, **973 upvote (cao nhất mọi thời của Notion)** | **13/05/2025** | PH ✅ |
| Enterprise Search — trả lời <300ms xuyên workspace + tool ngoài | 2025 | Contrary |
| AI Connectors: Google Docs/Sheets/Slides, Slack, GitHub (Jira/Teams/SharePoint beta) | 2025 | Contrary |
| **NOTION 3.0 — AGENTS.** "Rebuilt Notion AI from the ground up as Agents". Chạy tự động 20+ phút, memory dựng trên chính page/database, chọn model Claude Sonnet 4 / GPT-5 | **18/09/2025** | Changelog ✅ |
| Vượt **$500M doanh thu năm**; >100 triệu users; 4tr khách trả tiền; >50% Fortune 500 | 2025 | Wikipedia / Contrary |
| **Notion Custom Agents** — "Anything you can do in Notion, your Agent can do for you"; 431 upvote | **25/02/2026** | PH ✅ |
| **Notion Developer Platform** (v3.5) — "Build on Notion, not just inside it"; Workers, DB sync, external agents; >1 triệu Custom Agent đã được tạo | **13–14/05/2026** | Changelog + PH ✅ |
| v3.6 — External Agents (Claude, Cursor), HTML blocks | 01/07/2026 | Changelog ✅ |
| Notion Agents — app iOS riêng | 08/07/2026 | Changelog ✅ |
| **Ship OS by Notion** — "the agent-native way to ship software" | **10/07/2026** | PH ✅ |
| Chia sẻ Notion Workers giữa các team | 09/07/2026 | Changelog ✅ |
| AI Meeting Notes có thể trigger Custom Agents | 31/07/2026 | Changelog ✅ |
| Chia sẻ context cho Custom Agents từ menu Share | 07/08/2026 | Changelog ✅ |
| **Khai tử Notion Mail** (thông báo 06/2026, đóng 22/09/2026) | **22/09/2026** | Wikipedia |

**Tổng: ~48 mốc ứng viên.** Yêu cầu tối thiểu là 6 → dư sức lọc ở Step 1.

---

### 🔍 Quan sát sớm để mang sang Step 1

Ba thứ đáng đào tiếp khi dựng timeline:

1. **Notion Mail chết chưa đầy 18 tháng sau khi ra mắt** (04/2025 → 09/2026), dù từng được PH đón nhận tốt. Đây là *counter-example* hiếm — cần tìm lý do chính thức. Giả thuyết: chiến lược Agent nuốt luôn use case của Mail.
2. **Đường cong upvote PH kể một câu chuyện:** AI Meeting Notes 973 → Custom Agents 431 → Developer Platform 221 → Ship OS 174. Sản phẩm càng "agent-native" thì đón nhận cộng đồng càng giảm. Cần kiểm xem đây là dấu hiệu thật hay chỉ do Product Hunt suy giảm lưu lượng chung.
3. **Điểm gãy JTBD:** 2016–2023 Notion bán *"chỗ để bạn tự dựng công cụ"*; từ 2025 bán *"agent làm hộ bạn"*. Đây là hai JTBD khác hẳn nhau, không phải một cái mở rộng. Trục chính của bài phân tích nên xoay quanh điểm gãy này.

---

### ⏭ Việc còn lại trước khi sang Step 1

- [ ] Xác minh mốc "vay mẹ $150K" bằng nguồn primary (phỏng vấn/podcast founder) — hiện mới có blog thứ cấp.
- [ ] Lần phân trang changelog về trước 05/2026 để lấy các mốc 2024–2025 trực tiếp từ nguồn gốc thay vì qua Wikipedia.
- [ ] Tìm thông báo chính thức lý do khai tử Notion Mail.

---
---

## CP1 — Timeline & revert nguyên lý

### ⚠️ Đính chính context của mốc 11/2022 (ví dụ trong đề bài ghi ngược)

Đề bài đưa hàng mẫu: *"11/2022 · Notion ra Notion AI (waitlist) · **ChatGPT vừa ra**, cả ngành docs đang hoang mang"*.

Kiểm chứng lại thì **ngược thứ tự**:

| Sự kiện | Ngày | Nguồn |
|---|---|---|
| Notion AI ra private alpha | **16/11/2022** | [Product Hunt Awards](https://www.producthunt.com/products/notion/awards) |
| ChatGPT ra research preview | **30/11/2022** | [History.com](https://www.history.com/this-day-in-history/november-30/chatgpt-released-openai) |

→ Notion AI đi **trước ChatGPT 14 ngày**. Đây không phải chuyện bắt bẻ ngày tháng — nó **đổi hẳn nguyên lý** của mốc này. Nếu Notion ra sau ChatGPT thì đó là nước đi *phòng thủ, chạy theo sóng*. Ra trước 14 ngày thì đó là nước đi *đặt cược dựa trên thông tin nội bộ* — họ có early access GPT-4 từ mùa thu 2022 và tin vào nó trước khi thị trường biết generative AI là gì. Cả bảng dưới đây đọc theo hướng thứ hai.

Và đây không phải lần duy nhất. Xem mục "Quy luật thời điểm" cuối phần.

---

### 📊 BẢNG TIMELINE — 8 cột mốc

| # | Thời điểm | Cập nhật | Context lúc đó | Nguyên lý |
|---|---|---|---|---|
| **1** | **08/2016** | **Notion 1.0 (Web + Mac)** — #1 Product Hunt Day/Week/Month. Đơn vị nguyên tử của sản phẩm là **block**, không phải file. Mọi thứ (chữ, bảng, ảnh, database) đều là block lồng nhau được. → [PH Awards](https://www.producthunt.com/products/notion/awards) | Evernote + Google Docs thống trị mảng note; Slack đang bùng nổ. Công ty vừa chết hụt: 2015 cho nghỉ toàn bộ nhân viên, sang Kyoto viết lại từ đầu, còn đúng 2 người. Không ai nói tới AI. | **Moat — dựng lớp dữ liệu có cấu trúc trước khi biết cần nó để làm gì.** Chọn block/database thay vì document là quyết định UX ở 2016, nhưng nó tạo ra thứ mà 7 năm sau LLM đọc được: dữ liệu **đã có schema**, không phải văn bản phẳng. Đối thủ lưu file; Notion lưu cấu trúc. Đây là moat duy nhất trong bảng không thể sao chép bằng cách gọi API. |
| **2** | **19/05/2020** | **Notion 2.8 — bỏ trần 1.000 block, gói Personal free thành unlimited.** Trước đó muốn ghi thoải mái phải trả $5/tháng. → [Changelog 2.8](https://www.notion.com/releases/2020-05-19) · [TechCrunch](https://techcrunch.com/2020/05/19/notion-drops-usage-limit-on-its-its-personal-free-tier/amp/) | COVID + WFH đẩy nhu cầu workspace lên đỉnh. Vừa gọi $50M ở định giá $2B (01/2020). Roam Research đang chiếm sóng trong giới power user. | **Vòng lặp học + B2C2B — đổi doanh thu cá nhân lấy khối lượng dữ liệu thật.** Bỏ trần block = mời user đổ *toàn bộ* đời sống công việc vào, không tự kiểm duyệt. Tiền chuyển sang thu ở gói Team. Không có nước đi này thì 2022 Notion AI không có gì để đọc — kho dữ liệu bị cắt cụt ở block thứ 1.000. Đây là mốc nạp nhiên liệu cho moat #1. |
| **3** | **16/11/2022** | **Notion AI ra private alpha (waitlist)** — hơn 2 triệu người đăng ký. #1 PH Day/Week/Month; Golden Kitty 2022 Product of the Year. → [PH Awards](https://www.producthunt.com/products/notion/awards) · [Notion Blog](https://www.notion.com/blog/behind-the-scenes-notion-ai) | **Trước ChatGPT 14 ngày.** Notion có early access GPT-4 từ thu 2022 — Ivan Zhao: *"holy shit, this thing can actually 'think.'"* Thị trường chưa có khái niệm "generative AI". | **Wrapper — nhưng là wrapper đặt đúng chỗ có moat.** Bản thân việc gọi GPT-4 thì ai cũng làm được và sẽ bị commoditize trong vài tháng. Giá trị nằm ở chỗ AI *đứng cạnh dữ liệu user đã có sẵn* — không phải tab mới, không phải copy-paste. Nguyên lý: khi lớp model là hàng hóa chung, khác biệt duy nhất là khoảng cách từ AI tới dữ liệu và workflow. |
| **4** | **22/02/2023** | **Notion 2.21 — Notion AI GA cho mọi người.** Add-on $10/member/tháng. Thiết kế lại toàn bộ UI sau 10 tuần alpha: entry point là phím **space** (không phải `/`), và **bật mặc định** cho mọi người. → [Changelog 2.21](https://www.notion.com/releases/2023-02-22) · [Notion Blog](https://www.notion.com/blog/behind-the-scenes-notion-ai) | ChatGPT đạt 100tr user/tháng. GPT-4 **chưa** public (14/03). Microsoft 365 Copilot **chưa** công bố (16/03). Google Duet AI còn xa (I/O tháng 5). Notion GA trước cả hai gã khổng lồ. | **Định nghĩa "tốt" + giảm ma sát nhận thức về 0.** Hai quyết định UI mới là phần đắt giá: chọn **space** vì đó là phím user *đã bấm* khi định viết — AI nằm trên đường đi sẵn có, không bắt học chỗ mới; **bật mặc định** vì nếu để opt-in thì vòng lặp học không bao giờ khởi động. Pricing $10/đầu người chốt luôn định nghĩa "tốt" = *tiết kiệm thời gian viết*, đo bằng số lượt dùng. Định nghĩa này sẽ bị chính họ phá ở mốc #7. |
| **5** | **14/11/2023** | **Notion 2.35 — Q&A by Notion AI (beta).** Không sinh chữ nữa mà **trả lời từ chính workspace**, có trích nguồn, và **chỉ đọc page user có quyền xem**. Phím tắt `Cmd+Shift+K` gọi từ bất kỳ đâu. → [Changelog 2.35](https://www.notion.com/releases/2023-11-14) · [Notion Blog](https://www.notion.com/blog/introducing-q-and-a) | Microsoft 365 Copilot GA 01/11/2023. OpenAI DevDay 06/11 ra GPTs + Assistants API — ai cũng tự dựng được chatbot. Cuộc đua chuyển từ "viết hộ" sang "biết việc của bạn". | **Moat dịch chuyển từ model sang corpus.** Đúng lúc khả năng sinh chữ thành miễn phí, Notion đổi sân sang thứ OpenAI không có: **dữ liệu riêng của tổ chức + mô hình phân quyền**. Ivan Zhao: *"Less searching, more doing."* Chi tiết quan trọng nhất là **respect permission** — đó là rào cản kỹ thuật lẫn pháp lý mà một wrapper thuần không dựng nổi, và là thứ mở cửa vào enterprise. |
| **6** | **13/05/2025** | **Hai nước đi trong cùng một ngày:** (a) **AI Meeting Notes** — gõ `/meet`, Notion ghi âm phòng họp, transcript + summary + action item rơi thẳng vào nơi project đang nằm. **973 upvote — cao nhất mọi thời của Notion trên PH**. (b) **Khai tử add-on AI $10/tháng**, gói toàn bộ AI vào gói **Business $20/seat**. Free/Plus từ nay **không mua được AI ở bất kỳ giá nào**. → [Product Hunt](https://www.producthunt.com/products/notion) · [Notion Pricing](https://www.notion.com/pricing) | Granola, Otter, Fireflies, Fathom đang chia nhau mảng meeting notes. Dữ liệu cuộc họp — nơi phần lớn quyết định được đưa ra — nằm **hoàn toàn ngoài** Notion. Granola thậm chí có integration đẩy notes *vào* Notion. PLG bottom-up đang chững quanh mốc $500M ARR. | **Vertical AI + chốt lại segment sẽ phục vụ.** Về sản phẩm: chiếm nguồn dữ liệu chưa từng thuộc về mình — Notion không thắng Granola ở chất lượng transcript, mà thắng ở chỗ transcript rơi thẳng cạnh doc/database liên quan. Về kinh doanh: bỏ add-on = **thôi bán AI cho cá nhân**, dồn AI thành lý do nâng lên gói team. Đây là **mốc gây dịch chuyển tệp user rõ nhất cả bảng** (xem CP2). Ra tính năng và đổi giá cùng ngày không phải trùng hợp: tính năng mạnh nhất được dùng làm đòn bẩy cho cú đổi giá. |
| **7** | **18/09/2025** | **NOTION 3.0 — AGENTS.** *"We've rebuilt Notion AI from the ground up as Agents."* Chạy tự động **20+ phút**, thao tác qua hàng chục page, memory dựng trên **chính page/database**, user chọn model (Claude Sonnet 4 / GPT-5). → [Changelog 3.0](https://www.notion.com/releases/2025-09-18) · [Ivan Zhao trên X](https://x.com/ivanhzhao/status/1968761820241609063) · [TechCrunch](https://techcrunch.com/2025/09/18/notion-launches-agents-for-data-analysis-and-task-automation/) | **Trước Claude Agent SDK 11 ngày** (29/09) và **trước OpenAI AgentKit 18 ngày** (06/10). Công ty vượt $500M doanh thu năm, >100tr user. Zhao gọi đây là *"the first Knowledge Work Agent in the world"*. | **Đổi định nghĩa "tốt" — từ output sang outcome — và đó mới là chỗ x10.** "Tốt" không còn là *câu trả lời hay* mà là *việc đã xong*. x10 **không đến từ model** (họ dùng model của Anthropic/OpenAI), mà từ chỗ agent có **quyền ghi** vào cấu trúc dữ liệu dựng từ mốc #1 và **memory là chính page/database** chứ không phải vector store rời. Đây là lúc 3 mốc đầu bảng trả cổ tức: agent của đối thủ đọc được file, agent của Notion sửa được schema. |
| **8** | **13/05/2026** | **Notion Developer Platform (v3.5) + External Agents (v3.6, 01/07/2026)** — *"Build on Notion, not just inside it"*. Workers, database sync, và **cho agent ngoài (Claude, Cursor) đọc/ghi trực tiếp vào Notion**. Hơn **1 triệu Custom Agent** đã được user tạo. → [Changelog](https://www.notion.com/releases) · [Product Hunt](https://www.producthunt.com/products/notion) | MCP thành chuẩn chung của ngành. Thực tế phũ: Claude và Cursor là agent **mạnh hơn** agent của chính Notion. Rủi ro lớn nhất không còn là mất user, mà là bị hạ cấp thành cái kho dữ liệu cho agent của người khác. | **Chống bị wrapper hóa ngược — chủ động thua ở lớp agent để giữ lớp dữ liệu.** Thay vì cố thắng cuộc đua model (không thắng nổi), Notion mở cửa mời agent mạnh nhất vào làm việc trên dữ liệu của mình, tự đặt mình làm **substrate**. Nguyên lý: khi không thể thắng ở lớp trên, hãy đảm bảo mọi người thắng ở lớp trên đều phải đi qua lớp của bạn. Con số 1tr Custom Agent là switching cost do chính user dựng nên. |

---

### 🔁 Quy luật thời điểm — thứ chỉ lộ ra khi xếp cả 8 mốc cạnh nhau

Ba lần Notion ra mắt AI lớn, cả ba đều **đi trước sóng nền tảng vài tuần**:

| Nước đi của Notion | Sóng nền tảng đến sau | Khoảng cách |
|---|---|---|
| Notion AI alpha — 16/11/2022 | ChatGPT — 30/11/2022 | **trước 14 ngày** |
| Notion AI GA — 22/02/2023 | MS 365 Copilot công bố — 16/03/2023 | **trước 22 ngày** |
| Notion 3.0 Agents — 18/09/2025 | Claude Agent SDK — 29/09/2025 | **trước 11 ngày** |

Ba lần không phải may mắn. Nguyên lý đứng sau: **early access mô hình là lợi thế thông tin có thời hạn** — Notion dùng cửa sổ vài tháng biết trước năng lực model để *ship* thay vì để *nghiên cứu*. Khi sóng đến, họ đã có người dùng thật và dữ liệu phản hồi thật, còn đối thủ mới bắt đầu ở vạch xuất phát.

---

### ❓ Vì sao chọn 8 mốc này mà loại mốc kia

**1. Loại các vòng gọi vốn và mốc người dùng** ($275M/định giá $10B 10/2021; 1tr user 2019; 100tr user + $500M doanh thu 2025).
→ Đây là **kết quả, không phải quyết định**. Chúng thuộc cột *Context*, không phải cột *Cập nhật*. Đưa vào bảng là nhầm thước đo với nước đi — và đúng là bẫy mà đề bài cảnh báo. Mình đã dùng chúng làm context cho mốc #2 và #7.

**2. Loại Notion Calendar (01/2024) và cả chuỗi M&A** (Automate.io 09/2021, Cron 06/2022, Flowdash 07/2022, Skiff 02/2024).
→ Đây là **mua năng lực, không phải đổi vị thế sản phẩm**. Cron → Notion Calendar là đưa một app rời vào bộ sản phẩm; nó không đổi định nghĩa "tốt", không đổi moat, không đổi segment. Bằng chứng chúng không đủ trọng lượng: Skiff mua 02/2024 → đẻ ra Notion Mail 04/2025 → **khai tử 09/2026**. Cả một nhánh đi hết vòng đời mà trục sản phẩm không hề đổi hướng. Một quyết định thật sự lớn thì không thể biến mất êm như vậy.

**3. Loại việc khai tử Notion Mail (22/09/2026)** — mốc mình cân nhắc kỹ nhất, vì đóng một sản phẩm *là* một quyết định thật.
→ Loại vì nó là **hệ quả của mốc #7, không phải nguyên nhân độc lập**. Khi agent làm được việc trên mọi bề mặt thì một email client riêng mất lý do tồn tại — quyết định thật đã được đưa ra vào 09/2025, cái chết 09/2026 chỉ là nó chạy hết đường. Đưa vào bảng sẽ **đếm hai lần cùng một nước đi**. (Vẫn giữ lại làm bằng chứng cho luận điểm ở ý 2.)

**4. Mốc suýt vào bảng: Notion API beta (05/2021).**
→ Là quyết định platform thật, nhưng chỉ đạt #2 tháng trên PH và không đổi mô hình kinh doanh lẫn định nghĩa "tốt". Cùng một luận điểm platform được đại diện **tốt hơn** bởi mốc #8 — phiên bản trưởng thành, có hệ quả đo được (>1tr Custom Agent) và có sức ép cạnh tranh rõ ràng. Chọn mốc nói lên nhiều nhất về một nguyên lý, không chọn mốc xảy ra sớm nhất.

---

### 🧭 Đọc cả bảng thành một câu

Notion dành 2016–2020 dựng một **lớp dữ liệu có cấu trúc** mà lúc đó chưa biết để làm gì, 2022–2023 **gắn AI vào đúng chỗ dữ liệu đã nằm sẵn**, 2023–2025 **chuyển moat từ model sang corpus** khi model thành hàng hóa chung, rồi 2025–2026 **đổi định nghĩa "tốt" từ trả lời sang làm xong** và chấp nhận làm nền cho agent của người khác để không bị hạ cấp thành cái kho.

Điểm gãy JTBD nằm giữa mốc #6 và #7: từ *"cho tôi chỗ để tự dựng công cụ"* sang *"làm hộ tôi"*. Đây là hai job khác hẳn nhau — sẽ đào tiếp ở Step 2.

---
---

## CP2 — Tệp user & JTBD

### 👤 Gọi tên hai người thật

**Early adopter — "Minh, 2017"**
> Product designer 28 tuổi ở startup 12 người tại SF. Mở Product Hunt mỗi sáng như đọc báo. Đã bỏ Evernote vì ức chế cấu trúc cứng nhắc, đang chắp vá Trello + Google Sheets + một file Markdown. Sẵn sàng ngồi cả tối thứ Bảy dựng lại workspace từ đầu cho vừa ý. **Tự chọn Notion**, tự trả $4/tháng, rồi tự đi thuyết phục cả team dùng theo.

**User hiện tại — "Hà, 2026"**
> Trưởng nhóm vận hành 34 tuổi ở công ty 800 người, không làm trong ngành tech. **Không chọn Notion — công ty phát cho.** Workspace đã có sẵn do team Ops dựng, chị chỉ vào đúng 3 database quen thuộc. Không biết `/` có bao nhiêu lệnh và không có nhu cầu biết. Việc bực nhất trong tuần: mất 30 phút lục Slack + Drive + biên bản họp để trả lời một câu hỏi mà chắc chắn đã có người trả lời rồi.

Khác biệt gốc rễ giữa hai người: **Minh đi tìm một cái hộp rỗng để tự lắp. Hà đi tìm một câu trả lời.** Mọi thứ còn lại là hệ quả.

---

### 📊 BẢNG SO SÁNH HAI TỆP

| | **Early adopters (2016 – 2019)** | **Tệp user hiện tại (2024 – 2026)** |
|---|---|---|
| **Đặc điểm** | Designer / PM / founder ở startup tech <30 người, 25–35 tuổi, SF–NY. Đọc Product Hunt hằng ngày. **Tinkerer**: coi việc setup công cụ là thú vui, không phải chi phí. Tự bỏ tiền túi. Chấp nhận sản phẩm thiếu tính năng (chưa có app iOS, chưa có API) để đổi lấy sự tự do lắp ráp. | Knowledge worker ở công ty 200–10.000 người, **hơn 50% Fortune 500 có team dùng**; ~80% user ngoài Mỹ. **Không phải tinkerer** — được cấp workspace dựng sẵn. Công ty trả tiền theo seat. Không chịu được sản phẩm thiếu tính năng: cần SSO, phân quyền, compliance, audit log. |
| **Bằng chứng** | Notion 1.0 #1 PH Day/Week/Month (08/2016); **150+ comment** ở lần launch đầu, **180+ comment** qua vài lần đầu — Ivan và Simon tự đọc và trả lời từng cái. Yêu cầu nổi nhất trong comment: **"làm app iOS đi"**. → [PH Story](https://www.producthunt.com/stories/how-notion-fostered-an-avid-community-on-product-hunt) | >100tr user, **4tr khách trả tiền**, ~$600M ARR đầu 2026. **>50% ARR đến từ khách có bật AI, tăng hơn 2x sau một năm.** Khách tên tuổi: Amazon, Nike, Toyota, Figma, OpenAI, Ramp, Vercel. → [Contrary](https://research.contrary.com/company/notion) · [Sacra](https://sacra.com/c/notion/) |
| **JTBD chính** | *"Khi quy trình làm việc của tôi không vừa với bất kỳ công cụ có sẵn nào, tôi muốn **tự lắp ra đúng công cụ mình cần trong một buổi tối**, để không phải bẻ cong cách làm việc của mình cho vừa khuôn Trello hay Evernote."* | *"Khi tôi cần một thông tin mà tôi biết chắc công ty đã có ở đâu đó, tôi muốn **hỏi một câu và nhận câu trả lời kèm nguồn ngay**, để không mất 30 phút lục lọi hoặc làm lại việc người khác đã làm."* <br><br>Và từ 2025 thêm một job nữa: *"Khi có việc lặp lại mỗi tuần, tôi muốn **giao hẳn nó cho ai đó làm xong**, chứ không phải được gợi ý cách làm."* |
| **Trước đó họ làm bằng gì** | Chắp vá **Evernote + Trello + Google Sheets + giấy note**, mỗi thứ giữ một mảnh; hoặc tự code một cái nội bộ rồi bỏ dở. Đau nhất là dữ liệu đứt đoạn giữa các công cụ. | **Hỏi đồng nghiệp trên Slack** (và chờ), tự search từng app một, hoặc **chấp nhận làm lại từ đầu** vì tìm không ra. Với việc lặp lại: tự làm tay mỗi tuần, hoặc dựng automation Zapier rồi để nó hỏng âm thầm. |
| **Cột mốc gây dịch chuyển** | — | **Mốc #2 (19/05/2020)** mở cửa: bỏ trần block → sinh viên + creator tràn vào, đẻ ra nền kinh tế template (Thomas Frank **$2.1M**, Easlo **$500K+**). Đây là tệp *cầu nối*, vẫn còn chất tinkerer. <br><br>**Mốc #5 (14/11/2023 — Q&A)** đổi job: lần đầu Notion bán *"trả lời hộ"* thay vì *"chỗ để bạn tự dựng"*. <br><br>**Mốc #6 (13/05/2025) là cú chốt** — bỏ add-on AI $10, gói AI vào Business $20/seat. Từ ngày đó **cá nhân không mua được AI ở bất kỳ giá nào**. Notion chính thức thôi bán AI cho Minh và chỉ bán cho công ty của Hà. <br><br>**Mốc #7 (18/09/2025 — Agents)** hoàn tất: PLG bottom-up chững ở $500M, agent là thứ mở được cửa enterprise. |

**Đọc bảng theo một câu:** tệp user không trôi dần — nó bị **một quyết định giá đẩy đi** vào ngày 13/05/2025.

---

### ⚖️ 4 FORCES

Phân tích theo hai chiều: lực **kéo user vào** Notion, và lực **giữ user ở lại** (với user đang dùng, quán tính đổi phe — nó chống lại việc rời đi).

#### 1. PUSH — lực đẩy khỏi hiện trạng ✦✦✦✦ (mạnh)
Nhân viên nhảy qua lại ~10 ứng dụng mỗi ngày; công ty Mỹ quản trung bình 275 SaaS app. Cái đau không phải "thiếu công cụ" mà là **"work about work"** — thời gian tìm lại thứ đã có. Chính là câu Ivan Zhao dùng để bán Q&A: *"Less searching, more doing."* Lực này đang mạnh lên theo thời gian, và nó không thuộc về riêng Notion.

#### 2. PULL — lực hút của giải pháp mới ✦✦✦ (khá, nhưng đang loãng)
Sức hút của "hỏi một câu, có câu trả lời kèm nguồn" và "giao việc cho agent chạy 20 phút" là thật — bằng chứng là >50% ARR đến từ khách bật AI, tăng 2x/năm. **Nhưng** đây là lực yếu nhất trong 4 lực xét về tính bền: Microsoft Copilot, Google Gemini, Glean đều hứa đúng một câu như vậy. Pull không phải nơi Notion có moat.

#### 3. ANXIETY — lo lắng khi chuyển sang ✦✦✦ (đáng kể, và đang tăng)
- **Dữ liệu công ty đưa cho LLM** — nên Notion phải bán zero data retention ở gói Enterprise.
- **Không có chế độ offline** — than phiền lặp đi lặp lại của cộng đồng, lý do số 1 người ta bỏ sang Obsidian.
- **Chi phí khó dự đoán**: từ 04/05/2026 Custom Agents tính **$10 / 1.000 credit**. Với người mua ở công ty, giá theo seat thì duyệt được, giá theo mức dùng thì phải giải trình — đây là ma sát mới Notion tự tạo ra.
- **Sợ dựng lại từ đầu**: chính lực này lại giữ user *ở lại* Notion mạnh hơn là cản họ vào.

#### 4. HABIT / INERTIA — quán tính ✦✦✦✦✦ (mạnh nhất — lực đang giữ user)
Đây là câu trả lời cho câu hỏi phản biện. Với Notion hôm nay, quán tính không nằm ở thói quen cá nhân mà ở **tài sản tập thể**:
- Workspace **là hệ điều hành của công ty** — hàng trăm người bồi đắp qua nhiều năm. Không ai "đổi Notion" được; phải **di cư cả tổ chức**.
- Dữ liệu nằm trong **cấu trúc riêng** (block/database lồng nhau từ mốc #1) — export ra Markdown là mất hết relation, rollup, view.
- **Hơn 1 triệu Custom Agent** do chính user dựng (tính đến 05/2026) — switching cost do khách hàng tự tay tạo ra, không phải Notion áp đặt.
- Cả một nền kinh tế template + creator bên ngoài neo thêm.

---

### ❓ Nếu lực mạnh nhất biến mất thì sao?

**Lực mạnh nhất là quán tính tổ chức — và cái đang bào mòn nó chính là nước đi của Notion ở mốc #8.**

Quán tính đó đứng được nhờ một giả định: **di cư dữ liệu là việc khổ, tốn nhiều tháng người.** Đó là lý do người ta ở lại dù bực chuyện offline hay chi phí credit.

Mốc #8 (05–07/2026) mở cho agent ngoài — Claude, Cursor — **đọc và ghi trực tiếp** vào Notion. Nhưng một agent đọc/ghi được toàn bộ workspace kèm cấu trúc thì cũng chính là **công cụ di cư tốt nhất từng tồn tại**. Việc trước đây cần đội tư vấn làm ba tháng, giờ về mức một prompt chạy qua đêm.

Nếu điều đó thành hiện thực, thứ tự lực đảo ngược:
- Quán tính rớt từ ✦✦✦✦✦ xuống ✦✦ — dữ liệu vẫn ở đó nhưng không còn *bị giam* ở đó.
- **Pull trở thành lực quyết định** — mà Pull lại đúng là ô Notion yếu nhất, vì đó là sân model, nơi Microsoft và Google chi nhiều hơn.

Nói gọn: **Notion đang tự tay tháo cái khóa từng giữ chân khách hàng, để đổi lấy việc không bị hạ cấp thành cái kho câm.** Đó là canh bạc thật sự của mốc #8 — và là chỗ nên soi kỹ nhất ở Step 3.

*Phản biện cho chính mình:* lập luận trên giả định export qua agent giữ được đầy đủ relation/rollup/permission — chưa ai chứng minh. Nếu MCP chỉ đọc được nội dung phẳng mà không dựng lại được cấu trúc ở nơi đến, thì quán tính vẫn nguyên. **Đây là điểm cần kiểm chứng, chưa phải kết luận.**

---
---

## CP3 — Ba dự đoán cho 6–12 tháng tới (08/2026 → giữa 2027)

### 🔮 Dự đoán 1 — *Loại: thay đổi mô hình kiếm tiền*

**Dự đoán:** Credit sẽ thôi là thứ phụ thu riêng cho Custom Agents mà trở thành **đơn vị tính tiền chính của toàn bộ AI trong Notion**, kèm theo gói **cam kết dung lượng credit theo năm** cho enterprise — seat vẫn còn nhưng tụt xuống vai trò giá sàn, không còn là trục tăng trưởng.

**Lập luận:** Đây là bước thứ ba của một chuỗi đã chạy 15 tháng, không phải suy đoán rời: mốc #6 (13/05/2025) bỏ add-on để dồn AI vào seat → 24/02/2026 Custom Agents mở meter riêng → 04/05/2026 bật tính tiền $10/1.000 credit. Ivan Zhao nói thẳng trong phỏng vấn 2026 rằng công ty đang *"transitioning to a usage-based business model"*. Quan trọng hơn lời nói là **cách họ dọn đường**: ngày 14/04/2026 hạ chi phí chạy agent **35–50%** và ra dashboard credit — **ba tuần trước khi meter bật**. Không ai đi dọn đường kỹ đến thế cho một khoản phụ thu; người ta chỉ làm vậy khi sắp chuyển cả mô hình. Nối về Step 2: người trả tiền bây giờ là công ty của Hà chứ không phải Minh, và chỉ khách enterprise mới ký được hợp đồng commit.

---

### 🔮 Dự đoán 2 — *Loại: đe dọa từ Big Tech + phản ứng bằng tính năng*

**Dự đoán:** Notion sẽ ra **lớp quản trị agent** (agent governance) như một sản phẩm bán được ở gói Enterprise — kiểm soát agent ngoài nào được vào workspace, ai được chạy, chạm được dữ liệu nào, tốn bao nhiêu credit — chứ không cạnh tranh tiếp ở chất lượng agent.

**Lập luận:** Microsoft đang biến **Agent 365 + governance** thành điểm phân biệt của 2026, và đó là sân Notion không thể bỏ trống sau khi tự mở cửa cho Claude và Cursor ở mốc #8 — mở cửa mà không có cửa kiểm soát thì chính là kịch bản bị hạ cấp thành cái kho mà mốc #8 sinh ra để tránh. Notion đã đặt viên gạch đầu: audit log hiện ghi được **agent nào chạy, đổi gì, ai kích hoạt**. Tin tuyển dụng xác nhận hướng đi — họ đang tuyển đội platform lo *"search and context infrastructure… agent context primitives"* với roadmap xoay quanh *"latency, cost, reliability, **security, enterprise readiness**"*. Nối về Step 1: đây đúng là công thức của mốc #5 lặp lại — khi không thắng nổi ở lớp model, hãy thắng ở lớp phân quyền.

---

### 🔮 Dự đoán 3 — *Loại: mở rộng segment*

**Dự đoán:** Notion sẽ ra **bộ agent đóng gói sẵn theo phòng ban** (Ops, HR, Legal, Finance, CSKH) — cài là chạy, không bắt khách tự dựng — và bán theo phòng ban thay vì theo toàn công ty.

**Lập luận:** Đây là dự đoán mọc thẳng ra từ một **mâu thuẫn** tìm được ở Step 2: chiến lược agent của Notion đòi user *tự dựng agent*, nhưng tệp user hiện tại **không phải là người tự dựng đồ**. Con số 1 triệu Custom Agent nghe to nhưng gần như chắc chắn do đám tinkerer còn sót lại dựng ra — Hà không dựng agent, Hà chỉ vào 3 database quen. Nếu không có agent làm sẵn thì cú đặt cược ở mốc #7 chỉ chạm được phần đỉnh của tệp khách. Tín hiệu tuyển dụng khớp: **Account Executive là vị trí tuyển nhiều nhất — 19 role trên tổng 213**, và Zhao nói *"sales hiring is changing right now"*. Tuyển sales dày đặc như vậy chỉ có nghĩa khi thứ đem đi bán là giải pháp đóng gói theo nghiệp vụ, không phải một cái hộp rỗng để khách tự lắp.

---

### 🎯 Dấu hiệu để tự chấm điểm (đặt mốc kiểm lại: 02/2027)

| Dự đoán | Đúng nếu thấy | Sai nếu thấy |
|---|---|---|
| 1 — Credit | Trang pricing xuất hiện gói credit theo năm / "committed usage"; AI thường (Q&A, viết) bắt đầu trừ credit | Notion rút lại meter, quay về AI không giới hạn theo seat |
| 2 — Governance | Ra bảng điều khiển quản trị agent riêng ở Enterprise; có chính sách chặn/duyệt agent ngoài | Agent ngoài vẫn vào bằng OAuth thường, quản trị không tách thành sản phẩm |
| 3 — Agent đóng gói | Có thư viện agent theo phòng ban trên trang chủ; case study bán theo phòng ban | Vẫn chỉ đẩy "tự dựng Custom Agent"; template do cộng đồng làm là chính |

---

### ❓ Tự tin nhất ở dự đoán nào — và giả định nào làm nó gãy?

**Tự tin nhất: Dự đoán 1.** Vì nó không đòi Notion phải quyết định gì mới — chuỗi đã chạy được ba nhịp, meter đã bật, và CEO đã nói ra miệng. Dự đoán 2 và 3 còn phụ thuộc vào lựa chọn chưa xảy ra; dự đoán 1 chỉ là kéo dài đường thẳng đang có.

**Giả định làm nó gãy: "mức tiêu thụ credit đủ đoán trước được để một CFO dám ký cam kết năm."**

Giả định này mong manh hơn vẻ ngoài, và bằng chứng chống lại nó nằm ngay trong dữ liệu mình đã đào:
- Cách tính tiền hiện tại là **hết credit thì toàn bộ Custom Agent dừng ngay lập tức**. Với một phòng vận hành đang chạy quy trình thật, đó không phải chuyện tiền — đó là rủi ro gián đoạn. Phòng mua hàng sẽ đọc ra điều đó ngay.
- Chính việc Notion phải hạ chi phí 35–50% *trước khi* bật meter là dấu hiệu **họ tự biết con số ước tính ban đầu làm khách hoảng**. Báo chí ghi nhận giá credit là *"a shock for many teams"*.

Nếu giả định sai, kịch bản ngược lại là: khách enterprise ép quay về giá theo seat để còn duyệt ngân sách được, Notion buộc phải bán "AI không giới hạn" ở một gói cao (giống Microsoft $30/seat) và credit teo lại thành phụ thu cho phần dùng vượt. Khi đó dự đoán 1 sai ở phần *"credit thành trục chính"*, dù vẫn đúng ở phần *"seat thành giá sàn"*.

**Điểm yếu chung của cả 3:** cả ba đều giả định Notion giữ được quyền tự quyết. Nếu thương vụ [SpaceX mua Anysphere](https://www.artezio.com/pressroom/blog/revolutionizes-architecture-proprietary/) báo hiệu một đợt thâu tóm rộng hơn trong mảng công cụ AI, thì một Notion bị mua sẽ đi theo lộ trình của công ty mẹ chứ không theo logic nội tại mà bảng timeline này dựng ra. Xác suất thấp, nhưng nếu xảy ra thì nó phủ định cả ba cùng lúc.
