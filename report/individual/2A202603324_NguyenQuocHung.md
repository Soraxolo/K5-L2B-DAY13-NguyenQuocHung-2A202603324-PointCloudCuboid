# Báo cáo Day 13 — Nguyễn Quốc Hưng, 2A202603324

**Task:** `D13-2A202603324`  
**Nội dung:** Đọc dữ liệu camera–LiDAR, gán nhãn cuboid 3D và tự kiểm chất lượng.  
**Nguồn:** 10 ảnh preview `D13-2A202603324-s*.jpg`, `nhap-bangA.csv` (bảng A), `D13-2A202603324-tukiem.csv` (selfcheck), mẫu `2A202603324_NguyenQuocHung.md`.

> Báo cáo được hoàn thiện từ dữ liệu đã cung cấp. Các nhận xét về hình ảnh là đánh giá hậu kiểm; những thao tác thực tế, thông tin cá nhân của người kiểm chéo, ảnh Top/Side/Front gốc và lịch sử chỉnh sửa chưa có bằng chứng được ghi rõ để học viên bổ sung. Không coi cảnh báo tự động là lỗi nhãn đã xác nhận.

## 1. Kết luận trước

- Mã số: 2A202603324; task: `D13-2A202603324`.
- Hệ điều hành, trình duyệt, phiên bản CVAT (About): .
- MSSV bạn ngồi cạnh: 
- 10 frame: `s01f15`, `s01f38`, `s02f18`, `s02f39`, `s03f06`, `s03f41`, `s04f17`, `s04f58`, `s05f25`, `s05f46`.

Tổng cộng có 84 cuboid trong 10 frame: 65 Car, 17 Cyclist, 1 Bus và 1 Pedestrian; không có Truck. Frame ít nhất là `s05f46` với 3 cuboid, có thể do mật độ vật đủ điều kiện gán thấp và một số xe bị cảnh quan che khuất. Selfcheck cảnh báo 11/84 cuboid (13,10%); 73 cuboid không có cờ (86,90%), nhưng tỷ lệ này không phải độ chính xác của bộ nhãn. Phần có cơ sở đáng tin cậy hơn là nhận dạng xe gần và hướng của các xe chạy dọc đường; phần cần cải thiện là kích thước, đáy cuboid tại địa hình khác cao độ, vật xa và bị che khuất.

| Frame | Car | Truck | Bus | Cyclist | Pedestrian | Tổng | Có cờ |
|---|---:|---:|---:|---:|---:|---:|---:|
| s01f15 | 4 | 0 | 1 | 0 | 0 | 5 | 1 |
| s01f38 | 5 | 0 | 0 | 9 | 0 | 14 | 0 |
| s02f18 | 10 | 0 | 0 | 1 | 1 | 12 | 1 |
| s02f39 | 7 | 0 | 0 | 1 | 0 | 8 | 0 |
| s03f06 | 9 | 0 | 0 | 1 | 0 | 10 | 3 |
| s03f41 | 3 | 0 | 0 | 1 | 0 | 4 | 1 |
| s04f17 | 13 | 0 | 0 | 1 | 0 | 14 | 2 |
| s04f58 | 6 | 0 | 0 | 1 | 0 | 7 | 1 |
| s05f25 | 5 | 0 | 0 | 2 | 0 | 7 | 0 |
| s05f46 | 3 | 0 | 0 | 0 | 0 | 3 | 2 |
| **Tổng** | **65** | **0** | **1** | **17** | **1** | **84** | **11** |

**Cách sử dụng CVAT (quy trình cần đối chiếu với thao tác thực tế):**
1. Chọn góc nhìn Top để đọc vị trí tương đối, xoay và dời góc nhìn 3D để kiểm tra các mặt khuất.
2. Chọn Shape và class, tạo cuboid; nháy đúp để chọn/chỉnh đối tượng theo quy trình của bài, kiểm tra tâm, chiều dài, rộng, cao và đáy trên Top/Side/Front.
3. Bật Cuboid orientation để kiểm tra đầu vật; chạy preview để đối chiếu hình chiếu trên các camera và BEV.

## 2. Đọc frame (Bước 2)

### 2.1. Hai frame đọc kỹ

Trong ảnh preview BEV, đầu xe hướng lên trên; đối chiếu vị trí tương đối của các cuboid với CSV cho thấy quy ước hiển thị phù hợp với +x hướng trái, +y hướng xuống (phía trước là −y). Đây là suy ra từ preview và tọa độ, chưa xác minh trục bằng ảnh CVAT gốc. Mốc mặt đường −1,7 m lấy từ mẫu bài tập, không phải phép đo trực tiếp từ point cloud.

| Frame | Hướng xe và trục trên BEV | Mặt đường | Vật xa nhất đã gán (dist_m) | Loại vật | Phía sau/hai bên | Cụm chưa đọc rõ |
|---|---|---|---|---|---|---|
| `s01f15` | Trước: trên; +x trái, +y dưới (suy ra) | Camera cho thấy đường tương đối phẳng; cao độ tham chiếu −1,7 m | Bus idx 5: 27,59 m | 4 Car, 1 Bus | Xe xanh gần bên trái, xe con phía sau | Các xe xa nhỏ, điểm sát mép xe phía sau; chưa đủ dữ liệu phân cụm |
| `s01f38` | Trước: trên; +x trái, +y dưới (suy ra) | Đường tương đối phẳng; khu vực xe hai bánh ở phía bên phải có thể cao hơn mặt đường chính | Cyclist idx 12: 40,03 m (ngoài phạm vi 35 m của preview BEV) | 5 Car, 9 Cyclist | Xe con phía sau/bên trái; nhiều xe hai bánh bên phải | Các cyclist ở xa, một số bị cây và dải cây che; không xác định được nền cục bộ của idx 11, 12 từ selfcheck |

Ảnh minh chứng hiện có: `D13-2A202603324-s01f15.jpg` và `D13-2A202603324-s01f38.jpg`. Ảnh riêng `t1-<frame>-3d`, `t1-<frame>-top` có đánh dấu trục: .

**Ba thông tin camera cung cấp rõ hơn LiDAR trong hai frame:** màu xanh của xe con gần ở s01f15; hình thức xe buýt và biển/chữ phía sau xe; hình ảnh người điều khiển xe hai bánh và bối cảnh hàng cây/vỉa hè ở s01f38. LiDAR hình học không trực tiếp cho màu RGB hay chữ trên xe.

**Ba thông tin LiDAR cung cấp trực tiếp:** khoảng cách theo mét (xe gần s01f15 idx 1: 3,46 m; bus idx 5: 27,59 m); phân bố điểm và độ thưa theo khoảng cách (cyclist s01f38 idx 6 có 438 điểm, idx 12 có 17 điểm); hình học vị trí 3D của vật so với xe và mặt nền, cho phép kiểm kích thước, đáy, hướng trên BEV/Side/Front. Hai giá trị khoảng cách và số điểm lấy từ CSV, không đo trực tiếp bằng pixel ảnh. Camera đơn lẻ không trực tiếp đo các đại lượng này theo mét.

### 2.2. Tám frame đọc lướt

| Frame | Phía trước trên BEV | Quan sát đáng chú ý / nghi vấn |
|---|---|---|
| `s02f18` | Trên | Dải phân cách và lan can che phần dưới xe; nhiều xe ở làn ngược chiều; Car idx 12 xa và hẹp (1,304 m); cyclist idx 8 có ground_gap 0,36 m. |
| `s02f39` | Trên | Có xe từ đường nhánh; hướng xe không chỉ 90°/270°; idx 8 được đánh dấu che khuất; idx 7 có gap 0,34 m dù không có cờ. |
| `s03f06` | Trên | Nhiều xe gần nhau; hình chiếu ô tô gần cắt biên camera; Cyclist idx 10 ở cạnh dải cây có gap 0,58 m, cần kiểm đáy ưu tiên. |
| `s03f41` | Trên | Ít đối tượng gán; idx 4 cao 1,199 m, ngay dưới ngưỡng; một số xe xa nhìn thấy ở camera nhưng không thể khẳng định đủ điều kiện gán. |
| `s04f17` | Trên | Mật độ xe cao, nhiều khung sát nhau và lan can; idx 12 có 657 điểm sát ngoài mép, nguy cơ thiếu kích thước hoặc lẫn vật lân cận. |
| `s04f58` | Trên | Lan can có thể gây che khuất và lẫn điểm; idx 4 cao 1,192 m, gap 0,31 m; idx 7 xa 45,09 m, ngoài vùng BEV 35 m. |
| `s05f25` | Trên | Giao lộ, xe chạy ở nhiều vị trí; cần kiểm hướng theo đầu xe thực tế, không suy từ hướng chuyển động của ego. Không có cờ selfcheck. |
| `s05f46` | Trên | Vật bị cây, bia/cảnh quan che; cam05 có cuboid chiếu lên vùng cây, cần đối chiếu LiDAR và cam06 trước khi kết luận nhãn sai; idx 2 rộng 2,524 m, idx 3 cao 1,166 m. |

Không coi một hộp chiếu ra ngoài biên camera, xuất hiện trên phần bị che, hoặc số hộp khác nhau giữa các camera là lỗi mặc định: hình chiếu 3D phụ thuộc góc nhìn, che khuất và trường nhìn. Số hộp trên camera không được cộng để tính số vật duy nhất.

## 3. Ba cuboid có hướng dẫn (Bước 3)

| Vật | Frame, idx | Class | Hướng yaw | Đáy so với mặt đường | Kiểm Top/Side/Front + ảnh | Kích thước l × w × h (m) |
|---|---|---|---|---|---|---|
| (a) Xe con gần | s01f15, 1 | Car | 274,3°, phù hợp hướng dọc đường −y; kiểm lại mũi tên đầu xe | z đáy −1,516 m; gap cục bộ +0,26 m; trong ngưỡng 0,3 m | Preview camera + BEV đã xem; Top/Side/Front gốc chưa có | 4,604 × 1,979 × 1,233; w và h trong ngưỡng Car của selfcheck |
| (b) Xe buýt | s01f15, 5 | Bus | 280,3°, gần 270°, phù hợp xe phía trước | z đáy −2,092 m; thấp hơn mốc −1,7 m khoảng 0,392 m; gap cục bộ −0,16 m, cần kiểm nền thực | Camera trước có xe buýt; cần kiểm Side/Front và điểm che | 7,597 × 2,595 × 3,437; chưa có bảng 4.3 để kết luận kích thước Bus |
| (c) Xe hai bánh | s03f06, 10 | Cyclist | 273,5°, gần 270°; chưa xác nhận đầu xe bằng orientation gốc | z đáy −1,138 m; gap +0,58 m, có cờ lơ lửng | Camera 07/08 có xe hai bánh cạnh dải cây; cần kiểm mặt đứng | 1,553 × 1,000 × 1,241; chưa có bảng 4.3 cho Cyclist |

Ảnh `t2-a-car`, `t2-b-bus-truck`, `t2-c-ped-cyclist`: . Các preview tổng hợp có sẵn không thay thế ảnh kiểm ba mặt.

**Vòng hiệu chuẩn:** . Đề xuất nội dung đối chiếu: không ép đáy về cùng một cao độ cho xe trên đường và vật trên vỉa hè; kiểm đầu xe để tránh yaw lệch 180°; phân biệt điểm của vật với hàng rào hoặc vật cạnh bên.

**Vật có thể chưa đủ cơ sở:** s05f46 ở khu vực công trình cảnh quan/cây xanh (LOW_VISIBILITY); s01f38 các cụm cyclist xa bên phải (LOW_VISIBILITY/UNCERTAIN_CLASS nếu không đủ dấu hiệu phân loại); s03f41 các xe rất xa ở camera trước (LOW_VISIBILITY). Đây là các vị trí cần rà lại, không khẳng định học viên đã chủ động bỏ qua hay bỏ sót vật. Cần point cloud gốc và guideline phạm vi gán để lập danh sách vật thực sự bỏ qua.

## 4. Bốn hiện tượng chất lượng (Bước 4)

| Hiện tượng | Frame / tên ảnh / nguồn | Nguyên nhân (giả thuyết) | Dấu hiệu trên BEV / số điểm | Hệ quả khi gán và cách kiểm |
|---|---|---|---|---|
| 1. Bóng che | s02f18 – `D13-2A202603324-s02f18.jpg`, task cá nhân | Xe, dải phân cách/lan can có thể chặn tia LiDAR tới bề mặt vật phía sau | Camera thấy lan can che bánh và thân dưới; BEV cho thấy dải điểm dọc phân cách. Chưa có đủ 3D để xác nhận vùng bóng cụ thể | Không thu nhỏ cuboid chỉ theo mặt nhìn thấy; dựa vào phần nhìn được và quy tắc occlusion của bài. |
| 2. Thưa ở xa | s01f38 – `D13-2A202603324-s01f38.jpg`, task cá nhân | Độ phân giải góc làm mật độ điểm giảm theo khoảng cách | Cyclist idx 6: 438 điểm/9,96 m; idx 10: 21 điểm/33,00 m; idx 12: 17 điểm/40,03 m | Tăng bất định kích thước, yaw và class; áp dụng ngưỡng/quy tắc vật xa của guideline, không suy diễn vật không đủ cơ sở. |
| 3. Phản xạ thấp / ít điểm bất thường | s04f17 – `D13-2A202603324-s04f17.jpg`, task cá nhân | Có thể do vật liệu hấp thụ, góc tới, che khuất hoặc hộp thiếu kích thước | Car idx 10: 75 điểm/32,85 m; idx 9: 131 điểm/33,23 m. Hai vật ở khoảng cách gần nhau nhưng số điểm khác nhau. Chưa có intensity để phân biệt nguyên nhân | Kiểm nhiều góc camera và point cloud; không kết luận phản xạ thấp chỉ từ màu xe hoặc số điểm. |
| 4. Điểm lạ | s04f17 – `D13-2A202603324-s04f17.jpg`, task cá nhân | Có thể là điểm của vật sát bên, lan can hoặc điểm của chính xe bị nằm ngoài hộp; chưa xác nhận nhiễu cảm biến | Idx 12 có 587 điểm trong hộp, 657 điểm sát ngoài mép theo selfcheck; ảnh có nhiều phương tiện và vật thể sát nhau | Cô lập cụm điểm trước khi nới hộp; không kéo hộp theo điểm rời rạc hoặc vật khác. |

Không có file point cloud thô/intensity nên hiện tượng 3 và 4 là nghi vấn có cơ sở từ số liệu, chưa chứng minh được phản xạ thấp hay outlier cảm biến. Không sử dụng frame mượn.

## 5. Số từ cuboid của tôi (Bước 5)

### 5.1. Đáy, khoảng cách và hướng

Sử dụng z đáy = z − h/2; dist_m là khoảng cách ngang √(x²+y²), còn r = √(x²+y²+z²) là khoảng cách 3D. So sánh z đáy với mốc tham chiếu −1,7 m; nếu chênh quá 0,3 m thì cần kiểm tra. `ground_gap_m` là giá trị mặt nền do selfcheck sử dụng, không nhất thiết trùng với mốc cố định.

| Cuboid (frame, idx, class) | z (m) | h (m) | z đáy (m) | dist_m (m) | r (m) | yaw_deg | Nhận xét |
|---|---:|---:|---:|---:|---:|---:|---|
| s01f15, 1, Car | −0,899 | 1,233 | −1,516 | 3,46 | 3,578 | 274,3° | Gần mặt đường theo cả hai cách đo; gap +0,26 m. |
| s01f15, 5, Bus | −0,373 | 3,437 | −2,092 | 27,59 | 27,594 | 280,3° | Nghi chìm theo mốc cố định (−0,392 m), nhưng gap cục bộ −0,16 m; cần kiểm nền. |
| s03f06, 10, Cyclist | −0,517 | 1,241 | −1,138 | 9,21 | 9,219 | 273,5° | Nghi lơ lửng theo cả hai cách đo (+0,562 m và +0,58 m). |

**(a) Gần nhất và xa nhất:** gần nhất là `s03f06`, idx 2, Car: dist_m = 3,27 m, r = 3,397 m (2.213 điểm). Xa nhất là `s04f58`, idx 7, Car: dist_m = 45,09 m, r = 45,108 m (61 điểm). Vật xa nhất nằm ngoài phạm vi 35 m của ảnh BEV, vì vậy không thể chỉ dựa vào BEV hiện có để đánh giá.

**(b) Kích thước:** Car `s05f46`, idx 2 có l = 4,499 m, w = 2,524 m, h = 1,526 m; w vượt ngưỡng 2,3 m của selfcheck 0,224 m. Có thể do hộp chứa một phần cảnh quan/điểm cạnh xe hoặc do đặc tính phương tiện, cần đối chiếu Top/Front. Cyclist `s03f06`, idx 10 có 1,553 × 1,000 × 1,241 m. Chưa có bảng 4.3 nguyên bản cho Cyclist và chiều dài Car nên không xác nhận được toàn bộ kích thước theo bảng đó. Khoảng kiểm Car trích từ selfcheck: w 1,4–2,3 m, h 1,2–2,3 m.

**(c) Hướng:** Car `s03f06`, idx 5 ở phía trước (y = −9,686 m), yaw 275,1°, lệch 5,1° so với 270°. Car `s02f18`, idx 1 ở làn phía đối diện, yaw 91,2°, lệch 1,2° so với 90°. Hai hướng phù hợp quy ước của bài; cần xác nhận mũi tên chỉ đúng đầu xe, không chỉ trục dài của hộp.

### 5.2. Mật độ theo khoảng cách

Chọn cùng class Car để giảm khác biệt về loại vật.

| Cuboid (frame, idx, class) | dist_m (m) | points_in |
|---|---:|---:|
| s01f15, 1, Car | 3,46 | 3042 |
| s01f15, 2, Car | 11,90 | 728 |
| s01f15, 4, Car | 21,81 | 309 |
| s01f38, 14, Car | 39,94 | 54 |

Ở bốn mẫu này, khoảng cách tăng khoảng 11,54 lần từ 3,46 lên 39,94 m thì số điểm còn khoảng 1,78% (54/3042). Đây là xu hướng, không phải quy luật tuyệt đối cho mọi vật, do kích thước, góc quan sát, che khuất và chất lượng cuboid cũng ảnh hưởng.

Thống kê trung bình của toàn bộ 65 Car (chia lại khoảng 30–50 m của CSV để so sánh đúng với slide):

| Khoảng cách | Số Car | Trung bình points_in | Trung vị | Slide bài giảng |
|---|---:|---:|---:|---:|
| 0–10 m | 15 | 2104,2 | 2066 | 1968 |
| 10–20 m | 23 | 688,7 | 655 | 718 |
| 20–30 m | 13 | 252,0 | 250 | 214 |
| 30–40 m | 13 | 99,4 | 99 | 72 |
| 40–50 m | 1 | 61,0 | 61 | Không cung cấp |
| 60–80 m | 0 | — | — | 19 |

Kết quả có cùng xu hướng giảm mạnh với khoảng cách như slide; trung bình nhóm 30–40 m chỉ bằng khoảng 4,72% nhóm 0–10 m. Không có mẫu 60–80 m và chỉ một mẫu 40–50 m nên không thể đánh giá độ khớp ở khoảng cách rất xa.

### 5.3. Toàn bộ 11 cuboid có cờ selfcheck

| Frame | idx | Class | Vấn đề theo CSV | Đề xuất kiểm tra |
|---|---:|---|---|---|
| s01f15 | 3 | Car | 98 điểm sát ngoài mép; l = 3,033 m | Kiểm cụm điểm xe phía sau; không nới hộp nếu điểm thuộc vật khác. |
| s02f18 | 12 | Car | w = 1,304 m, 44 điểm | Kiểm Top/Front, vật xa và che khuất; tránh kéo theo lan can. |
| s03f06 | 6 | Car | h = 1,192 m | Kiểm mái và đáy trên Side/Front; chênh ngưỡng chỉ 8 mm. |
| s03f06 | 8 | Car | w = 1,372 m; 81 điểm ngoài mép | Kiểm độ rộng và tách cụm điểm của xe bên cạnh. |
| s03f06 | 10 | Cyclist | ground_gap = +0,58 m | Ưu tiên kiểm đáy, nền vỉa hè và chiều cao; không hạ hộp máy móc. |
| s03f41 | 4 | Car | h = 1,199 m (hiển thị 1,20 khi làm tròn) | Sai khác 1 mm so với ngưỡng; xác minh bằng số chưa làm tròn, không sửa chỉ để hết cờ. |
| s04f17 | 8 | Car | 58 điểm ngoài mép, 92 điểm trong | Kiểm hộp chật hay lẫn xe/lan can. |
| s04f17 | 12 | Car | 657 điểm ngoài mép, 587 điểm trong | Ưu tiên phân cụm, xem Top và Side; số điểm ngoài mép khoảng 112% số điểm trong. |
| s04f58 | 4 | Car | h = 1,192 m | Kiểm h và ground_gap +0,31 m, không chỉ chiều cao. |
| s05f46 | 2 | Car | w = 2,524 m | Kiểm bề rộng thực của xe, loại điểm cây/bia cảnh quan. |
| s05f46 | 3 | Car | h = 1,166 m | Kiểm phần mái bị che và đáy hộp. |

Có 7 cuboid bị cờ kích thước, 4 bị cờ điểm ngoài mép, 1 bị cờ đáy. Một cuboid (s03f06 idx 8) có hai loại cờ, nên tổng là 12 lượt cảnh báo trên 11 cuboid. Không có cờ yaw trong file, nhưng điều đó không chứng minh mọi hướng đều đúng.

### 5.4. Phát hiện bổ sung ngoài các cờ tự động

**Đáy theo mốc cố định:** 16/84 cuboid lệch quá 0,3 m so với −1,7 m (12 phía trên và 4 phía dưới). Trong đó 9 Cyclist của s01f38 đều cao hơn mốc 0,396–0,699 m; camera cho thấy chúng ở vùng bên phải/dải cây, có khả năng khác cao độ với đường chính. Không kết luận 9 vật này lơ lửng chỉ từ mốc cố định: 7 vật có ground_gap cục bộ 0,09–0,23 m, 2 vật thiếu ground_gap.

**Đáy theo ground_gap_m:** có 81 giá trị hữu hạn; 4 vượt +0,3 m và 3 thiếu giá trị. Cụ thể:

| Frame / idx | ground_gap_m | Cờ tương ứng |
|---|---:|---|
| s03f06 / 10 | +0,58 m | Cờ đáy |
| s02f18 / 8 | +0,36 m | Không cờ |
| s02f39 / 7 | +0,34 m | Không cờ |
| s04f58 / 4 | +0,31 m | Chỉ cờ kích thước |
| s01f38 / 11, 12; s04f58 / 7 | Không có | Không xác định được từ CSV |

Ngưỡng 0,3 m ở đây lấy từ mẫu bài tập để rà bổ sung; không có mã selfcheck nên chưa biết ngưỡng thực của chương trình. Các giá trị vượt ngưỡng cần kiểm lại, không mặc định selfcheck sai. Một số xe như s02f18 idx 10 có đáy −2,299 m nhưng ground_gap +0,15 m; có thể do mặt nền cục bộ khác cao độ hoặc cách ước lượng nền, cần xem mặt đứng.

**Che khuất và độ đầy đủ:** bảng A chỉ có 2 cuboid `occluded=1` (Bus s01f15 idx 5; Car s02f39 idx 8). Một số xe trong s02f18, s04f58, s05f46 có dấu hiệu bị che trên camera; cần đối chiếu định nghĩa occluded của guideline (theo LiDAR hay camera, mức che tối thiểu) trước khi thay đổi thuộc tính. Không thể tính recall hay số vật bị bỏ sót chỉ từ ảnh preview đã gán.

**Tự kiểm và chỉnh sửa:** chưa có phiên bản trước/sau để xác nhận hai cuboid thực sự đã sửa. Hai ứng viên đề xuất sửa sau xác minh là s03f06 idx 10 (đáy) và s04f17 idx 12 (điểm ngoài mép). Có thể giữ nguyên s03f41 idx 4 nếu hình học thực xác nhận chiều cao 1,199 m; và s01f15 idx 3 nếu 98 điểm ngoài mép thuộc vật khác. Đây là phương án, không phải lịch sử sửa hay quyết định đã thực hiện. 

**Đổi kiểm:** . Kiểm tra tự động thực hiện cho báo cáo: 84 khóa (frame, idx, label) khớp một-một giữa hai CSV; SHA-256 bảng A khớp với cột `bang_a_sha256` của selfcheck; dist_m chênh tối đa 0,05 m do bảng tự kiểm ghi một chữ số thập phân, z_bottom tính lại chênh tối đa 0,001 m. Hai kết quả này kiểm tra tính nhất quán dữ liệu, không thay thế đổi kiểm giữa học viên.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc

**Ý nghĩa đối với mô hình:** Nhãn 3D đo bằng mét giúp mô hình học vị trí, kích thước và hướng thật của vật trong hệ tọa độ LiDAR, thay vì học kích thước biểu kiến thay đổi theo khoảng cách/góc camera. Vật thưa điểm cần quy tắc riêng vì hộp và hướng trở nên khó xác định, dễ tạo nhãn nhiễu làm mô hình học sai hình học, phân loại và vị trí vật ở xa.

.

**Điều còn chưa chắc:** nguyên nhân thực của điểm ngoài mép; cách xác định nền cục bộ ở dải cây/vỉa hè; hướng đầu của vật bị che; phân loại và kích thước vật rất xa; liệu có vật chưa được gán theo phạm vi quy định hay không. Không có dữ liệu để khẳng định lỗi được phát hiện sau hạn nộp. Thiếu point cloud thô, ảnh Top/Side/Front riêng, bảng 4.3 đầy đủ và lịch sử chỉnh sửa nên chưa đánh giá được 3D IoU, precision/recall hay tỷ lệ nhãn đúng.

### Kết luận và kế hoạch cải thiện

Ưu tiên 1: rà lại Cyclist s03f06 idx 10 và Car s04f17 idx 12 vì hai trường hợp có dấu hiệu lệch hình học rõ từ selfcheck. Ưu tiên 2: kiểm Car s05f46 idx 2, Car s02f18 idx 12 và Car s03f06 idx 8 về kích thước; rà các vật có ground_gap vượt 0,3 m và các vật thiếu thông tin nền. Ưu tiên 3: kiểm hướng, class, occlusion và các hộp xa hoặc cắt biên; xác minh các vật nhìn thấy nhưng chưa gán theo guideline. Sau khi kiểm ba mặt và camera, chỉ sửa các hộp xác nhận có lỗi, xuất lại bảng A, chạy preview/selfcheck mới và đối chiếu hash để tránh dùng kết quả cũ. Ghi rõ thay đổi thực tế, trường hợp giữ nguyên, và lý do.

**Các mục học viên cần bổ sung trước khi nộp:** môi trường CVAT và MSSV bạn ngồi cạnh; ảnh t1/t2 theo yêu cầu; bảng 4.3 gốc nếu cần đối chiếu đầy đủ; kết quả hiệu chuẩn lớp, danh sách vật thực sự bỏ qua; hai chỉnh sửa thực tế, cảnh báo giữ nguyên và kết quả đổi kiểm. Không điền giả các thông tin này.
