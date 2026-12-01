# Report review lô ảnh CARLA

Mình review 30 ảnh theo [kịch bản S-01](../SCENARIO.md), xem ảnh gốc cùng ảnh vẽ nhãn trong [labels_carla/](../labels_carla/README.md). Box, mask và số liệu được đối chiếu với `objects.json`. Các chỗ đề nghị lọc chỉ ghi trong báo cáo, nhãn gốc vẫn được giữ nguyên. Visibility cho biết phần vật nhìn thấy; số trên overlay có thể được làm tròn.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Xe buýt trắng xanh chắn gần ngang đường, người đứng phía trước và nhìn thấy cả người. Trời tối, đường có phản sáng nhưng khó thấy vệt mưa. Bố cục khá đúng với S-01, chỉ còn thiếu lúc người chưa ra hẳn khỏi phía sau xe.
- Nhận xét nhãn: Nhãn bus #1 và person #3 đúng lớp. Box ôm khá sát, mask người tách khỏi thân xe phía sau. Visibility của xe là 0,986, của người là 1,000; nên giữ cả hai. Chưa thấy vật nào rõ ràng bị thiếu nhãn.
- Cần cải thiện kịch bản: Thêm ảnh lúc người mới ló đầu hoặc nửa người ra sau xe buýt. Với cảnh ngoài trời, có thể thử tăng mưa từ 42 lên 60–70 rồi xem vệt mưa đã rõ hơn chưa.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Xe buýt chắn ngang chỗ có dải phân cách và cây bên trái, bên phải là tường đá. Cây che một phần xe, còn người gần đầu xe vẫn nhìn thấy toàn thân. Đường phản chiếu ánh đèn khá rõ, nhưng mưa còn mờ.
- Nhận xét nhãn: Bus #1 có visibility 0,938; mask đã chừa phần cây và người đứng phía trước. Person #3 có box 48×145 px, visibility 1,000. Hai nhãn này nên giữ. Box xe có chứa vùng cây là bình thường, miễn mask không tô lên cây.
- Cần cải thiện kịch bản: Nên dịch xe buýt ra khỏi gốc cây và xem lại bánh xe ở dải phân cách. Giữ một vài ảnh cây che xe, đồng thời thêm ảnh người đi từ sau xe ra để có đúng tình huống cần làm.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Xe buýt nằm ngang ở giao lộ có nhiều cột đèn. Người ở gần giữa ảnh, phía trước phần sau của xe. Mặt đường khá sáng dù trời tối, chưa thấy mưa rõ và cũng chưa thấy xe con nào rõ trong ảnh.
- Nhận xét nhãn: Box và mask của bus #1, person #3 nhìn chung sát vật. Box người 40×120 px, visibility 0,999, gần như 1,000 nên giữ. Người gần như không bị che trong ảnh này.
- Cần cải thiện kịch bản: Cho người đi qua nhiều chỗ quanh đầu và đuôi xe, lấy cả lúc còn khuất. Thêm xe con vào vị trí camera nhìn được, vì tăng số xe trên bản đồ chưa chắc làm ảnh đông xe hơn.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Xe buýt nằm ngang qua chỗ có dải phân cách và cây. Người ở bên trái, gần bánh sau và sát mép phần đường nâng cao. Có thêm xe con đỏ bên phải giao lộ. Ảnh tối nên người hơi lẫn với thân xe; mưa chỉ thấy mờ.
- Nhận xét nhãn: Bus #1, person #3 và car #16 đều đúng lớp, nên giữ. Xe đỏ có box 129×39 px và visibility 1,000, vẫn thấy đủ hình dạng. Visibility của bus là 0,926, của person là 1,000. Mask xe đã chừa cây và người.
- Cần cải thiện kịch bản: Xem lại chỗ đặt xe buýt cạnh cây và dải phân cách. Nên cho người đi rõ trong phần đường xe chạy, lấy thêm lúc bị đầu xe che một phần. Giữ xe đỏ để cảnh có thêm xe khác.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt khá lớn, gần sát mép trái ảnh. Người ở giữa đường, phía trước xe; bên phải có vỉa hè và nhiều chậu hoa. Đầu xe nằm rất gần vỉa hè. Đường có phản sáng nhưng mưa chưa rõ.
- Nhận xét nhãn: Nên giữ bus #1 và person #3 vì cả hai đều nhìn thấy gần như trọn vẹn. Car #4 dưới gầm chỉ còn box 77×5 px, 55 pixel mask, visibility 0,012. Nhìn ảnh gốc rất khó nhận ra đó là ô tô, nên lọc nhãn này nếu dùng để huấn luyện.
- Cần cải thiện kịch bản: Thử đặt bus xa hơn trong khoảng 10–12 m và chừa khoảng cách với vỉa hè. Xe con phía sau cần lộ thêm thân, thay vì chỉ còn một dải cao 5 px dưới gầm.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Xe buýt chắn ngang đoạn đường cong, phía phải có nhà trắng và hàng rào thấp. Người trước nửa phải xe, nhìn rõ đầu, tay và chân. Cảnh có người trước bus như yêu cầu, nhưng chưa có lúc người mới ló ra hay xe con rõ ràng.
- Nhận xét nhãn: Bus #1 có visibility 0,985, person #3 là 1,000; nên giữ cả hai. Box người 44×138 px ôm phần nhìn thấy, mask tách tay và thân người khỏi xe. Box bus có chứa nền ở các góc nhưng vẫn bao đủ xe.
- Cần cải thiện kịch bản: Lấy ảnh ở ba lúc: người còn khuất, vừa ló ra và đã ra hẳn. Chỉnh hướng bus cho hợp với đường cong, xem lại đầu xe gần vỉa hè và thêm xe con ở làn bên cạnh.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Xe buýt chắn ngang cạnh dải phân cách, người ở trước phần giữa xe. Xe xanh đậm bên trái bị cắt ở mép ảnh; dưới gầm bus còn lộ một phần xe khác. Mặt đường có phản sáng và ánh đỏ từ đèn.
- Nhận xét nhãn: Nên giữ bus, person và car #12. Xe bên trái có box 207×71 px, visibility 0,935, dù bị cắt biên vẫn nhận ra rõ. Car #7 dưới gầm chỉ còn 82×18 px, visibility 0,183; nên kiểm tra riêng hoặc lọc. Box mỏng này đang ôm đúng phần xe lộ ra.
- Cần cải thiện kịch bản: Thêm một ảnh xe trái nằm trọn trong khung, giữ ảnh hiện tại để có trường hợp cắt biên. Dời xe dưới gầm hoặc đổi lúc chụp để thấy thêm thân xe. Cũng cần thêm lúc người bị bus che một phần.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Ảnh chụp trong hầm, có cột lớn bên trái và tường gạch sáng bên phải. Người trước phía trái xe buýt, vẫn nhìn thấy toàn thân. Đèn phản chiếu rõ trên đường, còn mưa bên ngoài thì khó đánh giá từ cảnh này.
- Nhận xét nhãn: Bus #1 và person #3 có box, mask khá sát nên giữ. Car #2 dưới phía trái xe chỉ còn 38×9 px, 185 pixel mask, visibility 0,031; nên lọc vì quá ít chi tiết. Người đứng gần cột nhưng chưa bị cột che.
- Cần cải thiện kịch bản: Giữ ảnh hầm để có thêm cảnh sáng đèn, bổ sung ảnh ở cửa hầm hoặc ngoài trời để thấy mưa. Dời xe con để lộ thêm thân và lấy thêm lúc người bị mép xe hay cột che một phần.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Xe buýt nằm ngang trước dãy nhà trắng có nhiều máy điều hòa. Người ở trước đầu xe, gần vạch làn bên phải. Cả người và xe đều khá rõ, nhưng mưa còn khó thấy và người gần như không bị che.
- Nhận xét nhãn: Bus #1 có visibility 0,988, person #3 là 1,000; nên giữ. Box người 43×133 px có đủ đầu và chân, mask nhìn chung sát vật. Box bus cũng bao được phần gương nhô ra bên phải.
- Cần cải thiện kịch bản: Chừa thêm khoảng cách giữa đầu bus và vỉa hè, xem lại chỗ bánh xe chạm đường. Thêm ảnh người vừa bước ra từ sau đầu xe và thử làm mưa rõ hơn.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đây là đoạn đường cong, xung quanh có nhà thấp, cây và hàng rào. Người ở trước bánh sau phía trái, nhìn thấy toàn thân. Đầu bus gần dải cỏ và vỉa hè phải; chỗ bánh xe cùng bóng đổ nhìn hơi thiếu tự nhiên, cần xem lại.
- Nhận xét nhãn: Nên giữ bus #1 có visibility 0,980 và person #3 có visibility 1,000. Box người 45×129 px sát phần nhìn thấy, mask không dính vào bánh xe. Trong ảnh chưa thấy xe con rõ để nhận xét là thiếu nhãn.
- Cần cải thiện kịch bản: Chỉnh lại chỗ đặt bus trên đường cong, nhất là bánh trước cạnh vỉa hè. Cho người đi từ phía sau xe ra và thêm một xe con ở đoạn đường cong để cảnh bớt trống.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Xe buýt nằm phía trước, người ở gần giữa làn bên phải. Nền có tường gạch, đèn và cây cao. Hai vật chính nhỏ hơn ở các ảnh chụp gần nhưng vẫn thấy rõ. Đường phản sáng loang, mưa chưa rõ và người không bị che.
- Nhận xét nhãn: Bus #1 có visibility 0,989, person #3 là 1,000. Box người 38×115 px vẫn đủ rõ, nên giữ. Box bus bao cả gương, mask chừa người và nền. Không thấy phần xe con nào có nhãn trong ảnh này.
- Cần cải thiện kịch bản: Giữ khoảng cách này để có thêm kích thước người và xe khác nhau. Chụp thêm lúc người vừa ló ra sau bus, đổi ngoại hình người và xem lại bánh trước gần vỉa hè.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt lớn, nằm gần phía trái ảnh; bên phải là dãy nhà nhiều tầng có cửa cuốn. Người ở trước bánh sau, gần vạch vàng và lộ toàn thân. Đường khá trống, hai vật chính sáng rõ nhưng mưa chưa nổi bật.
- Nhận xét nhãn: Nên giữ bus #1 và person #3, có visibility lần lượt 0,978 và 1,000. Box người 52×146 px không cắt mất đầu, chân. Mask người tách đúng khỏi thân và bánh xe phía sau, chưa thấy sai lớp rõ ràng.
- Cần cải thiện kịch bản: Trong khoảng cách 10–12 m, thay vị trí người để có cả lúc khuất và lúc đã ra hẳn. Thêm xe con vào làn nhìn thấy được, thử vài mức ánh sáng để có cả ảnh dễ nhìn và ảnh tối hơn.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Xe buýt nằm ngang giữa dải phân cách trái và tường cao bên phải. Đầu xe gần tường, chỗ tường có đèn chiếu khá gắt. Người trước nửa phải xe nhìn thấy toàn thân. Có một phần xe con bên trái bus và một dải xe dưới gầm.
- Nhận xét nhãn: Nên giữ bus, person và car #17. Xe ló bên trái có box 23×29 px, visibility 0,265; còn nhỏ nên cần xem kỹ khi giữ. Car #2 dưới gầm chỉ còn 80×6 px, 144 pixel mask, visibility 0,028, nên lọc. Hai phần này thuộc hai xe khác nhau.
- Cần cải thiện kịch bản: Đổi vị trí hoặc lúc chụp để car #17 lộ thêm thân. Dịch bus ra xa tường một chút, giảm chói ở vùng đèn và thêm lúc người còn bị xe che.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Xe buýt và người ở đoạn đường cạnh tường đá. Người gần nửa trái xe và lộ toàn thân. Có xe đỏ bên phải, bị cắt ở mép ảnh. Nhờ xe đỏ và ánh đèn, cảnh có thêm chi tiết giao thông, nhưng vẫn thiếu lúc người khuất sau bus.
- Nhận xét nhãn: Giữ bus #1, person #3 và car #14. Xe đỏ có box 181×59 px, visibility 0,968, cạnh phải kết thúc ở mép ảnh 960 px. Box đang đúng với phần xe nhìn thấy; đây là xe bị cắt ở mép ảnh.
- Cần cải thiện kịch bản: Thêm một ảnh xe đỏ nằm trọn trong khung, giữ ảnh này để có trường hợp cắt biên. Xem lại bus gần dải phân cách và chụp thêm lúc người còn ở sau đầu hoặc đuôi xe.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Xe buýt chắn ngang dải phân cách bên trái, đầu xe gần tường phải. Người đứng trước bánh trước, gần bên phải ảnh và đã lộ gần như toàn thân. Đường phản sáng dưới đèn, chưa thấy xe con rõ.
- Nhận xét nhãn: Nên giữ bus #1 và person #3, có visibility 0,981 và 0,999. Box người 38×122 px, mask tách được người khỏi bánh trước. Hai box chồng nhau vì người ở trước xe, còn người thực tế gần như không bị che.
- Cần cải thiện kịch bản: Xem lại bánh sau trên dải phân cách và khoảng cách từ đầu xe tới tường. Giữ bus ở một chỗ rồi chụp người từ lúc còn khuất, ló ra một phần đến khi ra hẳn.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Ảnh có hai người: một người trước đầu bus gần mép đường, một người áo xanh trên vỉa hè phải cạnh ghế và thùng rác. Cảnh có thêm người bên đường nên đỡ đơn điệu. Cả hai vẫn nhìn thấy rõ, chưa có người bị xe che đáng kể.
- Nhận xét nhãn: Nên giữ bus #1, person #3 và person #7. Hai người có box riêng 48×145 px và 53×187 px, visibility 0,999 và 1,000. Mask tách đúng hai người. Ghế và thùng rác không thuộc các lớp cần gán của bài.
- Cần cải thiện kịch bản: Giữ người trên vỉa hè, thêm một người đi từ sau bus ra đường. Đổi ngoại hình, hướng đi và khoảng cách của người chính; xem lại đầu xe buýt gần vỉa hè.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Xe buýt lớn nằm ngang trước tường gạch và cây. Người ở trước bánh sau phía trái, nhìn thấy toàn thân. Thân xe hơi nghiêng so với một số ảnh khác. Đường khá vắng, có phản sáng nhưng mưa còn mờ.
- Nhận xét nhãn: Nên giữ bus #1 có visibility 0,984 và person #3 có visibility 1,000. Box người 53×148 px bao đủ cơ thể, mask không dính vào bánh sau. Box bus bao được cả phần gương.
- Cần cải thiện kịch bản: Thử đặt bus nghiêng nhẹ theo hai hướng, chừa khoảng cách với lề đường. Cho người bắt đầu ở sau xe, đổi kiểu người và mức chiếu sáng để các ảnh bớt giống nhau.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt chiếm phần lớn ảnh, chắn qua khu vực dải phân cách bên trái. Người gần giữa đường, trước nửa phải xe; bên phải có hàng rào trắng và cây. Hai vật chính khá rõ, nhưng vị trí bus với dải phân cách nhìn chưa thật tự nhiên.
- Nhận xét nhãn: Giữ bus #1 có visibility 0,986 và person #3 có visibility 1,000. Box người 52×163 px đủ lớn, có cả đầu, tay và chân. Box và mask chưa thấy lỗi rõ; phần phản sáng trên đường không bị gộp vào người.
- Cần cải thiện kịch bản: Xem lại bánh sau và chỗ đặt bus cạnh dải phân cách. Cho người đi qua vùng phía sau xe, chụp thêm lúc còn khuất. Có thể đặt bus xa hơn trong khoảng 10–12 m để xe bớt chiếm ảnh.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Xe buýt nằm ngang ở giao lộ rộng, xung quanh có đèn tín hiệu và dãy nhà sáng cửa sổ. Người gần giữa ảnh, nhìn nghiêng nên thân khá hẹp nhưng vẫn thấy toàn thân. Đường xung quanh trống, mưa và xe con chưa rõ.
- Nhận xét nhãn: Nên giữ bus #1 và person #3, có visibility 0,988 và 1,000. Box người 27×126 px hẹp theo dáng người trong ảnh, vẫn bao đủ thân và chân. Chưa thấy vật giao thông rõ ràng nào bị thiếu nhãn.
- Cần cải thiện kịch bản: Thêm xe con ở các làn camera nhìn được. Giữ dáng người nhìn nghiêng, bổ sung người nhìn thẳng, quay lưng và vừa ló ra sau bus. Thử làm mưa rõ hơn ở cảnh ngoài trời.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Ảnh chụp dưới gầm cầu, phía trên là các dầm cầu và bên phải đầu bus có cột lớn. Người trước nửa phải xe, nhìn thấy cả người. Đèn và mặt đường phản chiếu khá sáng; mưa khó thấy ở đoạn có mái che này.
- Nhận xét nhãn: Nên giữ bus #1 có visibility 0,986 và person #3 có visibility 1,000. Box người 41×128 px khá sát. Mask xe chừa người và cột; trong ảnh này cột chưa che người.
- Cần cải thiện kịch bản: Chụp thêm ở mép gầm cầu để thấy rõ chỗ có mưa và chỗ được che. Dịch người hoặc bus để có lúc người bị che một phần, đồng thời xem lại khoảng cách đầu xe với cột và vỉa hè.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Xe buýt nằm ngang trước giao lộ, người ở trước bánh sau phía trái. Xe xanh đậm lộ phần đầu bên trái bus, đèn chiếu sáng mạnh lên đường. Ảnh có thêm xe bị che một phần, còn người vẫn lộ toàn thân.
- Nhận xét nhãn: Nên giữ bus, person và car #4. Xe bên trái có box 129×77 px, visibility 0,580, vẫn nhận ra được. Car #2 dưới bus chỉ còn 6×2 px, 9 pixel mask, visibility 0,001, nên lọc. Overlay ghi vis 0,00 do làm tròn, thực tế vẫn còn vài pixel.
- Cần cải thiện kịch bản: Giữ ảnh xe con lộ đầu và thêm ảnh xe lộ nhiều hơn. Dời car #2 để tránh phần nhãn chỉ có 9 pixel. Cho người đi từ sau bus ra để có thêm lúc người bị xe che.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cột lớn bên trái hầm che phần sau xe buýt. Đầu xe và người ở bên phải vẫn thấy rõ. Ảnh này có xe bị che khá rõ, nhưng người trước xe vẫn lộ toàn thân.
- Nhận xét nhãn: Giữ bus #1 có visibility 0,862. Mask đã chừa cột, box bao phần xe còn nhìn thấy. Person #3 có box 44×137 px, visibility 1,000, nên giữ. Phần cột nằm trong box xe không phải lỗi vì mask đã tách riêng.
- Cần cải thiện kịch bản: Thay nhẹ chỗ đặt camera hoặc đường đi của người để chụp thêm lúc người bị cột hay bus che. Giữ ảnh này để có xe bị che, bổ sung ảnh ngoài hầm cho phần đêm mưa.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Xe buýt chắn ngang dưới cầu, bên trái có ghế và hàng cây thấp, bên phải là cửa kính của tòa nhà. Người trước giữa xe, nhìn rõ toàn thân. Đầu bus rất gần vỉa hè phải, cần xem lại bánh trước. Mưa ở vùng dưới cầu chưa rõ.
- Nhận xét nhãn: Nên giữ bus #1 và person #3, có visibility 0,984 và 1,000. Box người 49×153 px, mask tách khỏi thân xe. Chưa thấy thiếu nhãn rõ ở người và xe; ghế, cây, công trình không thuộc ba lớp của bài.
- Cần cải thiện kịch bản: Dịch đầu xe và bánh trước ra khỏi sát mép vỉa hè, xem lại độ cao đặt xe. Thêm người đi từ sau bus ra, có xe con đi qua và vài ảnh ở rìa gầm cầu.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cột giữa hầm che khá nhiều thân xe buýt. Người ở trước cột nhưng rất tối, dễ lẫn vào nền. Điểm khó của ảnh là xe bị che và người thiếu sáng; người vẫn nhìn thấy đủ cơ thể trên mask.
- Nhận xét nhãn: Nên giữ bus #1 có visibility 0,660. Mask chừa cột, một box bao hai phần xe còn lộ ra là hợp lý. Person #3 có box 53×150 px, visibility 1,000; nên giữ để có ảnh người khó nhìn do tối.
- Cần cải thiện kịch bản: Giữ ảnh tối này, chụp thêm một ảnh tăng sáng nhẹ ở người để so sánh. Đổi đường đi để có lúc người thực sự khuất sau cột hoặc bus. Bổ sung cảnh ngoài trời để thấy rõ mưa.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ảnh ở giao lộ có vạch qua đường, ánh sáng khá thấp. Người ở trước đầu bus, xe đỏ lộ một phần ở bên phải, sau xe buýt. Vạch trắng và đèn xe nổi hơn người. Người vẫn lộ toàn thân dù khó nhìn trên nền tối.
- Nhận xét nhãn: Nên giữ bus, person và car #6. Xe đỏ có box 57×36 px, visibility 0,457, còn nhận ra được nhưng cần xem kỹ. Car #2 dưới bus chỉ còn 3×3 px, 7 pixel mask, visibility 0,002, nên lọc. Vis 0,00 trên overlay là số làm tròn.
- Cần cải thiện kịch bản: Cho người đi từ sau đầu bus ra rồi qua vạch đường. Giữ xe đỏ, thử tăng sáng nhẹ để người rõ hơn. Dời car #2 để tránh phần nhãn quá nhỏ, chỉ còn 7 pixel.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Xe buýt nằm ngang dưới dầm cầu, bên trái là đoạn đường với nhiều cột kéo dài. Người trước giữa xe, thấy rõ toàn thân. Đầu xe gần vỉa hè phải. Có một xe rất nhỏ ở xa bên trái, nhìn ảnh gốc khó nhận ra.
- Nhận xét nhãn: Nên giữ bus #1 có visibility 0,987 và person #3 có visibility 1,000. Car #4 cũng có visibility 1,000 nhưng box chỉ 9×4 px, 27 pixel mask, quá ít chi tiết nên đề nghị lọc. Xe này nhỏ do ở xa, không phải bị che nhiều.
- Cần cải thiện kịch bản: Đưa xe con lại gần hơn hoặc chỉnh hướng camera để thấy xe rõ. Xem lại bus cạnh vỉa hè và thêm lúc người mới ló ra sau xe. Có thể giữ nền dưới cầu để các ảnh có thêm bối cảnh khác nhau.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Tường chắn bên trái che phần sau bus. Người ở vùng tối sát mép tường, trước bánh sau nên rất khó tách khỏi nền. Đường phản chiếu ánh đèn, bên phải là tường cao. Người gần như không bị che theo thông tin nhãn.
- Nhận xét nhãn: Giữ bus #1 có visibility 0,797 và person #3 có visibility 1,000. Mask bus đã chừa tường chắn, box người 29×131 px ôm phần nhìn thấy. Người vẫn lộ toàn thân, chỉ là ảnh quá tối nên khó nhìn.
- Cần cải thiện kịch bản: Giữ ảnh này để có trường hợp thiếu sáng, thêm một ảnh chiếu sáng người hơn một chút. Cho người bắt đầu ở sau mép tường hoặc bus để có cả lúc bị che thật. Xem lại khoảng cách xe với hai bên đường.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Một người ở trước đầu bus, người còn lại mặc áo tối và quần xanh đứng trên vỉa hè phải. Nền là dãy nhà có cửa cuốn, đường có phản sáng. Có thêm người ở xa nhưng cả hai đều gần như lộ toàn thân.
- Nhận xét nhãn: Nên giữ bus #1, person #3 và person #29. Người chính có box 53×152 px, visibility 1,000; người trên vỉa hè có box 40×92 px, visibility 0,999, vẫn đủ rõ. Hai người có mask riêng, người bên phải chưa bị cắt ở mép ảnh.
- Cần cải thiện kịch bản: Giữ người trên vỉa hè, thay khoảng cách và hướng đứng ở các ảnh khác. Cho một người đi từ sau bus ra đường, thử thêm vài mức mưa và ánh sáng.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Xe buýt chắn ngang gần giao lộ, người ở trước bánh sau gần giữa ảnh. Bên phải có vạch qua đường và cột đèn sáng, mặt đường phản chiếu khá mạnh. Người và xe vẫn rõ, chưa có người bị che một phần hay xe con nhìn thấy rõ.
- Nhận xét nhãn: Nên giữ bus #1 có visibility 0,982 và person #3 có visibility 1,000. Box người 40×131 px, mask bám phần thân, tay và chân. Bóng và phản chiếu dưới chân không bị gộp vào người; hai lớp chưa thấy lỗi rõ.
- Cần cải thiện kịch bản: Đổi chỗ người sang phía sau đầu hoặc đuôi xe, thêm xe con ở vùng camera nhìn được. Thử giảm chói đèn ở một ảnh và làm mưa rõ hơn ở ảnh khác, giữ góc camera để dễ so sánh.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Xe buýt nằm ngang giữa dải phân cách trái và tường cao bên phải. Người ở trước gần bánh đầu xe, lộ toàn thân nhưng khá tối. Tường phải bị đèn chiếu rất sáng. Dưới phần sau bus có một mảnh xe con lộ ra.
- Nhận xét nhãn: Nên giữ bus #1 có visibility 0,985 và person #3 có visibility 1,000. Car #2 chỉ còn box 81×11 px, 428 pixel mask, visibility 0,094, khó nhận ra là xe. Có thể lọc khỏi tập chính hoặc để riêng nhóm bị che rất nhiều để kiểm tra thêm.
- Cần cải thiện kịch bản: Dịch bus ra xa tường, giảm chói ở vùng đèn và xem lại bánh xe gần dải phân cách. Dời xe con để lộ thêm thân, chụp thêm lúc người vừa ló ra sau bus.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Người hầu như đã ra hẳn trước xe buýt.** Trong 30 ảnh, cả 32 lượt nhãn person đều có visibility từ 0,999 trở lên. Ảnh 16 và 28 có thêm người trên vỉa hè, nhưng cũng nhìn thấy gần như toàn thân. Ở ảnh 22, 24, 27, vật bị cột hoặc tường che rõ lại là xe buýt. Vì vậy, phần còn thiếu nhất là lúc người mới ló ra sau xe.
  2. **Một số chỗ đặt xe nhìn chưa tự nhiên, mưa cũng chưa rõ.** Bus ở ảnh 02, 04, 15, 18 nằm sát hoặc chắn qua chỗ có cây, dải phân cách; ở ảnh 10, 23, đầu xe gần vỉa hè. Nên xem lại chỗ đặt xe và bánh xe trước khi sinh tiếp. Qua ảnh tĩnh chưa đủ để khẳng định xe đã va chạm. Nhiều ảnh có trời tối và đường phản sáng nhưng vệt mưa khá mờ. Các cảnh hầm, gầm cầu như 08, 20, 22–24, 26 có thêm kiểu ánh sáng khác, còn mưa ngoài trời khó đánh giá.
  3. **Người, xe buýt còn lặp lại, xe con rõ thì ít.** Nền có đổi giữa giao lộ, đường cong, hầm và gầm cầu, nhưng vẫn là bus trắng xanh và người chính có ngoại hình rất giống nhau. Có 20/30 ảnh không có nhãn car nào với box khác null. Trong 14 nhãn car nhìn thấy, 8 box có ít nhất một chiều dưới 20 px, 6 nhãn có visibility dưới 0,1. Nhiều xe chỉ còn một mảnh nhỏ nên khó dùng để học nhận dạng.

- Tình huống còn thiếu: Cần thêm ảnh người chỉ lộ đầu, đầu và vai, nửa người rồi mới ra hẳn trước bus. Nên có người với trang phục, dáng và hướng đi khác nhau; trong 30 ảnh này mình chưa thấy trẻ em rõ ràng. Xe con cũng cần được đặt ở chỗ nhìn thấy đủ hơn. Ngoài ra, nên thêm vài khoảng cách chụp, mức mưa và mức sáng khác nhau để các ảnh bớt giống nhau.

- Đề xuất kịch bản cho lần chạy sau: Giữ một lượt với Town03, seed 1729, ảnh 960×540 và FOV ngang 90° để so sánh. Chọn chỗ đặt bus cách cây, cột, tường và vỉa hè hợp lý, xem lại bánh xe có nằm đúng mặt đường không. Trong khoảng cách 10–12 m, thử cả chỗ gần và xa, chỉnh hướng xe theo đường. Cho người bắt đầu ở sau bus, chụp từ lúc còn khuất đến khi ra hẳn; thêm người có ngoại hình khác và trẻ em ở lượt riêng. Với cảnh ngoài trời, giữ một lượt mưa 42 rồi thử 60–70, chỉnh độ ướt đường và ánh đèn, sau đó xem lại ảnh. Đặt xe con ở vùng camera nhìn được, tránh chỉ lộ một dải dưới gầm. Khi chuẩn bị dữ liệu huấn luyện, nên xem riêng các nhãn quá nhỏ hoặc bị che gần hết, vẫn giữ những ảnh khó còn đủ hình dạng để nhận ra vật.

Số liệu của 30 ảnh được đếm từ `objects.json`, chỉ tính vật có `bbox_xywh` khác `null`. Đây là số lượt có nhãn trên ảnh; cùng một người hoặc xe có thể xuất hiện nhiều lần.

| Nội dung kiểm tra | Kết quả |
|---|---:|
| Ảnh đã review | 30, đều 960×540 |
| Nhãn bus có phần nhìn thấy | 30 |
| Nhãn person có phần nhìn thấy | 32 |
| Nhãn car có phần nhìn thấy | 14, nằm trong 10 ảnh |
| Tổng nhãn có box | 76 |
| Person có visibility từ 0,999 trở lên | 32/32 |
| Box car có ít nhất một chiều dưới 20 px | 8/14 |
| Nhãn car có visibility dưới 0,1 | 6/14 |

Những nhãn car cần xem kỹ là ảnh 05 (#4), 07 (#7), 08 (#2), 13 (#2), 21 (#2), 25 (#2), 26 (#4), 30 (#2). Ở ảnh 21 chỉ còn 9 pixel, ảnh 25 chỉ còn 7 pixel. Riêng ảnh 26, xe không bị che theo metadata (visibility 1,000) nhưng box chỉ 9×4 px vì ở quá xa. Mốc 20 px trong bảng dùng để mô tả kích thước, không phải ngưỡng lọc bắt buộc cho phần CARLA.

Khi tính lại từ mask, box và số pixel đều khớp thông tin nhãn; instance mask và class mask cũng khớp nhau trên 30 ảnh. Chưa thấy lỗi giữa các file này, còn nhận xét nhãn có đúng với vật hay không được ghi ở từng ảnh. Vật có box `null` và không có pixel nhìn thấy không được tính là thiếu nhãn. Phần review dùng nhãn trong `labels_carla/`; `road/qc/v1.json` là nhãn cũ nên không dùng.
