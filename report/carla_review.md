# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Xe buýt nằm gần ngang đường, chắn phần lớn tầm nhìn của camera. Một người đi bộ đang bước ngang ngay trước thân xe, nhìn rõ từ đầu đến chân. Bố trí người và xe khớp S-01. Trời tối, mặt đường có vùng phản sáng nhưng dấu hiệu mưa chưa rõ.
- Nhận xét nhãn: Box đỏ ôm sát người từ đầu đến chân, mask bám theo dáng người (vis=1.00). Box vàng bao trọn xe buýt, kể cả gương nhô ra bên phải. Ở chỗ người đi bộ che thân xe, mask vẫn tách rõ hai đối tượng (bus vis=0.99).
- Cần cải thiện kịch bản: Bổ sung vài khung hình lúc người mới ló ra ở mép xe buýt để có cả trường hợp bị che một phần. Tăng mức mưa hoặc độ ướt mặt đường để thể hiện cảnh đêm mưa rõ hơn

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Xe buýt nằm ngang đường, phần đuôi lấn lên vỉa hè bên trái. Người đi bộ đang bước ngang gần bánh trước, phía bên phải ảnh. Bố trí người và xe phù hợp với S-01. Mặt đường phản chiếu ánh đèn nhưng khó thấy hạt mưa.
- Nhận xét nhãn: Box và mask đỏ bám sát người từ đầu đến chân (vis=1.00). Box vàng bao trọn xe buýt đến tận gương bên phải. Tán cây che một phần nóc và cửa sổ phía sau, còn mask vàng bám theo phần xe nhìn thấy (vis=0.94). Nên giữ ảnh này làm ví dụ xe bị che một phần.
- Cần cải thiện kịch bản: Dời vị trí đặt xe ra xa vỉa hè bên trái để đuôi xe nằm trên lòng đường và tránh chồng lên vị trí gốc cây. Vẫn giữ xe ở góc gần ngang đường để tạo tình huống chắn tầm nhìn theo S-01.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Tương đối giống ảnh 0043cbf5.png, xe buýt cũng nằm gần ngang đường, chắn phần lớn tầm nhìn của camera. Một người đi bộ đang bước ngang ngay trước thân xe, nhìn rõ từ đầu đến chân. Bố trí người và xe khớp S-01. Trời tối, mặt đường có vùng phản sáng nhưng dấu hiệu mưa chưa rõ.
- Nhận xét nhãn: Box đỏ ôm sát người từ đầu đến chân, mask bám theo dáng người (vis=1.00). Box vàng bao trọn xe buýt, kể cả gương nhô ra bên phải. Ở chỗ người đi bộ che thân xe, mask vẫn tách rõ hai đối tượng (bus vis=0.99).
- Cần cải thiện kịch bản: Cần thêm khung cảnh khác, tránh bị trùng cảnh đã có 

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Xe buýt nằm ngang đường, đuôi xe lấn lên vỉa hè bên trái. Người đi bộ ở cạnh bánh sau, chân vẫn trên vỉa hè nên khung hình mới thể hiện thời điểm sát lúc xuống đường. Phía xa bên phải có một ô tô con. Cảnh có ánh đèn đường và mặt đường phản sáng, nhưng dấu hiệu mưa chưa rõ.    
- Nhận xét nhãn: Thân và tán cây che một phần đuôi xe buýt (vis=0.93), mask vàng bám theo phần xe còn nhìn thấy. Box đỏ bao sát người từ đầu đến chân (vis=1.00). Ô tô con phía xa có box và mask xanh riêng (vis=1.00), vẫn đủ rõ để giữ nhãn. 
- Cần cải thiện kịch bản: Dời xe buýt để bánh sau nằm trong lòng đường. Bổ sung khung hình khi người vừa bước qua mép vỉa hè và khi đã vào làn xe để thể hiện rõ tình huống băng qua đường của S-01. 

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt nằm gần ngang đường và chiếm phần lớn khung hình. Người đi bộ hiện rõ toàn thân trên lòng đường, ngay trước thân xe và sát vạch vàng đôi. Bố trí này phù hợp với S-01. Trời tối, mặt đường có vùng phản sáng nhưng khó thấy hạt mưa.
- Nhận xét nhãn: Box và mask của xe buýt (vis=0.99) và người đi bộ (vis=1.00) khá sát vật. Riêng nhãn car #2 (vis=0.01) chỉ là một dải xanh rất mỏng dưới gầm xe buýt. Phần lộ ra quá ít để nhận diện bằng mắt, nên đề xuất lọc riêng nhãn ô tô này khi dùng ảnh để huấn luyện.
- Cần cải thiện kịch bản: Dịch vị trí ô tô con sang bên để đầu xe lộ ra khỏi mép xe buýt. Giữ khung hình hiện tại làm ví dụ che khuất gần hoàn toàn và bổ sung khung hình có mức che nhẹ hơn để so sánh.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Xe buýt nằm gần ngang đường, chắn phần lớn tầm nhìn của camera. Một người đi bộ đang bước ngang ngay trước thân xe, nhìn rõ từ đầu đến chân. Bố trí người và xe khớp S-01. Trời tối, mặt đường có vùng phản sáng nhưng dấu hiệu mưa chưa rõ.
- Nhận xét nhãn: Box đỏ ôm sát người từ đầu đến chân, mask bám theo dáng người (vis=1.00). Box vàng bao trọn xe buýt, kể cả gương nhô ra bên phải. Ở chỗ người đi bộ che thân xe, mask vẫn tách rõ hai đối tượng (bus vis=0.99). 
- Cần cải thiện kịch bản: Bổ sung vài khung hình lúc người mới ló ra ở mép xe buýt để có cả trường hợp bị che một phần. Tăng mức mưa hoặc độ ướt mặt đường để thể hiện cảnh đêm mưa rõ hơn

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Xe buýt nằm ngang đường, người đi bộ đang bước qua làn xe ngay trước thân xe buýt, phù hợp với S-01. Bên trái có một ô tô bị cắt một phần ở mép ảnh. Trời tối, mặt đường có vệt phản sáng nhưng dấu hiệu mưa chưa rõ.
- Nhận xét nhãn: Box và mask của xe buýt (vis=0.99) và người đi bộ (vis=1.00) bám khá sát vật. Ô tô bên trái (car #12, vis=0.94) vẫn nhận diện rõ, nên giữ nhãn. Riêng car #7 (vis=0.18) chỉ lộ một dải hẹp dưới gầm xe buýt, ngay bên trái người đi bộ. Nên lọc nhãn này nếu phần lộ ra trong ảnh gốc quá ít để nhận diện là ô tô.
- Cần cải thiện kịch bản: Điều chỉnh vị trí car #7 để một phần đầu xe lộ ra cạnh đuôi xe buýt. Như vậy có thể so sánh hai mức che khuất của cùng một ô tô trong tình huống người đi bộ băng qua đường.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Xe buýt nằm gần ngang đường và chiếm phần lớn khung hình. Người đi bộ hiện rõ toàn thân trên lòng đường, ngay trước thân xe. Bố trí này phù hợp với S-01. Trời tối, mặt đường có vùng phản sáng nhưng khó thấy hạt mưa.
- Nhận xét nhãn: Box và mask của xe buýt (vis=0.99) và người đi bộ (vis=1.00) khá sát vật. Riêng nhãn car #2 (vis=0.03) chỉ là một dải xanh rất mỏng dưới gầm xe buýt. Phần lộ ra quá ít để nhận diện bằng mắt, nên đề xuất lọc riêng nhãn ô tô này khi dùng ảnh để huấn luyện.
- Cần cải thiện kịch bản: Dịch vị trí ô tô con lên trước để xe lộ ra khỏi mép xe buýt. Giữ khung hình hiện tại làm ví dụ che khuất gần hoàn toàn và bổ sung khung hình có mức che nhẹ hơn để so sánh.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Xe buýt nằm gần ngang đường, chắn phần lớn tầm nhìn của camera. Một người đi bộ đang bước ngang ngay trước thân xe, nhìn rõ từ đầu đến chân. Bố trí người và xe khớp S-01. Trời tối, mặt đường có vùng phản sáng nhưng dấu hiệu mưa chưa rõ.
- Nhận xét nhãn: Box đỏ ôm sát người từ đầu đến chân, mask bám theo dáng người (vis=1.00). Box vàng bao trọn xe buýt, kể cả gương nhô ra bên phải. Ở chỗ người đi bộ che thân xe, mask vẫn tách rõ hai đối tượng (bus vis=0.99).
- Cần cải thiện kịch bản: Bổ sung vài khung hình lúc người mới ló ra ở mép xe buýt để có cả trường hợp bị che một phần. Tăng mức mưa hoặc độ ướt mặt đường để thể hiện cảnh đêm mưa rõ hơn

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Xe buýt nằm gần ngang đường, chắn phần lớn tầm nhìn của camera. Một người đi bộ đang bước ngang ngay gần đuôi xe, nhìn rõ từ đầu đến chân. Bố trí người và xe khớp S-01. Trời tối, mặt đường có vùng phản sáng nhưng dấu hiệu mưa chưa rõ.
- Nhận xét nhãn: Box đỏ ôm sát người từ đầu đến chân, mask bám theo dáng người (vis=1.00). Box vàng bao trọn xe buýt, kể cả gương nhô ra bên phải. Ở chỗ người đi bộ che thân xe, mask vẫn tách rõ hai đối tượng (bus vis=0.99).
- Cần cải thiện kịch bản: Bổ sung vài khung hình lúc người mới ló ra ở mép xe buýt để có cả trường hợp bị che một phần. Tăng mức mưa hoặc độ ướt mặt đường để thể hiện cảnh đêm mưa rõ hơn

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Xe buýt nằm gần ngang đường, chắn phần lớn tầm nhìn của camera. Một người đi bộ đang bước ngang ngay trước thân xe, nhìn rõ từ đầu đến chân. Bố trí người và xe khớp S-01. Trời tối, mặt đường có vùng phản sáng nhưng dấu hiệu mưa chưa rõ.
- Nhận xét nhãn: Box đỏ ôm sát người từ đầu đến chân, mask bám theo dáng người (vis=1.00). Box vàng bao trọn xe buýt, kể cả gương nhô ra bên phải. Ở chỗ người đi bộ che thân xe, mask vẫn tách rõ hai đối tượng (bus vis=0.99).
- Cần cải thiện kịch bản: Bổ sung vài khung hình lúc người mới ló ra ở mép xe buýt để có cả trường hợp bị che một phần. Tăng mức mưa hoặc độ ướt mặt đường để thể hiện cảnh đêm mưa rõ hơn

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt nằm gần ngang đường, chắn phần lớn tầm nhìn của camera. Một người đi bộ đang bước ngang ngay gần đuôi xe, nhìn rõ từ đầu đến chân. Bố trí người và xe khớp S-01. Trời tối, mặt đường có vùng phản sáng nhưng dấu hiệu mưa chưa rõ.
- Nhận xét nhãn: Box đỏ ôm sát người từ đầu đến chân, mask bám theo dáng người (vis=1.00). Box vàng bao trọn xe buýt, kể cả gương nhô ra bên phải. Ở chỗ người đi bộ che thân xe, mask vẫn tách rõ hai đối tượng (bus vis=0.99).
- Cần cải thiện kịch bản: Bổ sung vài khung hình lúc người mới ló ra ở mép xe buýt để có cả trường hợp bị che một phần. Tăng mức mưa hoặc độ ướt mặt đường để thể hiện cảnh đêm mưa rõ hơn

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Xe buýt chắn ngang đường, đầu xe nằm sát bức tường bên phải. Người đi bộ hiện rõ toàn thân giữa hai vạch làn, phía trước thân xe buýt, phù hợp với S-01. Mặt đường phản chiếu ánh đèn nhưng khó thấy hạt mưa.
- Nhận xét nhãn: Box và mask bám sát xe buýt (vis=0.99) và người đi bộ (vis=1.00). car #17 (vis=0.27) còn lộ một phần ở bên trái đuôi xe buýt, có thể giữ làm ca che khuất. car #2 (vis=0.03) chỉ lộ một dải rất mỏng dưới đuôi xe, nên lọc riêng nhãn này khi huấn luyện.
- Cần cải thiện kịch bản: Xoay nhẹ xe buýt để đầu xe cách tường bên phải một khoảng hợp lý, đồng thời vẫn giữ được tình huống xe chắn tầm nhìn khi người đi bộ băng qua.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Xe buýt nằm ngang đường. Người đi bộ ở gần bánh sau, đang băng qua đường từ bên lề phải sang lề trái. Phía xa bên phải có một ô tô con. Cảnh có ánh đèn đường và mặt đường phản sáng, nhưng dấu hiệu mưa chưa rõ.    
- Nhận xét nhãn: Box và mask bám sát xe buýt (vis=0.99). Box đỏ bao sát người từ đầu đến chân (vis=1.00). Ô tô con phía xa có box và mask xanh riêng nhưng bị khuất mất một đoạn đầu xe nằm ngoài khung ảnh (vis=0.97), vẫn đủ rõ để giữ nhãn. 
- Cần cải thiện kịch bản: Bổ sung khung hình khi người vừa bước qua mép vỉa hè và khi đã vào làn xe để thể hiện rõ tình huống băng qua đường của S-01. 


## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Xe buýt nằm ngang đường, phần đuôi lấn lên vỉa hè bên trái. Người đi bộ đang bước ngang gần bánh trước, phía bên phải ảnh. Bố trí người và xe phù hợp với S-01. Mặt đường phản chiếu ánh đèn nhưng khó thấy hạt mưa.
- Nhận xét nhãn: Box và mask đỏ bám sát người từ đầu đến chân (vis=1.00). Box vàng bao trọn xe buýt đến tận gương bên phải. Tán cây che một phần nóc và cửa sổ phía sau, còn mask vàng bám theo phần xe nhìn thấy (vis=0.98). Nên giữ ảnh này làm ví dụ xe bị che một phần.
- Cần cải thiện kịch bản: Dời vị trí đặt xe ra xa vỉa hè bên trái để đuôi xe nằm trên lòng đường và tránh chồng lên vị trí gốc cây. Vẫn giữ xe ở góc gần ngang đường để tạo tình huống chắn tầm nhìn theo S-01.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Xe buýt nằm ngang đường. person #3 đang bước gần bánh trước, sát mép làn đường bên phải, còn person #7 đứng trên vỉa hè cạnh ghế dài. Cảnh phù hợp với tình huống người đi bộ băng qua trước xe buýt trong S-01. Mặt đường phản sáng dưới đèn nhưng dấu hiệu mưa chưa rõ.
- Nhận xét nhãn: Hai người có box và mask riêng, đều nhìn rõ từ đầu đến chân (vis=1.00). Ở vị trí person #3 che một phần bánh trước, mask đỏ bám theo chân người và tách rõ khỏi mask vàng của xe buýt (vis=0.98). Nên giữ cả ba nhãn.
- Cần cải thiện kịch bản: Giữ person #3 ở mép làn đường và điều chỉnh đường đi của person #7 để người này xuất hiện từ sau đầu xe buýt. Lấy thêm khung hình lúc person #7 mới ló ra để bổ sung tình huống một người nhìn rõ, một người bị che một phần.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Xe buýt nằm gần ngang đường và chiếm phần lớn khung hình. Người đi bộ hiện rõ toàn thân trên lòng đường, ngay trước bánh sau xe và sát vạch vàng đôi. Bố trí này phù hợp với S-01. Trời tối, mặt đường có vùng phản sáng nhưng khó thấy hạt mưa.
- Nhận xét nhãn: Box đỏ ôm sát người từ đầu đến chân, mask bám theo dáng người (vis=1.00). Box vàng bao trọn xe buýt, kể cả gương nhô ra bên phải. Ở chỗ người đi bộ che thân xe, mask vẫn tách rõ hai đối tượng (bus vis=0.98).
- Cần cải thiện kịch bản: Bổ sung vài khung hình lúc người mới ló ra ở mép xe buýt để có cả trường hợp bị che một phần. Tăng mức mưa hoặc độ ướt mặt đường để thể hiện cảnh đêm mưa rõ hơn

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt nằm ngang đường, đuôi xe nhô qua mép vỉa hè bên trái. Người đi bộ hiện rõ toàn thân trên lòng đường, phía trước thân xe buýt, phù hợp với S-01. Mặt đường phản chiếu ánh đèn nhưng khó nhìn thấy hạt mưa.
- Nhận xét nhãn: Box đỏ ôm sát người từ đầu đến hai bàn chân (person #3, vis=1.00). Mask đỏ tách rõ cánh tay và chân người ở vùng chồng lên thân xe. Box vàng bao trọn xe buýt, kể cả gương nhô ra bên phải (bus #1, vis=0.99). Nên giữ cả hai nhãn.
- Cần cải thiện kịch bản: Lùi camera dọc theo làn đường để góc nhìn rộng hơn, thấy rõ vị trí hai đầu xe buýt so với vỉa hè. Bổ sung khung hình lúc người đi bộ vừa bước xuống lòng đường để ghi lại giai đoạn đầu của tình huống băng qua.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Xe buýt chắn ngang ngã tư có đèn tín hiệu. Người đi bộ hiện rõ toàn thân phía trước sườn xe, ngay sát vạch trắng ngang đường. Cảnh phù hợp với tình huống băng qua đường trong S-01. Trời tối, mặt đường có vệt phản sáng nhưng dấu hiệu mưa chưa rõ.
- Nhận xét nhãn: Box đỏ ôm sát người từ đầu đến chân (person #3, vis=1.00). Mask đỏ tách rõ người ở đoạn thân và chân chồng lên sườn xe. Box vàng bao trọn xe buýt, kể cả gương bên phải (bus #1, vis=0.99). Nên giữ cả hai nhãn.
- Cần cải thiện kịch bản: Cho người đi bộ bắt đầu từ phía khuất sau đầu xe buýt và lưu thêm khung hình ngay lúc người vừa ló ra tại ngã tư. Khi đó có thể đánh giá khả năng nhận diện người ở cả hai mức độ che khuất.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Xe buýt chắn ngang đường dưới gầm cầu. Người đi bộ hiện rõ toàn thân gần bánh trước, ở phía bên phải khung hình. Vị trí người và xe phù hợp với S-01. Mặt đường dưới cầu có vệt phản sáng, nhưng dấu hiệu mưa chưa rõ.
- Nhận xét nhãn: Box đỏ bao sát người từ đầu đến chân (person #3, vis=1.00). Mask đỏ tách rõ người khỏi thân xe ở vùng chồng lấp. Box vàng bao trọn xe buýt đến gương bên phải (bus #1, vis=0.99). Nên giữ cả hai nhãn.
- Cần cải thiện kịch bản: Bổ sung một lượt mô phỏng với cùng hướng băng qua tại mép cầu, nơi camera nhìn thấy cả phần đường dưới cầu và phần đường hứng mưa. Góc này giúp đánh giá rõ hơn điều kiện đêm mưa của S-01.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Xe buýt chắn ngang đường tại giao lộ. Người đi bộ đang bước qua đường gần bánh sau, hiện rõ toàn thân. Đầu một ô tô lộ ra bên trái đuôi xe buýt. Bố trí người và xe phù hợp với S-01. Trời tối và mặt đường phản sáng, nhưng khó thấy hạt mưa.
- Nhận xét nhãn: Box và mask của người (vis=1.00) và xe buýt (vis=0.98) khá sát vật. Nên giữ car #4 (vis=0.58) vì phần đầu xe còn đủ rõ để nhận diện. Riêng car #2 hiển thị vis=0.00, chỉ còn một dấu nhãn rất nhỏ cạnh bánh sau xe buýt, nên lọc nhãn này khi huấn luyện.
- Cần cải thiện kịch bản: Điều chỉnh thời điểm car #2 đi qua giao lộ để một phần thân xe lộ khỏi đuôi xe buýt. Lấy thêm khung hình khi đó để so sánh với trường hợp xe gần như bị che kín trong ảnh này.
## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Xe buýt chắn ngang đường trong hầm. Trụ bê tông bên trái che một phần đuôi xe. Người đi bộ đang bước ngang gần bánh trước, phù hợp với tình huống chính của S-01. Đèn hầm phản chiếu trên mặt đường, khó đánh giá mưa từ vị trí này.
- Nhận xét nhãn: Mask xe buýt (vis=0.86) dừng đúng ở mép trụ. Box và mask người (vis=1.00) bao đủ từ đầu đến chân. Nên giữ ảnh làm ví dụ xe bị che một phần trong khi người vẫn hiện rõ.
- Cần cải thiện kịch bản: Lấy thêm một khung hình từ vị trí camera lệch sang phải để đuôi xe lộ ra khỏi trụ. Cặp ảnh sẽ cho thấy cùng một xe buýt ở hai mức che khuất. 

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Người đi bộ đang băng ngang trước sườn xe buýt, giữa vạch vàng đôi và vạch trắng. Cảnh dưới dầm cầu khá sáng. Bánh trước xe buýt trông như nằm trên vỉa hè bên phải, khiến vị trí xe thiếu tự nhiên.
- Nhận xét nhãn: Box xe buýt (vis=0.98) bao cả gương bên phải. Box người (vis=1.00) ôm sát đầu và hai bàn chân. Mask đỏ tách rõ cánh tay người ở đoạn chồng lên sọc tối trên thân xe.
- Cần cải thiện kịch bản: Chỉnh vị trí và góc đặt xe để bánh trước nằm trong lòng đường, sau đó kiểm tra lại khoảng cách giữa đầu xe và mép vỉa hè.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trụ lớn giữa hầm che khuất phần giữa xe buýt. Người đi bộ ở phía trước trụ, nhưng quần áo tối gần như hòa vào vùng bóng đổ. Đây là khung hình khó nhận ra người dù người hiện đủ toàn thân.
- Nhận xét nhãn: Box xe buýt (vis=0.66) trải từ đuôi đến đầu xe, còn mask vàng chỉ phủ hai phần xe lộ ra ở hai bên trụ. Nhãn người (vis=1.00) phù hợp vì cơ thể không bị vật khác che. Nên giữ ảnh làm ví dụ về độ tương phản thấp.
- Cần cải thiện kịch bản: Kiểm tra khoảng cách giữa thân xe và trụ trong mô phỏng. Giữ nguyên vị trí người rồi lấy thêm một khung hình có ánh đèn chiếu vào chân trụ để so sánh mức độ nhận diện người.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Người đi bộ ở sát vạch sang đường, phía trước xe buýt. Cảnh tối, mặt đường phản chiếu ánh đèn và một phần ô tô đỏ lộ ra phía sau đầu xe buýt. Vạch sang đường giúp xác định rõ vị trí người trong tình huống S-01.
- Nhận xét nhãn: Xe buýt (vis=0.99) và người (vis=1.00) có box sát vật. car #6 (vis=0.46) vẫn nhận ra được trong ảnh gốc, nên giữ. car #2 hiển thị vis=0.00, chỉ còn một dấu nhãn rất nhỏ gần bánh sau, nên lọc riêng nhãn này khi huấn luyện.
- Cần cải thiện kịch bản: Điều chỉnh thời điểm car #2 đi sau xe buýt để thu thêm khung hình có phần đầu hoặc đuôi ô tô lộ ra đủ nhận diện.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới dãy dầm cầu, người đi bộ hiện rõ giữa lòng đường, trước sườn xe buýt. Đường kéo dài về bên trái khung hình, nơi có một ô tô ở rất xa. Mặt đường bắt sáng nhưng dấu hiệu mưa chưa rõ.
- Nhận xét nhãn: Box và mask của xe buýt (vis=0.99) và người (vis=1.00) bám sát vật. car #4 cũng có vis=1.00 nhưng chỉ chiếm vài pixel. Xe quá nhỏ do ở xa dù không bị che, nên lọc nhãn này nếu yêu cầu nhận diện được loại vật thể bằng mắt.
- Cần cải thiện kịch bản: Đặt car #4 gần camera hơn trên đoạn đường bên trái để vẫn có xe ở hậu cảnh nhưng kích thước đủ lớn để kiểm tra nhãn.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Bức tường bên trái chiếm nhiều diện tích khung hình và che một phần đuôi xe buýt. Người đi bộ ở sát mép tường, trước bánh sau. Trong ảnh gốc, người rất khó nhận ra vì quần áo tối trùng với nền bánh xe và bóng đổ.
- Nhận xét nhãn: Mask xe buýt (vis=0.80) dừng ở mép tường. Box đỏ bao đủ người (vis=1.00), kể cả hai chân trong vùng tối. Nên giữ ảnh vì nó thể hiện đồng thời hai khó khăn khác nhau: xe bị che và người có độ tương phản thấp.
- Cần cải thiện kịch bản: Lấy thêm khung hình sau khi người bước vài bước ra khỏi vùng tối cạnh tường. Giữ nguyên góc camera để so sánh mức độ nhìn rõ người trước và sau khi đổi nền.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Có hai người ở hai vị trí khác nhau. person #3 đang bước ngang gần bánh trước xe buýt, còn person #29 ở trên vỉa hè bên phải, phía trước tòa nhà. Người thứ hai bổ sung bối cảnh giao thông cho S-01.
- Nhận xét nhãn: Hai người có box và mask riêng. person #3 (vis=1.00) được tách rõ ở vùng chồng lên đầu xe buýt (vis=0.98). Box của person #29 nằm trọn trong ảnh và bao đủ toàn thân dù người ở gần mép phải. Nên giữ cả ba nhãn.
- Cần cải thiện kịch bản: Cho người thứ hai tiến từ vỉa hè đến sát mép đường và lấy thêm khung hình trước khi họ bước xuống. Như vậy bộ ảnh có cả người đang băng qua và người chuẩn bị qua đường.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Xe buýt nằm gần ngang đường, chắn phần lớn tầm nhìn của camera. Một người đi bộ đang bước ngang ngay bánh sau của xe, nhìn rõ từ đầu đến chân. Bố trí người và xe khớp S-01. Trời tối, mặt đường có vùng phản sáng nhưng dấu hiệu mưa chưa rõ.
- Nhận xét nhãn: Box đỏ ôm sát người từ đầu đến chân, mask bám theo dáng người (vis=1.00). Box vàng bao trọn xe buýt, kể cả gương nhô ra bên phải. Ở chỗ người đi bộ che thân xe, mask vẫn tách rõ hai đối tượng (bus vis=0.98).
- Cần cải thiện kịch bản: Bổ sung vài khung hình lúc người mới ló ra ở mép xe buýt để có cả trường hợp bị che một phần. Tăng mức mưa hoặc độ ướt mặt đường để thể hiện cảnh đêm mưa rõ hơn

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Xe buýt nằm gần ngang đường và chiếm phần lớn khung hình. Người đi bộ hiện rõ toàn thân trên lòng đường, ngay trước thân xe và sát vạch trắng đơn. Bố trí này phù hợp với S-01. Trời tối, khôgn thấy có dấu hiệu mưa
- Nhận xét nhãn: Box và mask của xe buýt (vis=0.98) và người đi bộ (vis=1.00) khá sát vật. Riêng nhãn car #2 (vis=0.09) chỉ là một hình chữ nhật nhỏ dưới gầm xe buýt. Phần lộ ra quá ít để nhận diện bằng mắt, nên đề xuất lọc riêng nhãn ô tô này khi dùng ảnh để huấn luyện.
- Cần cải thiện kịch bản: Dịch vị trí ô tô con sang bên trái để đầu xe lộ ra khỏi mép xe buýt. Giữ khung hình hiện tại làm ví dụ che khuất gần hoàn toàn và bổ sung khung hình có mức che nhẹ hơn để so sánh.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: 
    1.Góc nhìn và thời điểm chụp ít thay đổi. Xe buýt thường nằm ngang khung hình, còn người đi bộ chính đã hiện rõ toàn thân phía trước sườn xe. Ngay cả ở ảnh 24 và 27, người khó nhận ra do đứng trong bóng tối nhưng nhãn vẫn ghi vis=1.00. Lô ảnh chủ yếu thể hiện giai đoạn người đã xuất hiện trước camera.
    2.Dấu hiệu mưa chưa rõ. Nhiều ảnh có mặt đường phản chiếu ánh đèn, nhưng khó xác định trời đang mưa hay mặt đường chỉ còn ướt. Điều này thấy rõ ở các ảnh ngoài trời như 01, 18 và 19.
    3.Một số nhãn ô tô có quá ít chi tiết để nhận diện. Ở ảnh 05, 13, 21, 25 và 30, xe buýt che gần hết ô tô phía sau, chỉ để lộ một dải nhỏ. Riêng ảnh 26, ô tô hiện đủ (vis=1.00) nhưng ở quá xa nên chỉ chiếm vài pixel.
- Tình huống còn thiếu: Thiếu nhất là khoảnh khắc người đi bộ vừa ló ra từ sau đầu hoặc đuôi xe buýt, khi camera mới nhìn thấy một phần cơ thể. Cũng cần thêm cảnh có nhiều người băng qua ở các khoảng cách khác nhau và cảnh mưa nặng hạt làm giảm tầm nhìn.
- Đề xuất kịch bản cho lần chạy sau: Cho người đi bộ xuất phát từ phía khuất sau xe buýt và lưu ba khung hình của cùng một lượt chạy: lúc người vừa ló ra, lúc thấy khoảng nửa người và lúc thấy toàn thân. Lặp lại với hai hướng băng qua và các mức mưa nhẹ, vừa, nặng. Khi đặt xe, kiểm tra vị trí bánh so với vỉa hè và khoảng cách đến tường hoặc trụ. Khi rà nhãn ô tô, đối chiếu cả vis lẫn kích thước box để nhận ra hai trường hợp khác nhau: xe bị che gần hết và xe hiện đủ nhưng quá xa.
