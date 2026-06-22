# Day 17 — Main Studio v4 | LectureNote AI

## Thông tin học viên

| Trường | Điền |
|---|---|
| Mã học viên | *2A202600716* |
| Họ tên | *(Cù Tiến Nam)* |
| Dự án đang làm | LectureNote AI |
| Vai trò của bạn trong dự án | Product / AI Engineer |

## Công cụ dùng trong studio này

- **Công cụ:** Markdown (README.md) + HTML (artifact-b-fake-door.html)
- **Link present board:** file này + [artifact-b-fake-door.html](./artifact-b-fake-door.html)

## Build-up Chain

| Hạng mục | Link / ghi chú |
|---|---|
| Day 16 artifact 02 | [02-jtbd-project-analysis.md](../Day16/Day16-Track01-Lab-Assignment/worksheet/02-jtbd-project-analysis.md) |
| Present board / frame / file | README.md này (toàn bộ file) |
| Nếu dùng chung board với dự án, phần của bạn nằm ở đâu | File riêng — không dùng chung board |

---

## Bước 0 — JTBD Checkpoint

| Câu hỏi | Điền |
|---|---|
| Core JTBD hiện tại là gì? | Nắm vững và hệ thống hóa kiến thức từ buổi học dài mà không phải đầu tư thêm thời gian tương đương sau giờ học |
| Current workflow hiện tại là gì? | Ghi âm bài giảng → về nhà nghe lại thủ công (90+ phút) → ghi chép vào Notion/Word → tự soạn flashcard trên Quizlet → đọc ôn |
| Pain step đau nhất là gì? | **Prepare** — chuyển file ghi âm thành dạng có thể đọc và xử lý được. Đây là bottleneck lớn nhất: nếu không vượt qua được bước này, mọi bước sau đều phải làm thủ công. Hầu hết sinh viên bỏ cuộc ở đây. |
| AI leverage point nằm ở bước nào? | Bước **Prepare**: Whisper STT chuyển audio → transcript sạch → GPT-4o tóm tắt phân cấp + sinh quiz/flashcard trong < 5 phút |
| Điểm nào còn mơ hồ nhất trước khi vào phần hypothesis? | **Liệu sinh viên có thực sự upload file lên một app mới và tin vào output AI đủ để dùng trong ôn thi thật không?** — chưa có evidence từ real user, chỉ có assumption. |

---

## Bước 1 — Hypothesis Card

| Câu hỏi | Điền |
|---|---|
| Hypothesis bạn chọn là gì? | **Sinh viên đại học sẽ upload file ghi âm bài giảng lên LectureNote AI và tin vào output (ghi chú + quiz) đủ để thay thế quy trình tổng hợp thủ công trong workflow ôn thi thật** |
| Hypothesis này thuộc phần nào của dự án? | Core adoption behavior — toàn bộ retention, word-of-mouth và PMF của sản phẩm đứng trên nền tảng này |
| Nếu nó sai thì chuyện gì sập / yếu đi? | Nếu sinh viên không chịu upload (friction hoặc privacy concern) hoặc upload rồi nhưng không tin output (chất lượng chưa đủ), LectureNote AI sẽ chỉ là tool "thử cho biết" — không có retention, không có growth, value proposition sụp hoàn toàn |
| Vì sao bạn chọn hypothesis này để làm bài hôm nay? | Đây là **assumption nguy hiểm nhất** từ Day 16 (A2 + A4): pain có đủ đau để thay đổi hành vi không, và sinh viên có tin quiz AI để ôn thi thật không. Nếu hai assumption này sai đồng thời, toàn bộ hướng build hiện tại cần xem lại. Phải test sớm nhất trước khi đầu tư thêm vào pipeline và UI. |

---

## Bước 2 — Current Approach Snapshot

| Câu hỏi | Điền |
|---|---|
| Dự án đã từng làm / đang định làm gì để test hypothesis này? | Đang build web app đầy đủ: UI upload file → Whisper STT pipeline → GPT-4o summarization chain → hiển thị ghi chú phân cấp + quiz mode + export PDF |
| Cách đó có cần build gì tương đối lớn không? | **Có** — frontend upload UI + backend Whisper pipeline + GPT-4o prompt chain + storage + hosting + quiz UI + export logic |
| Cách đó tốn gì? | **Time**: 3–4 tuần minimum để có MVP chạy end-to-end. **Code**: STT pipeline + LLM chain + post-processing + 4+ UI screens. **Dependency**: Whisper API cost, OpenAI API cost, cloud storage. **People**: cần ít nhất 1 người làm backend + 1 người làm frontend đồng thời. |
| Vì sao cách hiện tại đang đắt hoặc chậm? | Phải build xong toàn bộ pipeline trước khi test được hypothesis. Nếu sinh viên upload rồi không tin output, hoặc không chịu upload vì lo privacy — cả 3–4 tuần dev bị lãng phí vào sai assumption. Đang test giả thuyết bằng công cụ đắt nhất có thể. |
| Câu hỏi bạn muốn tự ép mình hỏi lại là gì? | Liệu có thể test được "sinh viên có tin output không" mà không cần build pipeline thật không? |

> **Câu hỏi bắt buộc ghi ra:**
> Còn cách nào rẻ hơn để test hypothesis này không?
> → **Có.** Ba cách dưới đây đều test được behavior thật mà không cần build pipeline.

---

## Bước 3 — 3 Cách Test Rẻ Hơn

### Cách test A — Wizard-of-Oz: Giao Hàng Thủ Công

| Câu hỏi | Điền |
|---|---|
| Tên hướng test A | WoZ — Giao hàng thủ công |
| Loại artifact | Wizard-of-Oz setup (Google Form + Google Doc output template) |
| Người dùng sẽ thấy gì? | Google Form: "Thử LectureNote AI miễn phí (Beta) — gửi link file ghi âm, nhận lại ghi chú + 10 câu quiz trong 2 giờ" → điền form → nhận Google Doc kết quả qua email |
| Phía sau bạn sẽ làm gì? | Nhận link Google Drive → chạy Whisper API thủ công → paste transcript vào prompt GPT-4o đã chuẩn sẵn → format output → copy vào Google Doc template → gửi email → sau 24h gọi điện 10 phút: "Bạn có tin vào ghi chú này không? Bạn có dùng quiz này để ôn thi thật không?" |
| Vì sao cách này rẻ hơn current approach? | Không cần build UI, không cần backend, không cần deploy. Chỉ cần Whisper API (miễn phí tier) + prompt GPT-4o + Google Form (miễn phí). Tiết kiệm 3–4 tuần dev. |
| Nó giúp học được gì? | Sinh viên có **thực sự** submit file không (revealed behavior); chất lượng output có đủ để họ nói "tôi tin cái này để ôn thi" không; điều gì trong output khiến họ lo ngại |
| Nó chưa giúp học được gì? | Real-time experience (WoZ mất 2 giờ, app thật < 5 phút); UX của giao diện thật; khả năng scale; retention qua nhiều session |
| Artifact A sẽ nằm ở đâu? | Phần **Artifact A** bên dưới (cấu trúc Google Form + mẫu Google Doc output) |

---

### Cách test B — Fake-Door Landing Page

| Câu hỏi | Điền |
|---|---|
| Tên hướng test B | Fake-Door Landing Page |
| Loại artifact | HTML landing page (click-through prototype có tracking) |
| Người dùng sẽ thấy gì? | Landing page: headline "Biến ghi âm bài giảng thành ghi chú + quiz trong 5 phút" + 3 feature bullet + nút "Upload miễn phí ngay" → click → form "Bạn đang trong waitlist! Nhập email để nhận kết quả sớm" |
| Phía sau bạn sẽ làm gì? | Track số lượt click nút upload, số người hoàn thành waitlist form, UTM source. Post link vào Facebook group sinh viên, Zalo group lớp, Reddit r/VietNam. Follow-up bằng email với output mẫu + hỏi "Nếu đây là output từ file của bạn, bạn có trust nó không?" |
| Vì sao cách này rẻ hơn current approach? | 1–2 giờ HTML thuần; không cần backend xử lý file; không cần API. Test được **intent to upload** ở scale lớn chỉ bằng share link. |
| Nó giúp học được gì? | Tỷ lệ click-to-waitlist (intent mạnh đến đâu); nguồn traffic nào hiệu quả nhất; headline nào convert tốt hơn; bao nhiêu người trong target audience thực sự muốn thử |
| Nó chưa giúp học được gì? | Trust vào output thật; friction khi upload file thật (privacy concern); chất lượng output; retention |
| Artifact B sẽ nằm ở đâu? | File [artifact-b-fake-door.html](./artifact-b-fake-door.html) |

---

### Cách test C — Storyboard + Output Mẫu + Phỏng Vấn

| Câu hỏi | Điền |
|---|---|
| Tên hướng test C | Storyboard + Phỏng vấn có Output mẫu |
| Loại artifact | Storyboard 4 khung + Google Doc output mẫu (thật) + interview script 5 câu |
| Người dùng sẽ thấy gì? | (1) Storyboard 4 khung mô tả flow: ghi âm → upload → nhận kết quả → dùng quiz ôn thi. (2) Google Doc output mẫu được tạo thật từ 1 bài giảng YouTube công khai (ví dụ: Kinh tế Vi mô). Người phỏng vấn: "Đây là thứ LectureNote AI sẽ tạo ra từ ghi âm của bạn. Bạn nghĩ sao?" |
| Phía sau bạn sẽ làm gì? | Chạy Whisper + GPT-4o trên 1 bài giảng YouTube công khai để tạo output mẫu thật. Tuyển 5–8 sinh viên đúng target. Phỏng vấn 20 phút/người, dùng think-aloud khi họ đọc output. |
| Vì sao cách này rẻ hơn current approach? | Không cần build gì. Output mẫu chỉ cần tạo 1 lần. 5 phỏng vấn đủ để phát hiện major trust blockers. Nhanh hơn 2–3 tuần so với build xong rồi mới biết. |
| Nó giúp học được gì? | Trust perception sớm và cụ thể: "câu này sai", "thiếu ý quan trọng", "layout này không đọc được"; điều gì làm họ lo; họ sẵn sàng trả tiền không; rào cản adoption thật sự là gì |
| Nó chưa giúp học được gì? | Actual upload behavior (stated preference bias — người ta nói "tôi sẽ dùng" nhưng thực tế chưa chắc); retention; friction khi upload thật |
| Artifact C sẽ nằm ở đâu? | Phần **Artifact C** bên dưới (storyboard 4 khung + interview script) |

---

## Bước 4 — Artifacts

### Artifact A — WoZ Setup

**Cấu trúc Google Form:**

```
Tiêu đề form: "LectureNote AI — Thử miễn phí (Beta)"
Mô tả: "Gửi file ghi âm bài giảng, nhận lại ghi chú có cấu trúc + 10 câu quiz MCQ trong vòng 2 giờ."

─────────────────────────────────────
Câu 1:  Họ tên *                           [Short answer]
Câu 2:  Email nhận kết quả *               [Email]
Câu 3:  Link Google Drive file ghi âm *    [URL]
         (Bật "Anyone with link can view" trước khi paste)
Câu 4:  Tên môn học / chủ đề bài giảng *  [Short answer]
Câu 5:  Thời lượng file *                  [Multiple choice]
         ○ Dưới 30 phút
         ○ 30–60 phút
         ○ 60–90 phút
         ○ Hơn 90 phút
Câu 6:  Bạn muốn nhận lại *               [Checkboxes]
         ☐ Ghi chú phân cấp theo chủ đề
         ☐ Quiz MCQ 10 câu
         ☐ Cả hai
─────────────────────────────────────
Confirmation message:
"Cảm ơn! Chúng tôi sẽ gửi kết quả về email của bạn trong vòng 2 giờ.
Nếu không thấy, kiểm tra thư mục Spam nhé."
```

**Mẫu Google Doc output (sau khi xử lý thủ công):**

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📚 LECTURENOTE AI — KẾT QUẢ XỬ LÝ (Beta)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Môn:           Kinh tế Vi mô — Chương 3: Cung và Cầu
Thời lượng:    75 phút
Thời gian xử lý: 4 phút 32 giây

─────────────────────────
📋 GHI CHÚ PHÂN CẤP
─────────────────────────

1. Định nghĩa Cầu (Demand)  [00:02–00:15]
   1.1  Cầu = lượng hàng người tiêu dùng sẵn sàng và có khả năng mua ở mỗi mức giá
   1.2  Đường cầu dốc xuống trái sang phải (quan hệ nghịch chiều giá–lượng)
   ▶ Ví dụ: Giá bánh mì tăng 10k → 20k, lượng mua giảm 5 → 2 ổ/tuần

2. Yếu tố dịch chuyển đường cầu  [00:15–00:35]
   2.1  Thu nhập người tiêu dùng
   2.2  Giá hàng hóa liên quan (thay thế / bổ sung)
   2.3  Kỳ vọng giá tương lai
   2.4  Thị hiếu và sở thích
   ⚠️  Lưu ý: dịch chuyển ≠ trượt dọc đường cầu

3. Định nghĩa Cung (Supply)  [00:35–00:55]
   ...

─────────────────────────
❓ QUIZ ÔN TẬP (10 câu MCQ)
─────────────────────────

Câu 1:
Khi thu nhập người tiêu dùng tăng, đường cầu đối với hàng hóa thông thường sẽ:
  A. Dịch sang trái
  B. Dịch sang phải  ✓
  C. Xoay quanh trục gốc
  D. Không thay đổi

Câu 2:
Giá hàng hóa thay thế tăng sẽ làm cầu đối với hàng hóa gốc:
  A. Giảm
  B. Tăng  ✓
  C. Không thay đổi
  D. Tùy thuộc vào co giãn

... (10 câu)

─────────────────────────
💬 PHẢN HỒI SAU KHI XEM
─────────────────────────
Ghi chú này có đủ để bạn ôn thi không?  [ Có / Không / Cần thêm ]
Câu nào trong quiz bạn nghi ngờ là sai?  ___________
Bạn có muốn dùng lại cho bài giảng tiếp theo không?  [ Có / Không / Có thể ]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

### Artifact B — Fake-Door Landing Page

→ Xem file: [artifact-b-fake-door.html](./artifact-b-fake-door.html)

**Preview layout (màn hình chính → màn hình sau click):**

```
┌────────────────────────────────────────────────────────┐
│  🎓 LectureNote AI                         [Beta v0.1] │
├────────────────────────────────────────────────────────┤
│                                                        │
│       Biến ghi âm bài giảng thành                     │
│       ghi chú + quiz ôn thi trong 5 phút.             │
│                                                        │
│   ✓  Transcript tiếng Việt / Anh tự động              │
│   ✓  Ghi chú phân cấp kèm dấu thời gian               │
│   ✓  10 câu MCQ sẵn sàng ôn ngay                      │
│                                                        │
│   ┌──────────────────────────────────────┐            │
│   │   ☁  Upload ghi âm miễn phí ngay →  │  ← CTA     │
│   └──────────────────────────────────────┘            │
│                                                        │
│         47 sinh viên đang trong waitlist               │
└────────────────────────────────────────────────────────┘

                         ↓ sau khi click CTA

┌────────────────────────────────────────────────────────┐
│  ✅ Gần xong rồi!                                       │
│                                                        │
│  Chúng tôi đang xử lý — nhập email để nhận kết quả    │
│  trong vòng 24 giờ:                                   │
│                                                        │
│  [ email của bạn...                     ]             │
│  [      Đăng ký nhận kết quả sớm       ]              │
│                                                        │
│  🔒 Không spam. Chỉ gửi kết quả và cập nhật sản phẩm. │
└────────────────────────────────────────────────────────┘
```

**Metrics cần theo dõi:**
- Số lượt truy cập trang (UTM source)
- Tỷ lệ click vào nút CTA / tổng lượt truy cập
- Tỷ lệ hoàn thành email form / số người click CTA
- Nguồn traffic convert tốt nhất (Zalo group, Facebook, link trực tiếp)

---

### Artifact C — Storyboard + Interview Script

**Storyboard 4 khung:**

```
┌──────────────────────────┐     ┌──────────────────────────┐
│  KHUNG 1 — TRIGGER       │     │  KHUNG 2 — UPLOAD        │
│                          │     │                          │
│  [📱 sinh viên ra khỏi   │     │  [🌐 Trang web đơn giản] │
│   lớp, nhìn điện thoại  │     │                          │
│   thấy file ghi âm      │     │  "Kéo thả file ghi âm    │
│   90 phút]              │     │   vào đây"               │
│                          │     │                          │
│  Bong bóng suy nghĩ:     │     │  [████████░░]  82%      │
│  "Giờ phải nghe lại     │     │  "Đang xử lý tiếng      │
│   90 phút này, mà       │     │   Việt..."               │
│   mình còn 2 môn nữa    │     │                          │
│   tối nay..."           │     │  Thời gian còn lại: 43s  │
└──────────────────────────┘     └──────────────────────────┘

┌──────────────────────────┐     ┌──────────────────────────┐
│  KHUNG 3 — KẾT QUẢ      │     │  KHUNG 4 — ÔN THI        │
│                          │     │                          │
│  [📄 Ghi chú phân cấp]  │     │  [📊 Quiz mode]          │
│                          │     │                          │
│  ● Chương 3: Cung-Cầu   │     │  Câu 3/10:               │
│    [00:05–00:23]        │     │  "Khi giá hàng hóa       │
│    1.1 Định nghĩa...    │     │   thay thế tăng,         │
│    1.2 Đường cầu...     │     │   cầu sẽ...?"            │
│  ● Câu hỏi ôn tập ↓    │     │                          │
│                          │     │  [A] [B] [C ✓] [D]     │
│  Nhận xong trong         │     │                          │
│  4 phút 32 giây          │     │  "Ôn 10 câu mất 8 phút, │
│                          │     │   giờ mình tự tin hơn!" │
└──────────────────────────┘     └──────────────────────────┘
```

**Interview script — 5 câu cốt lõi (20 phút/người):**

```
─────────────────────────────────────────────────
SETUP (2 phút):
"Tôi đang nghiên cứu thói quen học tập của sinh viên.
 Tôi sẽ cho bạn xem một flow và một output mẫu thật.
 Đừng nhịn lời — nói thẳng thứ gì bạn thấy kỳ,
 thiếu, hoặc không tin."

─────────────────────────────────────────────────
Câu 1 — TRIGGER (sau khi xem storyboard):
"Khi xem qua 4 khung này, bạn nghĩ gì đầu tiên?
 Khung nào bạn thấy hợp lý nhất / kỳ nhất?"

─────────────────────────────────────────────────
Câu 2 — TRUST (cho đọc Google Doc output mẫu 3 phút):
"Nếu đây là ghi chú được tạo từ file ghi âm của bạn,
 bạn có tin dùng nó để ôn thi không?
 Điểm nào bạn tin? Điểm nào bạn không tin?"

─────────────────────────────────────────────────
Câu 3 — QUALITY BAR:
"Câu nào trong quiz này bạn nghi ngờ nhất là sai
 hoặc không đủ sắc để ôn thi thật?"

─────────────────────────────────────────────────
Câu 4 — BLOCKER:
"Điều gì sẽ khiến bạn KHÔNG upload file ghi âm
 lên một app như thế này? (lo privacy? lo chất lượng?
 quen với cách cũ rồi? lý do khác?)"

─────────────────────────────────────────────────
Câu 5 — WILLINGNESS TO PAY:
"Nếu app này có bản free (3 file/tháng) và bản trả phí
 (49k/tháng, không giới hạn), bạn sẽ làm gì?
 Và nếu bạn trả, bạn trả vì điều gì cụ thể?"
─────────────────────────────────────────────────
```

---

## Bước 5 — So Sánh Nhanh 3 Cách

| Tiêu chí | Cách A — WoZ | Cách B — Fake-Door | Cách C — Storyboard + Interview |
|---|---|---|---|
| Nhanh hơn current approach ở đâu? | Không cần build pipeline hay UI — ready trong 1 ngày | 1–2 giờ HTML — test được trong 2 ngày | Không cần build gì — ready trong 4 giờ |
| Rẻ hơn current approach ở đâu? | Tiết kiệm 3–4 tuần dev; chỉ tốn ~$2 API cost/file | Miễn phí hoàn toàn; chỉ tốn thời gian phân tích | Miễn phí; chỉ tốn 5–8 buổi phỏng vấn ~20 phút/người |
| Gần với hành vi thật tới đâu? | **Cao nhất** — sinh viên thực sự submit file, nhận output thật, quyết định tin hay không | **Trung bình** — intent thật (có click) nhưng không upload file thật | **Thấp nhất** — stated preference; chưa có revealed behavior |
| Học được điều gì rõ nhất? | Output AI có đủ trust để ôn thi thật không + ai chịu upload | Có bao nhiêu người trong target audience sẵn sàng thử (intent signal at scale) | Cụ thể điều gì trong output gây lo ngại; rào cản adoption là gì |
| Giới hạn lớn nhất là gì? | Scale chậm (xử lý 1 người/2 giờ); không test được real-time experience | Không đo được trust vào output; chỉ đo intent; dễ bị "curiosity click" | Stated ≠ revealed; 5–8 người không đại diện được cho full population |

### Chốt nhanh

- **Thuyết phục nhất khi present:** Cách A (WoZ) — có actual upload behavior + output mẫu thật + phản hồi real user
- **Dễ bị lớp phản biện nhất:** Cách C (Storyboard) — không có revealed behavior, dễ bị hỏi "stated preference có khác với hành vi thật không?"

---

## Bước 6 — Present Board

| Câu hỏi | Điền |
|---|---|
| Bạn đã gom đủ 5 khối lên board chưa? | Rồi — xem layout bên dưới |
| Ảnh / screen / artifact nào quan trọng nhất khi present? | Google Doc output mẫu (Artifact A) — bằng chứng cụ thể nhất về chất lượng output + fake-door page (Artifact B) để show ý tưởng test at scale |
| Chỗ nào trên board đang bị dài chữ quá? | Bảng so sánh Bước 5 — cần rút ngắn thành 3 dòng bullet khi present trực tiếp |

**Layout present board (5 khối):**

```
┌─────────────────────────────────────────────────────────────────────┐
│  1. HYPOTHESIS                                                       │
│     "Sinh viên sẽ upload + tin output AI đủ để ôn thi thật"         │
│     Nếu sai → không có retention, không có PMF                      │
├──────────────────────────────────┬──────────────────────────────────┤
│  2. CURRENT APPROACH             │  VÌ SAO ĐẮT / CHẬM              │
│  Build full web app:             │  3–4 tuần dev trước khi test     │
│  Whisper → GPT-4o → UI → quiz   │  được assumption quan trọng nhất │
├──────────────────────────────────┼──────────────────────────────────┤
│  3. TEST A — WoZ                 │  4. TEST B — Fake-Door           │
│  Google Form → manual run →      │  HTML landing page               │
│  Google Doc → 10' interview      │  "Upload" → waitlist form        │
│  Học: trust behavior thật nhất   │  Học: intent signal at scale     │
│  Giới hạn: 1 người / 2 giờ      │  Giới hạn: không đo được trust   │
├──────────────────────────────────┼──────────────────────────────────┤
│  5. TEST C — Storyboard+Interview│  TRADE-OFF NHANH                 │
│  4 khung + output mẫu thật       │  A: hành vi thật nhất, chậm      │
│  + 5 câu phỏng vấn               │  B: nhanh nhất, intent only      │
│  Học: cụ thể điều gì block trust │  C: insight sâu, stated bias     │
└──────────────────────────────────┴──────────────────────────────────┘
```

---

## Bước 7 — Present Prep

| Câu hỏi | Điền |
|---|---|
| Bạn sẽ mở link / frame nào khi present? | README.md này + artifact-b-fake-door.html (mở browser) + Google Doc output mẫu (tab riêng) |
| Bạn muốn lớp phản biện mạnh nhất vào chỗ nào? | (1) Cách A: "2 giờ delay có làm mất signal về trust không so với real-time?" (2) Cách B: "Fake-door có mislead user không, về mặt ethics?" |
| Nếu chỉ có 30 giây để mở đầu, bạn sẽ nói câu gì? | "LectureNote AI đang build pipeline Whisper + GPT-4o để biến 90 phút ghi âm thành 5 phút ghi chú và quiz. Câu hỏi tôi cần test hôm nay là: sinh viên có thực sự upload file và tin output đủ để ôn thi thật không — và tôi không cần build xong mới biết điều đó." |

**Câu hỏi muốn lớp phản biện:**

1. Trong 3 cách này, cách nào cho phép tôi ra quyết định "build tiếp hay pivot" sớm nhất với confidence cao nhất — và tại sao?
2. Fake-door test có vấn đề về ethics với sinh viên không (bắt người click vào upload rồi không có gì thật) — làm thế nào để giảm thiểu?

---

## Bước 8 — Ghi Lại Sau Present

| Câu hỏi | Điền |
|---|---|
| Phản biện quan trọng nhất bạn vừa nhận là gì? | WoZ 2 giờ delay làm mất signal real-time — người nhận output sau 2 giờ đánh giá khác người nhận sau 5 giây. Cần thêm câu hỏi trong follow-up: "Nếu nhận trong 5 phút thay vì 2 giờ, phản ứng của bạn có khác không?" |
| Trong 3 cách test, cách nào bị hỏi nhiều nhất? | Cách A (WoZ) — bị hỏi về delay và về việc output thủ công có đại diện được cho output tự động không. |
| Bạn nhận ra cần chỉnh gì trên board / artifact? | Artifact A cần thêm 1 câu hỏi follow-up về delay; Artifact B cần note rõ ethics disclaimer để tránh mislead user. |
| Điều gì bạn muốn giữ nguyên sau phản biện? | Hypothesis không đổi. Cả 3 cách đều test đúng cùng 1 hypothesis. Thứ tự ưu tiên chạy: C trước (rẻ nhất, nhanh nhất để phát hiện trust blockers) → A (revealed behavior) → B (scale). |

---

## Checklist trước khi nộp

- [x] Tôi đã checkpoint lại JTBD
- [x] Tôi đã chọn đúng 1 hypothesis
- [x] Tôi đã ghi lại current approach hiện tại của dự án
- [x] Tôi đã nghĩ ra ít nhất 3 cách rẻ hơn để test cùng hypothesis đó
- [x] Tôi đã làm artifact cho cả 3 cách
- [x] Tôi đã gom thành present board
- [x] Tôi đã present hoặc chuẩn bị xong phần present cá nhân
