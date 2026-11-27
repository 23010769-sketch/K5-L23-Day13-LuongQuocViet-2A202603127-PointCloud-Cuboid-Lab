# Báo cáo Day 13 — Lương Quốc Việt, 2A202603127

## 1. Kết luận trước

- MSSV: 2A202603127. Windows, Google Chrome; CVAT server 2.83.1, tài khoản admin. Phiên bản UI chưa được ghi riêng từ About.
- Task cá nhân: D13-2A202603127, task/job #12. Task hiệu chuẩn: D13-HC485087, task/job #13.
- Người kiểm chéo: MSSV **2A202603157**.
- Nguồn: submission/D13-2A202603127-bangA.csv và submission/D13-2A202603127-tukiem.csv, xuất bằng sync; ảnh chỉ nằm trong ZIP nộp LMS.

Bảng A có **64 cuboid trên 10 frame**: 54 Car, 3 Bus, 3 Truck, 4 Cyclist. Có 54 hộp trong 30 m, toàn bộ trong 50 m và 19 hộp bật occluded. Frame ít hộp nhất là s05f37 với 5 hộp; số đã gán không chứng minh cảnh chỉ có 5 vật. Riêng s01f16 có 7 hộp, thiếu 1 so với yêu cầu thực hành 8 hộp ở frame đầu.

Phiếu tự kiểm cảnh báo **3/64 cuboid**. Ba mẫu ở mục 3 có đáy sát mặt đường cục bộ; class/kích thước của hai Bus nhỏ và chiều rộng một Car còn cần kiểm lại. Chưa có nhãn chuẩn để kết luận recall, IoU hoặc điểm đạt.

Thao tác: kéo chuột trái để xoay, chuột phải để dời, con lăn để thu phóng. Dùng **Shape**, nháy đúp đặt hộp; chỉnh tâm/kích thước/yaw ở Top, chỉnh đáy/chiều cao ở Side và Front. Bật **Appearance → Cuboid orientation**, căn vạch +X của hộp về đầu vật; dùng preview đối chiếu hộp trên 7 camera.

## 2. Đọc frame

Hệ VF: gốc ở LiDAR; +x trái, +y sau, +z lên; phía trước là −y. Hai frame đọc kỹ: s01f16 (CVAT 0) và s01f42 (CVAT 1).

| Frame | Hướng trong ảnh top đã chụp | Mặt đường và tầm quan sát | Vật và vùng chưa chắc |
|---|---|---|---|
| s01f16 | Phía trước −y về dưới; +y về trên, +x về phải theo góc xoay hiện tại | Tương đối phẳng cục bộ, mốc khoảng −1,7 m; vật đã gán xa nhất 47,10 m, không coi đây là giới hạn cảm biến | Xe con và xe buýt phía trước; xe con phía sau/sau-trái thấy qua cam05/cam09. Cụm thưa cuối tầm nhìn sát dải cây chưa đủ cơ sở phân loại |
| s01f42 | Phía trước −y về dưới-trái; +y về trên-phải, +x về dưới-phải | Tương đối phẳng cục bộ, cao độ thay đổi theo vị trí; vật đã gán xa nhất 40,90 m | Xe con phía trước/trái và phía sau; camera bên phải có người/xe hai bánh ngoài phần đã gán. Cụm ven đường xen cây và xe khó tách chỉ bằng LiDAR |

Ảnh: t1-s01f16-3d.png, t1-s01f16-top.png, t1-s01f42-3d.png, t1-s01f42-top.png. Hai ảnh top hiện chưa có mũi tên/chữ chú thích riêng; mô tả hướng trong bảng không thay thế yêu cầu đánh dấu trực tiếp trên ảnh.

Camera cho biết màu xe, chi tiết hình dáng để phân loại, và vạch sơn/biển báo. LiDAR cho biết tọa độ 3D theo mét, khoảng cách và kích thước/độ cao; không đọc trực tiếp các số đo này từ pixel của một ảnh chưa hiệu chuẩn. Cam01/cam03 nhìn trước, cam06 trước-trái, cam07 trước-phải, cam05 sau-trái, cam08 sau-phải, cam09 nhìn sau. LiDAR phủ 360°; camera có góc mù nên không thấy vật không đồng nghĩa vùng trống.

Tám frame còn lại được đối chiếu bằng preview cục bộ. Trong **BEV của preview**, phía trước −y hướng lên, +x sang trái, +y xuống; góc này khác góc xoay trong CVAT.

| Frame | Phía trước trong BEV preview | Quan sát chính |
|---|---|---|
| s02f36 | Trên (−y) | Xe hai chiều, dải phân cách và Cyclist trước-phải; camera bên cạnh giúp nhận người cùng xe |
| s02f54 | Trên (−y) | Xe cùng chiều phía trước và xe ngược chiều qua dải phân cách; lan can che một phần |
| s03f14 | Trên (−y) | Xe chở khách nhỏ, xe tải gần nhau; tường bao hạn chế quan sát; nhãn Bus nhỏ cần xem lại |
| s03f49 | Trên (−y) | Xe phía trước, người đi xe đạp bên phải; cần xem cả camera bên hông |
| s04f24 | Trên (−y) | Giao lộ có xe bên hông và phía sau; cam05/cam09 bổ sung vật ngoài hướng trước |
| s04f48 | Trên (−y) | Xe và Cyclist gần trước-phải, dải phân cách trái; vật sát nhau cần kiểm riêng từng hộp |
| s05f06 | Trên (−y) | Xe chở người rất gần bên phải, xe tải phía sau; Car gần có cảnh báo chiều rộng |
| s05f37 | Trên (−y) | Vật xa thưa điểm, xe tải bên trái bị cây che một phần; frame có ít hộp nhất |

## 3. Ba cuboid mẫu

idx dưới đây là chỉ số trong Bảng A, **không phải ID trên thẻ đối tượng CVAT**.

| Vật / ảnh | Frame, idx, class | Dài × rộng × cao (m) | Hướng, đáy và đối chiếu |
|---|---|---|---|
| Xe con gần; t2-a-car.png | s01f16, 2, Car | 4,90 × 2,02 × 1,56 | yaw 269,4°; đáy −1,792 m; ground_gap −0,03 m. Ảnh có Top/Side/Front và orientation; rộng vượt khoảng sedan, cần kiểm thân/gương |
| Xe buýt; t2-b-bus-truck.png | s01f16, 5, Bus | 12,40 × 2,65 × 3,35 | yaw 269,4°; đáy −1,991 m; ground_gap −0,03 m; occluded=1. Camera nhận ra xe buýt; dài/cao trong bảng, rộng hơn mốc 2,60 m khoảng 0,05 m |
| Xe hai bánh có người; t2-c-ped-cyclist.png | s02f36, 7, Cyclist | 2,00 × 0,90 × 1,63 | yaw 270,0°; đáy −1,768 m; ground_gap +0,01 m. Kích thước trong khoảng xe máy có người; có các view kiểm hộp và camera |

Mẫu Cyclist thực tế ở CVAT frame 2, khác ưu tiên lấy trong hai frame đầu. Các yaw gần 270° phù hợp hướng −y; chưa coi đây là kiểm hướng với nhãn chuẩn.

Hiệu chuẩn: đã có task chung và dùng cho ảnh hiện tượng; chưa có nhật ký so sánh ba cuboid hoặc kết luận coach để xác nhận đã hoàn thành vòng hiệu chuẩn. Hộp task chung không tính trong 64 hộp cá nhân.

Các cụm thưa cuối tầm nhìn/ven dải cây được ghi nhận LOW_VISIBILITY hoặc UNCERTAIN_CLASS; chưa có danh sách định vị từng vật bị bỏ qua. Không khẳng định đã gán hết vật trong 30 m.

## 4. Bốn hiện tượng chất lượng

Cả bốn ảnh dưới đây từ **task chung D13-HC485087**. Frame đọc từ thanh frame trong ảnh; nguyên nhân đều chỉ là giả thuyết.

| Hiện tượng / ảnh | Frame, quan sát | Giả thuyết | Hệ quả theo guideline và giới hạn |
|---|---|---|---|
| Bóng che; t4-1-bong-che.png | s03f00; vùng ngoài bề mặt tường bao và sau vật chắn ít điểm | Tường/vật gần ngăn tia LiDAR | Không coi vùng ít điểm là đường trống; nếu suy luận đủ vật bị che thì bao cả vật và bật occluded |
| Thưa ở xa; t4-2-thua-o-xa.png | s03f00; hộp Truck phóng lớn có rất ít điểm | Xa làm giảm số tia trúng vật; che khuất cũng có thể góp phần | Cần thấy khoảng 15–20% thể tích hoặc đủ cơ sở suy luận; nếu không thì LOW_VISIBILITY. Chưa có dist_m của vật task chung để tách chắc nguyên nhân do xa |
| Phản xạ thấp/ít điểm bất thường; t4-3-phan-xa-thap.png | s01f19; một số hộp xe chỉ có ít đường quét | Kính/vật liệu, góc tới hoặc che khuất làm giảm điểm phản hồi | Chưa có phép so intensity cùng khoảng cách; không kết luận chắc do vật liệu, không nới hộp theo vùng trống |
| Điểm lạ; t4-4-diem-la.png | s04f02; cụm sáng có cấu trúc bề mặt ở trái khung 3D | Có thể là phản xạ mạnh từ bề mặt thật, chưa đủ căn cứ gọi là nhiễu | Không gán riêng thành vật giao thông chỉ vì cụm sáng. Ảnh chưa chứng minh điểm ngoại lai/dưới đất; ví dụ cần đối chiếu thêm theo đề là s02f35 |

## 5. Số từ cuboid của tôi

### Đáy, khoảng cách và hướng

Công thức: z đáy = z − h/2; dist_m = √(x²+y²); r = √(x²+y²+z²). Khoảng cách đo tới tâm hộp; r tính từ tọa độ đã làm tròn trong Bảng A.

| Cuboid | z (m) | h (m) | z đáy (m) | ground_gap (m) | Nhận xét |
|---|---:|---:|---:|---:|---|
| s01f16, 2, Car | −1,012 | 1,560 | −1,792 | −0,03 | Gần chạm đường cục bộ; thấp hơn ước tính đường 0,03 m |
| s01f16, 5, Bus | −0,316 | 3,350 | −1,991 | −0,03 | Thấp hơn mốc −1,7 m khoảng 0,291 m nhưng sát đường cục bộ; không kết luận chìm chỉ từ mốc chung |
| s02f36, 7, Cyclist | −0,953 | 1,630 | −1,768 | +0,01 | Đáy cao hơn đường cục bộ khoảng 0,01 m, phù hợp chạm đường |

- **Gần nhất:** s03f14, idx 4, Car; (x,y,z)=(3,018; 2,306; −0,969) m; dist_m=3,80 m, r≈3,920 m.
- **Xa nhất:** s05f37, idx 3, Car; (x,y,z)=(−4,389; 48,201; −0,923) m; dist_m=48,40 m, r≈48,409 m, vẫn trong 50 m theo phương ngang.
- **Kích thước:** s01f42, idx 1, Car có 4,80 × 1,90 × 1,52 m, trong khoảng sedan/hatchback của bảng 4.3. s02f36, idx 7, Cyclist có 2,00 × 0,90 × 1,63 m, trong khoảng xe máy có người. Mẫu Car mục 3 rộng 2,02 m, cần kiểm mép thân/gương hoặc loại xe, không sửa số chỉ để khớp bảng.
- **Yaw:** cùng chiều s01f42, idx 1 là 270,0°, phù hợp −y; ngược chiều s02f36, idx 4 là 89,4°, gần 90,0°, đối chiếu dòng xe phía đối diện dải phân cách.

### Mật độ theo khoảng cách

Số điểm lấy từ points_in, không ước lượng theo độ sáng ảnh.

| Cuboid (đều Car) | dist_m (m) | points_in (điểm) |
|---|---:|---:|
| s01f16, 2 | 5,78 | 2477 |
| s01f16, 3 | 18,05 | 539 |
| s01f16, 4 | 20,00 | 373 |
| s01f16, 6 | 33,22 | 48 |

Trong bốn mẫu, xa hơn khoảng 5,75 lần (5,78 → 33,22 m) thì số điểm còn khoảng 1/51,6 (2477 → 48). Xu hướng giảm phù hợp số tham khảo của slide: 1968, 718, 214, 72 điểm ở các khoảng 0–10, 10–20, 20–30, 30–40 m. Không coi là công thức cố định: s01f16, idx 7 ở 47,10 m vẫn có 66 điểm, nhiều hơn mẫu ở 33,22 m; hình dạng, phần nhìn thấy và che khuất cũng ảnh hưởng.

### Tự kiểm và kiểm chéo

| Cuboid còn cờ | Cảnh báo thực tế | Hướng kiểm tra tiếp |
|---|---|---|
| s01f42, 6, Bus | Dài 5,90 m dưới ngưỡng 6,00 m của công cụ | Kiểm minibus/van và phần thân bị che; không tự đổi thành Car chỉ từ kích thước |
| s03f14, 1, Bus | 5,10 × 1,90 × 2,05 m đều dưới khoảng Bus của công cụ | Kiểm class/phạm vi hộp; không kéo thành xe buýt lớn để tắt cờ |
| s05f06, 1, Car | Rộng 2,42 m vượt ngưỡng 2,30 m của công cụ | Kiểm gương và cạnh hộp ở Top/Front; phân biệt phần chìa ra với hộp bao dư |

Các cờ được giữ trong dữ liệu hiện tại vì chưa có bản sửa xuất lại từ CVAT, chưa khẳng định đã sửa đúng hoặc xác nhận giữ nguyên sau kiểm tra thực địa. Chưa có nhật ký trước/sau để xác nhận yêu cầu **đã sửa ít nhất hai cuboid**. Hai đối tượng ưu tiên xem lại là s03f14, idx 1 và s05f06, idx 1; sửa thực tế cần Save rồi sync.

**Kiểm chéo:** người kiểm chéo có MSSV **2A202603157**, theo thông tin học viên cung cấp. Hai con số được đối chiếu và kết quả khớp/lệch chưa được ghi lại nên chưa xác nhận nội dung kiểm chéo. Việc tính lại số bằng công cụ không thay thế bước đổi kiểm trên màn hình.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc

Model phát hiện 3D cần tọa độ/kích thước theo **mét** để dự đoán vị trí, khoảng cách và không gian vật chiếm, nhất quán khi đổi độ phân giải hoặc khoảng cách camera; pixel đơn thuần không biểu diễn được các đại lượng đó. Quy tắc riêng cho vật thưa điểm hạn chế hộp đoán sai đi vào dữ liệu huấn luyện, gây nhiễu cho model về vị trí, kích thước và class.

Cách dùng AI:

- Công cụ: Codex.
- Câu hỏi chính: kiểm tra yêu cầu, tiến độ và hoàn thiện bộ bài nộp từ các file hiện có.
- Cách sử dụng: hỗ trợ sync, kiểm/đóng gói ảnh, đối chiếu CSV và soạn báo cáo từ số liệu cùng bằng chứng ảnh; ghi rõ phần chưa có bằng chứng. Phạm vi hỗ trợ bao gồm số liệu và bản nháp nhận xét, không dùng nó để xác nhận học viên đã tự thực hiện đủ bước thực hành theo RULES.md.

Điều còn chưa chắc: class/kích thước ba hộp còn cờ; độ khớp/độ phủ với nhãn chuẩn; cụm thưa bị che; nguyên nhân phản xạ thấp; bằng chứng điểm lạ. Chưa xác nhận kết quả hiệu chuẩn, chi tiết hai số kiểm chéo, hai lần sửa hộp, bổ sung hộp thứ tám ở frame đầu và đánh dấu trục trên ảnh top. Hai CSV giữ nguyên bản xuất, không sửa tay và không dùng số nhãn chuẩn.
