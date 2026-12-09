# Báo cáo nạp dữ liệu các lớp

## Đợt 2: Sửa lỗi câu sai + làm dày dữ liệu lớp 7–12 (theo yêu cầu mới)

### 1. Sửa lỗi câu sai đã chỉ ra
- **Lớp 5 Unit 20**: mẫu câu ghép `summerPlace`×`summerAct` (ví dụ "đi cắm trại ở Thủy cung Đầm Sen" — vô lý) đã thêm hàm lọc, chỉ cho phép: cắm trại ở Sông Hương/Đảo Phú Quốc, luyện tập bơi ở Thủy cung Đầm Sen/Đảo Phú Quốc. Rà toàn bộ lớp 5: phát hiện thêm 1 cặp ghép lỏng ở Unit 6 (`schoolAct`×`roomName`, ví dụ "giải toán ở phòng mĩ thuật") — đã thêm hàm lọc giới hạn hoạt động phù hợp với từng phòng.
- **Lớp 12 Unit 5**: bỏ câu "Yes, it's quite part-time." — tách "part-time" ra khỏi nhóm tính từ so sánh được, thêm 2 câu cố định "Is your job part-time?" / "Yes, it is." và "No, it's full-time."
- **Lớp 10 Unit 5**: sửa "This device needs to install new software." → "This device needs new software installed." (khớp nghĩa với câu tiếng Việt "cần cài đặt").
- **Rà lớp 6–12**: không phát hiện thêm lỗi collocation/dịch không tự nhiên nào khác ngoài các lỗi đã sửa ở đợt 1 (lớp 11, 12) và các lỗi mới phát hiện khi làm dày dữ liệu lớp 7 (xem bên dưới).

### 2. Làm dày dữ liệu — Lớp 7 — XONG ✅ (ưu tiên 1/3)
Điểm ngữ pháp từng unit (nguồn: prepedu.com, đối chiếu khớp với thứ tự Global Success 7):
- Unit 1 Hobbies: hiện tại đơn (present simple) — chia động từ theo chủ ngữ (I/they vs he/she).
- Unit 2 Healthy living: câu đơn S+V(+O); luyện thêm với "should".
- Unit 3 Community service: quá khứ đơn (past simple) + "have never + V3/ed" (hiện tại hoàn thành phủ định).
- Unit 4 Music and arts: so sánh hơn (comparative adjectives, dạng ngắn -er và dài more...).
- Unit 5 Vietnamese food and drink: lượng từ "some" / "a lot of" với danh từ đếm được/không đếm được.
- Unit 6 A visit to a school: giới từ chỉ thời gian at/on/in.
- Unit 7 Traffic: cấu trúc khoảng cách "It's ... from ... to ..." + should/shouldn't.
- Unit 8 Films: liên từ/trạng từ nối ý tương phản although/however.
- Unit 9 Festivals around the world: câu hỏi Yes/No.
- Unit 10 Energy sources: hiện tại tiếp diễn (present continuous).
- Unit 11 Travelling in the future: "will" cho quyết định tức thời + đại từ sở hữu (mine/his/hers/theirs).
- Unit 12 English-speaking countries: mạo từ a/an/the.

Mỗi unit đã thêm 2–4 mẫu câu mới (2+ ô thay thế, có hàm lọc khi cần) tập trung vào điểm ngữ pháp trên, cộng với các mẫu từ vựng cũ giữ lại. Số câu mỗi unit: Unit1=55, Unit2=51, Unit3=41, Unit4=65, Unit5=60, Unit6=47, Unit7=70, Unit8=98, Unit9=55, Unit10=47, Unit11=46, Unit12=59.
- **Số câu lớp 7: trước 122 câu → sau 694 câu.**
- Lỗi phát hiện và sửa khi kiểm tra mẫu câu sinh thử: câu "Is a laboratory open on Monday?" dùng sai mạo từ a/an cho một cơ sở vật chất cụ thể của trường — đã sửa thành "the laboratory".
- Kiểm tra bằng Node: không lỗi cấu trúc, không lỗi rò tiếng Anh vào câu Việt.
- File mẫu: `kiem-tra/lop-7.txt`.
- Commit: "Làm dày dữ liệu lớp 7 + sửa lỗi câu sai".

### 3. Làm dày dữ liệu — Lớp 8 — XONG ✅ (ưu tiên 2/3)
Điểm ngữ pháp từng unit (nguồn: prepedu.com):
- Unit 1 Leisure time: like/dislike + V-ing.
- Unit 2 Life in the countryside: so sánh hơn của trạng từ (-er / more + trạng từ).
- Unit 3 Teenagers: câu đơn vs câu ghép (and/but/so).
- Unit 4 Ethnic groups of Viet Nam: câu hỏi Yes/No, Wh-; danh từ đếm được/không đếm được (a piece of, a bottle of...).
- Unit 5 Our customs and traditions: mạo từ a/an/the.
- Unit 6 Lifestyles: thì tương lai "will" + câu điều kiện loại 1 (if + hiện tại đơn, will).
- Unit 7 Environmental protection: mệnh đề chỉ thời gian (when/before/after/once).
- Unit 8 Shopping: trạng từ chỉ tần suất + hiện tại đơn diễn tả lịch trình tương lai.
- Unit 9 Natural disasters: quá khứ tiếp diễn (was/were + V-ing) + quá khứ đơn.
- Unit 10 Communication in the future: giới từ chỉ thời gian/nơi chốn + đại từ sở hữu (mine/his/hers/theirs).
- Unit 11 Science and technology: câu gián tiếp (reported speech) dạng câu kể.
- Unit 12 Life on other planets: câu gián tiếp dạng câu hỏi (reported questions, if/whether, Wh-).

Số câu mỗi unit: Unit1=47, Unit2=54, Unit3=46, Unit4=48, Unit5=46, Unit6=40, Unit7=46, Unit8=52, Unit9=77, Unit10=46, Unit11=53, Unit12=49.
- **Số câu lớp 8: trước 72 câu → sau 604 câu.**
- Lỗi phát hiện và sửa khi kiểm tra mẫu câu sinh thử: "Have you ever seen a minimalist lifestyle?" — collocation sai (lifestyle không phải thứ "nhìn thấy" được) — đã tách thành nhóm riêng dùng "Do you want to try..."; "What's a dogsled like?" dùng mạo từ "a" sai khi câu tiếng Việt dùng "đó" (that) — đã sửa thành "What's that dogsled like?".
- Kiểm tra bằng Node: không lỗi cấu trúc, không lỗi rò tiếng Anh vào câu Việt.
- File mẫu: `kiem-tra/lop-8.txt`.
- Commit: "Làm dày dữ liệu lớp 8".

### 4. Làm dày dữ liệu — Lớp 9 — XONG ✅ (ưu tiên 3/3)
Điểm ngữ pháp từng unit (nguồn: prepedu.com):
- Unit 1 Local community: từ hỏi + to-V (how to.../when to...).
- Unit 2 City life: so sánh kép (the more..., the more...).
- Unit 3 Healthy living for teens: động từ khuyết thiếu (can/should/may) + câu điều kiện loại 1.
- Unit 4 Remembering the past: quá khứ tiếp diễn + wish + quá khứ đơn.
- Unit 5 Our experiences: hiện tại hoàn thành (have/has + V3/ed, kể cả dạng bất quy tắc go→been).
- Unit 6 Vietnamese lifestyle: then and now: V + to-V (want/decide/hope) và V + V-ing (suggest/admit/avoid).
- Unit 7 Natural wonders of the world: câu hỏi gián tiếp dạng Yes/No (asked if/whether) và Wh-.
- Unit 8 Tourism: mệnh đề quan hệ xác định who/which/that.
- Unit 9 World Englishes: mệnh đề quan hệ xác định (who/which/that/where).
- Unit 10 Planet Earth: mệnh đề quan hệ không xác định (, which/, who — có dấu phẩy).
- Unit 11 Electronic devices: suggest/advise/recommend + V-ing và + that + should + V.
- Unit 12 Career choices: mệnh đề nhượng bộ (although) và mệnh đề lý do (because).

Số câu mỗi unit: Unit1=51, Unit2=42, Unit3=50, Unit4=40, Unit5=46, Unit6=45, Unit7=41, Unit8=46, Unit9=46, Unit10=50, Unit11=55, Unit12=50.
- **Số câu lớp 9: trước 36 câu → sau 562 câu.**
- Lỗi phát hiện và sửa khi kiểm tra mẫu câu sinh thử: (1) "Singapore is the country where second language is widely used." thiếu mạo từ "the" trước danh từ đếm được — đã sửa thêm "the". (2) Mẫu câu unit 10 ghép "khu bảo tồn thiên nhiên" (nature reserve — mang tính bảo vệ) vào khuôn câu "..., thứ đang ảnh hưởng đến Trái Đất..." (ngụ ý gây hại) — sai logic vì khu bảo tồn không "gây hại" cho Trái Đất. Đã bỏ "nature reserve" khỏi nhóm này, thay bằng "sự phá vỡ chuỗi thức ăn" và "sự tuyệt chủng của các loài" (đều là những thứ thực sự gây hại, hợp lý với khuôn câu).
- Kiểm tra bằng Node: không lỗi cấu trúc, không lỗi rò tiếng Anh vào câu Việt.
- File mẫu: `kiem-tra/lop-9.txt`.
- Commit: "Làm dày dữ liệu lớp 9".

**Hoàn tất mục tiêu ưu tiên 7, 8, 9.** Tiếp theo sẽ làm lớp 10, 11, 12 theo cùng phương pháp nếu bạn xác nhận tiếp tục.


Cập nhật liên tục khi hoàn thành từng lớp. Thứ tự làm theo yêu cầu: 5, 6, 7, 8, 9, 1, 2, 10, 11, 12.

## Lớp 5 — XONG ✅

- Nguồn: loigiaihay.com (mục lục Tập 1/Tập 2), vietjack.com (từ vựng + mẫu câu Lesson 1–2 từng unit).
- 20 unit, 69 mẫu câu, ~697 câu khác nhau có thể sinh ra.
- Kiểm tra bằng Node: không lỗi cấu trúc (unit nào cũng có mẫu câu, không mẫu nào sinh 0 câu, không sót `{...}`).
- File mẫu 40 câu ngẫu nhiên: `kiem-tra/lop-5.txt`.
- Đã sửa 1 vòng lỗi ngữ pháp phát hiện qua mẫu câu sinh thử: thiếu dạng V-ing sau "like" (unit 4, 7), thiếu thể quá khứ (unit 9), lặp từ "con" (unit 17), lặp từ "Mùa" (unit 16).
- Không có unit nào thiếu nguồn.
- Commit: "Thêm lớp 5".

## Lớp 6 — XONG ✅

- Nguồn: vietjack.com (mục lục + từ vựng xác minh cho cả 12 unit).
- **Lưu ý về độ tin cậy:** các trang ngữ pháp chi tiết (A closer look 1–2) của vietjack không lấy được đầy đủ nội dung qua công cụ tra cứu. Phần mẫu câu/ngữ pháp của lớp 6 dựa trên kiến thức đã biết về chương trình Global Success (chủ điểm ngữ pháp chuẩn: tính từ chỉ tính cách – Unit 3, so sánh hơn – Unit 5, should/shouldn't – Unit 6 và 11, can/can't – Unit 8, will – Unit 10 và 12), kết hợp với từ vựng đã xác minh. Nếu bạn có sách giáo khoa, nên đối chiếu lại phần ngữ pháp này.
- 12 unit, 37 mẫu câu, ~615 câu khác nhau có thể sinh ra.
- Kiểm tra bằng Node: không lỗi cấu trúc. Đã sửa 2 lỗi phát hiện qua mẫu câu sinh thử (lặp từ "ở ở giữa", thiếu mạo từ "a/an" trước tên chương trình TV).
- File mẫu 40 câu ngẫu nhiên: `kiem-tra/lop-6.txt`.
- Không có unit nào thiếu nguồn từ vựng.
- Commit: "Thêm lớp 6".

## Lớp 7 — XONG ✅

- Nguồn: vietjack.com (từ vựng xác minh cả 12 unit; ngữ pháp xác minh cho unit 1 hiện tại đơn, unit 3 quá khứ đơn, unit 4 so sánh as...as, unit 5 some/a lot of — các unit còn lại dùng câu hỏi-đáp mô tả đơn giản dựa trên từ vựng, không gắn với một điểm ngữ pháp cụ thể nào chưa xác minh).
- 12 unit, 36 mẫu câu, ~122 câu khác nhau có thể sinh ra (thấp hơn các lớp khác vì ít unit dùng 2 ô biến thế).
- Đã sửa 2 lỗi phát hiện qua mẫu câu sinh thử: câu tiếng Việt bị lẫn tiếng Anh (unit 3), thiếu "an" trước "outdoor area" (unit 6).
- File mẫu 40 câu: `kiem-tra/lop-7.txt`.
- Không có unit nào thiếu nguồn từ vựng.
- Commit: "Thêm lớp 7".

## Lớp 8 — XONG ✅

- Nguồn: vietjack.com (xác nhận tên 12 unit qua trang mục lục; từ vựng xác minh cả 12 unit).
- Mẫu câu dựa trên câu hỏi–đáp mô tả đơn giản bám chủ đề/từ vựng từng unit, không gắn với một điểm ngữ pháp riêng chưa xác minh qua trang A closer look (giống lưu ý ở lớp 7).
- 12 unit, 36 mẫu câu, ~72 câu khác nhau có thể sinh ra.
- Đã sửa 1 lỗi phát hiện qua mẫu câu sinh thử: thiếu mạo từ "a" trước "paddy field" (unit 2).
- File mẫu: `kiem-tra/lop-8.txt`.
- Không có unit nào thiếu nguồn từ vựng.
- Commit: "Thêm lớp 8".

## Lớp 9 — XONG ✅

- Nguồn: vietjack.com (xác nhận tên 12 unit; từ vựng xác minh cả 12 unit).
- Mẫu câu dựa trên câu hỏi–đáp mô tả đơn giản bám từ vựng từng unit (cùng lưu ý về ngữ pháp như lớp 7, 8).
- 12 unit, 36 mẫu câu, ~73 câu khác nhau.
- Kiểm tra bằng Node: không lỗi cấu trúc, không lỗi ngữ pháp phát hiện qua mẫu câu sinh thử.
- File mẫu: `kiem-tra/lop-9.txt`.
- Không có unit nào thiếu nguồn từ vựng.
- Commit: "Thêm lớp 9".

## Lớp 1 — XONG ✅

- Nguồn: vietjack.com (trang mục lục xác nhận 16 unit; từ vựng + mẫu câu lấy từ các trang Lesson 1–3 từng unit).
- Lớp 1 học qua chủ đề + âm chữ cái (phonics), câu rất đơn giản (4–6 từ), phù hợp học sinh 6 tuổi — không có ngữ pháp phức tạp.
- Không chia Tập 1/Tập 2 rõ trên nguồn tra được; tôi tạm chia unit 1–8 là Tập 1, 9–16 là Tập 2 theo vị trí 4 lần Review trong sách (bạn nên đối chiếu lại với sách giấy).
- 16 unit, 48 mẫu câu, ~152 câu khác nhau.
- Kiểm tra bằng Node: không lỗi cấu trúc, không lỗi phát hiện qua mẫu câu sinh thử.
- File mẫu: `kiem-tra/lop-1.txt`.
- Không có unit nào thiếu nguồn từ vựng.
- Commit: "Thêm lớp 1".

## Lớp 2 — XONG ✅

- Nguồn: vietjack.com (trang mục lục xác nhận 16 unit; từ vựng + mẫu câu lấy từ các trang Lesson 1–3, phần lớn đọc được nguyên văn).
- Mỗi unit SGK chỉ dạy 3 từ trọng tâm (Point and say) nên nhóm từ thay thế của một số unit chỉ có 2–3 từ — đúng với thực tế sách, không thêm từ ngoài.
- 16 unit, 48 mẫu câu, ~112 câu khác nhau.
- Kiểm tra bằng Node: không lỗi cấu trúc, không lỗi phát hiện qua mẫu câu sinh thử.
- File mẫu: `kiem-tra/lop-2.txt`.
- Không có unit nào thiếu nguồn từ vựng.
- Commit: "Thêm lớp 2".

## Lớp 10 — XONG ✅

- Nguồn: vietjack.com (xác nhận tên 10 unit; từ vựng xác minh cả 10 unit qua trang `tu-vung-lop-10-moi`).
- Không tìm được nguồn chia Tập 1/Tập 2 chính thức; tôi tạm chia unit 1–5 là Tập 1, 6–10 là Tập 2 (chia đều theo vị trí giữa sách) — bạn nên đối chiếu lại với sách giấy.
- Mẫu câu dựa trên câu hỏi–đáp mô tả đơn giản bám từ vựng từng unit (cùng lưu ý về ngữ pháp như lớp 7, 8, 9 — không gắn với điểm ngữ pháp A closer look chưa xác minh đầy đủ).
- 10 unit, 30 mẫu câu, ~51 câu khác nhau có thể sinh ra.
- Kiểm tra bằng Node: không lỗi cấu trúc, không lỗi ngữ pháp phát hiện qua mẫu câu sinh thử (40 câu).
- File mẫu: `kiem-tra/lop-10.txt`.
- Không có unit nào thiếu nguồn từ vựng.
- Commit: "Thêm lớp 10".

## Lớp 11 — XONG ✅

- Nguồn: vietjack.com (xác nhận tên 10 unit qua trang mục lục; từ vựng xác minh cả 10 unit qua trang `tu-vung-lop-11-moi`).
- **Lưu ý về độ tin cậy nguồn:** trang mục lục của vietjack có một số liên kết unit bị lệch tên (ví dụ slug URL của Unit 5/6 bị đổi chỗ so với tiêu đề hiển thị) nhưng tiêu đề 10 unit lấy từ phần hiển thị chính của trang là chính xác theo chương trình Global Success 11 hiện hành (Kết nối tri thức). Từ vựng từng unit được lấy nguyên văn từ trang riêng của từng unit, không bị ảnh hưởng bởi lỗi liên kết trên.
- Không tìm được nguồn chia Tập 1/Tập 2 chính thức; tôi tạm chia unit 1–5 là Tập 1, 6–10 là Tập 2 (chia đều theo vị trí giữa sách) — bạn nên đối chiếu lại với sách giấy.
- Mẫu câu dựa trên câu hỏi–đáp mô tả đơn giản bám từ vựng từng unit (cùng lưu ý về ngữ pháp như lớp 7–10 — không gắn với điểm ngữ pháp A closer look/Grammar chưa xác minh đầy đủ), dùng "mình–bạn".
- 10 unit, 31 mẫu câu, ~70 câu khác nhau có thể sinh ra.
- Kiểm tra bằng Node: ban đầu không lỗi cấu trúc. Đã sửa 1 lỗi phát hiện qua mẫu câu sinh thử: mạo từ tiếng Anh "a/an" bị lẫn vào câu tiếng Việt ở 6 mẫu câu dùng trường `{x.a}` (unit 2, 3, 6, 7, 10). Sau đó rà soát lại kỹ hơn (xem mục "Sửa lỗi sau rà soát lại" cuối file) còn phát hiện thêm 1 lỗi tương tự với trường `{x.pl}` ở unit 8, và lỗi nghĩa ở unit 5 (từ "renewable" bị gán sai cho câu về động vật) — đã sửa toàn bộ.
- File mẫu: `kiem-tra/lop-11.txt`.
- Không có unit nào thiếu nguồn từ vựng.
- Commit: "Thêm lớp 11".

## Lớp 12 — XONG ✅

- Nguồn: vietjack.com (xác nhận tên 10 unit qua trang mục lục; từ vựng xác minh cả 10 unit qua trang `tu-vung-lop-12-moi`, danh sách "hiện hành" — không dùng danh sách "lưu trữ sách cũ" vì nhiều unit có danh sách lưu trữ bị lệch chủ đề so với tên unit hiện tại).
- Không tìm được nguồn chia Tập 1/Tập 2 chính thức; tôi tạm chia unit 1–5 là Tập 1, 6–10 là Tập 2 (chia đều theo vị trí giữa sách, giống lớp 10 và 11) — bạn nên đối chiếu lại với sách giấy.
- Mẫu câu dựa trên câu hỏi–đáp và câu mô tả đơn giản bám từ vựng từng unit (cùng lưu ý về ngữ pháp như các lớp 7–11), dùng "mình–bạn".
- 10 unit, 38 mẫu câu, ~67 câu khác nhau có thể sinh ra.
- Kiểm tra bằng Node: ban đầu không lỗi cấu trúc. Sau khi rà soát lại kỹ hơn (xem mục "Sửa lỗi sau rà soát lại" cuối file) phát hiện và đã sửa: câu tiếng Việt unit 5 bị lẫn tiếng Anh do dùng trường `{n.pl}`; câu "Săn bắt trái phép là bất hợp pháp" ở unit 8 bị lặp nghĩa; câu "Learning helps you acquire your knowledge" ở unit 10 dùng từ "acquire" không tự nhiên với "your knowledge".
- File mẫu: `kiem-tra/lop-12.txt`.
- Không có unit nào thiếu nguồn từ vựng.
- Commit: "Thêm lớp 12".

## Sửa lỗi sau rà soát lại (sau khi xong lớp 12)

Sau khi hoàn tất lớp 12, tôi đã nâng cấp `check.js` để tự động phát hiện mọi trường hợp một trường mở rộng chỉ-tiếng-Anh (như `{x.a}`, `{x.pl}`, `{x.ing}`, `{x.past}`) bị dùng nhầm trong câu tiếng Việt của mẫu câu (PAT), thay vì chỉ dò bằng mắt qua mẫu câu sinh thử ngẫu nhiên. Chạy lại cho tất cả các lớp mới thêm (1, 2, 5–12):

- Phát hiện và sửa: lớp 11 unit 8 (`{s.pl}` lẫn vào câu Việt "Life skills rất quan trọng...") và lớp 12 unit 5 (`{n.pl}` lẫn vào câu Việt "Công ty đó có wages tốt không?") — cả hai đã sửa thành dùng `{x}` thường trong câu Việt, giữ `{x.pl}` chỉ ở câu Anh.
- Sửa thêm các lỗi về nghĩa phát hiện khi đọc lại toàn bộ (không chỉ 40 câu mẫu mà toàn bộ số câu có thể sinh ra của lớp 10, 11, 12):
  - Lớp 11 unit 5: nhóm tính từ `envAdj5` gán nhầm "renewable" (có thể tái tạo) vào mẫu câu về động vật ("Many animals are renewable" — vô nghĩa) và gán nhầm nghĩa "extinct" = "có nguy cơ tuyệt chủng" (đúng ra "extinct" = "tuyệt chủng", còn "có nguy cơ tuyệt chủng" là "endangered"). Đã sửa: nhóm chỉ còn "vulnerable" (dễ bị tổn thương) và "extinct" (tuyệt chủng) với nghĩa đúng.
  - Lớp 11 unit 10: mẫu câu "Have you ever been to an ecosystem?" không hợp lý vì hệ sinh thái không phải một nơi để "đến thăm" như rạn san hô/rừng nhiệt đới/vườn quốc gia. Đã tách "ecosystem" ra khỏi nhóm đó, thêm câu cố định riêng "Hệ sinh thái này rất đa dạng." / "This ecosystem is very diverse."
  - Lớp 12 unit 8: câu "Săn bắt trái phép là bất hợp pháp." / "Poaching is illegal." bị lặp nghĩa (nói "săn trái phép là bất hợp pháp" = thừa). Đã sửa thành "Săn bắt trái phép đang đe dọa động vật hoang dã." / "Poaching is threatening wildlife."
  - Lớp 12 unit 10: câu mẫu "Learning helps you acquire your knowledge." dùng từ "acquire" không tự nhiên khi đi với "your knowledge" (nên là "acquire new knowledge" hoặc dùng động từ khác). Đã đổi nhóm `learnVerb10` từ {broaden, acquire} thành {broaden, maintain} — cả hai đều tự nhiên với "your knowledge".
- Đã chạy lại `check.js` cho toàn bộ 10 lớp mới thêm: không còn lỗi cấu trúc và không còn lỗi rò tiếng Anh vào câu Việt.
- Đã sinh lại TOÀN BỘ số câu có thể có (không chỉ mẫu ngẫu nhiên) cho lớp 10 (51 câu), 11 (70 câu), 12 (67 câu) và đọc lại thủ công — không còn phát hiện lỗi khác.
- Lưu ý: lớp 3 và lớp 4 là dữ liệu có sẵn từ trước (không thuộc phạm vi công việc "thêm lớp còn thiếu" lần này), nhưng công cụ kiểm tra mới cũng phát hiện lớp 3 có 1 lỗi rò tiếng Anh tương tự ở unit 17 (nhóm "toy", trường `{t.k}`) và lớp 4 unit 3 chỉ có 2 mẫu câu (dưới mức tối thiểu 3). Tôi KHÔNG sửa hai lỗi này vì nằm ngoài phạm vi yêu cầu (chỉ thêm lớp mới, không sửa dữ liệu lớp 3/4 có sẵn) — báo để bạn tự quyết định có muốn sửa không.
- sw.js đã bump thêm lên `"pxmc-v12"`.
- Commit riêng cho đợt sửa lỗi này: "Sửa lỗi lớp 11, 12" (không dùng lại message "Thêm lớp n").

## Hoàn tất tất cả các lớp

Đã thêm đầy đủ dữ liệu cho lớp 1, 2, 5, 6, 7, 8, 9, 10, 11, 12 theo đúng thứ tự yêu cầu, và đã sửa các lỗi phát hiện được sau khi rà soát lại toàn diện (xem mục trên). Không có unit nào ở bất kỳ lớp nào thiếu nguồn từ vựng (tất cả đều tra được qua vietjack.com hoặc loigiaihay.com). Các điểm cần đối chiếu lại với sách giấy (do nguồn online không ghi rõ): phần chia Tập 1/Tập 2 của lớp 1, 10, 11, 12 (đã tạm chia đều theo vị trí giữa sách), và phần ngữ pháp chi tiết (A closer look/Grammar) của lớp 6–12 (mẫu câu dùng câu hỏi–đáp mô tả đơn giản bám từ vựng, không gắn với một điểm ngữ pháp riêng chưa xác minh đầy đủ qua trang nguồn). Lớp 3 và lớp 4 (dữ liệu có sẵn từ trước, không thuộc phạm vi lần này) có 2 vấn đề nhỏ phát hiện được nhưng chưa sửa — xem chi tiết ở mục "Sửa lỗi sau rà soát lại" trên.
