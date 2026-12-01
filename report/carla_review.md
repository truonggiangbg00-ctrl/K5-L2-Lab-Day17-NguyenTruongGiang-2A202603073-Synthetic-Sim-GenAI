# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Bối cảnh ngã tư góc tòa nhà gạch đỏ bên trái (Town03), độ sáng trung bình (chập tối nhưng khá đều nhờ đèn đường). Mặt đường có độ bóng ướt nhưng không thấy hạt mưa hay vệt mưa rơi dù kịch bản S-01 đặt mưa 42; sương mù 12 hầu như không rõ. Xe buýt Fuso Rosa chắn ngang toàn bộ hai làn vạch vàng đôi, bánh trước bên phải hơi có cảm giác gồ/chênh nhẹ so với mặt đường cong; người đi bộ mặc đồ nâu đi ngang **phía trước** thân xe buýt nên không bị xe che khuất. Không thấy ô tô nào khác dù kịch bản yêu cầu mật độ tối đa 40 xe và 1 xe con phía trước.
- Nhận xét nhãn: Chỉ có 2 vật thể nhìn thấy (`bus #1` kích thước 579×242 px, `vis=0.986`; `person #3` 42×128 px, `vis=1.000`), còn lại 11 `car` và 3 `person` trong `objects.json` đều `vis=0.0` (khuất sau xe buýt hoặc ngoài khung hình). Mask bám sát hình dáng từng vật thể; tuy nhiên gương chiếu hậu nhô ra bên phải đẩy cạnh phải box `bus #1` rộng thêm một khoảng nền trống. Không có vật thể nhìn thấy bị thiếu nhãn; nên giữ cả 2 nhãn này.
- Cần cải thiện kịch bản: Bổ sung hiệu ứng hạt mưa rơi rõ hơn (`precipitation` tăng lên 60–75 kết hợp particle/giọt nước kính lái), đổi góc xoay xe buýt lệch khỏi 90° (ví dụ góc 20°–60° hoặc đỗ sát lề) để không chắn kín đường bất hợp lý, và đặt xe con cùng người đi bộ thứ hai ở vị trí ló một phần từ sau mũi/đuôi xe buýt thay vì bị che 100%.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đoạn đường hẹp có tường đá chắn cao bên phải và hàng cây dải phân cách bên trái. Xuất hiện **lỗi xuyên vật thể (clipping) nghiêm trọng**: thân sau xe buýt đâm xuyên thẳng qua thân cây và tán lá ở góc trên trái, còn đầu xe sát tường đá bên phải — hoàn toàn phi thực tế so với giao thông thật. Mặt đường phản chiếu bóng ướt nhẹ nhưng vẫn thiếu vệt mưa rơi. Người đi bộ mặc bộ đồ nâu quen thuộc đi phía trước gần bánh trước xe buýt, hoàn toàn lộ diện; toàn cảnh trống vắng dù metadata có tới 41 actor.
- Nhận xét nhãn: `bus #1` (659×271 px, `vis=0.938`) bị tán lá và thân cây cắt lỗ trên mask ở phía đuôi xe, box vẫn ôm toàn bộ chiều dài xe bao gồm phần gương chiếu hậu nhô phải. `person #3` (48×145 px, `vis=1.000`) có mask và box rất sát. 29 `car` và 10 `person` khác có `vis=0.0`. Không thiếu nhãn nào, nhưng **nên loại khung hình này khỏi tập huấn luyện** vì lỗi vật lý cây mọc xuyên thân xe buýt gây nhiễu đặc trưng thị giác.
- Cần cải thiện kịch bản: Bắt buộc bật kiểm tra va chạm (`collision check` / `road width check`) trước khi spawn xe buýt chắn ngang; chỉ spawn thế chắn ngang ở mặt cắt đường đủ rộng (≥ 10 m không vướng dải cây/tường) hoặc chuyển sang kịch bản xe buýt dừng song song lề đường.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư rộng có đèn tín hiệu và cầu vượt thép vàng phía xa bên phải, độ sáng nền tương đối cao so với mốc mặt trời −8°. Xe buýt đặt vuông góc cắt ngang vạch kẻ vàng đôi giữa ngã tư (ít hợp lý vì không giống xe đang rẽ hay dừng đón khách). Người đi bộ `person #3` đi ở khoảng giữa phía trước thân xe buýt, lộ toàn thân (`vis=0.999`) nên chưa tạo tình huống bất ngờ bị khuất tầm nhìn. Toàn bộ ngã tư không có thêm xe cộ hay người đi bộ nào khác; mưa 42 chỉ thể hiện bằng lớp bóng mặt đường nhẹ.
- Nhận xét nhãn: Có 2 nhãn hiển thị: `bus #1` (569×240 px, `vis=0.987`) và `person #3` (40×120 px, `vis=0.999`); 5 `car` khác bị khuất hoàn toàn (`vis=0.0`). Mask và box của cả 2 vật thể rất chính xác, không bị bỏ sót đối tượng nào trong khung ảnh; phần gương phải của xe buýt tiếp tục làm box dư nhẹ một dải nền bên phải. Cả 2 nhãn đều rõ nét, đủ điều kiện giữ lại.
- Cần cải thiện kịch bản: Tại bối cảnh ngã tư rộng, nên cho thêm 2–4 xe chạy tự do ở các làn cắt ngang/đối diện và tăng số người đi bộ chờ sang đường ở vỉa hè để đạt đúng mật độ S-01; đồng thời cho xe buýt đang rẽ chéo (góc 30°–50°) thay vì đứng thẳng ngang 90°.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Cùng tuyến đường tường đá bên phải như ảnh #02 nhưng tối hơn (`luma` thấp), bầu trời chập tối rõ hơn. Đuôi xe buýt trèo lên vỉa hè/dải đất bên trái và bị thân cây to che cắt phần đuôi; đầu xe chắn kín làn đường chính. Điểm tích cực là có thêm một xe con thể thao màu đỏ sẫm chạy ngang ở phía xa bên phải, giúp cảnh đỡ trống hơn các frame trước. Người đi bộ đứng gần gốc cây và đuôi xe buýt trong vùng tối, độ tương phản thấp giữa trang phục nâu và nền sẫm. Không thấy hạt mưa rơi.
- Nhận xét nhãn: Có 3 nhãn nhìn thấy: `bus #1` (533×230 px, `vis=0.926`, bị thân cây và tán lá che một phần đuôi nhưng mask cắt rất chính xác theo biên cây), `person #3` (44×123 px, `vis=1.000`, bám sát dù vùng ảnh tối) và `car #16` (129×39 px, `vis=1.000`, ôm gọn thân xe đỏ bên phải). Còn 23 `car` và 11 `person` ẩn (`vis=0.0`). Không thiếu nhãn; nên giữ đủ cả 3 nhãn (đặc biệt `car #16` và ca người ở vùng thiếu sáng).
- Cần cải thiện kịch bản: Tránh để đuôi xe buýt chèn lên vỉa hè/phía sau hàng cây ven đường; điều chỉnh vị trí người đi bộ lệch ra khỏi vùng bóng tối gầm cây hoặc bổ sung đèn pha/đèn đường thực tế hơn, và thay đổi model người đi bộ khỏi duy nhất một nhân vật áo nâu.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Khu vực quảng trường có vỉa hè lát gạch rộng và các bồn hoa đen bên phải (phía xa là ki-ốt đỏ, không phải xe). Xe buýt spawn quá gần camera so với yêu cầu 10–12 m (chiếm gần 3/4 chiều rộng ảnh), đầu xe lao thẳng lên vỉa hè và **đâm xuyên vào bồn hoa đá** ở góc phải — lỗi bố trí phi thực tế. Mặt đường sáng đều, bóng ướt nhưng không có vệt mưa. Người đi bộ vẫn là cùng một mẫu nhân vật đi phía trước thân xe.
- Nhận xét nhãn: `bus #1` (713×316 px, `vis=0.987`) và `person #3` (46×156 px, `vis=0.999`) có mask và box sát vật. Đáng chú ý là `car #4` nằm lấp ló dưới gầm xe buýt có kích thước chỉ **77×5 px** (`55` pixel nhìn thấy, `vis=0.012`), mắt người hoàn toàn không thể nhận ra đây là ô tô. **Bắt buộc lọc bỏ `car #4`** bằng ngưỡng `min_visible` (ví dụ ≥ 0.15–0.20) và `min_area` để tránh gây nhiễu cho bộ phát hiện. Không có vật thể nào bị thiếu nhãn (ki-ốt đỏ phía sau không thuộc 3 lớp mục tiêu).
- Cần cải thiện kịch bản: Cố định khoảng cách tối thiểu giữa camera và xe buýt (10–14 m) và kiểm tra ranh giới vỉa hè/chướng ngại vật (`sidewalk/prop clearance`) để đầu xe không leo lên quảng trường đâm bồn hoa; áp dụng hậu xử lý lọc nhãn có `visibility < 0.15`.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đoạn đường cong tối gần khu nhà dân bên phải và tường chắn bên trái; ánh sáng chập tối và lớp sương nhẹ ở hậu cảnh khá sát kịch bản S-01 (mặt trời −8°, sương 12), tuy nhiên vẫn không thấy hạt mưa rơi. Đèn pha xe ego chiếu vệt sáng xuống mặt đường ẩm, tạo cảm giác chân thực hơn các frame sáng gắt. Xe buýt vẫn nằm ngang gần 90° chắn cả khúc cua, đầu xe sát hàng rào nhà dân; người đi bộ đi trước mũi xe buýt, không có xe cộ hay người khác trong khung hình.
- Nhận xét nhãn: Có 2 đối tượng nhìn thấy là `bus #1` (628×255 px, `vis=0.985`) và `person #3` (44×138 px, `vis=1.000`); 8 `car` và 2 `person` khác có `vis=0.0`. Mask và box khớp sát biên vật thể, không bị lem hay sót đối tượng. Cả 2 nhãn đều sạch và nên giữ lại.
- Cần cải thiện kịch bản: Tận dụng bối cảnh thiếu sáng và sương nhẹ như khung hình này nhưng bổ sung ít nhất 1–2 phương tiện bật đèn pha/đèn hậu chạy ở làn ngược chiều và thêm người đi bộ thứ hai bước ra từ phía sau đuôi xe buýt để tạo ca che khuất thực sự.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Góc đường cạnh tòa nhà gạch đỏ (lặp bối cảnh với ảnh #01). Xe buýt đặt ngang đường, bánh sau chèn lên dải phân cách bê tông bên trái. Điểm tốt là có xe con màu xanh đen (`car #12`) đang tiến vào từ rìa trái khung hình (bị cắt mép trái), tạo mật độ đa phương tiện tốt hơn; ngoài ra còn thấy ánh đèn phanh đỏ phản chiếu dưới mặt đường từ một xe khác khuất sau xe buýt. Tuy vậy người đi bộ chính vẫn đi ngay phía trước xe buýt, chưa bị che khuất, và mưa rơi vẫn không xuất hiện trên ảnh.
- Nhận xét nhãn: Có 4 nhãn hiển thị: `bus #1` (554×228 px, `vis=0.986`), `person #3` (38×119 px, `vis=1.000`), `car #12` (207×71 px, `vis=0.935`, cắt mép trái `x=0`, mask sát xe) và `car #7` (82×18 px, `885` px nhìn thấy, `vis=0.183`) chỉ lộ phần gầm/cản thấp dưới bụng xe buýt. Nên giữ `bus #1`, `person #3`, `car #12`; riêng `car #7` (`vis=0.183`, tỷ lệ dẹt 82×18 px dưới gầm xe) rất khó nhận diện là ô tô nếu không có ngữ cảnh nên **cân nhắc lọc bỏ** (hoặc đánh cờ `occluded` / đặt ngưỡng `min_visible = 0.20`). Không có đối tượng bị thiếu nhãn.
- Cần cải thiện kịch bản: Đưa xe khuất sau xe buýt (`car #7`) lệch sang bên trái hoặc phải để lộ một phần thân/đèn pha (visibility 0.35–0.70) thay vì chỉ lộ khe gầm xe; đảm bảo bánh xe buýt không leo lên dải phân cách.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: **Bối cảnh bên trong hầm chui** (tường gạch men trắng bên phải, trụ bê tông lớn bên trái, đèn trần chiếu sáng mạnh). Cảnh này sai lệch lớn so với kịch bản S-01 ("đêm mưa ngoài trời"): trong hầm sáng gắt (`luma=101.7`) nhưng mặt đường bên trong hầm lại bóng loáng như đang dầm mưa ngoài trời — rất phi thực tế. Xe buýt nằm chắn ngang gần như kẹt kín từ trụ hầm bên trái sang sát tường gạch bên phải, gần như không thể xảy ra ở giao thông thật. Người đi bộ mặc áo nâu đi gần bánh sau bên trái, không bị che khuất.
- Nhận xét nhãn: `bus #1` (606×260 px, `vis=0.986`) và `person #3` (49×138 px, `vis=1.000`) có mask/box chính xác. Tuy nhiên có `car #2` bị kẹt sau xe buýt, chỉ lộ mảnh gầm kích thước **38×9 px** (`185` pixel, `vis=0.031`) ngay cạnh chân người đi bộ — hoàn toàn là nhiễu nhãn, **phải lọc bỏ**. 13 `car` và 5 `person` khác có `vis=0.0`. Không sót nhãn nào.
- Cần cải thiện kịch bản: Loại bỏ các waypoint bên trong đường hầm (`is_tunnel` / kiểm tra có trần che phía trên) khỏi danh sách điểm spawn của kịch bản S-01 đêm mưa ngoài trời, đồng thời thiết lập bộ lọc tự động loại mọi box có `visibility < 0.15` hoặc chiều cao `< 15 px`.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường phố trước tòa chung cư tường trắng bên phải, tổng thể ảnh khá sáng (`luma=102.7`) do ánh sáng môi trường và mặt tường phản xạ mạnh, cảm giác giống chiều muộn râm mát hơn là "đêm mưa, mặt trời −8°". Đầu xe buýt trèo lên sát vỉa hè bên phải, thân xe chắn ngang toàn bộ làn đường. Vẫn là cùng một mẫu người đi bộ áo nâu băng qua ngay phía trước bánh trước xe buýt, lộ hoàn toàn. Không có xe con hay người đi bộ khác xuất hiện; không có vệt mưa rơi.
- Nhận xét nhãn: Chỉ có 2 vật thể hiển thị: `bus #1` (614×275 px, `vis=0.988`) và `person #3` (43×133 px, `vis=1.000`); 2 `car` và 4 `person` khác có `vis=0.0`. Box và mask bám khít, không bỏ sót vật thể nào; phần gương chiếu hậu bên phải tiếp tục làm rộng box xe buýt. Nên giữ cả 2 nhãn này.
- Cần cải thiện kịch bản: Giảm độ sáng môi trường/exposure của camera (hoặc giảm góc mặt trời xuống −10° đến −15° khi có đèn đường mạnh) để đúng chất lượng ảnh ban đêm, tăng mật độ xe lưu thông gần ego trong bán kính 30 m thay vì rải đều toàn bản đồ.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khu dân cư vùng ven với nhà gỗ nâu và bãi cỏ bên phải, ánh sáng tối hơn rõ rệt (`luma=69.7`), phù hợp khung giờ chập tối S-01. Tuy nhiên đầu xe buýt chồm lên hẳn bãi cỏ ven đường bên phải và thân xe nằm ngang góc cua thiếu tự nhiên. Người đi bộ `person #3` đi gần bánh sau bên trái, áo quần màu nâu tối trùng tông với dải đen/xanh sẫm thân xe buýt nên độ tương phản khá thấp. Không thấy hạt mưa hay phương tiện giao thông nào khác.
- Nhận xét nhãn: Có 2 nhãn nhìn thấy: `bus #1` (604×255 px, `vis=0.980`) và `person #3` (45×129 px, `vis=1.000`); chỉ còn 1 `car` và 2 `person` bị ẩn (`vis=0.0`), mật độ actor toàn khung rất thấp (tổng cộng 5). Mask và box của cả hai đối tượng đều chuẩn xác, không thiếu nhãn; nên giữ vì đây là ca tương phản thấp hữu ích cho mô hình.
- Cần cải thiện kịch bản: Kiểm soát vị trí spawn để bánh xe buýt nằm trọn trong lòng đường nhựa, không leo lên cỏ; đa dạng hóa trang phục người đi bộ (áo sáng, áo mưa, màu phản quang và màu tối) và tăng số phương tiện lân cận.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường phố hai chiều cạnh tường gạch thấp và hàng cây lá vàng bên phải. Mặt đường phản chiếu ánh sáng đèn đường tạo hiệu ứng ướt nhưng hoàn toàn không thấy hạt mưa rơi và sương mù rất mờ nhạt. Xe buýt đặt vuông góc chặn ngang giữa đường, mũi xe gần sát bãi cỏ lề phải; người đi bộ đứng gần chính giữa phía trước thân xe. Toàn khung hình cực kỳ thưa thớt: chỉ có tổng cộng 3 actor trong metadata (gồm đúng 1 xe buýt, 1 người đi bộ và 1 xe con ẩn sau xe buýt) — thấp xa so với mức tối đa 40 xe, 20 người của kịch bản.
- Nhận xét nhãn: Hiển thị `bus #1` (544×239 px, `vis=0.989`) và `person #3` (38×115 px, `vis=1.000`), duy nhất 1 `car` bị che hoàn toàn (`vis=0.0`). Mask cắt chính xác từng chi tiết bánh xe và thân người, box ôm sát, không sót nhãn nào. Đủ chất lượng để giữ lại nhưng tính đa dạng cảnh kém.
- Cần cải thiện kịch bản: Đảm bảo mật độ traffic cục bộ tối thiểu (ví dụ spawn ít nhất 3–5 xe và 2–4 người đi bộ trong bán kính 50 m quanh vị trí sự kiện) thay vì để Traffic Manager phân tán xe ra tận đầu kia bản đồ.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đoạn đường trước khu chung cư cong nhiều ban công màu be bên phải. Độ sáng tổng thể rất cao (`luma=102.7`), không tạo được cảm giác đêm mưa tối; mặt đường ẩm bóng nhưng không có mưa rơi. Xe buýt đặt khá sát camera (chiếm 680×302 px, sát mép trái) chắn ngang vạch vàng đôi, đầu xe cách vỉa hè phải chỉ một khoảng rất hẹp. Người đi bộ đứng ngay trước chữ "CARLA" và bánh sau bên trái, hoàn toàn không bị che khuất. Không thấy bất kỳ ô tô hay người đi bộ nào khác dù metadata ghi nhận 36 actor.
- Nhận xét nhãn: Chỉ có `bus #1` (680×302 px, `vis=0.978`) và `person #3` (52×146 px, `vis=1.000`) hiện diện; 21 `car` và 13 `person` đều `vis=0.0`. Mask và box khớp tốt; lưu ý hộp box của `person #3` nằm hoàn toàn bên trong diện tích box `bus #1` (chồng lấn mạnh nhưng đều rõ nét nên cần giữ cả hai). Không có vật thể thiếu nhãn.
- Cần cải thiện kịch bản: Tăng khoảng cách camera–xe buýt để mở rộng tầm nhìn hai bên đường, tạo không gian cho các xe khác và người đi bộ thứ hai lọt vào khung hình; giảm độ sáng chung của cảnh đêm.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Lặp lại đoạn đường tường đá cao bên phải (cùng tuyến với #02, #04). Độ tối và lớp sương nhẹ ở hậu cảnh khá sát kịch bản S-01, nhưng đèn pha xe buýt chiếu thẳng một quầng sáng trắng gắt vào tường đá sát mũi xe nhìn thiếu tự nhiên vì xe nằm vuông góc sát tường. Đuôi xe buýt trèo qua vạch liền trái; phía sau góc trái đuôi xe có một ô tô bật đèn pha đang ló mũi (`car #17`), dưới gầm đuôi xe có ánh đèn hậu đỏ của xe bị che khuất (`car #2`). Người đi bộ vẫn là cùng một mẫu nhân vật đi trước xe buýt; không thấy vệt mưa rơi.
- Nhận xét nhãn: Có 4 nhãn nhìn thấy: `bus #1` (533×216 px, `vis=0.989`) và `person #3` (36×113 px, `vis=1.000`) chuẩn xác, nên giữ. `car #17` (23×29 px, `410` px nhìn thấy, `vis=0.265`) ló góc đầu xe kèm đèn pha ngay sát đuôi trái xe buýt — kích thước hơi nhỏ nhưng vẫn nhận diện được đầu xe, có thể giữ làm ca che khuất khó (hoặc đánh dấu `occluded`). Ngược lại, `car #2` (80×6 px, `144` px, `vis=0.028`) chỉ là dải đen mảnh cao 6 px dưới gầm đuôi xe buýt, **cần lọc bỏ hoàn toàn**. Không sót vật thể nào.
- Cần cải thiện kịch bản: Tránh đặt xe buýt cắm mũi vuông góc sát tường chắn đá; đặt ngưỡng lọc hậu kỳ `min_visible >= 0.15` và `min_height >= 15 px` để loại bỏ các dải xe dưới gầm như `car #2`.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Lại trùng tuyến đường tường đá bên phải và lặp lại cả chiếc xe thể thao đỏ sẫm chạy ở phía bên phải giống ảnh #04 (chỉ khác góc tiến gần hơn). Ánh sáng chập tối (`luma=74.1`) và mặt đường phản chiếu ánh đèn tốt hơn nhiều frame sáng gắt, nhưng vẫn thiếu hạt mưa rơi. Xe buýt nằm chắn ngang toàn bộ lòng đường, đầu xe sát lề phải; người đi bộ áo nâu đi ngang trước khoảng giữa thân xe, lộ toàn thân.
- Nhận xét nhãn: Có 3 nhãn nhìn thấy: `bus #1` (615×263 px, `vis=0.987`), `person #3` (48×140 px, `vis=1.000`) và `car #14` (181×59 px, `vis=0.968`, xe con đỏ bị cắt nhẹ đuôi ở biên phải `x=960`). Còn 20 `car` và 10 `person` ẩn (`vis=0.0`). Mask và box cả 3 vật thể đều sát biên, rõ ràng, không sót đối tượng; nên giữ cả 3 nhãn (lưu ý `car #14` là trường hợp `truncated`).
- Cần cải thiện kịch bản: Giảm tần suất lấy mẫu lặp lại trên cùng một đoạn đường cong có tường đá ở Town03 bằng cách rải điểm spawn theo khoảng cách địa lý tối thiểu giữa các frame và đa dạng hóa bản đồ (thêm Town01, Town05, Town10HD).

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tiếp tục là cùng tuyến đường tường đá cao bên phải và tường gạch nâu bên trái (lặp bối cảnh lần thứ 4 cùng #02, #04, #13, #14). Độ sáng trung bình, mặt đường ướt bóng kéo vệt đèn nhưng không thấy mưa rơi. Xe buýt đỗ ngang chiếm gần trọn đường, mũi xe sát lề phải; người đi bộ bước đến gần sát bánh trước xe buýt, phần thân tối hơi hòa vào bánh xe đen. Dù metadata ghi tới 43 actor (cao nhất lô), ngoài thực tế trong ảnh lại hoàn toàn vắng bóng mọi xe cộ và người khác.
- Nhận xét nhãn: Chỉ có `bus #1` (564×230 px, `vis=0.981`) và `person #3` (38×122 px, `vis=0.999`) nhìn thấy; toàn bộ 30 `car` và 11 `person` còn lại đều `vis=0.0`. Mask và box chuẩn xác, không bị sót nhãn; nên giữ cả 2 nhãn nhưng khung hình gần như trùng lặp về bố cục so với các frame cùng tuyến đường.
- Cần cải thiện kịch bản: Loại bỏ việc sinh nhiều frame trên cùng đoạn đường tường đá; tập trung spawn xe tự do trong vùng tầm nhìn phía trước camera (`FOV 90°`) để tận dụng 40 xe/20 người thay vì để tất cả bị che hoặc nằm ngoài khung hình.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Khu phố dân cư có ghế đá, thùng rác và hàng rào cây xanh trên vỉa hè bên phải. Đây là một trong **rất ít frame (chỉ 2/30 ảnh) có người đi bộ thứ hai hiển thị**: một phụ nữ mặc áo xanh lá đứng trên vỉa hè bên phải (`person #7`), giúp cảnh đa dạng và chân thực hơn. Tuy nhiên, đầu xe buýt tiến rất sát lề vỉa hè ngay bên cạnh người này, còn người đi bộ chính (`person #3`) vẫn đi ngay trước bánh trước xe buýt (cả hai đều lộ 100%, không ai bị xe buýt che khuất một phần như kỳ vọng). Mặt đường bóng nhẹ, không thấy hạt mưa rơi và không có ô tô nào khác.
- Nhận xét nhãn: Có 3 nhãn nhìn thấy: `bus #1` (629×271 px, `vis=0.978`), `person #3` (48×145 px, `vis=0.999`) và `person #7` (53×187 px, `vis=1.000`). Mask và box đều rất gọn, sát từng người; chỉ lưu ý box `bus #1` có cạnh phải chạm nhẹ/chồng mép đầu box `person #7` do phần gương chiếu hậu nhô ra. Không sót vật thể nào; nên giữ đủ cả 3 nhãn.
- Cần cải thiện kịch bản: Bố trí thêm người đi bộ thứ hai ở trạng thái đang bước từ **phía sau đầu/đuôi xe buýt** ra lòng đường (visibility 0.3–0.7) thay vì đứng yên trên vỉa hè lộ 100%, và bổ sung thêm ô tô lưu thông để cân bằng 3 lớp.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường phố cạnh tường gạch thấp bên phải và khung cầu thép màu cam/vàng mờ xa bên trái (tương đồng bối cảnh với ảnh #11). Mặt đường có vệt loang ướt bóng nhưng không thấy hạt mưa; ánh sáng chập tối ổn định. Xe buýt đặt gần camera (656×298 px) chắn vuông góc vạch vàng đôi, đuôi xe lấn sang làn ngược chiều. Người đi bộ áo nâu đi gần bánh sau bên trái, không bị che khuất. Toàn bộ metadata chỉ có 3 actor (1 bus, 1 person, 1 car ẩn) — đường phố hoàn toàn trống vắng, chưa đạt mật độ S-01.
- Nhận xét nhãn: Hiển thị `bus #1` (656×298 px, `vis=0.984`) và `person #3` (53×148 px, `vis=1.000`), duy nhất 1 `car` có `vis=0.0`. Mask và bounding box khớp rất chính xác với đường viền đối tượng, không thiếu nhãn; nên giữ cả 2 nhãn nhưng ảnh thiếu yếu tố che khuất và mật độ thấp.
- Cần cải thiện kịch bản: Tăng mật độ giao thông quanh khu vực ego, thay đổi hướng xe buýt (cho xe chạy/đỗ theo chiều làn đường hoặc xoay chéo) và thay đổi model nhân vật người đi bộ (thêm trẻ em, người cầm ô/mặc áo mưa).

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đoạn đường thẳng có mũi tên rẽ trên mặt đường và hàng rào gỗ trắng thấp bên phải. Độ sáng tương đối cao (`luma=96.9`), ánh đèn hắt mạnh lên thân xe trắng và mặt đường ướt nhưng không có vệt mưa rơi. Xe buýt spawn rất gần camera (chiếm tới 726×292 px, gần kín chiều ngang khung hình) và nằm vuông góc sát hàng rào trắng bên phải, khiến xe trông như bị đặt ngang bất thường giữa phố. Người đi bộ đi ngay giữa khoảng hai bánh xe phía trước thân xe buýt; không thấy bất kỳ ô tô hay người nào khác dù metadata có 28 actor.
- Nhận xét nhãn: Chỉ có `bus #1` (726×292 px, `vis=0.986`) và `person #3` (52×163 px, `vis=1.000`) hiển thị; 14 `car` và 12 `person` còn lại đều `vis=0.0`. Box và mask rất sắc nét, bám sát chi tiết, không có đối tượng bị sót nhãn; nên giữ 2 nhãn này.
- Cần cải thiện kịch bản: Giữ khoảng cách spawn xe buýt trong đúng dải 10–14 m (tránh quá gần như frame này khiến xe chiếm > 75% bề rộng khung hình và che mất toàn bộ hậu cảnh giao thông); bổ sung mưa rơi rõ rệt.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư đô thị có dãy nhà gạch cổ và hệ thống đèn giao thông đỏ ở hai bên (đèn xanh phía sau xuyên nhẹ qua kính cửa sổ xe buýt). Ánh sáng chập tối (`luma=72.7`) khá chân thực và cân bằng, mặt đường ướt phản xạ đèn tốt nhưng vẫn thiếu các vệt mưa rơi. Xe buýt nằm chắn vuông góc giữa ngã tư; người đi bộ `person #3` ở tư thế nhìn nghiêng hẹp (bề rộng chỉ 27 px) đứng giữa trước thân xe. Ngã tư hoàn toàn không có xe khác lưu thông dù có đèn tín hiệu (chỉ 6 actor trong metadata).
- Nhận xét nhãn: Có 2 nhãn nhìn thấy: `bus #1` (582×237 px, `vis=0.988`) và `person #3` (27×126 px, `vis=1.000`); 4 `car` khác bị ẩn (`vis=0.0`). Mask của `bus #1` bao phủ liền mạch cả phần kính cửa sổ trong suốt, box của `person #3` mảnh và rất sát cơ thể. Không có vật thể bị thiếu nhãn; nên giữ cả 2 nhãn.
- Cần cải thiện kịch bản: Thêm xe đang dừng chờ đèn đỏ ở các nhánh ngã tư và người đi bộ đứng chờ tại vạch sang đường để bối cảnh ngã tư sống động và sát mật độ S-01 hơn; bật thêm đèn pha/đèn xi-nhan cho xe buýt.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Tuyến đường chạy bên dưới gầm cầu vượt thép vàng có trụ bê tông tròn lớn ở vỉa hè bên phải. **Ánh sáng gầm cầu sáng bất thường** (`luma=90.9`) và mặt đường dưới mái cầu vượt rộng lại vẫn bóng ướt đều như ngoài trời mưa. Mũi xe buýt và gương chiếu hậu đặt sát rạt vào cột trụ bê tông bên phải (có cảm giác sắp va/chạm cột), thân xe chắn ngang toàn bộ hai làn vạch vàng đôi. Người đi bộ áo nâu đi trước mũi xe buýt, lộ 100%; không có ô tô hay người nào khác thấy được.
- Nhận xét nhãn: Hiển thị `bus #1` (594×258 px, `vis=0.986`) và `person #3` (41×128 px, `vis=1.000`); 9 `car` và 5 `person` khác có `vis=0.0`. Mask và box bám khít, gương phải xe buýt sát mép trụ cầu vẫn tách chính xác; không thiếu nhãn nào. Có thể giữ nhãn nhưng bối cảnh bị lặp gần giống với ảnh #26.
- Cần cải thiện kịch bản: Tránh spawn xe buýt vuông góc sát chân cột cầu vượt; kiểm tra khoảng trống ngang tối thiểu ở hai đầu xe buýt (≥ 1,5 m so với cột/tường) và hạn chế sinh nhiều frame cùng khu vực gầm cầu.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư rộng có cầu thép vàng phía xa (cùng cụm ngã tư với ảnh #03). Điểm nổi bật là có một xe sedan xanh đen (Tesla Model 3, `car #4`) bật đèn pha sáng đang ló nửa thân trước từ phía sau đuôi xe buýt bên trái — đây là **ca che khuất một phần rất tốt và thực tế** cho lớp `car`. Tuy nhiên người đi bộ chính vẫn đi phía trước đuôi xe buýt (không bị che), mặt đường vẫn thiếu hạt mưa rơi và tổng thể cảnh sáng hơn mức đêm mưa chuẩn.
- Nhận xét nhãn: Có 4 nhãn hiển thị: `bus #1` (687×271 px, `vis=0.985`), `person #3` (54×154 px, `vis=1.000`) và `car #4` (129×77 px, `vis=0.580`, lộ rõ đầu xe và đèn pha sau đuôi xe buýt) đều có mask/box rất chuẩn, **rất nên giữ làm dữ liệu huấn luyện** (nhất là `car #4` cho bài toán che khuất). Riêng `car #2` chỉ là một **đốm siêu nhỏ 6×2 px** (`9` pixel, `vis=0.001`) kẹt giữa chân người đi bộ và bánh sau xe buýt — hoàn toàn vô hình bằng mắt thường, **bắt buộc phải lọc bỏ**. Không có đối tượng bị sót nhãn.
- Cần cải thiện kịch bản: Nhân rộng kiểu bố trí xe ló nửa thân như `car #4` cho cả lớp `person` (người đi bộ bước từ sau mũi/đuôi xe buýt với `vis` 0.3–0.7), đồng thời lọc tự động mọi nhãn nhỏ hơn `min_area` (ví dụ 400 px²) hoặc `vis < 0.15`.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: **Bối cảnh bên trong đường hầm** (tương tự ảnh #08 nhưng ở đoạn dốc/cửa hầm tường nghiêng). Xuất hiện lỗi bố trí nghiêm trọng: phần đuôi xe buýt bị tường nghiêng bên trái che khuất/cắm sát vào góc tường, còn mũi và gương phải xe buýt sát tường gạch men bên phải — xe gần như mắc kẹt ngang lòng hầm. Mặt đường trong hầm vẫn bóng ướt không hợp lý với kịch bản mưa ngoài trời; người đi bộ áo nâu băng ngang ngay trước bánh trước trong không gian hầm vốn cấm người đi bộ. Không có xe khác nhìn thấy.
- Nhận xét nhãn: Có 2 nhãn hiển thị: `bus #1` (552×249 px, `vis=0.862`, mask cắt sắc nét dọc theo mép tường hầm nghiêng bên trái nhưng hộp chữ nhật vẫn chứa phần góc tam giác nền tường dưới-trái) và `person #3` (44×137 px, `vis=1.000`). 14 `car` và 5 `person` khác có `vis=0.0`. Không thiếu nhãn, nhưng ảnh sai miền kịch bản (trong hầm, người đi bộ trong hầm) nên **nên loại hoặc đánh dấu ngoài kịch bản S-01**.
- Cần cải thiện kịch bản: Lọc bỏ toàn bộ các waypoint thuộc khu vực hầm chui/đường có mái che khi sinh dữ liệu kịch bản đêm mưa và băng qua đường; không spawn người đi bộ trong hầm xe cơ giới.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đường phố ngay cạnh tuyến đường sắt trên cao khung thép vàng (cùng khu vực với #20, #26). Đây là **ảnh sáng nhất trong cả lô (`luma=114.0`)**: độ sáng đồng đều đến mức trông giống ban ngày trời âm u thay vì chập tối mặt trời −8°, hoàn toàn mất không khí đêm mưa của S-01. Mặt đường chỉ hơi phản xạ nhẹ, không thấy hạt mưa hay sương mù. Xe buýt đặt vuông góc sát cửa hàng bên phải; người đi bộ vẫn là cùng một nhân vật áo nâu đi giữa thân xe. Metadata chỉ có 3 actor, phố hoàn toàn vắng tanh.
- Nhận xét nhãn: Hiển thị `bus #1` (683×282 px, `vis=0.984`) và `person #3` (49×153 px, `vis=1.000`); duy nhất 1 `car` ẩn (`vis=0.0`). Mask và box rất gọn gàng, bám sát vật thể, không thiếu nhãn nào. Dù nhãn sạch nhưng ánh sáng sai lệch lớn so với mục tiêu S-01.
- Cần cải thiện kịch bản: Kiểm tra lại nguồn sáng đèn đường/auto-exposure của camera trong CARLA (`enable_postprocess_effects`, `exposure_mode=manual` hoặc giảm `exposure_compensation`) để ảnh đêm không bị đẩy sáng lên như ban ngày; tăng số phương tiện trên đường.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: **Lỗi nghiêm trọng nhất cả lô**: trong hầm chui đường cong, một **cột trụ bê tông khổng lồ nằm giữa làn đường cắt đôi thân xe buýt** (phần đuôi xe lòi bên trái trụ, phần đầu xe bên phải trụ — lỗi xuyên vật thể nặng, hoàn toàn bất khả thi trong thực tế). Ánh sáng rất tối (`luma=51.2`), và đặc biệt người đi bộ `person #3` đứng ngay trước mặt tối đen của cột trụ bê tông nên gần như **tàng hình bằng mắt thường** nếu không xem ảnh overlay. Sai cả về vật lý lẫn bối cảnh S-01 (trong hầm thay vì đường mưa ngoài trời).
- Nhận xét nhãn: `bus #1` (628×274 px, `vis=0.660`) có mask bị tách làm 2 mảnh rời nhau hai bên cột bê tông nhưng gom chung trong 1 bounding box lớn chứa toàn bộ cột trụ ở giữa. `person #3` (53×150 px, `vis=1.000`) được gán `vis=1.00` dù thực tế gần như hòa đen vào nền trụ bê tông (độ tương phản cực thấp, rất dễ gây nhầm lẫn/khó học nếu không có kiểm soát độ sáng). 1 `car` ẩn (`vis=0.0`). Không sót nhãn, nhưng **bắt buộc loại bỏ ảnh này khỏi tập dữ liệu** do lỗi xe đâm xuyên trụ hầm.
- Cần cải thiện kịch bản: Cấm spawn trong hầm và bắt buộc bật kiểm tra va chạm 3D (`bounding box collision` với toàn bộ static mesh như cột trụ, cây cối, tường) trước khi chụp; bổ sung chỉ số kiểm tra độ tương phản cục bộ cho `person` ở cảnh đêm.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ngã tư có **vạch kẻ sang đường cho người đi bộ (zebra crosswalk)** và ánh sáng ban đêm rất tối (`luma=39.6`), kèm lớp sương nhẹ — bối cảnh và ánh sáng này bám khá sát tinh thần "đêm mưa, người băng qua đường" của S-01 (chỉ còn thiếu vệt mưa rơi). Tuy nhiên xe buýt lại đỗ chắn ngang ngay trên vạch sang đường, còn người đi bộ mặc đồ nâu tối đi sát thân xe khiến khó quan sát ở nền tối. Phía bên phải mũi xe buýt có một xe con màu đỏ bật đèn pha đang ló phần đầu (`car #6`), tạo tình huống thực tế tốt.
- Nhận xét nhãn: Có 4 nhãn nhìn thấy: `bus #1` (547×248 px, `vis=0.987`), `person #3` (33×117 px, `vis=1.000`, tuy tối nhưng vẫn thấy dáng đi trên vạch kẻ) và `car #6` (57×36 px, `vis=0.457`, lộ rõ đầu xe đỏ + bánh trước + đèn pha bên phải mũi xe buýt) đều hợp lệ và **nên giữ lại** (đặc biệt tốt cho bài toán ban đêm và che khuất). Ngược lại, `car #2` chỉ là **1 chấm nhỏ 3×3 px** (`7` pixel, `vis=0.002`) ở mép gầm trước bánh sau xe buýt — hoàn toàn là nhiễu, **cần lọc bỏ**. Không thiếu nhãn nào.
- Cần cải thiện kịch bản: Ưu tiên spawn sự kiện tại các vị trí có vạch sang đường như frame này, tăng nhẹ ánh sáng đèn đường/đèn pha để người đi bộ không quá chìm vào bóng tối, và lọc bỏ mọi nhãn rác có `vis < 0.15` hoặc diện tích `< 400 px²`.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới gầm cầu vượt thép vàng, **bối cảnh gần như trùng lặp với ảnh #20** (cùng trụ đá, vỉa hè gạch đỏ bên phải và đường hầm dầm vàng sâu phía trái). Độ sáng tổng thể vẫn khá cao (`luma=97.6`), không mang cảm giác đêm mưa và không thấy hạt mưa rơi. Xe buýt đặt chắn ngang hai làn đường, người đi bộ áo nâu đi trước giữa thân xe, lộ hoàn toàn. Xa tít cuối đoạn gầm cầu bên trái có một chấm xe nhỏ rất khó thấy.
- Nhận xét nhãn: `bus #1` (654×279 px, `vis=0.987`) và `person #3` (48×146 px, `vis=1.000`) có mask/box sát vật, hợp lệ. Riêng `car #4` ở xa tít phía sau bên trái có kích thước chỉ **9×4 px** (`27` pixel, diện tích `36 px²`) dù `vis=1.000` (không bị che nhưng quá xa và mờ thành một vệt xám nhỏ không thể nhận diện là ô tô). **Cần lọc bỏ `car #4`** theo ngưỡng diện tích tối thiểu (`min_area_px2`, ví dụ ≥ 300–400 px² tương đương 20×20 px) vì chỉ lọc theo `visibility` sẽ không bắt được ca này. Không sót vật thể nào.
- Cần cải thiện kịch bản: Kết hợp đồng thời hai ngưỡng lọc nhãn (`min_area` và `min_visible`), giảm lặp bối cảnh gầm cầu (đã xuất hiện ở #20, #23, #26), và điều chỉnh độ sáng môi trường về đúng mức chập tối −8°.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: **Ảnh tối nhất toàn lô (`luma=30.8`)** tại cửa hầm/đoạn tường chắn hẹp với tường tối đen bên trái và tường đá bên phải. Phần đuôi xe buýt bị cắt/chìm thẳng vào bức tường bên trái (lỗi xuyên/chèn vật thể do lòng đường quá hẹp để đặt xe buýt xoay ngang 90°). Đặc biệt nguy hiểm về mặt chất lượng dữ liệu là `person #3` đứng sát mép tường tối đen ngay trước bánh sau màu đen của xe buýt: chỉ thấy lờ mờ đôi giày dưới quầng đèn phản chiếu mặt đường, còn thân và đầu gần như hòa lẫn hoàn toàn vào bóng tối. Không có mưa rơi và không có phương tiện nào khác.
- Nhận xét nhãn: `bus #1` (492×243 px, `vis=0.797`) bị tường trái che mất khoảng 20% đuôi xe; mask cắt sát mép tường. `person #3` (29×131 px, `vis=1.000`) dù có `vis=1.00` về mặt hình học 3D nhưng thực tế trên ảnh RGB cực kỳ khó nhìn vì thiếu sáng nghiêm trọng. 6 `car` và 6 `person` khác có `vis=0.0`. Không thiếu nhãn nào, nhưng **nên loại khung hình này** vì lỗi đuôi xe buýt cắm vào tường và độ tối cực đoan khiến người đi bộ gần như mất đặc trưng.
- Cần cải thiện kịch bản: Cấm spawn tại cửa hầm/lòng đường hẹp dưới 10 m, kiểm tra va chạm 3D ở đuôi và mũi xe buýt, đồng thời bật đèn pha xe ego đủ sáng hoặc thêm đèn đường tại các đoạn tối để đối tượng còn nhìn thấy đặc trưng.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Lặp lại đoạn đường trước tòa chung cư cong màu be bên phải giống ảnh #12, độ sáng vẫn khá cao (`luma=96.0`) chưa đúng cảm giác đêm mưa. Điểm cộng là đây là frame thứ 2 (cùng #16) xuất hiện **người đi bộ thứ hai** (`person #29` mặc áo sơ mi kẻ caro đứng trên vỉa hè xa bên phải), giúp có thêm hình mẫu trang phục khác ngoài bộ đồ nâu. Tuy nhiên xe buýt vẫn chắn vuông góc sát vỉa hè, cả `person #3` (đi trước bánh trước xe buýt) lẫn `person #29` đều lộ toàn thân không bị xe che khuất, và hoàn toàn thiếu xe con trong khung hình dù metadata có 38 actor.
- Nhận xét nhãn: Hiển thị 3 nhãn: `bus #1` (670×274 px, `vis=0.980`), `person #3` (53×152 px, `vis=1.000`) và `person #29` (40×92 px, `vis=0.999`). Tất cả mask và box đều rất khít, đúng lớp, không có vật thể bị bỏ sót. Cả 3 nhãn đều sạch và nên giữ lại.
- Cần cải thiện kịch bản: Tăng tỷ lệ các frame có từ 2–5 người đi bộ với nhiều ngoại hình khác nhau (như `person #29`), đặc biệt cho người bước từ sau xe buýt ra đường; giảm lặp điểm chụp trước cùng tòa nhà chung cư.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có cột đèn giao thông bật đèn xanh ở phía xa bên trái và cột đèn trắng ngay sát mũi xe buýt bên phải. Xe buýt đặt vuông góc chặn ngang hai làn đường, đuôi xe lấn sát mép dải phân cách trái, đầu và gương chiếu hậu suýt chạm cột đèn phải — vị trí đỗ thiếu thực tế. Người đi bộ áo nâu đi ngay trước bánh sau xe buýt, lộ toàn thân; mặt đường có vệt bóng đèn ướt nhưng vẫn không thấy hạt mưa rơi hay sương rõ rệt. Không có xe con nào hiển thị dù ở ngã tư.
- Nhận xét nhãn: Có 2 nhãn nhìn thấy: `bus #1` (598×245 px, `vis=0.982`) và `person #3` (40×131 px, `vis=1.000`); 8 `car` và 2 `person` khác có `vis=0.0`. Mask và box ôm sát từng vật thể, không bị sót hay lệch nhãn; nên giữ cả 2 nhãn.
- Cần cải thiện kịch bản: Điều chỉnh khoảng cách an toàn so với cột đèn/dải phân cách khi spawn xe buýt, xoay xe theo góc rẽ tự nhiên tại ngã tư và thêm xe cộ lưu thông theo tín hiệu đèn xanh ở hướng vuông góc.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Tiếp tục lặp lại đoạn đường tường đá cao bên phải (lần thứ 6 cùng #02, #04, #13, #14, #15). Đèn pha xe buýt chiếu một vùng trắng chói thẳng vào tường đá sát mũi xe nhìn rất gượng (tương tự #13) vì xe bị đặt vuông góc sát tường. Người đi bộ mặc bộ đồ nâu đi ngay trước bánh trước xe buýt, lộ hoàn toàn; dưới gầm đuôi xe buýt lộ khe bánh/gầm của chiếc xe con phía sau. Độ sáng trung bình, có sương mờ rất nhẹ phía xa nhưng vẫn không thấy vệt mưa rơi; đường vắng dù metadata ghi nhận 37 actor.
- Nhận xét nhãn: Có 3 nhãn nhìn thấy: `bus #1` (539×226 px, `vis=0.985`) và `person #3` (38×117 px, `vis=1.000`) chuẩn xác, nên giữ. Riêng `car #2` nằm khuất dưới gầm đuôi xe buýt chỉ có kích thước **81×11 px** (`428` px nhìn thấy, `vis=0.094`), thực chất chỉ là dải đen mảnh của gầm/lốp xe sát mặt đường — **nên lọc bỏ** vì quá thấp và bị che trên 90%. 25 `car` và 9 `person` khác ẩn (`vis=0.0`). Không sót nhãn nào.
- Cần cải thiện kịch bản: Ngưng lặp bối cảnh đoạn đường tường đá; kiểm tra hướng làn đường để xe buýt không chiếu đèn vuông góc vào tường; áp dụng bộ lọc loại nhãn `vis < 0.15` để loại dứt điểm các mảnh xe con dưới gầm như `car #2`.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Bố trí xe buýt cứng nhắc (~90° ngang đường) gây lỗi xuyên vật thể và lặp bố cục đơn điệu:** Toàn bộ 30/30 ảnh đều dùng đúng một mẫu xe buýt Mitsubishi Fuso Rosa màu trắng hướng mũi sang phải, đặt gần như vuông góc cắt ngang đường cách camera ~10–12 m. Do không kiểm tra va chạm 3D và bề rộng đường, nhiều frame bị lỗi vật lý nặng như cây đâm xuyên thân xe (#02), cột trụ hầm cắt đôi xe (#24), đuôi xe cắm vào tường hầm (#22, #27), mũi xe đâm bồn hoa (#05) hoặc leo vỉa hè/dải phân cách (#04, #07, #09, #10, #13, #29, #30).
  2. **Thiếu hoàn toàn tính đa dạng về người đi bộ, mật độ giao thông và bản chất kịch bản che khuất:** Trong cả 30/30 ảnh, người đi bộ chính (`person #3`) đều là **cùng một mẫu nhân vật mặc đồ nâu** và luôn đi **phía trước** thân xe buýt (`vis ≈ 1.00`), hoàn toàn không có frame nào thể hiện người đi bộ bị xe buýt che một phần hoặc bất ngờ bước ra từ sau xe buýt. Dù kịch bản đặt tối đa 40 xe và 20 người, thực tế 18/30 ảnh chỉ thấy đúng 2 vật thể (`bus #1` + `person #3`), chỉ 5 ảnh thấy ô tô rõ ràng (#04, #07, #14, #21, #25) và chỉ 2 ảnh có người đi bộ thứ hai (#16, #28); hầu hết actor còn lại bị chính xe buýt chắn kín (`vis=0.0`) hoặc nằm ngoài tầm nhìn.
  3. **Thời tiết, ánh sáng và bối cảnh chưa đạt chuẩn S-01 kèm nhãn nhiễu ở vật thể bị che/quá nhỏ:** Dù đặt mưa 42, toàn bộ 30 ảnh đều **không thấy hạt mưa hay vệt mưa rơi** mà chỉ có độ bóng mặt đường ướt (thậm chí bóng ướt ngay bên trong hầm chui có mái che ở #08, #22, #24). Ánh sáng chập tối (−8°) rất thất thường: quá sáng như ban ngày ở #08, #09, #12, #23, #26 (`luma` 98–114) nhưng quá tối đến mức người đi bộ gần như biến mất ở #24, #27 (`luma` 31–51). Bối cảnh Town03 lặp lại dày đặc (6 ảnh cùng đường tường đá, 4 ảnh trong hầm, 3 ảnh gầm cầu vượt). Về nhãn, dù mask CARLA bám rất sát, có nhiều nhãn `car` siêu nhỏ hoặc bị che > 90% dưới gầm xe buýt cần lọc bỏ: `car #4` 77×5 px `vis=0.012` (#05), `car #2` 38×9 px `vis=0.031` (#08), `car #2` 80×6 px `vis=0.028` (#13), `car #2` 6×2 px `vis=0.001` (#21), `car #2` 3×3 px `vis=0.002` (#25), `car #4` 9×4 px `vis=1.000` quá xa (#26), `car #2` 81×11 px `vis=0.094` (#30), và ca biên `car #7` 82×18 px `vis=0.183` (#07).
- Tình huống còn thiếu:
  - **Người đi bộ (đặc biệt trẻ em) bị che khuất một phần (visibility 0.25–0.75) khi bất ngờ bước ra từ sau mũi hoặc đuôi xe buýt đang đỗ sát lề đường** — ca nguy hiểm cốt lõi nhất của bài toán ADAS nhưng vắng bóng hoàn toàn trong 30 ảnh.
  - **Đa dạng góc nhìn và loại phương tiện:** Xe buýt đỗ song song lề đường, xe buýt quay đầu/rẽ góc 20°–60°, xe buýt hướng từ phải sang trái, nhiều mẫu xe buýt/xe khách khác màu; xe máy, xe đạp và người lái xe hai bánh (rất phổ biến tại Việt Nam).
  - **Đa dạng người đi bộ:** Trẻ em (vóc dáng thấp dễ bị đầu xe che khuất), người già, nhóm 2–5 người băng qua cùng lúc, người cầm ô hoặc mặc áo mưa vào đêm mưa.
  - **Thời tiết và điều kiện thị giác khắc nghiệt thực sự:** Mưa to có vệt mưa rơi và giọt nước/vệt gạt mưa trên kính lái, phản xạ đèn pha chói trên đường ướt, sương mù dày làm giảm tầm nhìn xa, ngược sáng hoàng hôn/đèn pha xe ngược chiều.
  - **Bối cảnh đường phố Việt Nam và mật độ giờ cao điểm:** Ngõ hẹp có xe đỗ hai bên, đường phố đông đúc giờ tan tầm nhiều làn hỗn hợp (xe buýt, ô tô con, xe tải nhỏ, xe máy và người đi bộ chen chúc).
- Đề xuất kịch bản cho lần chạy sau:
  - **Bản đồ và vị trí spawn:** Chạy trên nhiều bản đồ (`Town01`, `Town02`, `Town03`, `Town05`, `Town10HD`) với nhiều `seed` khác nhau; bắt buộc lọc bỏ mọi điểm trong hầm chui/gầm cầu kín, áp dụng khoảng cách địa lý tối thiểu ≥ 40 m giữa các frame để tránh trùng cảnh, và bật kiểm tra va chạm 3D + khoảng trống lề đường trước khi chụp.
  - **Bố trí xe buýt và người đi bộ đúng bản chất che khuất:** Chuyển xe buýt sang các thế thực tế (đỗ song song sát lề, lệch góc 15°–45°, hướng trái/phải ngẫu nhiên, thay đổi khoảng cách 8–18 m và đa dạng màu/loại xe buýt). Randomize toàn bộ catalog blueprint `walker.pedestrian.*` (gồm cả trẻ em và nhiều màu trang phục), đặt 50% kịch bản có người bước ra từ **phía sau mũi/đuôi xe buýt** với độ che khuất mục tiêu `0.30 ≤ visibility ≤ 0.80`, và cho 2–5 người xuất hiện trong vùng nhìn gần.
  - **Mật độ giao thông cục bộ:** Spawn trực tiếp 4–10 phương tiện (ô tô con, xe tải nhỏ, xe van, xe hai bánh) trong bán kính 15–50 m phía trước camera theo đúng chiều làn đường để khung hình thực sự có giao thông chứ không bị xe buýt che sạch.
  - **Thời tiết và camera:** Tăng cường độ mưa (`precipitation = 65–85`, `precipitation_deposits = 60–80`, `wetness = 70–90`), bổ sung hiệu ứng vệt mưa/giọt nước post-process, tách riêng nhóm sương mù dày (`fog_density = 45–70`, `fog_distance = 10–25`), điều chỉnh `sun_altitude_angle` thành dải (`−12°` đến `−4°` cho chập tối/đêm, `+5°` đến `+15°` hướng đối diện camera cho ngược sáng) và khóa dải `exposure` hợp lý để tránh ảnh quá sáng (#23) hoặc quá tối mất đặc trưng (#24, #27).
  - **Hậu xử lý lọc nhãn tự động sau khi xuất:** Áp dụng đồng thời ngưỡng diện tích tối thiểu (`min_area_px2 = 400` ở độ phân giải 960×540, tương đương 20×20 px, giúp loại `car #4` 9×4 px ở #26) và ngưỡng hiển thị tối thiểu (`min_visible = 0.15–0.20` cho các lớp `person`, `car`, `bus`, giúp loại sạch các mảnh gầm xe 3–11 px ở #05, #08, #13, #21, #25, #30), đồng thời gắn cờ `occluded=1` khi `visibility < 0.85` và kiểm tra độ tương phản cục bộ ở ảnh đêm.
