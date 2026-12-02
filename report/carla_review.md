# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

> Cách review: xem từng ảnh RGB và ảnh overlay, đối chiếu `labels_carla/objects.json` (box, `visibility`, `visible_pixels`) và đo độ sáng trung bình ảnh xám (thang 0–255, ghi là "độ sáng"). Ngưỡng lọc đề xuất dùng chung cho cả lô: bỏ object có box < 20×20 px **hoặc** visibility < 0,25. Theo ngưỡng đó, mọi object `bbox_xywh = null` (bị che hoàn toàn) cũng phải bỏ.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Đường 4 làn rộng, nhà gạch đỏ bên trái, nhà dân bên phải. Trời xám chì nhưng cảnh sáng đều (độ sáng 96), giống chập tối nhẹ hơn là đêm. Mặt đường chỉ hơi ẩm, không thấy hạt mưa, vũng nước hay vệt phản chiếu đèn nên chưa đạt "mưa 42". Xe buýt Fuso Rosa trắng-xanh nằm vuông góc giữa đường, cách khoảng 10–12 m, đúng kịch bản. Người đi bộ (đồng phục kaki) đi từ trái sang phải trước đầu xe, giữa hai bánh. Không thấy xe con nào dù kịch bản yêu cầu "một xe con phía trước". Gầm xe buýt không có bóng tiếp đất nên xe trông hơi lơ lửng.
- Nhận xét nhãn: Box bus (224,73,579×242) sát thân, mép phải kéo ra để gồm cả gương chiếu hậu, chấp nhận được. Mask bus phủ kín, kể cả kính. Box person (42×128) sát từ đầu tới gót. 14 object còn lại (11 car, 3 person) có `bbox = null`, visibility 0, phải lọc. Không thấy vật nào bị thiếu nhãn.
- Cần cải thiện kịch bản: Tăng `precipitation_deposits` và `wetness` lên khoảng 60–80 để mặt đường có vũng và phản chiếu. Hạ góc mặt trời từ −8° xuống −15° đến −20° để cảnh tối hẳn. Spawn xe con dẫn đầu ở làn ego, cách 6–8 m, để đúng mô tả kịch bản.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đường cạnh tường kè đá bên phải, có đèn đường bật. Mặt đường có vệt phản chiếu đèn nhẹ, gần với "đêm mưa" hơn ảnh 01, nhưng vẫn không thấy hạt mưa. Xe buýt khá gần (box rộng 659 px), cành cây thông phía trên che một góc trên-trái nóc xe. Người đi bộ đứng sát bánh trước bên phải, quay người theo hướng trái sang phải như mọi frame khác. Dưới gầm xe lộ ra gốc cây phía sau, cành cây lại vẽ đè lên xe nên quan hệ trước/sau của cây trông hơi lạ.
- Nhận xét nhãn: Box bus vẫn bao cả vùng cành cây che (vis 0,94), hợp lý vì box tính theo phần nhìn thấy. Mask đã khoét đúng phần cành cây. Box person (48×145) sát. Có 29 car và 10 person bị che hoàn toàn (`null`): metadata nói cảnh đông, nhưng ảnh không cho thấy được ai, nên cần lọc hết.
- Cần cải thiện kịch bản: 10 người bị che hoàn toàn nên lô chưa có ca "người khuất sau xe buýt" nhìn thấy được. Nên đặt 1–2 người đứng ló ra ở đầu hoặc đuôi xe buýt, visibility khoảng 0,3–0,6.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư rộng, có cột đèn hai bên, đèn tín hiệu và nhà phía xa. Ánh sáng đều (độ sáng 98), có sương mờ phía nền, mặt đường khô màu xám, không có dấu hiệu mưa. Xe buýt chắn ngang làn, người đi bộ ở giữa thân xe. Cảnh chỉ có 7 actor, và ngoài bus với người chính thì không thấy xe hay người nào khác, nên mật độ thấp hơn nhiều so với "40 xe, 20 người".
- Nhận xét nhãn: Box bus (569×240) và box person (40×120) đều sát. Người cao khoảng 120 px, đủ lớn để giữ. 5 car `null` phải lọc. Không thiếu nhãn.
- Cần cải thiện kịch bản: Ở ngã tư nên có xe chờ đèn ở làn đối diện. Bật traffic manager cho khoảng 10–15 xe trong bán kính 50 m quanh ego để tăng số xe thật sự lọt khung.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Tối hơn (độ sáng 72), mặt đường có loang sáng phản chiếu đèn đường. Thân cây lớn bên trái che phần đầu trái xe buýt. Người đi bộ đứng ngay sau thân cây, sát đuôi trái xe. Bên phải xa có một xe con tối màu đang đi, bật đèn pha. Đây là một trong số ít frame có xe con nhìn thấy được.
- Nhận xét nhãn: Box bus vis 0,93, mask đã khoét phần cành và thân cây. Box person (44×123) sát. Box car #16 (129×39, vis 1,0) sát thân xe, giữ. 34 object `null` phải lọc.
- Cần cải thiện kịch bản: Giữ frame này làm ca "người lẫn với vật cản bên đường". Nên thêm biến thể người bị thân cây che một nửa (vis khoảng 0,5) để có ca che khuất vừa phải.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt rất gần: box chiếm gần hết chiều ngang (713×316) và đầu xe tràn ra mép trái, ước tính dưới 8 m, gần hơn mức 10–12 m của kịch bản. Bên phải có vỉa hè lát gạch và chậu hoa, nhà cao tầng. Sau đầu xe bên phải lộ một mảng đỏ, có vẻ là xe khác đỗ phía sau. Không thấy mưa, mặt đường khô.
- Nhận xét nhãn: Box bus và person (46×156) sát. Car #4 chỉ là dải 77×5 px dưới gầm xe (55 pixel, vis 0,01), phải lọc. Mảng xe màu đỏ sau đầu xe buýt (khoảng x 700–730, y 210–245) không có box, nghi thiếu nhãn hoặc là object ngoài 3 lớp; cần kiểm tra lại instance mask.
- Cần cải thiện kịch bản: Ràng buộc khoảng cách ego–bus trong 10–12 m (kiểm tra theo transform trước khi chụp). Frame này lệch kịch bản nên đánh dấu là ca "bus rất gần", hoặc loại.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Khúc cua, nhà mái đỏ bên phải, tường rào bên trái. Tối vừa (độ sáng 73), có đèn đường. Mặt đường tối nhưng không có phản chiếu ướt rõ. Xe buýt chắn ngang, người đi bộ ở sau nửa phải thân xe. Không có xe con nào nhìn thấy.
- Nhận xét nhãn: Box bus (628×255) gồm cả gương phải, sát. Box person (44×138) sát. 8 car và 2 person `null` phải lọc. Không thiếu nhãn.
- Cần cải thiện kịch bản: Ở khúc cua nên thêm xe đi ngược chiều bật đèn pha để có ca chói sáng. Tăng `wetness` để đèn pha phản chiếu trên mặt đường.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Tòa nhà gạch đỏ bên phải, cây và cột đèn tín hiệu bên trái. Có xe con màu xanh (giống Tesla) đậu ở bên trái, sát mép khung. Dưới gầm xe buýt thấy ánh đỏ của đèn hậu một xe phía sau, có hắt lên mặt đường, là chi tiết tốt cho cảnh đêm. Người đi bộ đứng trước bánh sau bên phải. Không thấy mưa rơi.
- Nhận xét nhãn: Car #12 (207×71, vis 0,94) bị cắt ở mép trái, nên giữ và gắn `truncated`. Car #7 (82×18, vis 0,18) chỉ lộ phần gầm dưới xe buýt, nên lọc theo visibility. Box bus và person sát.
- Cần cải thiện kịch bản: Đây là một trong các frame tốt nhất về mật độ. Nên có thêm frame xe phía sau bus lộ ra ở đuôi (vis khoảng 0,4) thay vì chỉ lộ gầm.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh nằm **trong hầm hoặc gầm cầu**: trần bê tông, tường gạch men trắng, đèn huỳnh quang. Mặt đường có vũng nước phản chiếu rất rõ, nhưng trong hầm thì không có mưa rơi, nên không đúng "đêm mưa ngoài trời". Ánh sáng trắng gắt (độ sáng 102). Bên trái xe buýt có đèn hậu đỏ của một xe bị che. Người đi bộ ở sau thân trái, trước bánh trước.
- Nhận xét nhãn: Car #2 (38×9, vis 0,03) chỉ là đèn hậu lộ ra, phải lọc. Box bus (606×260) sát, box person (49×138) sát.
- Cần cải thiện kịch bản: Loại các spawn point trong hầm, hoặc tách thành nhóm "hầm" riêng, vì mưa không áp dụng trong hầm. Lọc spawn point theo `is_junction`/khu vực có mái che.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Phố đô thị, tòa nhà trắng có cục điều hòa bên phải. Cảnh sáng (độ sáng 103), mặt đường hơi bóng ở bên trái. Xe buýt chắn ngang, đuôi xe ở bên trái đè lên vạch. Người đi bộ ở sau nửa phải xe. Vỉa hè vắng, không có người hay xe đỗ nào, nên phố trông "chết".
- Nhận xét nhãn: Box bus và box person (43×133) sát. 2 car và 4 person `null` phải lọc. Không thiếu nhãn.
- Cần cải thiện kịch bản: Spawn người đứng hoặc đi trên vỉa hè trong khung hình, đặt walker spawn gần camera (bán kính dưới 40 m) thay vì ngẫu nhiên toàn bản đồ.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khu dân cư ngoại ô, nhà gỗ, bãi cỏ và cây hai bên, đường cong. Tối (độ sáng 70), mặt đường có loang sáng. Xe buýt nằm chéo qua khúc cua, đầu xe phải gần chạm bãi cỏ, vị trí kém tự nhiên. Người đi bộ ở trước bánh trước trái. Cảnh rất thưa, chỉ 5 actor, không có xe khác.
- Nhận xét nhãn: Box bus (604×255) sát. Box person (45×129) sát, mask phủ đủ. 1 car và 2 person `null` phải lọc.
- Cần cải thiện kịch bản: Đặt xe buýt theo hướng làn (waypoint yaw ± 90°) trên đoạn thẳng, không đặt ở khúc cua. Thêm xe đậu ven đường khu dân cư.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường rộng, cây trơ lá và tường gạch bên phải, đèn đường bên trái. Có sương mờ nền, ánh sáng xám đều. Mặt đường khô, không có mưa. Xe buýt hơi chéo, người đi bộ ở trước nửa phải thân xe. Toàn cảnh chỉ có 3 actor (bus, 1 người, 1 car bị che), quá thưa so với kịch bản.
- Nhận xét nhãn: Box bus (544×239) và person (38×115) sát. Car `null` phải lọc. Không thiếu nhãn.
- Cần cải thiện kịch bản: Frame này cho thấy lệnh spawn mật độ không chạy (3 actor so với 40 xe + 20 người). Cần kiểm tra lại số actor sau khi spawn và chụp lại nếu dưới ngưỡng.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Phố có chung cư nhiều ban công bên phải. Xe buýt rất gần, box rộng 680 px, đầu xe gần mép trái, ước dưới 10 m. Người đi bộ ở trước bánh sau trái. Cảnh sáng (độ sáng 103), mặt đường khô. Metadata có 21 car và 13 person nhưng ảnh không thấy ai.
- Nhận xét nhãn: Box bus (680×302) sát, box person (52×146) sát. 34 object `null` phải lọc. Không thiếu nhãn.
- Cần cải thiện kịch bản: Giữ khoảng cách bus ổn định. Phố chung cư nên có xe đậu dọc lề và người đứng ở cửa nhà.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đường có tường kè đá bên phải, khu nhà mái xám bên trái. Tối (độ sáng 74), hai cột đèn bật. Đèn pha của một xe bị che sau đầu xe buýt rọi thành vệt trắng lớn lên tường bên phải, rất giống thực tế. Xe buýt chắn ngang, người đi bộ ở trước nửa phải.
- Nhận xét nhãn: Car #17 (23×29, vis 0,27) ở xa bên trái, chỉ lộ đầu xe, sát ngưỡng nên lọc theo kích thước. Car #2 (80×6, vis 0,03) là gầm, phải lọc. Box bus (533×216) và person (36×113) sát.
- Cần cải thiện kịch bản: Ca chói đèn pha là tình huống hay. Nên thêm biến thể xe phía sau bus ló đầu ra (vis 0,4–0,6) để model học xe bị che một phần.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đường có tường đá bên phải, cột đèn bên trái. Tối (độ sáng 74). Một xe con màu xám đang đi ở bên phải, bị mép khung cắt. Xe buýt ở giữa, người đi bộ ở trước bánh sau trái. Mặt đường không ướt.
- Nhận xét nhãn: Car #14 (181×59, vis 0,97) bị cắt mép phải, nên giữ và gắn `truncated`. Box bus (615×263) và person (48×140) sát. 30 object `null` phải lọc.
- Cần cải thiện kịch bản: Thêm mưa thấy được (hạt mưa trước đèn pha) và đèn pha của xe bên phải để có ánh sáng chiếu ngược vào camera.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Cùng đoạn đường tường đá như ảnh 13 và 14, nhưng góc khác: mặt đường có vệt bóng ướt rõ ở giữa. Người đi bộ ở đầu phải xe buýt, đúng tình huống "bước ra từ đầu xe", rất có giá trị. Bên trái là tường gạch đỏ và cây. Có 41 object `null`, metadata đông nhất lô, nhưng ảnh không thấy xe nào khác.
- Nhận xét nhãn: Box person (38×122) sát, mask đủ. Box bus (564×230) sát. Khối tối cạnh bánh sau là chắn bùn của xe buýt, không phải chân người (đã phóng to kiểm tra), nên không thiếu nhãn.
- Cần cải thiện kịch bản: Giữ frame này. Thêm chuỗi frame người đang ló dần ra từ đầu xe (vis 0,2 → 0,6 → 1,0) để có ca khó.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Khu dân cư có nhà đá bên trái, công viên với ghế, bụi cây và thùng rác bên phải. Có **hai người**: người chính ở đầu phải xe buýt, thêm một người nữ (áo hai dây) đứng trên vỉa hè phải. Đây là frame hiếm có người thứ hai, và người này khác ngoại hình. Ánh sáng sáng (độ sáng 96), mặt đường khô.
- Nhận xét nhãn: Person #7 (53×187, vis 1,0) sát từ đầu tới chân, giữ. Person #3 (48×145) sát. Box bus (629×271) sát. 2 car và 2 person `null` phải lọc.
- Cần cải thiện kịch bản: Tăng tỉ lệ frame có người trên vỉa hè như frame này, đồng thời dùng nhiều blueprint walker khác nhau.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường ngoại ô, tường gạch và cây bên phải, khu nhà bên trái. Có sương mờ, ánh sáng xám. Xe buýt gần (656×298), người đi bộ ở đuôi trái, trước bánh sau. Mặt đường khô, có mảng loang tối nhưng không phải nước. Chỉ có 3 actor.
- Nhận xét nhãn: Box bus và person (53×148) sát. 1 car `null` phải lọc.
- Cần cải thiện kịch bản: Mật độ gần như bằng 0. Cần đặt xe đi ngược chiều ở làn trái và xe dẫn đầu như kịch bản.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường có hàng rào gỗ và cây bên phải, mũi tên quay đầu trên mặt đường, cây lớn bên trái. Mặt đường có loang sáng nhẹ. Xe buýt gần (726×292), người đi bộ đã đi khỏi bus một đoạn (đứng ở giữa làn, box xuống tới y=368), gần camera hơn các frame khác.
- Nhận xét nhãn: Person (52×163) sát, mask đủ. Box bus sát. 14 car và 12 person `null` phải lọc.
- Cần cải thiện kịch bản: Frame người đã ra hẳn giữa làn rất có giá trị cho bài toán phanh. Nên có thêm vài frame người ở 5–8 m trước ego.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn tín hiệu đỏ, dãy nhà phố gạch có cửa sổ sáng đèn. Xe buýt đứng ngay trên vạch dừng giữa ngã tư. Người đi bộ đứng nghiêng, nhìn từ cạnh nên rất mảnh (27 px). Mặt đường có vệt ướt nhẹ. Tối vừa (độ sáng 73).
- Nhận xét nhãn: Box person (27×126) sát nhưng rất hẹp. Vẫn trên ngưỡng 20 px nên giữ, đây là ca khó tốt. Box bus (582×237) sát. 4 car `null` phải lọc.
- Cần cải thiện kịch bản: Ngã tư đang đèn đỏ mà không có xe nào chờ là không thực tế. Nên spawn 2–3 xe dừng chờ đèn ở các hướng.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Cảnh dưới đường ray trên cao: kết cấu dầm thép phía trên, nhà gạch bên phải. Ánh sáng sáng (độ sáng 91), mặt đường khô loang. Có mái che phía trên nên mưa (nếu có) cũng bị chặn, khó dùng làm ca mưa. Người đi bộ ở trước bánh trước phải.
- Nhận xét nhãn: Box bus (594×258) và person (41×128) sát. 9 car và 5 person `null` phải lọc.
- Cần cải thiện kịch bản: Hạn chế spawn ở vùng có mái che như gầm đường ray hay hầm. Nếu giữ thì gắn tag "covered" để tách khi đánh giá theo thời tiết.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Đường rộng, phía sau là cầu vượt và nhà. Xe con màu xanh ló ra một nửa sau đầu trái xe buýt, đèn bật: đúng loại che khuất vừa phải mà lô đang thiếu. Người đi bộ ở trước đầu trái xe. Mặt đường xám, hơi bóng, có vệt sáng trắng phản chiếu ở bên trái.
- Nhận xét nhãn: Car #4 (129×77, vis 0,58) sát phần thấy được, giữ và bật `occluded`. Car #2 (6×2 px, vis 0,00) là nhãn rác, phải lọc. Box bus (687×271) và person (54×154) sát.
- Cần cải thiện kịch bản: Nhân rộng cấu hình này: xe khác dừng ngay sau hoặc cạnh bus, lộ 30–60%.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Lại là **trong hầm**: tường gạch men, đèn trần huỳnh quang. Một trụ bê tông lớn bên trái che phần đuôi xe buýt (bus vis 0,86). Ánh sáng tương phản mạnh, bên trái tối, bên phải trắng. Không có mưa. Người đi bộ ở trước bánh trước phải.
- Nhận xét nhãn: Box bus (552×249) tính phần thấy được, mép trái dừng đúng tại trụ. Box person (44×137) sát. 14 car và 5 person `null` phải lọc.
- Cần cải thiện kịch bản: Giống ảnh 08: tách hoặc loại spawn trong hầm. Nếu giữ thì đổi nhãn thời tiết thành "trong hầm, khô".

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới đường ray trên cao, bên trái có bụi cây và ghế công viên, bên phải là cửa hàng kính. Đây là ảnh **sáng nhất lô** (độ sáng 114): mặt đường bóng, trời gần như không tối, mâu thuẫn với "mặt trời −8°, đêm mưa". Chỉ có 3 actor.
- Nhận xét nhãn: Box bus (683×282) sát, box person (49×153) sát. 1 car `null` phải lọc.
- Cần cải thiện kịch bản: Giảm cường độ đèn đường và độ phơi sáng camera (`exposure_mode=manual`, giảm `exposure_compensation`) để giữ cảm giác đêm.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Bãi hoặc hầm đỗ xe nhiều cột. Một cột bê tông lớn che giữa thân xe buýt, chia xe thành hai mảng (bus vis 0,66). Người đi bộ đứng ngay trước cột, trong vùng tối nên gần như thành bóng đen (độ sáng toàn ảnh 51). Đây là ca khó thật cho nhận diện người ban đêm.
- Nhận xét nhãn: Một box bus phủ cả hai mảng nên chứa luôn cột ở giữa; box vẫn đúng định nghĩa "bao phần thấy được", còn mask thể hiện đúng hai mảng. Box person (53×150) sát dù người rất tối, giữ. Car `null` phải lọc.
- Cần cải thiện kịch bản: Giữ làm ca "người tối trước vật cản". Do vẫn trong hầm, cần nhân lại tình huống này ở đường ngoài trời có mưa.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Frame **đúng tinh thần kịch bản nhất**: tối thật (độ sáng 40), có vạch qua đường, xe buýt chắn ngang ngay sau vạch, người đi bộ trên vạch. Phía sau đầu xe có xe con bật đèn pha, rọi sáng mặt đường. Nền là nhà mái đỏ và vòng xuyến. Mưa vẫn không thấy rõ.
- Nhận xét nhãn: Car #6 (57×36, vis 0,46) ló ra sau đầu xe, giữ và bật `occluded`. Car #2 (3×3 px, 7 pixel) là nhãn rác, phải lọc. Box person (33×117) sát dù tối. Box bus (547×248) sát.
- Cần cải thiện kịch bản: Lấy cấu hình ánh sáng của frame này làm chuẩn cho cả lô. Thêm hạt mưa và vũng nước ở vạch qua đường.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới đường ray trên cao, nhà đá bên phải. Mặt đường loang bóng. Phía xa bên trái có một xe rất nhỏ. Người đi bộ ở trước nửa phải xe buýt. Ánh sáng sáng (độ sáng 98).
- Nhận xét nhãn: Car #4 (9×4 px, vis 1,0) là xe ở rất xa, dưới ngưỡng 20×20, phải lọc. Box bus (654×279) và person (48×146) sát. 3 person `null` phải lọc.
- Cần cải thiện kịch bản: Cảnh này có mái che phía trên (như ảnh 20 và 23). Nên dời sang đoạn đường hở để mưa có tác dụng.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: **Tối nhất lô** (độ sáng 31). Một bức tường lớn bên trái che phần đuôi xe buýt (vis 0,80). Người đi bộ đứng sát mép tường, nhìn nghiêng, gần như hòa vào nền tối. Có vệt đèn chiếu trên mặt đường phía trước. Tường kè đá bên phải.
- Nhận xét nhãn: Box person (29×131) hẹp nhưng sát, giữ vì là ca khó. Box bus (492×243) dừng đúng mép tường. 6 car và 6 person `null` phải lọc.
- Cần cải thiện kịch bản: Ca khó tốt. Nên thêm biến thể người mặc áo phản quang hoặc cầm ô để đa dạng ngoại hình trong đêm.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Phố đô thị có chung cư bên phải. Hai người: người chính ở đầu phải xe buýt, thêm một người nhỏ hơn (áo đỏ) đứng trên vỉa hè phải. Mặt đường xám khô. Cảnh sáng (độ sáng 96). Metadata có 22 car và 13 person bị che.
- Nhận xét nhãn: Person #29 (40×92, vis 1,0) bị mép phải khung gần cắt, nên giữ và gắn `truncated` nếu chạm mép. Person #3 (53×152) và bus (670×274) sát.
- Cần cải thiện kịch bản: Thêm xe đậu dọc lề phải. Người phụ nên đi lại hoặc chuẩn bị sang đường để có thêm ca nguy hiểm.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư, đèn tín hiệu vàng bên trái, cột lớn bên phải sát đầu xe buýt. Có sương mờ nền, ánh sáng xám đều (độ sáng 86). Người đi bộ ở trước nửa trái, gần giữa xe. Mặt đường khô. Có bóng người đổ nhẹ trên mặt đường, khá thật.
- Nhận xét nhãn: Box bus (598×245) và person (40×131) sát. 8 car và 2 person `null` phải lọc. Không thiếu nhãn.
- Cần cải thiện kịch bản: Thêm xe chờ ở ngã tư. Tăng `fog_density` khoảng 25–30 nếu muốn ca sương rõ hơn mức 12 hiện tại (gần như không thấy).

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Lại đoạn tường đá giống ảnh 13, 14, 15: đèn pha xe bị che sau đầu xe buýt rọi thành vệt sáng trên tường phải. Người đi bộ ở trước bánh trước phải. Mặt đường có vệt ướt nhẹ. Cây thông và cột đèn bên trái.
- Nhận xét nhãn: Car #2 (81×11, vis 0,09) chỉ lộ gầm dưới xe buýt, phải lọc. Box bus (539×226) và person (38×117) sát. 25 car và 9 person `null` phải lọc.
- Cần cải thiện kịch bản: Có 4 frame (13, 14, 15, 30) cùng một đoạn đường, nền lặp nhiều. Nên giới hạn tối đa 2 frame cho mỗi spawn point.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Không có mưa thấy được và nhiều frame không giống đêm.** Không frame nào có hạt mưa hay vệt mưa. Chỉ một số ít frame có mặt đường bóng ướt rõ (02, 04, 08, 15, 22), trong đó 08 và 22 là sàn hầm. Độ sáng trung bình phần lớn trong khoảng 85–114, nên cảnh giống hoàng hôn xám. Chỉ 24, 25, 27 thật sự tối (31–51). Ngoài ra 5 frame (08, 20, 22, 23, 26) và 24 nằm trong hầm hoặc dưới mái che, nơi mưa không có ý nghĩa.
  2. **Thiếu đa dạng: một xe buýt, một người, một tư thế.** Cả 30 frame dùng cùng một blueprint người đi bộ (đồng phục kaki), luôn đi từ trái sang phải. Cùng một chiếc Fuso Rosa trắng-xanh, luôn vuông góc với làn. Nền lặp lại (đoạn tường đá xuất hiện ở 13, 14, 15, 30). Model dễ học thuộc "người kaki trước bus trắng".
  3. **Mật độ trên giấy không lên hình, và nhãn rác nhiều.** Metadata có tới 43 actor nhưng mỗi frame chỉ thấy 0–2 xe, trung bình dưới 0,5. "Xe con phía trước" theo kịch bản gần như không có. Những người khuất sau xe buýt đều bị che hoàn toàn (`null`). Ngoài ra có 9 box car cần lọc trước khi huấn luyện: 7 box chỉ lộ gầm hoặc đèn hậu dưới xe buýt (vis ≤ 0,18, có box chỉ 3×3 hay 6×2 px) và 2 box quá nhỏ (9×4 px ở 26, 23×29 px vis 0,27 ở 13). Khoảng cách ego–bus cũng dao động: ở 05, 12, 18 bus chiếm hơn 70% chiều ngang, gần hơn mức 10–12 m.
- Tình huống còn thiếu:
  - Người **ló ra một phần** ở đầu hoặc đuôi xe buýt (vis 0,2–0,6), là ca nguy hiểm chính mà lô không có.
  - Trẻ em, người cầm ô, người mặc áo mưa, người đi xe máy (rất phổ biến ở Việt Nam), và người đi từ phải sang trái.
  - Xe buýt đỗ dọc lề (thay vì chắn ngang), đèn pha chiếu ngược gây chói, vũng nước phản chiếu.
  - Giao thông đông thật, có xe dẫn đầu, xe chờ đèn ở ngã tư.
- Đề xuất kịch bản cho lần chạy sau:
  - Thời tiết: `sun_altitude = −18°`, `precipitation = 70`, `precipitation_deposits = 70`, `wetness = 80`, `fog_density = 15`. Camera để `exposure_mode = manual` để giữ cảnh tối. Kiểm tra QC: loại frame có độ sáng trung bình > 80.
  - Vị trí: lọc spawn point không nằm trong hầm hay dưới mái che. Mỗi spawn point tối đa 2 frame. Dùng ít nhất 3 bản đồ (Town03, Town05, Town10HD).
  - Actor: random trong ít nhất 8 blueprint walker (có trẻ em), hướng đi ngẫu nhiên. Xe buýt có 2 tư thế: chắn ngang (50%) và đỗ dọc lề (50%). Cách ego 10–12 m, có assert theo transform. Spawn 1 người ló ra sau bus với vis mục tiêu 0,2–0,6 ở 40% frame.
  - Mật độ: spawn xe và người trong bán kính 60 m quanh ego, có 1 xe dẫn đầu cách 6–8 m. Chỉ chụp khi có ít nhất 2 object vis > 0,3 ngoài bus.
  - Nhãn: tự động bỏ box < 20×20 px hoặc vis < 0,25, và gắn `truncated` cho box chạm mép ảnh.
