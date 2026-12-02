# Ảnh sinh bằng AI

- **Model / công cụ:** Pollinations.ai Image API (`image.pollinations.ai`, model `flux`, text-to-image), gọi qua script Python. Ảnh 960×540, tức cùng độ phân giải với lô CARLA. Seed cố định cho từng ảnh (bảng dưới). Bản free gắn watermark "pollinations.ai" ở góc phải dưới. Watermark được giữ nguyên, không gán nhãn. Khi train nên crop bỏ 30 px đáy.
- **Gán nhãn:** dùng YOLO11x (COCO, ngưỡng 0,25) để tạo box nháp, map `person→person`, `car/truck→car`, `bus→bus`, rồi bỏ box < 20×20 px và gộp box trùng. Sau đó **rà từng ảnh bằng mắt và sửa tay**:
  - g1_01: tách box bus/van bị dính thành 2 box.
  - g1_01 gốc (minibus vàng bị nhận là car), g4_01: đổi lớp → `bus`.
  - g4_02: xe nhỏ bên phải bị nhận là bus, đổi → `car`.
  - g2_02: xóa box `bus` sai phủ lên mặt nhà.
  - g5_01: gộp 2 box chồng nhau trên cùng một xe tải.

  `occluded=1` khi box bị một box gần camera hơn (đáy thấp hơn) đè hơn 20% diện tích. `truncated=true` khi box chạm mép ảnh. File `ai_images/boxes.xml` mở lại được bằng `python scripts/label_ai.py --resume ai_images/boxes.xml`. Tổng cộng 22 ảnh, 120 box (69 person, 41 car, 10 bus), 14 box occluded.
- **Prompt:** mọi prompt đều nối thêm hậu tố
  `, realistic forward-facing car dashcam photo, eye level from driver seat, wide angle, natural proportions, photorealistic`

| Nhóm | Prompt (phần chính) | Seed | Sinh | Giữ |
|---|---|---|---:|---:|
| G1 lần 1 | `Vietnamese residential street, a city bus parked at the curb on the right, a small child stepping out from behind the front of the parked bus into the road, a few parked cars, daytime` | 1711–1715 | 5 | 0 |
| G1 lần 2 | `a young Vietnamese schoolboy in white shirt and blue shorts running out into the road from behind the front of a large white city bus parked at the right curb, the child is in the middle of the frame close to the camera, residential street in Vietnam, daytime` | 1806–1810 | 5 | 1 (g1_01) |
| G1 lần 3 | `a small Vietnamese child running across the street right in front of the camera, a white bus parked at the right curb behind the child, the child just came out from behind the parked bus, residential street, daytime` | 1911–1915 | 5 | 4 (g1_02–g1_05) |
| G2 | `Hanoi street at night, heavy rain, one or two pedestrians with umbrellas crossing the road in front of the car, a bus and cars ahead, wet road reflections, street lights` | 1721–1725 | 5 | 4 |
| G3 | `narrow Vietnamese alley in daytime, cars parked along both sides, several people walking in the alley, houses with shop fronts` | 1731–1735 | 5 | 4 |
| G4 | `Vietnamese road in dense fog, a bus and two cars ahead in the lane, one person walking on the roadside, low visibility, grey morning` | 1741–1745 | 5 | 5 |
| G5 | `crowded Vietnamese city street at rush hour, city buses, cars and pedestrians on the sidewalk and crossing, late afternoon` | 1751–1755 | 5 | 4 |

So với prompt gợi ý trong SCENARIO.md, prompt được viết cụ thể hơn: nói số lượng vật, vị trí trong khung hình và góc nhìn dashcam. G1 phải sửa prompt 2 lần (xem phần lỗi).

- **Số ảnh sinh ra:** 35 **Số ảnh giữ lại:** 22 (G1: 5, G2: 4, G3: 4, G4: 5, G5: 4). **Loại 13 ảnh:**
  - 10 ảnh G1: 9 ảnh không có đứa trẻ nào, trong đó 1 ảnh còn không có xe buýt mà chỉ có xe ba gác. 1 ảnh (seed 1912) là chân dung cận mặt em bé chiếm nửa khung, không còn là góc nhìn đường.
  - 1 ảnh G2 (seed 1724): đám đông hai bên vỉa hè biến thành một khối bóng đen liền nhau, không tách được từng người để gán box.
  - 1 ảnh G3 (seed 1734): con hẻm trống, không có người hay xe nào.
  - 1 ảnh G5 (seed 1754): có một người bị nhòe kéo dài như bóng ma giữa đường (người biến dạng).
- **Lỗi thường gặp ở ảnh AI:**
  1. **Không theo đúng bố cục yêu cầu.** Model gần như bỏ qua chi tiết "trẻ em bước ra từ sau xe buýt": 9/10 ảnh G1 ở hai lần đầu không có trẻ em. Chỉ khi đưa "child" lên đầu prompt thì mới ra trẻ em. G3 không có người đi bộ nào dù prompt ghi "several people walking". G4 không có "person on roadside" trong cả 5 ảnh. "Ngõ hẹp" bị vẽ thành phố 2 làn rộng.
  2. **Xe buýt sai kiểu hoặc biến dạng.** Xe buýt Việt Nam thường bị vẽ thành minibus, van cứu thương hay xe cắm trại (g1_02, g1_03, g1_05). Ở g1_01, xe buýt và xe van dính liền thành một khối. Biển số và chữ trên bảng tuyến là ký tự vô nghĩa.
  3. **Người và đám đông.** Người ở xa thường bị vẽ thành khối dính nhau, nhòe hoặc không có mặt. Trẻ em có tỉ lệ đầu to như búp bê (g1_02, g1_05). Ở G2 người đi bộ hầu như chỉ nhìn từ phía sau, che ô.
  4. **Thiếu đặc trưng giao thông Việt Nam.** Rất ít xe máy (thứ phổ biến nhất ngoài đời). Phố trông giống Đông Nam Á chung chung, mặt đường sạch và rộng bất thường.
  5. **Góc nhìn không nhất quán.** Có ảnh camera ở ngang tầm em bé hoặc ngay giữa đường như người đứng chụp, không đúng độ cao 1,6 m trên xe. Một ảnh G5 có viền đen letterbox.
- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**
  - *Hơn:*
    - Đa dạng hơn hẳn: mỗi ảnh có bối cảnh, kiểu xe và kiểu người khác nhau. CARLA thì 30/30 frame cùng một người mặc kaki và cùng một chiếc Fuso Rosa.
    - Mưa đêm trông thật hơn nhiều: vũng nước, phản chiếu đèn, người che ô. CARLA không có hạt mưa nào nhìn thấy được.
    - Có sương mù dày thật (G4), trẻ em, đám đông giờ tan tầm, kiến trúc giống Việt Nam. Đây đều là những thứ lô CARLA thiếu.
    - Sinh nhanh, không cần dựng map hay spawn actor.
  - *Kém:*
    - **Không có nhãn sẵn.** Phải tự gán, box chỉ chính xác ở mức detector cộng mắt người, không có mask hay visibility đo theo pixel như CARLA.
    - Không điều khiển được chính xác vị trí, khoảng cách và số lượng vật. Kịch bản then chốt "trẻ ló ra sau xe buýt" phải sinh 15 ảnh mới được 5 ảnh dùng được.
    - Có lỗi hình học (xe dính nhau, người nhòe) mà detector huấn luyện trên ảnh thật có thể học sai.
    - Không có thông số camera hay độ sâu. Không lặp lại được chuỗi frame liên tiếp để tạo ca che khuất tăng dần.
    - Có watermark, và phải để ý giấy phép hay điều khoản của dịch vụ sinh ảnh.
  - *Kết luận:* ảnh AI phù hợp để **bù đa dạng ngoại hình và thời tiết**, còn CARLA phù hợp cho **các ca che khuất có kiểm soát và nhãn chính xác**. Nên dùng kết hợp cả hai, và tách riêng tập AI khi đánh giá.
