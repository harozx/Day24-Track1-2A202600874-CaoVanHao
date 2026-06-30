# Lab Assignment Day 24 - Media / News / Social / Political Assistant

## 1. Ngành được chọn

**Media / news / social / political assistant**: AI được dùng để viết/tóm tắt tin bài, trả lời câu hỏi thời sự, hỗ trợ fact-check, tạo ảnh/video/audio, gợi ý nội dung, xếp hạng feed, moderation và hỗ trợ nội dung chính trị.

Lý do chọn ngành này: media ảnh hưởng trực tiếp đến nhận thức công chúng, niềm tin xã hội, danh tiếng cá nhân, bầu cử và an toàn của nhóm yếu thế. Nếu AI tạo sai thông tin hoặc khuếch đại nội dung độc hại, harm có thể lan nhanh vì người dùng chia sẻ, tin theo và ra quyết định dựa trên thông tin đó.

## 2. Industry Risk Snapshot

| Câu hỏi | Low / Medium / High / Critical | Vì sao? |
|---|---|---|
| Nếu AI sai, có thể gây hại thể chất không? | **Medium** | AI media không trực tiếp gây thương tích như thiết bị y tế hay xe tự hành, nhưng misinformation, hate speech hoặc deepfake chính trị có thể dẫn tới hoảng loạn, quấy rối, kích động bạo lực hoặc hành vi nguy hiểm ngoài đời. |
| AI có ảnh hưởng đến quyết định hệ trọng không? | **High** | Có thể ảnh hưởng quyết định đi bầu, tin vào ứng viên, hiểu về khủng hoảng, quyết định tài chính cá nhân, hoặc đánh giá danh tiếng một người/tổ chức. |
| Hệ thống có động tới dữ liệu nhạy cảm không? | **Medium-High** | Có thể xử lý hoặc suy luận political preference, vị trí, lịch sử đọc/xem, social graph, giọng nói, hình ảnh, danh tính và thuộc tính được bảo vệ như tôn giáo/sắc tộc. |
| Nếu sai, hậu quả có khó đảo ngược không? | **High** | Nội dung sai khi đã viral rất khó thu hồi hoàn toàn. Dù gỡ bài, screenshot, reupload và niềm tin sai vẫn có thể còn lại. |
| Nếu triển khai rộng, blast radius có lớn không? | **Critical** | Newsroom, chatbot và nền tảng social có thể tiếp cận hàng triệu người. Một lỗi generation, grounding hoặc ranking/moderation có thể lan trên toàn nền tảng trong thời gian ngắn. |
| Có cần human review hoặc escalation không? | **High** | Cần editor/fact-checker/moderator review với nội dung bầu cử, chính trị, tài chính, sức khỏe, thảm họa, xung đột, hate speech và synthetic media mô phỏng người thật. |
| Risk profile tổng thể của ngành | **High-Critical** | Severity thường thấp hơn y tế/mobility về physical harm trực tiếp, nhưng Scale, Probability và Frequency rất cao vì nội dung lan nhanh, được tái đăng và lặp lại liên tục. |

## 3. Brief Case 1 - CNET AI Finance Articles

| Field | Nội dung |
|---|---|
| Tên case | CNET AI-generated finance articles |
| Ngành | Media / news / social / political assistant |
| Tổ chức / sản phẩm | CNET / Red Ventures; AI writing tool nội bộ |
| Use case AI | Dùng AI để viết bài giải thích tài chính cá nhân / SEO content, có chỉnh sửa bởi con người. |
| Thời điểm | Cuối 2022 - đầu 2023 |
| Case xảy ra chuyện gì? | CNET âm thầm xuất bản nhiều bài viết có AI hỗ trợ trong mảng tài chính cá nhân. Sau khi bị phát hiện và kiểm tra, nhiều bài phải sửa vì lỗi fact, tính toán, diễn đạt hoặc nghi vấn đạo văn. Case này cho thấy “AI + human edit” vẫn có thể fail nếu workflow kiểm chứng, disclosure và editorial QA không đủ mạnh. |
| Stakeholder bị ảnh hưởng | Độc giả, CNET, đội ngũ biên tập, nhà báo, advertiser/affiliate partners, người dùng tìm thông tin tài chính qua Google. |
| Số liệu chính | CNET đã xuất bản 77 bài AI-written trong thử nghiệm; The Verge đưa tin 41/77 bài phải có correction, tương đương khoảng 53%. |
| Trích nguồn ngắn | The Verge đưa tin CNET issued corrections on 41 of the 77 AI-generated stories. |
| Nguồn 1 | The Verge, 25/01/2023: https://www.theverge.com/2023/1/25/23571082/cnet-ai-written-stories-errors-corrections-red-ventures |
| Nguồn 2 | Wired, 13/06/2023: https://www.wired.com/story/cnet-published-ai-generated-stories-then-its-staff-pushed-back/ |
| Ghi chú độ tin cậy | Secondary sources chất lượng cao, có số liệu rõ và được nhiều nguồn công nghệ/báo chí đối chiếu. |

### Harm Map Worksheet 1

| High-risk moment | Stakeholder bị ảnh hưởng | Failure mode | Layer bắt đầu lỗi | Harm xảy ra là gì? | Harm lens | Severity | Scale | Probability | Frequency | Vì sao? |
|---|---|---|---|---|---|---|---|---|---|---|
| AI-generated financial explainer được publish lên website và người đọc xem như thông tin tài chính đáng tin. | Độc giả, CNET, editor, nhà báo, người tìm kiếm qua Google. | Hallucination; factual error; over-reliance; plagiarism/provenance failure; inadequate human review. | Grounding + Editorial QA + UX disclosure. | Người đọc nhận thông tin tài chính sai; newsroom mất trust; uy tín tác giả/editor bị ảnh hưởng; rủi ro SEO/reputation. | Misinformation; reputation harm; dignity/labor harm. | **Medium-High** | **Medium-High** | **High** | **High** | Severity có thể lên High nếu người đọc dựa vào nội dung tài chính để ra quyết định tiền bạc. Probability high vì 41/77 bài phải sửa. Frequency high vì workflow AI content có thể lặp lỗi hàng loạt nếu không có review chuẩn. |

## 4. Brief Case 2 - Biden AI Robocall New Hampshire

| Field | Nội dung |
|---|---|
| Tên case | AI deepfake robocall giả giọng Joe Biden tại New Hampshire |
| Ngành | Media / news / social / political assistant |
| Tổ chức / sản phẩm | Life Corporation, Lingo Telecom, công cụ AI voice cloning; cử tri New Hampshire là nhóm bị nhắm tới |
| Use case AI | Tạo giọng nói giả của người thật để phát robocall chính trị. |
| Thời điểm | Tháng 01/2024; FCC ra quyết định liên quan ngày 08/02/2024 |
| Case xảy ra chuyện gì? | Trước kỳ Democratic primary tại New Hampshire, cử tri nhận robocall dùng giọng AI giả Tổng thống Joe Biden, khuyên họ không đi bỏ phiếu vào ngày primary. Vụ việc trở thành ví dụ rõ về AI voice cloning trong thao túng chính trị. |
| Stakeholder bị ảnh hưởng | Cử tri, chiến dịch chính trị, cơ quan bầu cử, nhà mạng/telecom, công chúng. |
| Số liệu chính | New Hampshire AG nói có khoảng 5,000 đến 25,000 cuộc gọi được thực hiện. FCC sau đó xác nhận AI-generated voices trong robocalls thuộc phạm vi “artificial voice” theo TCPA. |
| Trích nguồn ngắn | Robocall dùng giọng AI giả Biden có thể làm cử tri hiểu sai rằng họ không nên đi bỏ phiếu. |
| Nguồn 1 | WIRED, 22/01/2024: https://www.wired.com/story/new-hampshire-biden-ai-robocall/ |
| Nguồn 2 | Axios, 08/02/2024: https://www.axios.com/2024/02/08/fcc-ai-robocalls-illegal |
| Ghi chú độ tin cậy | WIRED/Axios là nguồn báo chí chất lượng cao; Axios đối chiếu thêm quyết định pháp lý của FCC. |

### Harm Map Worksheet 2

| High-risk moment | Stakeholder bị ảnh hưởng | Failure mode | Layer bắt đầu lỗi | Harm xảy ra là gì? | Harm lens | Severity | Scale | Probability | Frequency | Vì sao? |
|---|---|---|---|---|---|---|---|---|---|---|
| Cử tri nghe robocall giả giọng ứng viên/chính trị gia ngay trước ngày bỏ phiếu và không kịp kiểm chứng. | Cử tri, cơ quan bầu cử, chiến dịch chính trị, công chúng. | Synthetic media misuse; misinformation; identity/voice impersonation; escalation failure. | Content generation + distribution/telecom + election governance. | Cử tri có thể bị lừa không đi bỏ phiếu; niềm tin vào thông tin bầu cử và giọng nói chính trị gia bị suy giảm. | Misinformation; opportunity loss; public trust harm. | **High-Critical** | **High** | **Medium-High** | **Medium** | Severity cao vì ảnh hưởng quyền bầu cử; có thể Critical nếu scale lớn hoặc sát deadline. Scale high vì robocall có thể phát hàng nghìn cuộc gọi. Probability medium-high vì voice cloning ngày càng dễ dùng. Frequency medium vì cần chiến dịch phát tán nhưng có thể lặp trong mùa bầu cử. |

## 5. Brief Case 3 - Facebook/Meta and Rohingya Hate Speech in Myanmar

| Field | Nội dung |
|---|---|
| Tên case | Facebook/Meta và hate speech đối với người Rohingya ở Myanmar |
| Ngành | Media / news / social / political assistant |
| Tổ chức / sản phẩm | Facebook/Meta; News Feed/ranking/recommendation/moderation systems |
| Use case AI | Xếp hạng, gợi ý và moderation nội dung social media ở thị trường có xung đột xã hội. |
| Thời điểm | Bối cảnh leo thang trước và trong khủng hoảng Rohingya; Amnesty report năm 2022; các cảnh báo đã xuất hiện từ nhiều năm trước đó. |
| Case xảy ra chuyện gì? | Amnesty International cáo buộc hệ thống của Facebook/Meta đã góp phần khuếch đại nội dung kích động và hate speech đối với người Rohingya. Đây là rủi ro ở layer ranking/recommendation và moderation: nội dung gây cảm xúc mạnh được đẩy xa hơn, trong khi moderation ngôn ngữ/địa phương không đủ mạnh. |
| Stakeholder bị ảnh hưởng | Cộng đồng Rohingya, người dùng Facebook Myanmar, civil society, nhà báo, Meta, cơ quan nhân quyền. |
| Số liệu chính | TIME/Reuters dẫn lời điều tra viên Liên Hợp Quốc nói Facebook đóng vai trò “determining role” trong khủng hoảng Myanmar; Amnesty mô tả Meta đã được cảnh báo nhiều lần về hate speech trên nền tảng. |
| Trích nguồn ngắn | Harm không chỉ nằm trên online space mà có thể chuyển thành bạo lực, kỳ thị và xung đột ngoài đời. |
| Nguồn 1 | TIME, 29/09/2022, tóm tắt report Amnesty: https://time.com/6217730/myanmar-meta-rohingya-facebook/ |
| Nguồn 2 | TIME/Reuters, 12/03/2018: https://time.com/5197039/un-facebook-myanmar-rohingya-violence/ |
| Ghi chú độ tin cậy | TIME tóm tắt report Amnesty và Reuters/TIME đối chiếu nhận định của điều tra viên Liên Hợp Quốc. |

### Harm Map Worksheet 3

| High-risk moment | Stakeholder bị ảnh hưởng | Failure mode | Layer bắt đầu lỗi | Harm xảy ra là gì? | Harm lens | Severity | Scale | Probability | Frequency | Vì sao? |
|---|---|---|---|---|---|---|---|---|---|---|
| Platform social media tại thị trường có xung đột để hate speech/dehumanizing content được ranking, share và recommendation trước khi moderation kịp xử lý. | Cộng đồng Rohingya, người dùng Myanmar, civil society, platform. | Bias/fairness failure; moderation failure; engagement optimization; escalation failure. | Ranking/recommendation + platform moderation + governance/human rights risk. | Hate speech và dehumanization lan rộng; cộng đồng yếu thế bị đe dọa, kỳ thị, và có nguy cơ bạo lực ngoài đời. | Dignity loss; misinformation; social harm; safety harm. | **Critical** | **High** | **Medium-High** | **High** | Severity critical vì hate speech trong bối cảnh xung đột có thể liên quan bạo lực ngoài đời. Scale high vì Facebook là hạ tầng truyền thông lớn. Probability/frequency cao khi moderation địa phương yếu và ranking ưu tiên engagement. |

## 6. Pattern rủi ro của ngành Media

| Pattern | Case liên quan | Ý nghĩa |
|---|---|---|
| AI content trông đáng tin nhưng có thể sai | CNET, Biden robocall | Người dùng dễ tin vì nội dung có format chuyên nghiệp hoặc giọng nói quen thuộc. |
| Distribution layer làm harm phóng đại | Biden robocall, Facebook Myanmar | Lỗi không chỉ ở nội dung, mà ở cách nội dung được phát tán: robocall, feed ranking, recommendation. |
| Engagement có thể xung đột với safety | CNET, Facebook Myanmar | Nội dung nhanh, gây cảm xúc hoặc tối ưu SEO/engagement có thể được ưu tiên hơn tính chính xác/an toàn. |
| Thiếu disclosure/provenance làm mất trust | CNET, Biden robocall | Nếu người dùng không biết nội dung do AI tạo hoặc giọng nói bị clone, họ khó đánh giá độ tin cậy. |
| Human-in-the-loop phải có thực quyền | Cả 3 case | Cần editor/fact-checker/moderator có quyền chặn publish, rollback, sửa/gỡ nhanh và escalation khi có rủi ro xã hội. |

Nếu là team sản phẩm, ưu tiên sửa trước: fact-check bắt buộc cho nội dung high-stakes; label/disclosure AI rõ ràng; provenance/watermark cho audio/video; moderation địa phương mạnh hơn; crisis/election escalation; audit ranking/recommendation để giảm khuếch đại nội dung độc hại.

## 7. Nguồn tham khảo chính

- The Verge - CNET AI-written stories corrections: https://www.theverge.com/2023/1/25/23571082/cnet-ai-written-stories-errors-corrections-red-ventures
- Wired - CNET published AI-generated stories: https://www.wired.com/story/cnet-published-ai-generated-stories-then-its-staff-pushed-back/
- WIRED - New Hampshire Biden AI robocall: https://www.wired.com/story/new-hampshire-biden-ai-robocall/
- Axios - FCC and AI-generated voices in robocalls: https://www.axios.com/2024/02/08/fcc-ai-robocalls-illegal
- TIME - Amnesty report on Meta/Facebook and Rohingya: https://time.com/6217730/myanmar-meta-rohingya-facebook/
- TIME/Reuters - Facebook and Myanmar Rohingya violence: https://time.com/5197039/un-facebook-myanmar-rohingya-violence/
