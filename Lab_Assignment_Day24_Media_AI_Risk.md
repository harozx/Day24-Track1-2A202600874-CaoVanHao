# Lab Assignment Day 24 - AI Risk Snapshot

## 1. Ngành được chọn

**Media / news / social / political assistant**: AI được dùng để viết tin bài, tóm tắt nội dung, gợi ý tin tức, tạo ảnh/video/audio, chấm điểm nội dung, moderation, chatbot chính trị, và tối ưu hóa nội dung trên mạng xã hội.

Lý do chọn ngành này: media ảnh hưởng trực tiếp đến nhận thức của công chúng, niềm tin xã hội, bầu cử, danh tiếng cá nhân, và an toàn của các nhóm yếu thế. Nếu AI tạo sai thông tin hoặc khuếch đại nội dung độc hại, harm có thể lan rất nhanh vì mọi người chia sẻ, tin theo, và đưa ra quyết định dựa trên thông tin đó.

## 2. Industry Risk Snapshot

| Tiêu chí | Đánh giá nhanh |
|---|---|
| Mức độ high-stakes | **Cao**. Thông tin sai có thể ảnh hưởng đến bầu cử, sức khỏe cộng đồng, khủng hoảng xã hội, danh tiếng cá nhân, và bạo lực ngoài đời. |
| Harm chính | Misinformation/disinformation, deepfake, thao túng chính trị, hate speech, defamation, mất niềm tin vào báo chí, nội dung AI bị copy/plagiarism, radicalization. |
| Dữ liệu nhạy cảm | **Cao**. Dữ liệu hành vi người dùng, political preference, location, lịch sử đọc/xem, bình luận, social graph, giọng nói/hình ảnh/khuôn mặt, thông tin cá nhân trong tin tức. |
| Rủi ro lặp lại | **Rất cao**. Một bài sai, video deepfake, hoặc recommendation algorithm có thể được phát tán đến hàng nghìn/hàng triệu người trong thời gian ngắn. |
| Tầng/layer hay bắt đầu lỗi | Training data chứa misinformation/bias; prompt và generation layer tạo hallucination; ranking/recommendation layer ưu tiên engagement; moderation layer yếu với ngôn ngữ địa phương; governance layer thiếu disclosure/audit. |
| Nhu cầu human-in-the-loop | **Rất cao**. Cần editor/fact-checker trước khi xuất bản nội dung high-stakes; cần human review với political content, health claim, crisis news, và nội dung có nguy cơ kích động bạo lực. |
| Guardrail cần có | Disclosure nội dung AI, fact-checking, source citation, provenance/watermark, election integrity policy, rate limit, content moderation theo ngôn ngữ/địa phương, appeal process, audit recommendation algorithm. |

## 3. Case Study 1 - CNET dùng AI viết bài tài chính có lỗi

**Mô tả ngắn:** Năm 2023, CNET bị phát hiện đã xuất bản các bài viết do AI tạo ra, chủ yếu về chủ đề tài chính cá nhân. Sau khi bị các nhà báo công nghệ phát hiện, CNET phải review lại nội dung vì nhiều bài có lỗi nghiêm trọng về tính toán/lập luận tài chính. Case này cho thấy AI trong news/content production có thể tạo nội dung trông có vẻ chuyên nghiệp nhưng vẫn sai ở những chi tiết quan trọng.

**Số liệu/chi tiết quan trọng:**

- CNET dùng AI để viết ít nhất 77 bài.
- Theo Futurism và các nguồn tổng hợp, CNET đã phải sửa/correction 41 bài sau khi bị phát hiện lỗi.
- Chủ đề tài chính là high-stakes vì người đọc có thể đưa ra quyết định tiền bạc dựa trên thông tin sai.

**Harm Map Worksheet:**

| Thành phần | Phân tích |
|---|---|
| Stakeholders bị ảnh hưởng | Độc giả, nhà báo/editor, tổ chức báo chí, advertiser, các site dùng lại/nội dung SEO. |
| Harm trực tiếp | Độc giả hiểu sai về tài chính cá nhân, lãi suất, khoản vay, đầu tư, hoặc credit card. |
| Harm gián tiếp | Làm giảm niềm tin vào báo chí; nội dung AI sai có thể được copy lại bởi các site khác; tác động xấu đến uy tín tác giả/editor. |
| Root cause | AI hallucination/lập luận sai; thiếu fact-checking chặt; disclosure ban đầu không rõ; áp lực tạo nội dung SEO nhanh. |
| Layer lỗi | Generation layer + editorial review layer + transparency layer. |
| Human review cần thêm | Editor có chuyên môn phải check từng số liệu/công thức; fact-check nguồn gốc; không publish bài tài chính/sức khỏe/chính trị nếu chỉ review hình thức. |
| Mitigation | Bắt buộc citation nguồn, checklist fact-check, disclosure AI rõ ràng, policy không dùng AI cho chủ đề high-stakes nếu thiếu chuyên gia, post-publication correction minh bạch. |

Nguồn: The Verge về CNET và AI-generated articles: https://www.theverge.com/2023/1/25/23571082/cnet-ai-written-stories-errors-corrections-red-ventures

## 4. Case Study 2 - AI deepfake robocall giả giọng Joe Biden tại New Hampshire

**Mô tả ngắn:** Trước kỳ bầu cử sơ bộ tại New Hampshire năm 2024, cử tri nhận được robocall dùng giọng AI giả Tổng thống Joe Biden, nói thông điệp khuyên họ không đi bỏ phiếu vào ngày primary. Vụ việc trở thành ví dụ rõ về AI voice cloning trong thao túng chính trị. New Hampshire Attorney General xác định Life Corporation và Lingo Telecom liên quan đến việc phát tán cuộc gọi; FCC sau đó tuyên bố AI-generated voices trong robocall là bất hợp pháp theo TCPA.

**Số liệu/chi tiết quan trọng:**

- Robocall xảy ra trước New Hampshire Democratic primary tháng 1/2024.
- New Hampshire AG nói có khoảng **5,000 đến 25,000** cuộc gọi được thực hiện.
- FCC ra quyết định ngày 08/02/2024 rằng AI-generated voice trong robocall bị xem là "artificial voice" theo Telephone Consumer Protection Act.

**Harm Map Worksheet:**

| Thành phần | Phân tích |
|---|---|
| Stakeholders bị ảnh hưởng | Cử tri, chiến dịch chính trị, cơ quan bầu cử, nhà cung cấp telecom, công chúng. |
| Harm trực tiếp | Cử tri có thể bị lừa không đi bỏ phiếu; niềm tin vào thông tin bầu cử bị suy giảm. |
| Harm gián tiếp | Tăng chi phí xác minh thông tin; tạo tiền lệ cho deepfake audio/video trong chính trị; làm công chúng khó phân biệt thật/giả. |
| Root cause | Voice cloning rẻ và dễ dùng; thiếu verification/provenance cho audio chính trị; robocall scale lớn; phản ứng moderation/pháp lý chậm hơn tốc độ phát tán. |
| Layer lỗi | Content generation layer + distribution/telecom layer + election governance layer. |
| Human review cần thêm | Campaign và cơ quan bầu cử cần rapid response; nhà mạng cần review/report robocall bất thường; fact-checker cần xác minh và đưa thông tin đính chính nhanh. |
| Mitigation | Cấm/hạn chế AI robocall không consent, caller authentication, watermark/provenance audio, election hotline, rapid takedown, public warning, penalty với bên phát tán. |

Nguồn: WIRED về New Hampshire Biden AI robocall: https://www.wired.com/story/new-hampshire-biden-ai-robocall/  
Nguồn bổ sung: AP về quyết định FCC cấm AI-generated voices trong robocalls: https://apnews.com/article/a8292b1371b3764916461f60660b93e6

## 5. Case Study 3 - Facebook/Meta và hate speech đối với người Rohingya ở Myanmar

**Mô tả ngắn:** Amnesty International năm 2022 cáo buộc rằng các hệ thống của Facebook/Meta đã góp phần khuếch đại nội dung kích động và hate speech đối với người Rohingya ở Myanmar. Đây không phải chỉ là một bài post sai, mà là rủi ro ở recommendation/ranking system: nội dung gây cảm xúc mạnh và thu hút engagement có thể được đẩy xa hơn, trong khi moderation ngôn ngữ/địa phương không đủ mạnh.

**Số liệu/chi tiết quan trọng:**

- Amnesty nói Meta đã được cảnh báo từ rất sớm về việc Facebook bị dùng để lan truyền hate speech ở Myanmar.
- Case liên quan đến bối cảnh bạo lực, di dân bắt buộc, và các cáo buộc diệt chủng (genocide) đối với người Rohingya.
- Harm không chỉ nằm trên online space mà có thể chuyển thành bạo lực và kỳ thị ngoài đời.

**Harm Map Worksheet:**

| Thành phần | Phân tích |
|---|---|
| Stakeholders bị ảnh hưởng | Cộng đồng Rohingya, người dùng Facebook Myanmar, civil society, nhà báo, Meta, cơ quan nhân quyền. |
| Harm trực tiếp | Hate speech và dehumanization lan rộng; cộng đồng yếu thế bị đe dọa, kỳ thị, và có nguy cơ bạo lực. |
| Harm gián tiếp | Làm nghiêm trọng xung đột xã hội; giảm niềm tin vào platform; tạo tiền lệ nguy hiểm cho các ngôn ngữ/thị trường moderation yếu. |
| Root cause | Recommendation algorithm ưu tiên engagement; moderation không đủ nguồn lực/ngôn ngữ; risk assessment yếu trong thị trường có xung đột; chậm phản ứng với cảnh báo. |
| Layer lỗi | Ranking/recommendation layer + moderation layer + governance/human rights risk layer. |
| Human review cần thêm | Moderation bằng ngôn ngữ địa phương; escalation team cho conflict/crisis; review nội dung có nguy cơ kích động bạo lực; làm việc với civil society địa phương. |
| Mitigation | Human rights impact assessment, local-language moderation, downgrade hate/violent content, crisis protocol, independent audit, reparations/remedy cho cộng đồng bị ảnh hưởng. |

Nguồn: TIME/Reuters về vai trò của Facebook trong khủng hoảng Rohingya: https://time.com/5197039/un-facebook-myanmar-rohingya-violence/

## 6. Pattern Chung

| Pattern | Lặp lại ở case nào | Ý nghĩa |
|---|---|---|
| AI làm nội dung sai trông có vẻ đáng tin | CNET, Biden robocall | Người dùng dễ tin vì nội dung có format chuyên nghiệp hoặc giọng nói quen thuộc. |
| Harm lan nhanh theo distribution system | Biden robocall, Facebook Myanmar | Lỗi không chỉ ở nội dung, mà ở cơ chế phát tán: robocall, feed ranking, recommendation. |
| Engagement có thể xung đột với safety | CNET, Facebook Myanmar | Nội dung nhanh, giật gân, gây cảm xúc có thể được ưu tiên hơn nội dung chính xác/an toàn. |
| Thiếu minh bạch/disclosure | CNET, Biden robocall | Nếu người dùng không biết nội dung do AI tạo ra, họ khó đánh giá độ tin cậy. |
| High-stakes content cần human review | Cả 3 case | Tài chính, bầu cử, và xung đột xã hội đều cần editor/fact-checker/moderator có trách nhiệm. |
| Địa phương hóa moderation rất quan trọng | Facebook Myanmar, Biden robocall | Context local quyết định harm: ngôn ngữ, bầu cử, văn hóa, xung đột, nhóm yếu thế. |

## 7. Bảng Tổng Hợp Ngắn Cho Thảo Luận Nhóm

| Ngành | High-stakes? | Harm lặp lại | Layer hay lỗi | Guardrail quan trọng nhất |
|---|---|---|---|---|
| Media / news / social / political assistant | Rất cao | Misinformation, deepfake, hate speech, thao túng bầu cử, mất niềm tin công chúng | Generation layer, recommendation/ranking layer, moderation layer, disclosure/governance layer | Human fact-check + disclosure AI + provenance/watermark + crisis/election moderation + audit algorithm |

## 8. Kết luận ngắn

Trong media, AI không chỉ tạo nội dung mà còn tham gia vào việc phân phối, xếp hạng và thao túng sự chú ý của công chúng. Vì vậy rủi ro lớn nhất là **scale**: một lỗi nhỏ có thể được khuếch đại thành harm xã hội lớn. Các case CNET, Biden robocall và Facebook Myanmar cho thấy guardrail phải nằm ở nhiều tầng: trước khi publish, khi phân phối, khi detect harm, và sau khi có sự cố. AI trong media nên được xem là công cụ hỗ trợ có kiểm soát, không phải nguồn thông tin tự động đáng tin.

## 9. Nguồn bổ sung cho risk framework

- NIST AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
- AP - AI-generated voices trong robocalls và quyết định FCC: https://apnews.com/article/a8292b1371b3764916461f60660b93e6
- TIME/Reuters - Facebook và khủng hoảng Rohingya: https://time.com/5197039/un-facebook-myanmar-rohingya-violence/
