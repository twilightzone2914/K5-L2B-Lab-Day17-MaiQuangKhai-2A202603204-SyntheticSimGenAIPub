# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Bầu trời xám tối đúng tầm chập tối (`sun -8°`), đèn pha ego và đèn đường chiếu khá sáng lên mặt đường ẩm phản chiếu nhẹ nhưng **không thấy hạt mưa rơi** (Mưa 42 chưa rõ) và sương 12 gần như không nhận ra. Xe buýt Fuso Rosa (`bus #1`) nằm chắn ngang toàn bộ lòng đường, bánh trước bên phải trông hơi lơ lửng/hẫng bóng so với mặt đường; `person #3` (đồng phục màu be) đang bước sang trái ngay trước mặt xe buýt chứ chưa phải tình huống ló ra từ sau xe. Không thấy xe con hay người đi bộ nào khác trong khung hình dù S-01 yêu cầu có xe con phía trước và tối đa 40 xe.
- Nhận xét nhãn: `bus #1` (`vis=0.986`, `579×242 px`) và `person #3` (`vis=1.0`, `42×128 px`) có mask và bounding box ôm rất sát vật (bao gồm cả gương chiếu hậu xe buýt). Trong `objects.json` còn 14 đối tượng `car` đều có `vis=0.0` (`bbox_xywh=null`), không có vật thể nhìn thấy nào bị sót nhãn.
- Cần cải thiện kịch bản: Tăng cường hiệu ứng hạt mưa (`weather.rain` lên `65–75` kèm vệt mưa/bắn nước) và giảm cường độ đèn pha gắt; căn chỉnh hạ sát bánh xe buýt xuống mặt đường đúng vật lý; đưa thêm xe con vào tầm nhìn phía trước/sau và đặt người đi bộ xuất phát từ phía sau xe buýt để tạo ca che khuất.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Bối cảnh đoạn đường kẹp giữa vỉa hè trái và bức tường bê tông cao bên phải. **Lỗi phi thực tế nặng:** xe buýt đỗ chắn ngang lên cả vỉa hè bên trái và **đâm xuyên thẳng qua thân và tán cây xanh** (cây mọc xuyên giữa đuôi xe buýt), đầu xe sát tường phải. Mặt đường bóng ẩm nhưng thiếu vệt mưa rơi; `person #3` bước ngay trước đầu xe buýt bên phải. Hoàn toàn vắng bóng xe cộ khác (39/41 đối tượng trong `objects.json` bị che 100%).
- Nhận xét nhãn: Mask của `bus #1` (`vis=0.938`, `659×271 px`) tách chính xác phần thân cây và tán lá che phía trước xe (cắt đúng vùng bị cây che), box tổng bao quanh hợp lý; `person #3` (`vis=1.0`, `48×145 px`) bám sát chuẩn xác. Không sót nhãn vật thể nào nhìn thấy.
- Cần cải thiện kịch bản: Bổ sung kiểm tra va chạm/khoảng trống (`collision & clearance check`) khi spawn xe buýt để không xuyên qua cây và không leo lên vỉa hè; dịch vị trí xe buýt vào lòng đường và đặt thêm xe con trong tầm quan sát.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Bối cảnh ngã tư rộng với nhiều cột đèn giao thông và tòa nhà trắng phía sau. Bầu trời tối phù hợp chập tối, mặt đường ướt phản chiếu đèn đường nhưng hầu như không thấy hạt mưa rơi hay sương mù. Xe buýt đặt vuông góc giữa ngã tư (đuôi xe hơi hẫng nhẹ trên vạch vàng), `person #3` (vẫn là mẫu nhân vật đồng phục be) đi ngang chính giữa trước thân xe buýt. Ngã tư quá trống trải: không có bất kỳ xe con hay người đi bộ nào khác xuất hiện (5/7 đối tượng trong `objects.json` đều khuất).
- Nhận xét nhãn: `bus #1` (`vis=0.987`, `569×240 px`) và `person #3` (`vis=0.999`, `40×120 px`) có mask và box ôm khít, chính xác. Không có box thừa hay vật thể nhìn thấy bị thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mật độ xe lưu thông quanh ngã tư (thêm xe dừng chờ đèn hoặc rẽ) để đúng mật độ S-01; đa dạng hóa trang phục/dáng người đi bộ và đặt người chính di chuyển từ phía sau xe buýt bước ra thay vì đi ngang trước mặt xe.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Bối cảnh giao lộ trước bức tường bê tông và dãy nhà bên phải, có **1 xe con đỏ tối (`car #16`)** chạy ở nhánh đường phía xa bên phải có bật đèn pha, sát với yêu cầu có xe con hơn. Tuy nhiên xe buýt vẫn đặt chắn ngang đè qua vạch vàng và chồm lên vỉa hè trái ngay sát thân cây (tán lá che nhẹ góc trên trái xe buýt); `person #3` đang đi trên vỉa hè/mép trái trước đuôi xe buýt thay vì băng qua lòng đường. Mặt đường ẩm nhưng vẫn thiếu vệt mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.926`, `533×230 px`) có mask trừ đúng phần thân cây và tán lá che phía trước; `person #3` (`vis=1.0`, `44×123 px`) và `car #16` (`vis=1.0`, `129×39 px`) đều có mask và box ôm sát chuẩn xác. 34 đối tượng khác trong `objects.json` bị che 100%, không sót nhãn.
- Cần cải thiện kịch bản: Đưa `person #3` xuống lòng đường gần đầu/đuôi xe buýt để tạo ca băng qua đường nguy hiểm đúng S-01; tránh spawn xe buýt chồm lên vỉa hè trái sát cây và tăng hạt mưa rơi.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt nằm rất gần camera (`713×316 px`, gần hơn mức 10–12 m của S-01), bánh sau hơi hẫng trên mặt đường còn phần đầu chồm lên sát mép vỉa hè lát gạch bên phải gần bồn hoa. `person #3` đi ngang trước giữa xe buýt. Dưới gầm xe buýt có ánh đèn đỏ hắt xuống mặt đường từ một xe bị che gần như hoàn toàn phía sau (`car #4`). Hạt mưa rơi vẫn không thấy rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.987`) và `person #3` (`vis=0.999`, `46×156 px`) có mask và box rất sát. Riêng **`car #4` (`vis=0.012`, `bbox=[444, 295, 77, 5]`, 55 pixels)** chỉ là một dải mảnh cao `5 px` lộ dưới gầm xe buýt, mắt thường chỉ thấy ánh đèn hắt chứ không nhận diện được xe — **nên lọc bỏ** khỏi tập huấn luyện.
- Cần cải thiện kịch bản: Áp dụng ngưỡng lọc `min_visible >= 0.15` và chiều cao tối thiểu (`>= 15 px`) để loại bỏ nhãn mảnh gầm xe như `car #4`; giữ cự ly xe buýt 10–12 m đúng S-01 và không cho đầu xe chồm lên vỉa hè.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Bối cảnh giao lộ ban đêm cạnh nhà dân mái đỏ bên phải và bức tường bê tông bên trái. Đèn pha và đèn đường chiếu sáng rõ, mặt đường ẩm có vệt phản chiếu ở góc trái nhưng không thấy hạt mưa rơi. Xe buýt đặt chắn ngang lòng đường (bánh trước chạm mép lề phải), `person #3` (vẫn cùng mẫu nhân vật đồ be) bước đi trước thân xe buýt với bóng đổ khá gắt. Hoàn toàn thiếu xe con và người đi bộ khác trong khung hình (10/12 đối tượng trong `objects.json` đều khuất 100%).
- Nhận xét nhãn: `bus #1` (`vis=0.985`, `628×255 px`) và `person #3` (`vis=1.0`, `44×138 px`) có mask và box ôm khít chuẩn xác (tính cả gương chiếu hậu xe buýt). Không sót nhãn.
- Cần cải thiện kịch bản: Tăng `weather.rain` lên `60–75` và thêm `weather.fog` lên `25–35` để thấy rõ mưa đêm; thay đổi trang phục/nhân vật đi bộ cho đa dạng và bổ sung xe con lưu thông trong tầm nhìn camera.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Giao lộ trước tòa nhà gạch đỏ bên phải. Khung hình có thêm **1 xe con xanh đen (`car #12`)** đang chạy tới từ nhánh đường bên trái, và ánh đèn đỏ/trắng hắt dưới gầm xe buýt từ **`car #7`** bị che phía sau, khá sát kịch bản S-01. Tuy nhiên đuôi xe buýt đè qua vạch trắng lên hẳn lề đường bên trái, `person #3` đi ngang trước xe buýt, và vẫn chưa thấy hạt mưa rơi rõ rệt.
- Nhận xét nhãn: `bus #1` (`vis=0.986`), `person #3` (`vis=1.0`), và `car #12` (`vis=0.935`, `207×71 px`, chạm mép trái `x=0` nên cần bật `truncated`) có mask và box ôm sát chuẩn xác. Riêng **`car #7` (`vis=0.183`, `bbox=[428, 283, 82, 18]`, 885 px)** chỉ lộ một phần gầm dưới xe buýt — nằm ở ngưỡng ranh giới (nếu giữ làm ca che khuất nặng phải gắn `occluded`, nhưng với detector 2D thông thường có thể cân nhắc lọc nếu yêu cầu nhận diện được thân xe).
- Cần cải thiện kịch bản: Tránh để đuôi xe buýt trèo lên lề đường bên trái; đặt xe con phía sau (`car #7`) lệch sang một bên để lộ một phần đầu/đuôi xe thay vì chỉ lộ khe gầm; bổ sung người đi bộ phụ lấp ló sau xe buýt.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Bối cảnh **bên trong đường hầm** (tường gạch trắng sáng chói, trần bê tông, cột lớn bên trái) — **sai lệch với kịch bản "đêm mưa"** vì trong hầm không có mưa rơi và nguồn sáng đèn hầm phản chiếu lên tường trắng rất gắt. Xe buýt đặt chắn ngang lòng hầm (đuôi sát cột bê tông trái, đầu sát tường phải), `person #3` đứng trước phần đuôi xe buýt, và phía dưới gầm trái hắt ánh đèn đỏ từ `car #2` khuất sau xe. 18 đối tượng khác trong `objects.json` bị che hoàn toàn.
- Nhận xét nhãn: `bus #1` (`vis=0.986`, `606×260 px`) và `person #3` (`vis=1.0`, `49×138 px`) có mask và box chuẩn xác. Riêng **`car #2` (`vis=0.031`, `bbox=[240, 286, 38, 9]`, 185 pixels)** chỉ là vệt rất nhỏ lấp ló ngay sau chân `person #3` dưới gầm xe buýt — mắt thường không thể nhận ra là ô tô nên cần **lọc bỏ**.
- Cần cải thiện kịch bản: **Loại bỏ các điểm spawn trong đường hầm (`tunnel`)** khỏi kịch bản "đêm mưa" ngoài trời; lọc bỏ các box có `visibility < 0.15` hoặc `height < 15 px` như `car #2`.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Đường phố trước dãy nhà trắng nhiều cửa sổ và cục nóng điều hòa bên phải. Đèn pha xe ego chiếu sáng rõ mặt đường ẩm nhưng không thấy hạt mưa rơi hay sương mù. Xe buýt đặt chắn ngang đường với phần đầu chồm hẳn lên vỉa hè phải sát tòa nhà, bánh sau hơi hẫng nhẹ; `person #3` bước ngang về phía phải trước đầu xe buýt. Không thấy xe con hay người đi bộ nào khác (6/8 đối tượng trong `objects.json` đều khuất 100%).
- Nhận xét nhãn: `bus #1` (`vis=0.988`, `614×275 px`) và `person #3` (`vis=1.0`, `43×133 px`) có mask và box bám sát từng chi tiết (bao gồm gương chiếu hậu). Không sót nhãn.
- Cần cải thiện kịch bản: Điều chỉnh vị trí spawn xe buýt để đầu xe không lao lên vỉa hè; đặt thêm xe con phía trước hoặc làn đối diện và thêm người đi bộ ló ra sau xe buýt, đồng thời tăng hiệu ứng mưa rơi.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong có hàng rào/căn nhà bên phải và cây cối mờ sương nhẹ phía xa bên trái; góc dưới trái mặt đường có vệt texture/vết lốp hơi thô. Xe buýt đặt cắt ngang khúc cua, bánh trước phải sát mép cỏ bên phải và bánh sau hơi hẫng trên mặt đường; `person #3` đi ngang trước giữa xe buýt. Tổng cộng chỉ có 5 đối tượng trong `objects.json` (3 xe khác bị che khuất), hoàn toàn không thấy xe con nào trong khung hình, mưa rơi không rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.98`, `604×255 px`) và `person #3` (`vis=1.0`, `45×129 px`) có mask và box ôm khít, chuẩn xác. Không sót đối tượng nhìn thấy nào.
- Cần cải thiện kịch bản: Tránh đặt tình huống chắn ngang ở đoạn cua sát lề cỏ; bổ sung xe con chạy tới/đỗ trong tầm nhìn và người đi bộ thứ hai khuất sau xe buýt; tăng `weather.rain` để thấy rõ vệt mưa.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đoạn đường thẳng có tường gạch hai bên và cây lá vàng bên phải. Có thấy vài vệt mưa mờ rất nhẹ trên nền trời tối, mặt đường ẩm nhưng lộ rõ **hiện tượng lặp ô vuông texture (`texture tiling`)** trên mặt nhựa đường dưới ánh đèn pha. Xe buýt chắn ngang sát mép cỏ phải, `person #3` bước sang trái trước thân xe buýt. Chỉ có 3 đối tượng trong `objects.json` (1 đối tượng ẩn), không có xe con hay người khác, chưa đạt mật độ S-01.
- Nhận xét nhãn: `bus #1` (`vis=0.989`, `544×239 px`) và `person #3` (`vis=1.0`, `38×115 px`) có mask và box chính xác, không sót nhãn hay có box nhiễu.
- Cần cải thiện kịch bản: Giảm độ bóng/lặp texture nhân tạo trên mặt đường hoặc tăng hạt mưa rơi; tăng mật độ xe/người xung quanh vùng camera và đặt người chính bước từ phía sau xe buýt ra.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Đường phố trước tòa nhà cao tầng có ban công bên phải, mặt đường phía trước cũng lộ rõ các ô vuông texture lặp dưới ánh đèn pha. Xe buýt đặt khá gần (`680×302 px`), chắn ngang qua vạch vàng đôi, bánh trước bên phải sát mép lề đường. `person #3` đi ngang trước bánh sau xe buýt (ngay trên vạch vàng). Dù `objects.json` có tới 36 đối tượng, 34 xe/người khác đều bị che khuất hoặc nằm ngoài khung hình; không thấy mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.978`, `680×302 px`) và `person #3` (`vis=1.0`, `52×146 px`) có mask và box ôm khít chuẩn xác. Không sót đối tượng nào nhìn thấy.
- Cần cải thiện kịch bản: Đưa xe buýt ra đúng khoảng cách 10–12 m và xoay góc tự nhiên hơn; điều chỉnh spawn để các xe con trong tổng số 40 xe thực sự xuất hiện trong tầm quan sát và tăng hiệu ứng mưa đêm.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Bối cảnh giữa bức tường bê tông bên phải (có vệt đèn pha tròn rọi rất gắt lên tường) và vỉa hè/cây bên trái. Đầu xe buýt áp sát chân tường phải, bánh sau hơi hẫng trên mặt đường có mũi tên rẽ trái; `person #3` đi ngang trước đầu xe buýt. Điểm tích cực là có **1 xe con tối màu (`car #17`)** ló đầu và đèn pha ở phía sau đuôi xe buýt bên trái, cùng ánh đèn đỏ hắt dưới gầm đuôi xe buýt từ `car #2`. Mưa rơi vẫn rất mờ, hầu như chỉ thấy sương nhẹ ở đèn đường xa.
- Nhận xét nhãn: `bus #1` (`vis=0.989`), `person #3` (`vis=1.0`, `36×113 px`), và **`car #17` (`vis=0.265`, `23×29 px`)** có mask và box sát — nên **giữ lại** `car #17` (gắn `occluded`) vì nhận biết được phần đầu xe và đèn pha ló ra sau xe buýt. Ngược lại, **`car #2` (`vis=0.028`, `80×6 px`, 144 px)** chỉ là dải mảnh dưới gầm xe buýt nên **cần lọc bỏ**.
- Cần cải thiện kịch bản: Lọc bỏ các mảnh gầm xe `vis < 0.15` như `car #2`; lùi xe buýt khỏi tường phải để không như đang đâm vào tường và bổ sung thêm người đi bộ phụ bị che sau xe buýt.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Giao lộ cạnh bức tường bê tông phải (lặp lại góc đường tương tự `1ec8b76a.png`), có **1 xe con thể thao màu đỏ (`car #14`)** đang chạy bên nhánh đường phải bật đèn pha rọi rõ mặt đường, phù hợp kịch bản S-01. Tuy nhiên đuôi xe buýt vẫn đè lên vỉa hè trái ngay sát cột đèn, `person #3` bước ngang trước thân xe buýt, và chưa thấy hạt mưa rơi rõ rệt. 30/33 đối tượng trong `objects.json` bị che khuất hoàn toàn.
- Nhận xét nhãn: `bus #1` (`vis=0.987`), `person #3` (`vis=1.0`, `48×140 px`), và `car #14` (`vis=0.968`, `181×59 px`, chạm sát mép phải `x+w=960` nên cần chú ý cờ `truncated`) đều có mask và box ôm sát chuẩn xác. Không sót nhãn.
- Cần cải thiện kịch bản: Giảm trùng lặp bối cảnh giao lộ tường bê tông giữa các frame; giữ đuôi xe buýt nằm trong lòng đường thay vì đè lên vỉa hè trái; bổ sung người đi bộ phụ khuất sau xe buýt và tăng hạt mưa.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đoạn đường kẹp giữa vỉa hè trái và bức tường bê tông bên phải (bối cảnh lặp lại gần giống `097fbf54.png` và `659549ba.png`). Đầu xe buýt đỗ sát tường phải, còn **đuôi xe buýt và bánh sau trèo hẳn lên mặt vỉa hè bên trái**. `person #3` đi ngay sát đầu xe buýt bên phải. Dù `objects.json` ghi nhận tới 43 đối tượng (cao nhất lô), có tới 41 đối tượng bị che khuất hoàn toàn, không thấy chiếc xe con nào; mặt đường ẩm nhưng thiếu mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.981`, `564×230 px`) và `person #3` (`vis=0.999`, `38×122 px`) có mask và box bám sát chuẩn xác. Không sót vật thể nào nhìn thấy.
- Cần cải thiện kịch bản: Sửa lỗi spawn khiến xe buýt leo lên vỉa hè trái; giảm tỷ lệ lặp lại đoạn đường tường bê tông và phân bố lại các xe xung quanh để camera nhìn thấy được mật độ giao thông thay vì 41/43 đối tượng bị khuất.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Khu dân cư có nhà đá bên trái và hàng rào cây xanh, ghế băng, thùng rác bị đặt nghiêng bất thường trên vỉa hè phải. Khung hình có **2 người đi bộ** nhìn thấy rõ: `person #3` (đồ be) bước ngay trước bánh trước xe buýt và **`person #7`** (nữ mặc áo xanh) đứng quay mặt trên vỉa hè phải. Dù vậy cả hai người đều lộ 100% (chưa có ca người khuất sau xe buýt như S-01) và hoàn toàn thiếu xe con; mặt đường chỉ ẩm nhẹ, không thấy hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.978`), `person #3` (`vis=0.999`, `48×145 px`), và `person #7` (`vis=1.0`, `53×187 px`) có mask và box tách biệt chính xác từng instance, ôm sát vật. Không sót nhãn.
- Cần cải thiện kịch bản: Di chuyển `person #7` vào vị trí bị xe buýt che một phần (ví dụ đang ló ra từ sau đuôi hoặc đầu xe buýt) thay vì đứng yên trên vỉa hè; bổ sung xe con trong lòng đường và tăng hạt mưa.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đoạn đường hai chiều có tường gạch thấp hai bên và cầu vượt thép mờ phía xa bên trái; mặt đường lộ khá rõ hiện tượng lặp ô vuông texture dưới ánh đèn pha. Xe buýt đặt chắn ngang lòng đường (đuôi ở làn đối diện, đầu sát mép cỏ phải), bánh xe hơi tách bóng; `person #3` bước ngang trước đuôi xe buýt. Chỉ có 3 đối tượng trong `objects.json` (1 xe bị che khuất), hoàn toàn không có xe con hay người khác và không thấy hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.984`, `656×298 px`) và `person #3` (`vis=1.0`, `53×148 px`) có mask và box bám khít, không lỗi hay thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mật độ xe thực tế xuất hiện gần xe ego để tránh khung cảnh trống vắng; khắc phục lặp texture trên mặt nhựa đường và tăng thông số mưa/sương.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đường phố tối có hàng rào gỗ trắng và cây xanh bên phải. Xe buýt nằm rất gần camera (`726×292 px` — lớn nhất trong 30 ảnh), **đuôi xe nhô hẳn lên vỉa hè trái** và đầu xe sát lề phải. `person #3` bước ngang trước thân xe buýt. Dù `objects.json` có 28 đối tượng, 26 xe/người khác đều khuất 100%, hoàn toàn vắng xe con; mặt đường ẩm bóng nhưng không thấy hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.986`, `726×292 px`) và `person #3` (`vis=1.0`, `52×163 px`) có mask và box ôm khít, rõ nét. Không sót vật thể nhìn thấy nào.
- Cần cải thiện kịch bản: Lùi xe buýt về đúng cự ly 10–12 m của S-01 và giữ toàn bộ thân xe nằm trong lòng đường (không leo vỉa hè trái); bổ sung xe con và người đi bộ phụ khuất sau xe buýt cùng hiệu ứng mưa rơi.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư rộng có nhà gạch đỏ bên phải, dãy nhà sáng đèn bên trái và các cột đèn giao thông đều bật đèn đỏ. Mặt đường ướt có vũng nước phản chiếu ở góc phải nhưng không thấy hạt mưa rơi rõ. Xe buýt đặt chắn ngang giữa ngã tư ngay trên vạch dừng, hơi hẫng nhẹ so với mặt đường; `person #3` đứng theo góc nghiêng/thẳng hẹp (`27×126 px`) ngay trước thân xe buýt. Ngã tư hoàn toàn không có xe con nào (4/6 đối tượng trong `objects.json` đều khuất).
- Nhận xét nhãn: `bus #1` (`vis=0.988`, `582×237 px`) và `person #3` (`vis=1.0`, `27×126 px`) có mask và box ôm rất sát (dù dáng người hẹp theo chiều ngang). Không sót nhãn.
- Cần cải thiện kịch bản: Bổ sung xe con đang dừng đèn đỏ hoặc lưu thông tại ngã tư để tăng tính thực tế; thêm người đi bộ thứ hai khuất một phần sau xe buýt và tăng độ dày hạt mưa rơi.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Bối cảnh ngay **dưới gầm cầu vượt thép** (dầm thép vàng-xám phía trên). Xe buýt đặt chắn ngang đường, **đầu xe đụng/chạm sát vào trụ cột bê tông cầu vượt bên phải**, bánh sau hơi hẫng trên vạch vàng đôi. `person #3` bước trước bánh trước xe buýt. Dưới gầm cầu nên không thấy hạt mưa rơi, mặt đường chỉ bóng nhẹ; toàn bộ 14 đối tượng khác trong `objects.json` đều bị che 100%, không thấy xe con nào.
- Nhận xét nhãn: `bus #1` (`vis=0.986`, `594×258 px`) và `person #3` (`vis=1.0`, `41×128 px`) có mask và box bám sát (tính cả gương chiếu hậu bên phải gần trụ cầu). Không sót nhãn.
- Cần cải thiện kịch bản: Thêm kiểm tra khoảng cách tối thiểu tới trụ cầu/vật cản bên đường khi spawn xe buýt để không đâm sát trụ bê tông; hạn chế spawn kịch bản "đêm mưa" ngay dưới gầm cầu che kín và bổ sung xe cộ xung quanh.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Bối cảnh ngã tư có cầu vượt phía xa (góc tương tự `1ec8b76a.png`), có **1 xe con xanh đậm (`car #4`)** đang chạy tới từ phía bên trái sau đuôi xe buýt (bật đèn pha rọi mặt đường) — tạo tình huống che khuất một phần khá sát S-01. Tuy nhiên xe buýt vẫn nằm chắn ngang giữa ngã tư, `person #3` đi ngang trước đuôi xe buýt, và dưới gầm cạnh bánh sau lộ một mẩu siêu nhỏ của `car #2`. Mưa rơi vẫn hầu như không thấy rõ.
- Nhận xét nhãn: `bus #1` (`vis=0.985`), `person #3` (`vis=1.0`, `54×154 px`), và **`car #4` (`vis=0.58`, `129×77 px`, bị xe buýt che một phần đầu bên phải)** có mask và box rất chuẩn xác (nên giữ `car #4` với `occluded`). Ngược lại, **`car #2` (`vis=0.001`, `bbox=[307, 294, 6, 2]`, 9 pixels)** là mẩu gầm xe siêu nhỏ cạnh lốp sau xe buýt, cần **lọc bỏ** hoàn toàn.
- Cần cải thiện kịch bản: Đặt ngưỡng lọc `min_visible >= 0.15` và `min_area_px2` để loại các mẩu `6×2 px` như `car #2`; bổ sung người đi bộ khuất sau xe buýt và tăng hạt mưa rơi.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Bối cảnh **bên trong đường hầm** (giống `40394169.png`: tường gạch trắng bên phải, đèn trần chiếu sáng rực, cột bê tông lớn bên trái che mất khoảng 14% đuôi xe buýt). Vị trí trong hầm **sai kịch bản S-01 ("đêm mưa")** do không có mưa hay bầu trời tối. `person #3` bước ngang trước bánh trước xe buýt; toàn bộ 19 đối tượng còn lại trong `objects.json` bị che khuất hoàn toàn, không có xe con nào.
- Nhận xét nhãn: `bus #1` (`vis=0.862`, `552×249 px`) có mask cắt chính xác theo mép cột bê tông che khuất bên trái (box giữ nguyên phần không bị che); `person #3` (`vis=1.0`, `44×137 px`) chuẩn xác. Không sót nhãn.
- Cần cải thiện kịch bản: Cấm spawn kịch bản "đêm mưa" trong hầm có mái che; nếu muốn giữ mẫu che khuất bởi cột/kiến trúc (`vis ~ 0.85`), hãy đưa ra ngã tư hoặc trạm xe buýt ngoài trời mưa và bổ sung xe cộ lưu thông.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Đoạn đường hai chiều cạnh gầm cầu vượt thép (trụ cầu và ghế băng bên trái, tòa nhà gạch đỏ và cửa kính xanh bên phải). Xe buýt đặt chắn ngang lòng đường với **bánh trước bên phải trèo hẳn lên vỉa hè phải** (một phần lốp hơi lún vào mép vỉa hè), bánh sau hơi hẫng trên mặt đường. `person #3` đi ngang trước thân xe buýt. Khung cảnh hoàn toàn trống vắng ngoài 2 vật thể chính (chỉ 3 đối tượng trong `objects.json`, 1 bị khuất), không có xe con và không thấy hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.984`, `683×282 px`) và `person #3` (`vis=1.0`, `49×153 px`) có mask và box bám sát chuẩn xác. Không sót đối tượng nhìn thấy nào.
- Cần cải thiện kịch bản: Chỉnh lại tọa độ/hướng spawn xe buýt để bánh trước không leo lên vỉa hè; tăng số lượng xe con và người đi bộ trong tầm quan sát, đồng thời tăng hiệu ứng mưa rơi và sương mù.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Bối cảnh **bên trong đường hầm có hàng cột bê tông lớn giữa đường**, và một **trụ cột bê tông khổng lồ nằm đâm thẳng qua giữa thân xe buýt** (chẻ đôi xe buýt thành hai mảng, bánh sau biến mất trong cột, thân xe gần như lơ lửng không chạm đất)! Ngoài lỗi va chạm xuyên vật thể nghiêm trọng và sai môi trường "đêm mưa", `person #3` đứng sát phần tối của trụ cột nên rất chìm và khó nhận ra trong ảnh RGB. Chỉ có 3 đối tượng trong `objects.json` (1 xe ẩn), không có xe con nào.
- Nhận xét nhãn: `bus #1` (`vis=0.66`, `628×274 px`) có mask tách chuẩn thành hai phần ở hai bên trụ cột và gộp một bbox bao phủ toàn bộ; `person #3` (`vis=1.0`, `53×150 px`) có mask và box sát dù rất tối trên ảnh RGB. Không sót nhãn.
- Cần cải thiện kịch bản: **Cấm spawn trong hầm và bắt buộc bật kiểm tra va chạm (`collision check`) với trụ cột/tường** để tuyệt đối tránh xe buýt xuyên qua cột bê tông; chuyển ca che khuất bởi cột ra ngoài trời mưa (ví dụ cột đèn/trụ cầu nhẹ che người đi bộ, không cắt đôi thân xe buýt).

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Giao lộ ban đêm tối hơn và thực tế hơn mặt bằng chung của lô: thấy rõ vạch qua đường (`zebra crossing`), ánh đèn pha chiếu lên dải cỏ xanh bên phải, và **1 xe con màu đỏ (`car #6`)** ló mũi xe và đèn pha từ phía sau đầu xe buýt. Xe buýt đặt chắn ngang ngay sau vạch qua đường (bánh hơi hẫng nhẹ), `person #3` bước ngang trước đầu xe buýt (nhưng lại đứng phía sau vạch qua đường thay vì trên vạch), và dưới gầm gần bánh sau có ánh đèn đỏ với một chấm siêu nhỏ của `car #2`. Mưa rơi vẫn rất mờ, chủ yếu thấy mặt đường ẩm.
- Nhận xét nhãn: `bus #1` (`vis=0.987`), `person #3` (`vis=1.0`, `33×117 px`), và **`car #6` (`vis=0.457`, `57×36 px`)** có mask và box chuẩn xác (nên giữ `car #6` kèm `occluded`). Riêng **`car #2` (`vis=0.002`, `bbox=[294, 283, 3, 3]`, 7 pixels)** là đốm nhiễu `3×3 px` cạnh lốp sau xe buýt, bắt buộc phải **lọc bỏ**.
- Cần cải thiện kịch bản: Lọc bỏ các nhiễu siêu nhỏ `< 15×15 px` / `vis < 0.15` như `car #2`; dịch `person #3` đi đúng trên vạch qua đường hoặc bước từ sau xe buýt ra và tăng cường hạt mưa rơi.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Đường dưới gầm cầu vượt dầm thép (tương tự `a126bc19.png` và `b5167bd2.png`), mặt đường lộ ô vuông texture lặp rõ dưới ánh đèn pha. Xe buýt đặt chắn ngang, bánh trước chạm sát/chồm mép vỉa hè phải và bánh sau hơi hẫng; `person #3` bước ngang trước giữa xe buýt. Ở rất xa dọc dưới gầm cầu bên trái có **1 xe con cực nhỏ (`car #4`)** với đèn pha mờ. Không có mưa rơi rõ rệt.
- Nhận xét nhãn: `bus #1` (`vis=0.987`) và `person #3` (`vis=1.0`, `48×146 px`) có mask và box ôm khít. Riêng **`car #4` (`vis=1.0`, `bbox=[113, 230, 9, 4]`, 27 pixels)** tuy có `visibility=1.0` nhưng chỉ lớn `9×4 px` do ở quá xa — dưới ngưỡng nhận diện tối thiểu (20×20 px), nên **lọc bỏ** (hoặc chuyển sang `ignore`) khi xuất nhãn train.
- Cần cải thiện kịch bản: Kết hợp lọc theo **cả `min_visible` lẫn `min_area_px2`** để loại các vật thể quá xa dù `vis=1.0`; đưa xe con lại gần hơn và tránh lặp lại bối cảnh gầm cầu vượt.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Bối cảnh cửa hầm/đường dốc kẹp giữa bức tường bê tông khổng lồ bên trái (che khuất khoảng 20% phần đuôi xe buýt) và tường chắn bên phải. Nửa trái khung hình rất tối khiến `person #3` đứng sát góc tường bên trái gần như chìm vào nền tối trong ảnh RGB (chỉ thấy lờ mờ vệt sáng dưới chân). Không thấy xe con nào (12/14 đối tượng trong `objects.json` đều khuất 100%); mặt đường bóng nhẹ nhưng không thấy hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.797`, `492×243 px`) có mask cắt chuẩn theo mép tường bên trái; `person #3` (`vis=1.0`, `29×131 px`) có mask và box bám sát — đây là ca thiếu sáng khó (`low-light`), có giá trị kiểm thử nếu tăng thêm chút tương phản hoặc ánh sáng phản chiếu. Không sót nhãn.
- Cần cải thiện kịch bản: Tránh spawn ngay miệng hầm bị tường chắn mất 20% xe buýt và dìm người đi bộ vào bóng tối hoàn toàn; đặt thêm đèn đường/đèn xe phụ và bổ sung xe con cùng mưa rơi rõ hơn.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đường phố trước tòa nhà ban công màu be bên phải (lặp lại bối cảnh của `6274601d.png`). Khung hình có **2 người đi bộ**: `person #3` (đồ be) bước trước đầu xe buýt bên phải, và **`person #29`** (nam mặc áo sơ mi ca-rô/quần tối) đứng quay lưng trên vỉa hè phải. Xe buýt đặt chắn ngang (bánh sau hơi hẫng, mặt đường lộ nhẹ ô vuông texture). Dù `objects.json` có 38 đối tượng, 35 đối tượng khác đều bị che khuất hoàn toàn, không có xe con nào; không thấy hạt mưa rơi.
- Nhận xét nhãn: `bus #1` (`vis=0.98`), `person #3` (`vis=1.0`, `53×152 px`), và `person #29` (`vis=0.999`, `40×92 px`) có mask và box phân tách rõ từng người, ôm sát chuẩn xác. Không sót nhãn.
- Cần cải thiện kịch bản: Cho người đi bộ thứ hai (`person #29`) băng qua đường từ phía sau xe buýt để tạo tình huống che khuất đúng S-01 thay vì đứng quay lưng trên vỉa hè; bổ sung xe con trong làn đường và tăng hiệu ứng mưa rơi.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư ban đêm có cột đèn giao thông (đèn vàng bên trái, đèn đỏ phía sau xe buýt) và vỉa hè/bãi đỗ bên phải. Xe buýt đặt chắn ngang ngã tư: bánh trước chồm lên mép vỉa hè phải ngay sát cột đèn, đuôi xe đè qua vạch dừng gần mép đảo giao thông bên trái, bánh sau hơi hẫng. `person #3` đi ngang trước giữa xe buýt. Mưa rơi rất mờ (chỉ lấm tấm nhẹ ở vùng sáng xa), và ngã tư hoàn toàn vắng bóng xe con (10/12 đối tượng trong `objects.json` khuất 100%).
- Nhận xét nhãn: `bus #1` (`vis=0.982`, `598×245 px`) và `person #3` (`vis=1.0`, `40×131 px`) có mask và box ôm khít chuẩn xác. Không có đối tượng thấy được nào bị thiếu nhãn.
- Cần cải thiện kịch bản: Căn chỉnh lại vị trí dừng xe buýt để không đâm sát cột đèn và leo lên vỉa hè phải; tăng xe con lưu thông qua ngã tư, thêm người đi bộ phụ khuất sau xe buýt và tăng độ rõ hạt mưa.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Bối cảnh kẹp giữa vỉa hè trái và bức tường bê tông bên phải có vệt đèn pha rọi tròn rất gắt (lặp lại góc tương tự `659549ba.png` và `72f550e0.png`). Đầu xe buýt áp sát chân tường phải (bánh trước chạm mép vỉa hè), bánh sau hơi hẫng nhẹ; `person #3` bước ngang trước đầu xe buýt. Dưới gầm đuôi xe buýt lộ nhẹ mép lốp và ánh đèn đỏ phản xuống mặt đường của **`car #2`**. 34/37 đối tượng trong `objects.json` bị che 100%, và vẫn không thấy hạt mưa rơi rõ rệt.
- Nhận xét nhãn: `bus #1` (`vis=0.985`, `539×226 px`) và `person #3` (`vis=1.0`, `38×117 px`) có mask và box chuẩn xác. Riêng **`car #2` (`vis=0.094`, `bbox=[295, 278, 81, 11]`, 428 pixels)** chỉ lộ dải gầm mỏng cao `11 px` dưới đuôi xe buýt — rất khó nhận diện là ô tô nên cần **lọc bỏ** (hoặc đánh dấu `ignore`).
- Cần cải thiện kịch bản: Thiết lập ngưỡng lọc `min_visible >= 0.15` và chiều cao tối thiểu `>= 15 px` để loại nhãn gầm xe như `car #2`; giảm lặp lại cảnh tường bê tông bên phải và đặt xe con lộ phần thân rõ ràng hơn phía sau xe buýt.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Sắp đặt xe buýt và vật lý phi thực tế, sai vị trí:** Ở cả 30/30 ảnh, xe buýt đều dựng vuông góc chắn ngang toàn bộ lòng đường; nhiều ảnh bị leo lên vỉa hè/lề đường (`097fbf54`, `1ec8b76a`, `2b359456`, `3c3a5540`, `4cdef839`, `6274601d`, `72f550e0`, `96ed17c4`, `b5167bd2`, `e2d4c819`, `f49a4e3a`), lơ lửng nhẹ khỏi bóng mặt đường (`0043cbf5`, `2b359456`, `a126bc19`, `e04b23dc`…), hoặc thậm chí **đâm xuyên cây xanh** (`097fbf54`) và **xuyên qua trụ cột bê tông trong hầm** (`ba18d40f`). Ngoài ra có 3 ảnh (`40394169`, `aa16401a`, `ba18d40f`) và 1 ảnh cửa hầm (`dc597ecd`) bị đặt trong hầm có mái che, sai hoàn toàn bối cảnh "đêm mưa".
  2. **Thiếu đa dạng người đi bộ, sai vai trò che khuất và mật độ giao thông ảo quá cao:** Trong 30/30 ảnh, người đi bộ chính luôn là duy nhất một nhân vật `person #3` mặc đồng phục be đi ngang *phía trước* xe buýt (`visibility >= 0.999` ở cả 30 ảnh — không hề bị xe buýt che khuất); chỉ có 2 người phụ xuất hiện ở vỉa hè phải (`8a6f0943`, `e04b23dc`). Trong `objects.json` có tới **457/533 (85,7%)** đối tượng có `visibility = 0.0` (khuất 100%), dẫn đến dù cấu hình tối đa 40 xe thì chỉ có **14 `car` nhìn thấy rải rác trên 10/30 ảnh** (20/30 ảnh hoàn toàn trống xe con).
  3. **Hiệu ứng thời tiết "đêm mưa" và chất lượng mặt đường/nhãn biên chưa đạt:** Mưa 42, sương 12 gần như chỉ tạo mặt đường bóng ẩm kết hợp đèn pha ego quá gắt và lặp ô vuông texture mặt nhựa (`5b7d2bfe`, `6274601d`, `8ebd5b5d`, `d5f2d73a`), hầu như không thấy hạt mưa rơi hay sương mù. Về nhãn, dù mask và box trên vật thể rõ rất chính xác, lô vẫn giữ lại **7 nhãn nhiễu siêu nhỏ/khe gầm xe** có `visibility < 0.10` hoặc kích thước vài pixel (`2b359456`, `40394169`, `659549ba`, `a3cc7d29`, `cac46a37`, `d5f2d73a`, `f49a4e3a`) cần được lọc bỏ.
- Tình huống còn thiếu:
  - **Ca người đi bộ thực sự bị xe buýt che khuất / bất ngờ bước ra từ sau đầu hoặc đuôi xe buýt** (theo đúng mục tiêu S-01: hiện tại `person #3` luôn lộ 100% ở phía trước xe buýt, còn 2 người phụ thì đứng trên vỉa hè).
  - **Đa dạng góc tiếp cận xe buýt và bối cảnh giao thông thực tế:** Thiếu tình huống xe buýt đỗ sát lề đường đúng chiều giao thông (không chắn ngang), người băng qua trên vạch kẻ đường trong mưa lớn, hoặc cảnh đường phố đông xe, có xe hai bánh/ngõ hẹp đặc trưng ngoài CARLA Town03.
  - **Hiệu ứng thị giác bất lợi thực tế của đêm mưa:** Thiếu hạt mưa dày, vệt nước bắn từ bánh xe, giọt nước/nhòe kính lái, ánh đèn pha ngược chiều gây chói và sương mù làm giảm tương phản ở cự ly trung–xa.
- Đề xuất kịch bản cho lần chạy sau:
  - **Vị trí & bản đồ:** Lọc bỏ các waypoint trong hầm (`tunnel`) và dưới gầm cầu thấp; bật kiểm tra va chạm + khoảng cách lề đường (`clearance check`) khi spawn để xe buýt đỗ đúng làn/sát lề hoặc hơi nghiêng (góc `15°–45°` khi tấp/rẽ thay vì `90°` chắn toàn bộ mặt đường và leo vỉa hè), giữ khoảng cách `10–15 m`.
  - **Người đi bộ & xe khác:** Random hóa `walker` blueprint (đa dạng độ tuổi, quần áo tối/sáng màu, dáng đi/chạy), đặt người chính di chuyển từ phía **sau** thân xe buýt bước dần ra làn xe chạy để tạo chuỗi frame từ `visibility = 0.2–0.5` đến `1.0`; thêm 1–2 `person` phụ trên vỉa hè/sau xe buýt và ép spawn tối thiểu `3–6` xe con trong bán kính `40 m` trước mặt ego.
  - **Thời tiết & ánh sáng:** Tăng `weather.rain` lên `65–80`, `weather.fog` lên `25–40`, `weather.wetness/puddles` lên `70–85`, giảm `sun_altitude_deg` xuống `-12°` đến `-15°` hoặc chỉnh cường độ đèn pha để tránh cháy sáng tường/mặt đường và giảm lặp texture nhựa đường.
  - **Hậu xử lý nhãn (Auto-filter):** Áp dụng bộ lọc `min_visible >= 0.15` kết hợp `min_area_px2 >= 250–400 px²` (và cạnh ngắn `>= 15 px` ở độ phân giải `960×540`) để tự động loại bỏ các nhãn mảnh gầm xe (`6×2`, `3×3`, `80×6 px`) và xe quá xa (`9×4 px`), đồng thời bật cờ `occluded` / `truncated` cho các ca che khuất/cắt biên hợp lệ (`car #4`, `car #6`, `car #12`, `car #14`, `car #17`).
