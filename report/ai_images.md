# Ảnh sinh bằng AI

## Model và prompt

Mình dùng **Stable Diffusion v1.5**, model `stable-diffusion-v1-5/stable-diffusion-v1-5`, chạy bằng thư viện Diffusers trên Google Colab theo hướng dẫn của lab. Bộ này sinh tổng cộng **25 ảnh**, giữ lại **25 ảnh**, chưa loại ảnh nào. Mỗi nhóm có 5 ảnh, kích thước đều là **768×432 px**.

Mình dùng 5 prompt sau:

- **G1:** `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus`
- **G2:** `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections`
- **G3:** `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime`
- **G4:** `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside`
- **G5:** `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians`

Ảnh được đặt tên từ `g1_01.png` đến `g5_05.png` trong [ai_images/](../ai_images/). Các nhóm được chia theo prompt đã dùng; không phải ảnh nào cũng thể hiện đầy đủ tình huống yêu cầu.

## Nhận xét bộ ảnh

**G1 – Trẻ em xuất hiện từ sau xe buýt.** Ảnh có trẻ em và xe chở khách, nhưng phần hành động chưa đúng như mong muốn. Nhiều ảnh lại thành trẻ đi xe hai bánh giữa đường. [g1_02.png](../ai_images/g1_02.png) có trẻ đứng gần phía sau xe, sát với tình huống hơn các ảnh còn lại, nhưng từ một ảnh tĩnh vẫn chưa thể khẳng định trẻ đang bước ra. Xe xanh trong `g1_05.png` có phần nóc và thân xe bị chồng bất thường.

**G2 – Đêm mưa, người băng qua đường.** Ảnh tạo được ánh đèn ban đêm, đường ướt và vùng phản sáng. Tuy nhiên, camera thường quá thấp và ảnh bị nhòe nhiều; người băng qua chưa rõ ở phần lớn ảnh. [g2_04.png](../ai_images/g2_04.png) chủ yếu là vệt sáng, khó phân biệt thân xe hay người. Nhóm này thể hiện thời tiết và ánh sáng tốt hơn hành động chính của kịch bản.

**G3 – Ngõ hẹp ban ngày.** Nhóm này có nền nhà, dây điện, xe đỗ và người trong ngõ khá dễ nhận ra. [g3_02.png](../ai_images/g3_02.png) và `g3_04.png` có ô tô đỗ cùng người, phù hợp yêu cầu hơn. Một số ảnh khác chủ yếu có xe máy, còn người ở xa quá nhỏ hoặc bị lẫn vào đồ vật. Ở vài chỗ, tay chân người và chi tiết xe vẫn chưa tự nhiên.

**G4 – Sương mù.** Cả nhóm thể hiện được đường có sương, tầm nhìn xa giảm và xe phía trước. Xe ở gần như trong [g4_01.png](../ai_images/g4_01.png) vẫn đủ rõ để đặt box. Tuy vậy, cảnh khá vắng, chưa có đủ xe buýt và người bên đường như prompt. Ảnh `g4_04.png` có xe bị cắt ở mép phải, nên cần chú ý thuộc tính `truncated`.

**G5 – Giờ tan tầm đông đúc.** Ảnh có mật độ giao thông cao, nhưng nhiều góc chụp nhìn từ trên xuống, chưa giống camera gắn trên xe. Khi phóng to, có xe bị kéo dài, hai xe dính vào nhau hoặc hình người lẫn với mui, yên và ghi đông xe máy. [g5_05.png](../ai_images/g5_05.png) có một số người ở gần dễ phân biệt hơn, còn phần đám đông phía xa vẫn khó gán chính xác.

Lỗi lặp lại nhiều nhất là người và xe bị biến dạng, vật thể bị dính, chữ trên biển hiệu sai, góc camera lệch yêu cầu và prompt có nhắc hành động nhưng ảnh không thể hiện rõ hành động đó. Mình giữ bộ 25 ảnh này để làm bài, đồng thời ghi lại các hạn chế trên. Nếu sinh tiếp, mình sẽ ưu tiên làm lại G1, G2 và G5: giảm số vật trong cảnh, đặt người chính ở khoảng cách vừa và yêu cầu góc nhìn ngang tầm camera trên xe rõ hơn.

## Gán nhãn

Mình kiểm tra lại bộ box nháp, sửa nhãn và xuất bản cuối ở [ai_images/boxes.xml](../ai_images/boxes.xml). XML có đủ **25 ảnh và 168 box**, gồm **44 person, 119 car, 5 bus**.

| Nhóm | Số ảnh giữ | person | car | bus | Tổng box |
|---|---:|---:|---:|---:|---:|
| G1 | 5 | 8 | 10 | 4 | 22 |
| G2 | 5 | 1 | 6 | 1 | 8 |
| G3 | 5 | 15 | 8 | 0 | 23 |
| G4 | 5 | 0 | 5 | 0 | 5 |
| G5 | 5 | 20 | 90 | 0 | 110 |
| **Tổng** | **25** | **44** | **119** | **5** | **168** |

Người đi bộ và người lái xe hai bánh thuộc `person`; ô tô, xe tải, xe van thuộc `car`; xe buýt, xe khách thuộc `bus`. Không đặt nhãn riêng cho xe máy và xe đạp. Box bám phần nhìn thấy; `occluded` dùng khi bị vật khác che, còn `truncated` dùng khi đối tượng bị cắt ở mép ảnh. Ảnh tối hoặc có sương không tự động được tính là bị che.

Khi rà cảnh đông, mình bỏ các box nhận nhầm bộ phận xe thành người, xe máy hoặc xe ba bánh thành ô tô, cùng những hình bị méo đến mức không xác định được lớp hay ranh giới. Hai ảnh `g2_04.png` và `g3_05.png` được giữ trong XML nhưng không có box sau khi kiểm tra. Với những hình quá nhỏ hoặc không rõ, mình không đoán thêm đối tượng hay phần bị che.

File XML đã được kiểm tra bằng bộ đọc của lab: tên task, tên ảnh, kích thước, lớp và tọa độ đều hợp lệ. Kiểm tra này xác nhận cấu trúc file; chất lượng hình và các vùng khó phân biệt vẫn là hạn chế của bộ dữ liệu.

## So với ảnh CARLA

Ảnh AI tạo được nhiều kiểu nền gần với đường phố Việt Nam hơn, như ngõ hẹp, nhà mặt phố, dây điện và cảnh nhiều xe hai bánh. Chỉ cần đổi prompt là có thể thử thêm sương mù, đường đêm hoặc giờ tan tầm. Điều này giúp bổ sung bối cảnh mà lô CARLA hiện tại còn ít.

Điểm yếu là khó giữ đúng góc camera, số người, vị trí xe và hành động cụ thể. Một ảnh nhìn tổng thể khá ổn nhưng khi gán nhãn mới thấy xe bị dính hoặc người không có hình thể rõ. Nhãn cũng phải rà bằng mắt, nhất là ở G2 và G5.

Với CARLA, vị trí camera và thông số kịch bản có thể kiểm soát, đồng thời đã có box, mask và visibility để đối chiếu. Lô CARLA vẫn có chỗ đặt xe chưa tự nhiên, nền và nhân vật còn lặp, nhưng việc xác định từng đối tượng và phần bị che rõ ràng hơn. Mình thấy ảnh AI phù hợp để thử ý tưởng và tăng độ đa dạng bối cảnh; trước khi dùng làm dữ liệu huấn luyện, cần lọc kỹ hơn và sinh lại những ảnh sai góc nhìn hoặc biến dạng nặng.
