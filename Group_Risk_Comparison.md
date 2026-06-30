# Group Risk Comparison - Day 24

File này là phần tổng hợp nhóm theo Bước 5 và Bước 6 trong slide lab. Bước 5 liệt kê case từng thành viên đã share; Bước 6 gom lại theo **ngành**, mỗi ngành một dòng, để tránh trùng theo từng người.

## 1. Case được share bởi các thành viên

| Thành viên | Ngành | Case chính đã share |
|---|---|---|
| Đàm Xuân Giáp | Content creator | CNET AI financial articles; New York Times v. OpenAI & Microsoft; “Heart on My Sleeve” AI voice clone |
| Cao Văn Hảo | Media / news / social / political assistant | CNET AI finance articles; Biden AI robocall New Hampshire; Facebook/Meta Rohingya hate speech |
| Đỗ Tuấn Đạt | Y tế / symptom checker / health assistant | Epic Sepsis Model; IBM Watson for Oncology; NEDA Tessa chatbot |
| Nguyễn Tuấn Minh | Media / news / social / political assistant | Election chatbot misinformation; Grok antisemitic incident; Sports Illustrated fake AI authors |
| Đặng Trần Đạt | Content creator | Getty Images v. Stability AI; CNET AI-generated articles; Taylor Swift AI deepfake images |

## 2. Bảng so sánh risk profile giữa các ngành

| Ngành | Harm dễ gặp nhất | Failure mode hay lặp lại | Layer hay bắt đầu lỗi | Risk profile tổng thể | Vì sao? |
|---|---|---|---|---|---|
| HR / tuyển dụng | Opportunity loss, dignity loss, fairness/legal harm | Bias/fairness, proxy discrimination, over-reliance vào score | Data, Model, UX, Policy | **High** | AI có thể ảnh hưởng cơ hội nghề nghiệp. Sai lệch trong ranking/filtering có thể làm ứng viên mất cơ hội và tạo rủi ro pháp lý. |
| Giáo dục / AI tutor | Misinformation, over-reliance, unequal support | Hallucination, sycophancy, harmful learning shortcut | Model, UX, Grounding | **Medium-High** | AI tutor có thể giúp học tốt hơn nhưng cũng có thể làm học sinh học sai, phụ thuộc, hoặc nhận hỗ trợ không đồng đều. |
| Y tế / symptom checker / health assistant | Injury, delayed intervention, harmful advice, privacy loss | Harmful advice, false negative, hallucination, escalation failure, over-reliance | Safety, Grounding, Model, UX, Governance | **Critical** | Lỗi AI y tế có thể làm chậm can thiệp sepsis, gợi ý điều trị sai hoặc đưa advice nguy hiểm cho người có rối loạn ăn uống. Dữ liệu y tế nhạy cảm và cần escalation sang con người. |
| Mobility / autonomous driving | Physical injury, system reliability harm | Perception failure, planning failure, fail-safe/escalation failure | Sensor, Model, Safety, System architecture | **Critical** | Lỗi có thể gây hại thể chất trực tiếp và hậu quả khó đảo ngược. Hệ thống hoạt động trong môi trường mở nên cần fail-safe, monitoring và human escalation nghiêm ngặt. |
| Media / news / social / political assistant | Misinformation, manipulation, public trust harm, dignity loss | Hallucination, bias, prompt injection, synthetic media misuse, lack of disclosure | Grounding, Model, Safety, UX, Platform moderation, Distribution | **High-Critical** | Nội dung sai về bầu cử/chính trị có thể ảnh hưởng quyền công dân; deepfake/robocall có thể thao túng; social ranking có thể khuếch đại hate speech. Scale và blast radius rất lớn. |
| Content creator | Copyright harm, reputation harm, misinformation, privacy/dignity loss | Hallucination, plagiarism/provenance failure, misuse/deepfake, over-reliance | Data governance, Grounding, Editorial QA, Safety, Platform moderation | **High** | AI content scale nhanh, dễ vướng copyright/provenance, deepfake/voice clone, non-consensual synthetic media và loss of trust. |

## 3. Tổng hợp ngắn về risk profile giữa các ngành

**Severity cao nhất:** Y tế và Mobility vì lỗi có thể gây hại thể chất, chậm can thiệp hoặc ảnh hưởng sinh mạng. Media có thể lên Critical khi liên quan bầu cử, hate speech, khủng hoảng xã hội hoặc kích động ngoài đời.

**Scale lớn nhất:** Media/news/social/political assistant và Content creator vì nội dung có thể lan qua social, search, ads, robocall và recommendation rất nhanh, đạt tới hàng nghìn hoặc hàng triệu người.

**Probability/Frequency cao nhất:** Content creator và Media vì AI tạo/phân phối nội dung liên tục. Nếu workflow sai, lỗi có thể lặp lại qua nhiều bài, nhiều prompt, nhiều lượt publish hoặc nhiều lần share.

**Dữ liệu nhạy cảm rõ nhất:** Y tế xử lý dữ liệu sức khỏe; HR xử lý hồ sơ nghề nghiệp/nhân khẩu học; Media và Content creator có thể xử lý giọng nói, hình ảnh, danh tính, political preference và audience data.

**Cần human-in-the-loop rõ nhất:** Y tế, Mobility và HR cần con người chốt hoặc giám sát quyết định high-stakes. Media và Content creator cần human review trước khi publish nội dung bầu cử, sức khỏe, tài chính, pháp lý, khủng hoảng hoặc synthetic media mô phỏng người thật.

**Bar "được ship" cao nhất:** Y tế và Mobility cần bar Critical do physical harm. HR và Media/political assistant cũng cần release bar rất cao vì liên quan fairness, pháp lý, quyền công dân và an toàn xã hội.

## 4. Ghi chú nguồn tổng hợp

Phần nhóm được tổng hợp từ các repo thành viên được chia sẻ trong nhóm:

- Đàm Xuân Giáp: https://github.com/Sinbad-04/Day24-Track1-2A202600740-DamXuanGiap
- Cao Văn Hảo: repo hiện tại
- Đỗ Tuấn Đạt: https://github.com/Dotuandat615/Day24-Track1-2A202600818-DoTuanDat
- Nguyễn Tuấn Minh: https://github.com/MinnhMin/Day24-Track1-2A202600692-NguyenTuanMinh
- Đặng Trần Đạt: https://github.com/dtrdat999/Day24-Track1-2A202600662-DangTranDat
