# Memo Teardown — NOTION

**Nhóm:** _[điền tên nhóm]_

**Thành viên:**
1. Nguyễn Thanh Hùng — 2A202601808
2. Đỗ Quý Đức — 2A202601628

**Vì sao chọn sản phẩm này:** Notion là ca hiếm đi trọn vòng đời từ SaaS truyền thống (2016) thành sản phẩm AI-native (2026), qua **hai lần pivot lớn** — nên đọc được *sự dịch chuyển* của JTBD chứ không chỉ đọc một sản phẩm đứng yên. Nguồn công khai cực dày: changelog gốc đánh số version liên tục, blog first-party kể quyết định nội bộ, 25 lần launch trên Product Hunt.

> 📎 Ghi chú nguồn: bản đào nguồn thô đầy đủ (~48 mốc ứng viên, 10 nguồn đã tự mở kiểm chứng) nằm ở [WORKING-NOTES.md](WORKING-NOTES.md).

---

## §1. Timeline các cập nhật lớn

| Thời điểm | Cập nhật | Context lúc đó | Nguyên lý |
|---|---|---|---|
| **08/2016** | **Notion 1.0 (Web + Mac)** — #1 PH Day/Week/Month. Đơn vị nguyên tử là **block**, không phải file. → [PH Awards](https://www.producthunt.com/products/notion/awards) | Evernote + Google Docs thống trị. Công ty vừa chết hụt: 2015 cho nghỉ toàn bộ nhân viên, sang Kyoto viết lại từ đầu, còn 2 người. Không ai nói tới AI. | **Moat — dựng lớp dữ liệu có cấu trúc trước khi biết cần nó làm gì.** Chọn block/database thay vì document là quyết định UX ở 2016, nhưng tạo ra thứ 7 năm sau LLM đọc được: dữ liệu **đã có schema**. Đối thủ lưu file; Notion lưu cấu trúc. Là moat duy nhất trong bảng không sao chép được bằng cách gọi API. |
| **19/05/2020** | **Notion 2.8 — bỏ trần 1.000 block**, gói Personal free thành unlimited. Trước đó muốn ghi thoải mái phải trả $5/tháng. → [Changelog 2.8](https://www.notion.com/releases/2020-05-19) · [TechCrunch](https://techcrunch.com/2020/05/19/notion-drops-usage-limit-on-its-its-personal-free-tier/amp/) | COVID + WFH đẩy nhu cầu workspace lên đỉnh. Vừa gọi $50M ở định giá $2B. Roam Research đang chiếm sóng giới power user. | **Vòng lặp học + B2C2B — đổi doanh thu cá nhân lấy khối lượng dữ liệu thật.** Bỏ trần block = mời user đổ *toàn bộ* đời sống công việc vào, không tự kiểm duyệt. Tiền chuyển sang thu ở gói Team. Không có nước đi này thì 2022 Notion AI không có gì để đọc — kho dữ liệu bị cắt cụt ở block thứ 1.000. |
| **16/11/2022** | **Notion AI private alpha (waitlist)** — hơn 2 triệu người đăng ký. Golden Kitty 2022 Product of the Year. → [PH Awards](https://www.producthunt.com/products/notion/awards) · [Notion Blog](https://www.notion.com/blog/behind-the-scenes-notion-ai) | **Trước ChatGPT 14 ngày.** Notion có early access GPT-4 từ thu 2022 — Ivan Zhao: *"holy shit, this thing can actually 'think.'"* Thị trường chưa có khái niệm "generative AI". | **Wrapper — nhưng là wrapper đặt đúng chỗ có moat.** Gọi GPT-4 thì ai cũng làm được và sẽ bị commoditize trong vài tháng. Giá trị nằm ở chỗ AI *đứng cạnh dữ liệu user đã có sẵn* — không phải tab mới, không copy-paste. Khi lớp model là hàng hóa chung, khác biệt duy nhất là khoảng cách từ AI tới dữ liệu. |
| **22/02/2023** | **Notion 2.21 — AI GA cho mọi người.** Add-on $10/member/tháng. Thiết kế lại UI sau 10 tuần alpha: entry point là phím **space** (không phải `/`), **bật mặc định**. → [Changelog 2.21](https://www.notion.com/releases/2023-02-22) | ChatGPT đạt 100tr user/tháng. GPT-4 **chưa** public (14/03). MS 365 Copilot **chưa** công bố (16/03). Notion GA trước cả hai gã khổng lồ. | **Định nghĩa "tốt" + giảm ma sát nhận thức về 0.** Chọn **space** vì đó là phím user *đã bấm* khi định viết — AI nằm trên đường đi sẵn có, không bắt học chỗ mới. **Bật mặc định** vì để opt-in thì vòng lặp học không bao giờ khởi động. Giá $10/đầu người chốt định nghĩa "tốt" = *tiết kiệm thời gian viết*. Định nghĩa này sẽ bị chính họ phá ở mốc #7. |
| **14/11/2023** | **Notion 2.35 — Q&A.** Không sinh chữ nữa mà **trả lời từ chính workspace**, có trích nguồn, **chỉ đọc page user có quyền xem**. → [Changelog 2.35](https://www.notion.com/releases/2023-11-14) · [Notion Blog](https://www.notion.com/blog/introducing-q-and-a) | MS 365 Copilot GA 01/11/2023. OpenAI DevDay 06/11 ra GPTs + Assistants API — ai cũng tự dựng được chatbot. Cuộc đua chuyển từ "viết hộ" sang "biết việc của bạn". | **Moat dịch chuyển từ model sang corpus.** Đúng lúc khả năng sinh chữ thành miễn phí, Notion đổi sân sang thứ OpenAI không có: **dữ liệu riêng của tổ chức + mô hình phân quyền**. Chi tiết quan trọng nhất là **respect permission** — rào cản kỹ thuật lẫn pháp lý mà wrapper thuần không dựng nổi, và là cửa vào enterprise. |
| **13/05/2025** | **Hai nước đi cùng ngày:** (a) **AI Meeting Notes** — `/meet` ghi âm phòng họp, transcript + action item rơi thẳng vào nơi project đang nằm; **973 upvote, cao nhất mọi thời**. (b) **Khai tử add-on AI $10**, gói AI vào **Business $20/seat** — Free/Plus từ nay **không mua được AI ở bất kỳ giá nào**. → [Product Hunt](https://www.producthunt.com/products/notion) · [Notion Pricing](https://www.notion.com/pricing) | Granola, Otter, Fireflies chia nhau mảng meeting notes. Dữ liệu cuộc họp nằm **hoàn toàn ngoài** Notion. PLG bottom-up đang chững quanh $500M ARR. | **Vertical AI + chốt lại segment sẽ phục vụ.** Về sản phẩm: chiếm nguồn dữ liệu chưa từng thuộc về mình — Notion không thắng Granola ở chất lượng transcript mà ở chỗ transcript rơi thẳng cạnh doc/database liên quan. Về kinh doanh: bỏ add-on = **thôi bán AI cho cá nhân**. Ra tính năng và đổi giá cùng ngày không phải trùng hợp: tính năng mạnh nhất được dùng làm đòn bẩy cho cú đổi giá. |
| **18/09/2025** | **NOTION 3.0 — AGENTS.** *"We've rebuilt Notion AI from the ground up as Agents."* Chạy tự động **20+ phút**, memory dựng trên **chính page/database**, user chọn model (Claude Sonnet 4 / GPT-5). → [Changelog 3.0](https://www.notion.com/releases/2025-09-18) · [Ivan Zhao trên X](https://x.com/ivanhzhao/status/1968761820241609063) | **Trước Claude Agent SDK 11 ngày** (29/09), **trước OpenAI AgentKit 18 ngày** (06/10). Vượt $500M ARR, >100tr user. | **Đổi định nghĩa "tốt" — từ output sang outcome — và đó mới là chỗ x10.** "Tốt" không còn là *câu trả lời hay* mà là *việc đã xong*. x10 **không đến từ model** (họ dùng model của Anthropic/OpenAI) mà từ chỗ agent có **quyền ghi** vào cấu trúc dữ liệu dựng từ mốc #1, và **memory là chính page/database** chứ không phải vector store rời. Agent đối thủ đọc được file; agent Notion sửa được schema. |
| **13/05/2026** | **Developer Platform (v3.5) + External Agents (v3.6, 01/07)** — *"Build on Notion, not just inside it"*. Cho agent ngoài (**Claude, Cursor**) đọc/ghi trực tiếp vào Notion. Hơn **1 triệu Custom Agent** đã được user tạo. → [Changelog](https://www.notion.com/releases) · [TechCrunch](https://techcrunch.com/2026/05/13/notion-just-turned-its-workspace-into-a-hub-for-ai-agents/) | MCP thành chuẩn ngành. Thực tế phũ: Claude và Cursor là agent **mạnh hơn** agent của chính Notion. Rủi ro lớn nhất không còn là mất user mà là bị hạ cấp thành kho dữ liệu cho agent người khác. | **Chống bị wrapper hóa ngược — chủ động thua ở lớp agent để giữ lớp dữ liệu.** Thay vì cố thắng cuộc đua model (không thắng nổi), Notion mời agent mạnh nhất vào làm việc trên dữ liệu của mình, tự đặt mình làm **substrate**. Khi không thể thắng ở lớp trên, hãy đảm bảo mọi người thắng ở lớp trên đều phải đi qua lớp của bạn. |

### 🔁 Quy luật chỉ lộ ra khi xếp cả 8 mốc cạnh nhau

Ba lần Notion ra mắt AI lớn, cả ba đều **đi trước sóng nền tảng vài tuần**:

| Nước đi của Notion | Sóng nền tảng đến sau | Khoảng cách |
|---|---|---|
| Notion AI alpha — 16/11/2022 | [ChatGPT — 30/11/2022](https://www.history.com/this-day-in-history/november-30/chatgpt-released-openai) | **trước 14 ngày** |
| Notion AI GA — 22/02/2023 | MS 365 Copilot công bố — 16/03/2023 | **trước 22 ngày** |
| Notion 3.0 Agents — 18/09/2025 | Claude Agent SDK — 29/09/2025 | **trước 11 ngày** |

Ba lần thì không phải may. Nguyên lý: **early access mô hình là lợi thế thông tin có thời hạn** — Notion dùng cửa sổ vài tháng biết trước năng lực model để *ship* thay vì để *nghiên cứu*. Khi sóng đến, họ đã có user thật và dữ liệu phản hồi thật.

> ⚠️ **Đính chính so với ví dụ trong đề bài.** Đề đưa hàng mẫu *"11/2022 · Notion AI · **ChatGPT vừa ra**…"*. Kiểm chứng lại thì ngược thứ tự: Notion AI alpha **16/11/2022**, ChatGPT **30/11/2022**. Đây không phải bắt bẻ ngày tháng — nó đổi hẳn nguyên lý: ra *sau* ChatGPT là nước đi chạy theo sóng; ra *trước* 14 ngày là đặt cược dựa trên lợi thế thông tin nội bộ.

### Vì sao chọn những mốc này

Tiêu chí: một mốc phải **đổi ít nhất một trong ba thứ** — định nghĩa "tốt", cấu trúc moat, hoặc tệp khách hàng được phục vụ. Đã loại: **các vòng gọi vốn và mốc người dùng** ($10B 2021, 100tr user 2025) vì đó là *kết quả*, thuộc cột Context chứ không phải cột Cập nhật — nhầm thước đo với nước đi. **Chuỗi M&A** (Cron, Skiff, Automate.io) vì là mua năng lực, không đổi vị thế; bằng chứng: Skiff mua 02/2024 → đẻ Notion Mail 04/2025 → khai tử 09/2026, cả nhánh đi hết vòng đời mà trục sản phẩm không đổi hướng. **Việc khai tử Notion Mail** — cân nhắc lâu nhất vì đóng một sản phẩm *là* quyết định thật — loại vì nó là **hệ quả của mốc #7 chứ không phải nguyên nhân độc lập**; đưa vào sẽ đếm hai lần cùng một nước đi. **Notion API beta (05/2021)** suýt vào bảng, nhưng cùng luận điểm platform được đại diện tốt hơn bởi mốc #8 — phiên bản trưởng thành, có hệ quả đo được.

---

## §2. Tệp user & JTBD

### Gọi tên hai người thật

**Early adopter — "Minh, 2017":** Product designer 28 tuổi ở startup 12 người tại SF. Mở Product Hunt mỗi sáng như đọc báo. Đã bỏ Evernote vì ức chế cấu trúc cứng nhắc, đang chắp vá Trello + Google Sheets. Sẵn sàng ngồi cả tối thứ Bảy dựng lại workspace cho vừa ý. **Tự chọn Notion**, tự trả $4/tháng, rồi tự đi thuyết phục cả team.

**User hiện tại — "Hà, 2026":** Trưởng nhóm vận hành 34 tuổi ở công ty 800 người, không thuộc ngành tech. **Không chọn Notion — công ty phát cho.** Workspace do team Ops dựng sẵn, chị chỉ vào đúng 3 database quen. Không biết `/` có bao nhiêu lệnh và không có nhu cầu biết. Việc bực nhất trong tuần: mất 30 phút lục Slack + Drive + biên bản họp để trả lời một câu chắc chắn đã có người trả lời rồi.

> Khác biệt gốc rễ: **Minh đi tìm một cái hộp rỗng để tự lắp. Hà đi tìm một câu trả lời.** Mọi thứ còn lại là hệ quả.

| | **Early adopters (2016–2019)** | **Tệp hiện tại (2024–2026)** |
|---|---|---|
| **Đặc điểm** | Designer / PM / founder ở startup tech <30 người, 25–35 tuổi, SF–NY. Đọc Product Hunt hằng ngày. **Tinkerer** — coi việc setup công cụ là thú vui, không phải chi phí. Tự bỏ tiền túi. Chấp nhận sản phẩm thiếu tính năng (chưa có iOS, chưa có API) để đổi lấy tự do lắp ráp. | Knowledge worker ở công ty 200–10.000 người; **>50% Fortune 500 có team dùng**; ~80% user ngoài Mỹ. **Không phải tinkerer** — được cấp workspace dựng sẵn. Công ty trả theo seat. Không chịu được sản phẩm thiếu tính năng: cần SSO, phân quyền, compliance, audit log. |
| **Bằng chứng** | #1 PH Day/Week/Month (08/2016); **150+ comment** lần launch đầu, **180+ comment** qua vài lần đầu — Ivan và Simon tự đọc và trả lời từng cái. Yêu cầu nổi nhất: *"làm app iOS đi"*. → [PH Story](https://www.producthunt.com/stories/how-notion-fostered-an-avid-community-on-product-hunt) | >100tr user, **4tr khách trả tiền**, ~$600M ARR đầu 2026. **>50% ARR đến từ khách có bật AI, tăng hơn 2x sau một năm.** Khách: Amazon, Nike, Toyota, Figma, OpenAI, Ramp, Vercel. → [Contrary](https://research.contrary.com/company/notion) · [Sacra](https://sacra.com/c/notion/) |
| **JTBD chính** | *"Khi quy trình làm việc của tôi không vừa với bất kỳ công cụ có sẵn nào, tôi muốn **tự lắp ra đúng công cụ mình cần trong một buổi tối**, để không phải bẻ cong cách làm việc của mình cho vừa khuôn Trello hay Evernote."* | *"Khi tôi cần một thông tin mà tôi biết chắc công ty đã có ở đâu đó, tôi muốn **hỏi một câu và nhận câu trả lời kèm nguồn ngay**, để không mất 30 phút lục lọi hoặc làm lại việc người khác đã làm."*<br><br>Từ 2025 thêm một job: *"Khi có việc lặp lại mỗi tuần, tôi muốn **giao hẳn nó cho ai đó làm xong**, chứ không phải được gợi ý cách làm."* |
| **Trước đó họ làm bằng cách nào** | Chắp vá **Evernote + Trello + Google Sheets + giấy note**, mỗi thứ giữ một mảnh; hoặc tự code một cái nội bộ rồi bỏ dở. Đau nhất là dữ liệu đứt đoạn giữa các công cụ. | **Hỏi đồng nghiệp trên Slack** (và chờ), tự search từng app một, hoặc **chấp nhận làm lại từ đầu** vì tìm không ra. Với việc lặp lại: làm tay mỗi tuần, hoặc dựng automation Zapier rồi để nó hỏng âm thầm. |

### Dịch chuyển tệp — mốc nào gây ra?

Tệp user **không trôi dần — nó bị một quyết định giá đẩy đi.**

- **Mốc #2 (19/05/2020)** mở cửa: bỏ trần block → sinh viên + creator tràn vào, đẻ ra nền kinh tế template (Thomas Frank **$2.1M**, Easlo **$500K+**). Đây là tệp *cầu nối*, vẫn còn chất tinkerer.
- **Mốc #5 (14/11/2023 — Q&A)** đổi job: lần đầu Notion bán *"trả lời hộ"* thay vì *"chỗ để bạn tự dựng"*.
- **Mốc #6 (13/05/2025) là cú chốt.** Bỏ add-on AI $10, gói AI vào Business $20/seat → **cá nhân không mua được AI ở bất kỳ giá nào**. Notion chính thức thôi bán AI cho Minh và chỉ bán cho công ty của Hà.
- **Mốc #7 (18/09/2025 — Agents)** hoàn tất: PLG bottom-up chững ở $500M, agent là thứ mở được cửa enterprise.

### Switching cost — map 4 forces

| Lực | Mức | Nội dung |
|---|---|---|
| **PUSH** — đẩy khỏi hiện trạng | ✦✦✦✦ | Nhân viên nhảy ~10 app mỗi ngày; công ty Mỹ quản trung bình 275 SaaS app. Cái đau không phải "thiếu công cụ" mà là **"work about work"** — thời gian tìm lại thứ đã có. Chính là câu Ivan Zhao dùng bán Q&A: *"Less searching, more doing."* Lực này đang mạnh lên, và **không thuộc riêng Notion**. |
| **PULL** — hút của giải pháp mới | ✦✦✦ | "Hỏi một câu có câu trả lời kèm nguồn" + "giao việc cho agent chạy 20 phút" là sức hút thật — >50% ARR từ khách bật AI, tăng 2x/năm. **Nhưng** Microsoft Copilot, Gemini, Glean đều hứa đúng một câu như vậy. Pull **không phải nơi Notion có moat**. |
| **ANXIETY** — lo khi chuyển sang | ✦✦✦ | Dữ liệu công ty đưa cho LLM (nên phải bán zero data retention ở Enterprise). **Không có offline mode** — lý do số 1 người ta bỏ sang Obsidian. **Chi phí khó dự đoán**: từ 04/05/2026 Custom Agents tính **$10/1.000 credit**; giá theo seat thì duyệt được, giá theo mức dùng thì phải giải trình. |
| **HABIT / INERTIA** — quán tính | ✦✦✦✦✦ | **Lực mạnh nhất.** Không nằm ở thói quen cá nhân mà ở **tài sản tập thể**: workspace **là hệ điều hành của công ty**, hàng trăm người bồi đắp qua nhiều năm — không ai "đổi Notion" được, phải **di cư cả tổ chức**. Dữ liệu nằm trong cấu trúc riêng (block/database từ mốc #1) — export ra Markdown là mất hết relation, rollup, view. **>1 triệu Custom Agent** do chính user dựng: switching cost do khách hàng tự tay tạo ra. |

**Nếu lực mạnh nhất biến mất?** Quán tính tổ chức đứng được nhờ một giả định: **di cư dữ liệu là việc khổ.** Mốc #8 mở cho Claude/Cursor đọc-ghi trực tiếp — nhưng một agent đọc/ghi được toàn bộ workspace kèm cấu trúc **cũng chính là công cụ di cư tốt nhất từng tồn tại**. Việc trước cần đội tư vấn ba tháng, giờ về mức một prompt chạy qua đêm. Khi đó quán tính rớt từ ✦✦✦✦✦ xuống ✦✦, và **Pull thành lực quyết định — đúng ô Notion yếu nhất**. Nói gọn: Notion đang tự tay tháo cái khóa từng giữ chân khách hàng, để đổi lấy việc không bị hạ cấp thành cái kho câm.

*Tự phản biện:* lập luận trên giả định export qua agent giữ được đầy đủ relation/rollup/permission — **chưa ai chứng minh**. Nếu MCP chỉ đọc được nội dung phẳng mà không dựng lại được cấu trúc ở nơi đến thì quán tính vẫn nguyên. Đây là điểm cần kiểm chứng, chưa phải kết luận.

---

## §3. Ba dự đoán hướng đi (08/2026 → giữa 2027)

### Dự đoán 1 *(loại: thay đổi mô hình kiếm tiền)*

- **Dự đoán:** Credit sẽ thôi là phụ thu riêng cho Custom Agents mà trở thành **đơn vị tính tiền chính của toàn bộ AI trong Notion**, kèm gói **cam kết dung lượng credit theo năm** cho enterprise — seat vẫn còn nhưng tụt xuống vai trò giá sàn, không còn là trục tăng trưởng.
- **Lập luận:** Đây là bước thứ ba của chuỗi đã chạy 15 tháng, không phải suy đoán rời — mốc #6 (13/05/2025) bỏ add-on dồn AI vào seat → 24/02/2026 Custom Agents mở meter riêng → 04/05/2026 bật tính tiền $10/1.000 credit; Ivan Zhao nói thẳng công ty đang *"transitioning to a usage-based business model"*. Quan trọng hơn lời nói là **cách họ dọn đường**: ngày 14/04/2026 hạ chi phí chạy agent **35–50%** và ra dashboard credit — **ba tuần trước khi meter bật**; không ai dọn đường kỹ vậy cho một khoản phụ thu. Nối về §2: người trả tiền giờ là công ty của Hà chứ không phải Minh, và chỉ khách enterprise mới ký được hợp đồng commit.

### Dự đoán 2 *(loại: đe dọa từ Big Tech + phản ứng bằng tính năng)*

- **Dự đoán:** Notion sẽ ra **lớp quản trị agent** (agent governance) như sản phẩm bán được ở gói Enterprise — kiểm soát agent ngoài nào được vào workspace, ai được chạy, chạm dữ liệu nào, tốn bao nhiêu credit — chứ không cạnh tranh tiếp ở chất lượng agent.
- **Lập luận:** Microsoft đang biến **Agent 365 + governance** thành điểm phân biệt của 2026, và đó là sân Notion không thể bỏ trống sau khi tự mở cửa cho Claude/Cursor ở mốc #8 — mở cửa mà không có cửa kiểm soát thì chính là kịch bản bị hạ cấp thành cái kho mà mốc #8 sinh ra để tránh. Notion đã đặt viên gạch đầu: audit log hiện ghi được **agent nào chạy, đổi gì, ai kích hoạt**; tin tuyển dụng xác nhận họ đang tuyển đội platform lo *"search and context infrastructure… agent context primitives"* với roadmap xoay quanh *"latency, cost, reliability, **security, enterprise readiness**"*. Nối về §1: đây đúng là công thức mốc #5 lặp lại — khi không thắng nổi ở lớp model, hãy thắng ở lớp phân quyền.

### Dự đoán 3 *(loại: mở rộng segment)*

- **Dự đoán:** Notion sẽ ra **bộ agent đóng gói sẵn theo phòng ban** (Ops, HR, Legal, Finance, CSKH) — cài là chạy, không bắt khách tự dựng — và bán theo phòng ban thay vì theo toàn công ty.
- **Lập luận:** Dự đoán này mọc thẳng từ một **mâu thuẫn** tìm được ở §2: chiến lược agent của Notion đòi user *tự dựng agent*, nhưng tệp user hiện tại **không phải người tự dựng đồ** — con số 1 triệu Custom Agent nghe to nhưng gần như chắc chắn do đám tinkerer còn sót lại dựng ra; Hà không dựng agent, Hà chỉ vào 3 database quen. Không có agent làm sẵn thì cú đặt cược ở mốc #7 chỉ chạm được phần đỉnh của tệp khách. Tín hiệu tuyển dụng khớp: **Account Executive là vị trí tuyển nhiều nhất — 19 role trên tổng 213**, và Zhao nói *"sales hiring is changing right now"*; tuyển sales dày đặc như vậy chỉ có nghĩa khi thứ đem bán là giải pháp đóng gói theo nghiệp vụ, không phải cái hộp rỗng để khách tự lắp.

### Dấu hiệu để tự chấm điểm — đặt mốc kiểm lại 02/2027

| Dự đoán | Đúng nếu thấy | Sai nếu thấy |
|---|---|---|
| 1 — Credit | Pricing page có gói credit theo năm / "committed usage"; AI thường (Q&A, viết) bắt đầu trừ credit | Notion rút meter, quay về AI không giới hạn theo seat |
| 2 — Governance | Bảng điều khiển quản trị agent riêng ở Enterprise; có chính sách chặn/duyệt agent ngoài | Agent ngoài vẫn vào bằng OAuth thường, quản trị không tách thành sản phẩm |
| 3 — Agent đóng gói | Thư viện agent theo phòng ban trên trang chủ; case study bán theo phòng ban | Vẫn chỉ đẩy "tự dựng Custom Agent"; template do cộng đồng làm là chính |

### Tự tin nhất ở dự đoán nào — giả định nào làm nó gãy?

**Tự tin nhất: Dự đoán 1**, vì nó không đòi Notion quyết định gì mới — chuỗi đã chạy ba nhịp, meter đã bật, CEO đã nói ra miệng. Dự đoán 2 và 3 còn phụ thuộc lựa chọn chưa xảy ra; dự đoán 1 chỉ là kéo dài đường thẳng đang có.

**Giả định làm nó gãy: "mức tiêu thụ credit đủ đoán trước được để một CFO dám ký cam kết năm."** Giả định này mong manh hơn vẻ ngoài, và bằng chứng chống lại nằm ngay trong dữ liệu đã đào: cách tính hiện tại là **hết credit thì toàn bộ Custom Agent dừng ngay lập tức** — với phòng vận hành đang chạy quy trình thật, đó không phải chuyện tiền mà là rủi ro gián đoạn, phòng mua hàng sẽ đọc ra ngay. Và chính việc Notion phải hạ chi phí 35–50% *trước khi* bật meter là dấu hiệu họ tự biết con số ước tính ban đầu làm khách hoảng; báo chí ghi nhận giá credit là *"a shock for many teams"*. Nếu giả định sai, kịch bản ngược lại: khách enterprise ép quay về giá theo seat để duyệt được ngân sách, Notion phải bán "AI không giới hạn" ở một gói cao (giống Microsoft $30/seat) và credit teo lại thành phụ thu vượt mức.

**Điểm yếu chung của cả 3:** đều giả định Notion giữ được quyền tự quyết. Nếu thương vụ SpaceX mua Anysphere báo hiệu một đợt thâu tóm rộng hơn trong mảng công cụ AI, một Notion bị mua sẽ đi theo lộ trình công ty mẹ chứ không theo logic nội tại mà bảng timeline này dựng ra. Xác suất thấp, nhưng nếu xảy ra thì phủ định cả ba cùng lúc.

---

## §4. AI Log

> ⚠️ **Bảng dưới chỉ khai phần việc của Nguyễn Thanh Hùng.** Theo yêu cầu "mỗi người tự khai phần việc của mình, không ai khai hộ ai", các thành viên còn lại tự bổ sung hàng của mình vào bảng này.

| Việc | AI làm hay nhóm làm? | Nhóm kiểm chứng / phán đoán lại thế nào? |
|---|---|---|
| Khai phá nguồn, tổng hợp ~48 mốc ứng viên từ changelog + Product Hunt + Wikipedia | **AI** (Claude, web search + fetch) | Tự mở lại **10 nguồn**, trong đó 7 là primary. **Phát hiện và phân xử 2 mâu thuẫn ngày:** nhiều blog ghi Notion 1.0 ra 3/2016 — trang PH Awards ghi rõ *"August 2016"* → chốt 8/2016. Contrary Research ghi *"March 2018: Released Notion 1.0"* — thực tế là **2.0** → loại con số sai. Rút ra: nguồn thứ cấp, kể cả research firm, chép sai ngày lẫn nhau. |
| Kiểm chứng context mốc 11/2022 | **AI** tra ngày, **nhóm phán đoán lại ý nghĩa** | Ví dụ trong đề bài ghi *"ChatGPT vừa ra"*. Tra lại: Notion AI alpha **16/11/2022**, ChatGPT **30/11/2022** → **ngược thứ tự**. Không dừng ở sửa ngày mà **đổi luôn nguyên lý của mốc**: từ "chạy theo sóng" thành "đặt cược bằng lợi thế thông tin". Sau đó kiểm thêm 2 mốc nữa → phát hiện quy luật *ship trước sóng nền tảng* (14 / 22 / 11 ngày). |
| Chọn 8 mốc từ 48 mốc ứng viên | **AI đề xuất, tiêu chí do nhóm chốt** | Tiêu chí chốt trước khi lọc: mốc phải đổi ít nhất một trong ba — định nghĩa "tốt", cấu trúc moat, hoặc tệp khách hàng. Áp tiêu chí đó **loại thủ công** funding/user milestone (là kết quả, không phải quyết định), chuỗi M&A (mua năng lực), và việc khai tử Notion Mail (là hệ quả của mốc #7, đưa vào sẽ đếm hai lần). |
| Phát hiện mốc 13/05/2025 là **hai nước đi cùng ngày** | **Nhóm phát hiện khi đối chiếu chéo** | Ban đầu bảng timeline chỉ ghi AI Meeting Notes. Khi đào giá cho §2 mới thấy add-on AI $10 bị khai tử **đúng cùng ngày**. Xác nhận bằng [trang pricing gốc của Notion](https://www.notion.com/pricing) → **quay lại sửa hàng #6 ở §1**. Đây là mốc quan trọng nhất của §2 mà suýt bỏ sót. |
| Dựng persona "Minh 2017" / "Hà 2026" | **AI dựng từ dữ liệu đã kiểm chứng** | Persona là **suy luận, không phải dữ liệu** — đã ràng mỗi đặc điểm vào một bằng chứng cụ thể (150+ comment PH 2016, yêu cầu "làm app iOS", >50% Fortune 500, ~80% user ngoài Mỹ). ⚠️ **Chi tiết đã loại:** một blog thứ cấp nói Notion có "onboarding quiz" phân loại persona sớm — bài gốc trên Product Hunt **không hề nhắc tới** → bỏ, không đưa vào memo. |
| Phân tích 4 forces + 3 dự đoán | **AI viết, nhóm ép tự phản biện** | Mỗi kết luận buộc phải kèm điều kiện làm nó sai: 4 forces → *"giả định export qua agent giữ được relation/rollup — chưa ai chứng minh"*; dự đoán 1 → *"giả định CFO dám ký commit, nhưng hết credit là agent dừng ngay"*. Thêm **bảng dấu hiệu tự chấm điểm mốc 02/2027** để dự đoán sai được một cách kiểm chứng được. |
| Số liệu doanh thu / thị phần | **AI tổng hợp** | ⚠️ **Các nguồn mâu thuẫn nhau**: $400M (2024) vs $500M ARR (09/2025) vs ~$600M (đầu 2026); "50% Fortune 500" vs "75% Fortune 500". Đã **để dạng khoảng và ghi rõ mốc thời gian** thay vì chọn bừa một con số. Không dùng số nào làm trụ cho lập luận. |

### Chỗ nào AI làm thay nhiều nhất — bỏ ra thì còn tự giải thích được không?

**AI làm thay nhiều nhất ở lớp *thu thập và tổng hợp*** — đọc 10 nguồn, rút 48 mốc, tra chéo ngày tháng. Làm tay hết phần này mất nhiều giờ. Đây là chỗ phụ thuộc AI nặng nhất, và cũng là chỗ **rủi ro nhất**: ba lỗi thực tế trong bài đều đến từ lớp này (ngày 1.0 sai, "Notion 1.0 ra 2018" sai, "onboarding quiz" không có thật) — cả ba chỉ lộ ra khi mở nguồn gốc đọc lại.

**Nhưng bỏ lớp đó ra thì phần lập luận vẫn đứng.** Bốn thứ mang giá trị thật của bài không đến từ tổng hợp mà đến từ **đối chiếu chéo**, và đều có thể tự bảo vệ mà không cần AI:
1. Quy luật *ship trước sóng nền tảng* — chỉ lộ ra khi xếp 3 mốc cạnh nhau và trừ ngày, AI không nêu sẵn.
2. Ngày 13/05/2025 là **hai nước đi cùng ngày** — phát hiện do bắt gặp mâu thuẫn giữa §1 và §2, buộc phải sửa ngược lại §1.
3. Mâu thuẫn *"chiến lược agent đòi user tự dựng, nhưng tệp user hiện tại không phải người tự dựng đồ"* — cơ sở của dự đoán 3.
4. Nghịch lý mốc #8 *"tự tháo cái khóa từng giữ chân khách hàng"* — cơ sở của phần 4 forces.

**Thành thật về ranh giới:** nếu bỏ AI ra hoàn toàn thì bài này **không kịp làm trong 80 phút** — độ phủ nguồn sẽ mỏng hơn nhiều. Cái AI **không** làm thay được là chọn tiêu chí lọc mốc, quyết định mốc nào là *quyết định* còn mốc nào là *hệ quả*, và chấp nhận đặt tên một dự đoán cùng với điều kiện làm nó sai. Đó là phần chịu trách nhiệm — và nó thuộc về người viết.
