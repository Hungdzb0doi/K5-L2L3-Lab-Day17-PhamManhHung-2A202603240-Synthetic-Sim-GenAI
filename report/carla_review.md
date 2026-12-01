# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Trời tối, mặt đường hơi ẩm nhưng nhìn không ra đang mưa hay có sương mù như kịch bản S-01. Xe buýt nằm chắn vuông góc ngay giữa đường trông rất gượng, bánh xe thiếu bóng đổ nên nhìn hơi lơ lửng. Người đi bộ đi ngay trước thân xe, thấy rõ toàn thân; ngoài ra đường trống trơn, thiếu hẳn xe con và các phương tiện xung quanh.
- Nhận xét nhãn: Đủ nhãn cho cả xe buýt và người đi bộ, không bị sót. Box và mask đều bám sát vật thể, cả hai đều rõ và không bị che nhiều nên giữ nguyên.
- Cần cải thiện kịch bản: Đổi vị trí xe buýt cho đỗ sát lề hoặc chếch góc tự nhiên hơn. Tăng mưa và sương mù lên để thấy rõ trời đêm mưa, đồng thời thêm xe con, giao thông xung quanh và các góc có người bị khuất một phần sau xe buýt.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Lỗi vật lý nặng khi xe buýt đâm xuyên thẳng qua thân cây trên dải phân cách, còn đầu xe lại chúi sát bức tường bê tông bên phải. Đường hơi bóng nhưng không thấy mưa rơi hay sương mù, xung quanh trống trơn không có xe khác. Người đi bộ vẫn lặp lại cùng tạo hình cũ, đi ngay trước đầu xe.
- Nhận xét nhãn: Mask của xe buýt cắt theo tán cây phía trước khá chính xác, box và mask của người đi bộ cũng ôm sát. Tuy nhãn đúng nhưng ảnh bị lỗi xuyên vật thể quá nặng nên tốt nhất là loại cả ảnh khỏi tập huấn luyện.
- Cần cải thiện kịch bản: Thêm bước kiểm tra va chạm với cây cối và tường trước khi đặt xe buýt. Đổi sang đoạn đường thoáng hơn, tăng hiệu ứng mưa đêm và đa dạng hóa tạo hình người đi bộ.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Cảnh ngã tư buổi tối khá thoáng nhưng hoàn toàn không thấy hạt mưa hay sương mù như S-01. Xe buýt dừng chắn ngang giữa ngã tư vẫn hơi gượng, người đi bộ băng qua ngay trước thân xe và lộ rõ toàn thân. Đường vắng tanh, thiếu xe con phía trước lẫn giao thông nền.
- Nhận xét nhãn: Đủ nhãn cho xe buýt và người đi bộ, không sót vật thể nào. Box và mask bám rất sát, cả hai đều lớn và rõ nên giữ nguyên.
- Cần cải thiện kịch bản: Bổ sung thêm xe con và phương tiện qua lại ở ngã tư để đúng mật độ kịch bản. Tăng mưa, vũng nước phản chiếu và thêm tình huống người đi bộ ló ra từ phía sau đầu hoặc đuôi xe buýt.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Có thêm một xe con chạy phía xa bên phải nên khung cảnh đỡ trống hơn, nhưng vẫn chưa thấy rõ trời mưa hay sương mù. Xe buýt đỗ ngang đường với phần đuôi gác lên dải phân cách sát gốc cây nhìn khá bất hợp lý. Người đi bộ vẫn là nhân vật cũ đi sát bánh sau xe buýt.
- Nhận xét nhãn: Cả xe buýt, người đi bộ và xe con bên phải đều được gán đủ, box và mask ôm sát. Xe buýt chỉ bị thân cây và tán lá che nhẹ góc trên trái nên giữ nguyên cả ba nhãn.
- Cần cải thiện kịch bản: Căn chỉnh lại vị trí xe buýt cho nằm gọn trong lòng đường thay vì trèo lên dải phân cách. Thêm mưa rơi, đổi tạo hình người đi bộ và đặt thêm xe ở các làn gần hơn.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Bối cảnh phố có vỉa hè rộng và các chậu hoa bên phải, nhưng bánh trước xe buýt lại đâm sát và lấn vào chậu hoa trông thiếu tự nhiên. Trời tối nhưng không thấy hạt mưa hay sương, đường khá vắng. Người đi bộ vẫn cùng nhân vật cũ băng ngang ngay trước thân xe.
- Nhận xét nhãn: Nhãn xe buýt và người đi bộ bám sát, rõ ràng nên giữ. Riêng nhãn xe con nằm dưới gầm xe buýt bị che gần như hoàn toàn, chỉ còn một vệt siêu mảnh không thể nhận ra bằng mắt thường nên cần lọc bỏ để tránh gây nhiễu.
- Cần cải thiện kịch bản: Tránh đặt xe buýt đâm vào vật cản bên lề đường, điều chỉnh góc đỗ tự nhiên hơn. Lọc bỏ tự động các nhãn bị che quá nặng khi xuất dữ liệu và tăng hiệu ứng mưa đêm.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Cảnh ngã rẽ khu nhà dân buổi tối, mặt đường hơi ẩm nhưng nhìn không giống đang có mưa hay sương mù. Xe buýt nằm chắn ngang sát hàng rào bên phải, người đi bộ vẫn lặp lại nhân vật cũ đi ngay trước thân xe. Không có xe con phía trước hay phương tiện xung quanh như S-01 yêu cầu.
- Nhận xét nhãn: Đủ nhãn cho xe buýt và người đi bộ, box và mask đều ôm rất sát, không bị che khuất nên giữ nguyên cả hai.
- Cần cải thiện kịch bản: Thêm xe con và giao thông nền vào gần khu vực camera. Tăng lượng mưa và sương mù, đồng thời cho xe buýt chạy hoặc đỗ theo góc chéo tự nhiên hơn.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Có thêm xe con chạy ở làn ngược chiều bên trái nên cảnh bớt đơn điệu, nhưng vẫn không thấy hạt mưa rơi. Xe buýt nằm chắn ngang hết hai làn bên phải với đuôi chạm sát dải phân cách trông hơi gượng. Người đi bộ vẫn lộ toàn thân ngay trước xe buýt, chưa có tình huống bị che khuất.
- Nhận xét nhãn: Nhãn xe buýt, người đi bộ và xe con bên trái đều sát và rõ nên giữ lại. Tuy nhiên nhãn xe con lọt khe dưới gầm xe buýt bị che gần hết, rất khó nhận diện nên lọc bỏ.
- Cần cải thiện kịch bản: Thêm ngưỡng lọc bỏ các vật thể bị che quá nhiều sau gầm xe. Tăng hiệu ứng mưa, đổi dáng và trang phục người đi bộ, đồng thời tạo thêm ca người bước ra từ phía sau xe buýt.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Bối cảnh nằm hẳn trong đường hầm nên không đúng với yêu cầu đêm mưa ngoài trời của S-01, dù mặt đường có vệt bóng nước. Xe buýt nằm chắn ngang hết lòng hầm, gần chạm cả cột bê tông bên trái lẫn tường gạch bên phải trông rất vô lý. Ngoài người đi bộ cũ thì không thấy rõ xe nào khác.
- Nhận xét nhãn: Nhãn xe buýt và người đi bộ bám sát, rõ nét nên giữ nếu dùng riêng cho cảnh hầm. Nhãn xe con dưới gầm đuôi xe buýt chỉ là một mẩu nhỏ xíu không thể nhận ra là ô tô nên cần lọc bỏ.
- Cần cải thiện kịch bản: Loại bỏ khu vực đường hầm khỏi vùng chọn điểm sinh cảnh cho kịch bản mưa đêm. Nếu cần dữ liệu trong hầm thì phải cho xe buýt chạy đúng chiều làn đường thay vì chắn ngang.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Cảnh trước tòa nhà trắng buổi tối, đầu xe buýt leo hẳn lên vỉa hè và gần chạm tường nhà trông rất gượng. Mặt đường chỉ hơi bóng chứ không thấy mưa rơi hay sương mù. Đường hoàn toàn trống, thiếu xe con và người xung quanh, nhân vật đi bộ vẫn y hệt các ảnh trước.
- Nhận xét nhãn: Đủ nhãn cho xe buýt và người đi bộ, không sót vật thể nào. Mask và box đều ôm sát và nhìn rất rõ nên giữ nguyên cả hai.
- Cần cải thiện kịch bản: Ràng buộc vị trí đặt xe buýt không được leo lên vỉa hè. Bổ sung thêm xe chạy trên đường, tăng hiệu ứng mưa đêm và thay đổi trang phục, dáng đi của người đi bộ.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong khu dân cư buổi tối, mặt đường có các mảng bóng mờ hình ô vuông nhìn hơi giả và không thấy hạt mưa. Xe buýt chắn ngang đường cong với phần đầu lao thẳng lên bãi cỏ sát nhà dân rất phi thực tế. Đường vắng không có xe khác, người đi bộ vẫn lặp lại tạo hình cũ.
- Nhận xét nhãn: Nhãn xe buýt và người đi bộ đều đủ, box và mask bám sát, không bị che khuất nên giữ nguyên.
- Cần cải thiện kịch bản: Kiểm tra vùng hợp lệ trên mặt đường để xe buýt không bị đặt trồi lên bãi cỏ. Tăng hiệu ứng mưa, cải thiện chất liệu phản chiếu mặt đường và thêm xe cộ lưu thông quanh ngã rẽ.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường thẳng có tường gạch thấp bên phải, mặt đường lộ các mảng phản chiếu vuông trông hơi giả và hoàn toàn không thấy mưa hay sương mù. Xe buýt vẫn chắn vuông góc giữa đường, đầu xe sát vỉa hè. Đường trống trơn không có xe con hay người khác như kịch bản S-01.
- Nhận xét nhãn: Gán đủ nhãn cho xe buýt và người đi bộ, không bị thiếu. Box và mask đều sát vật thể, rõ ràng nên giữ nguyên.
- Cần cải thiện kịch bản: Cho xe buýt đỗ sát lề hoặc chếch góc thay vì nằm ngang đường. Tăng mật độ xe con và người đi bộ gần camera hơn, đồng thời tăng mưa và sương mù cho đúng bối cảnh.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Bối cảnh trước khu chung cư buổi tối, xe buýt nằm chắn ngang vạch vàng đôi ở khoảng cách khá gần camera nhưng vẫn thiếu tự nhiên. Không thấy hạt mưa rơi hay sương mù, đường vắng hoàn toàn không có xe khác. Người đi bộ vẫn cùng mẫu cũ bước ngang trước bánh sau xe buýt.
- Nhận xét nhãn: Đủ nhãn cho xe buýt và người đi bộ, mask và box ôm sát, cả hai đều rất rõ nên giữ nguyên.
- Cần cải thiện kịch bản: Bổ sung thêm xe con ở làn đối diện hoặc phía trước và thêm người đi bộ trên vỉa hè. Tăng hiệu ứng mưa đêm và thay đổi khoảng cách, góc xoay của xe buýt để dữ liệu đỡ lặp.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Bối cảnh lặp lại đoạn đường sát tường bê tông cao bên phải giống ảnh 02, đầu xe buýt chiếu đèn thẳng vào tường trông rất gượng, đuôi xe lại chạm dải phân cách. Vẫn không thấy mưa rơi hay sương mù, người đi bộ lặp lại mẫu cũ đi ngay trước thân xe.
- Nhận xét nhãn: Xe buýt và người đi bộ có box, mask rất sát và rõ nên giữ. Hai nhãn xe con phía sau xe buýt đều bị che gần hết (một chiếc chỉ là vệt mảnh dưới gầm, chiếc kia chỉ ló góc rất nhỏ sau đuôi xe), khó nhận ra bằng mắt thường nên lọc bỏ cả hai để tránh làm nhiễu.
- Cần cải thiện kịch bản: Giảm tần suất lặp lại đoạn đường tường bê tông và tránh đặt xe buýt hướng đầu thẳng vào tường. Thêm bộ lọc loại bỏ các nhãn có phần nhìn thấy quá nhỏ, đồng thời tăng mưa và sương mù.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Bối cảnh và bố cục lặp lại rất giống ảnh 04, cũng là đoạn tường bê tông bên phải, xe buýt chắn ngang với đuôi gác lên dải phân cách và một xe con chạy tới từ bên phải. Đường có thêm phương tiện nhưng vẫn không thấy mưa rơi hay sương mù, người đi bộ vẫn y hệt mẫu cũ.
- Nhận xét nhãn: Đủ nhãn cho xe buýt, người đi bộ và xe con bên phải, không bỏ sót. Cả ba đối tượng đều rõ nét, box và mask bám sát nên giữ nguyên.
- Cần cải thiện kịch bản: Đa dạng hóa vị trí sinh cảnh trên bản đồ để tránh lặp lại cùng một góc phố. Chỉnh vị trí xe buýt không đè lên dải phân cách, tăng hiệu ứng mưa đêm và đổi mẫu người đi bộ.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Lại tiếp tục lặp lại đoạn đường tường bê tông bên phải giống ảnh 02 và 13. Đầu xe buýt sát tường, đuôi xe gác lên dải phân cách trông rất gượng. Không thấy mưa rơi hay sương, đường trống trơn không có xe khác, người đi bộ vẫn là nhân vật cũ đi sát trước đầu xe.
- Nhận xét nhãn: Đủ nhãn cho xe buýt và người đi bộ, box và mask ôm sát và rõ ràng nên giữ nguyên.
- Cần cải thiện kịch bản: Tránh lấy quá nhiều ảnh ở cùng một tuyến đường, kiểm tra vị trí xe buýt để không chạm tường hay leo dải phân cách. Bổ sung thêm xe cộ xung quanh và tăng rõ hiệu ứng mưa đêm.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Cảnh phố có ghế đá và hàng cây bên phải, điểm cộng là có thêm người đi bộ thứ hai đứng trên vỉa hè với tạo hình khác nên bớt đơn điệu. Tuy nhiên xe buýt vẫn chắn ngang hết lòng đường và gương chiếu hậu gần chạm sát đầu người đứng trên vỉa hè. Vẫn thiếu hạt mưa rơi và xe con xung quanh.
- Nhận xét nhãn: Gán đủ cả xe buýt và hai người đi bộ, mask tách bạch tốt ngay cả chỗ gương xe gần đầu người trên vỉa hè, box bám sát và rõ nên giữ nguyên cả ba nhãn.
- Cần cải thiện kịch bản: Giữ mật độ người đi bộ đa dạng như ảnh này nhưng đặt xe buýt gọn hơn để không áp sát vỉa hè. Bổ sung thêm xe con lưu thông và tăng hiệu ứng mưa đêm.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đoạn đường rộng có tường gạch bên phải và cầu vượt xa bên trái, mặt đường có mảng phản chiếu hình ô vuông hơi giả và không thấy mưa hay sương mù. Xe buýt nằm chắn vuông góc giữa đường, đường vắng tanh không có xe khác. Người đi bộ vẫn cùng nhân vật cũ đi phía trước đuôi xe buýt.
- Nhận xét nhãn: Nhãn xe buýt và người đi bộ đều đầy đủ, box và mask bám sát, nhìn rõ toàn bộ nên giữ nguyên.
- Cần cải thiện kịch bản: Thêm xe con và giao thông xung quanh cho đúng mật độ S-01. Tăng mưa, làm mặt đường ướt tự nhiên hơn và đổi góc xe buýt cho hợp lý.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đoạn đường hẹp khu dân cư có hàng rào gỗ trắng bên phải, xe buýt chắn kín từ lề này sang lề kia, đuôi gác lên vỉa hè trái còn đầu sát hàng rào trông rất gượng. Mặt đường chỉ hơi bóng, không thấy mưa rơi hay sương. Đường trống hoàn toàn, thiếu xe con và người khác.
- Nhận xét nhãn: Đủ nhãn cho xe buýt và người đi bộ, box và mask ôm sát, rõ ràng nên giữ nguyên.
- Cần cải thiện kịch bản: Không đặt xe buýt chắn ngang trên đường quá hẹp khiến xe leo lên lề. Bổ sung thêm phương tiện và người trên vỉa hè, đồng thời tăng hiệu ứng mưa đêm.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Cảnh ngã tư lớn có đèn đỏ giao thông, xe buýt dừng ngang ngay giao lộ nên đỡ vô lý hơn so với các cảnh đâm tường, nhưng vẫn gần như vuông góc cố định với camera. Không thấy hạt mưa rơi hay sương mù, đường vẫn trống trơn không có xe cộ nào khác. Người đi bộ lặp lại nhân vật cũ đi ngay trước thân xe.
- Nhận xét nhãn: Nhãn xe buýt và người đi bộ bám sát, rõ nét và không sót vật thể nào nên giữ nguyên.
- Cần cải thiện kịch bản: Thêm xe đang dừng đèn đỏ hoặc chạy cắt ngang ngã tư để cảnh tự nhiên hơn. Tăng hiệu ứng mưa đêm, đổi tạo hình người đi bộ và thêm trường hợp người bị khuất một phần sau xe buýt.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Bối cảnh dưới gầm cầu vượt buổi tối, đầu xe buýt đâm sát vào trụ bê tông lớn bên vỉa hè phải trông rất gượng và vô lý. Vẫn không thấy mưa rơi hay sương mù như kịch bản S-01, đường trống không có xe con hay người khác, nhân vật đi bộ vẫn lặp lại mẫu cũ.
- Nhận xét nhãn: Đủ nhãn cho xe buýt và người đi bộ, box và mask đều ôm sát, rõ nét nên giữ nguyên.
- Cần cải thiện kịch bản: Tránh sinh vị trí xe buýt ngay sát trụ cầu vượt. Thêm xe con lưu thông dưới gầm cầu, tăng mưa đêm và tạo thêm tình huống che khuất từ trụ cầu hoặc xe buýt.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư có cầu vượt phía sau, có một xe con bật đèn pha chạy tới từ phía sau đuôi xe buýt bên trái tạo tình huống che khuất khá tự nhiên. Tuy nhiên xe buýt vẫn nằm chắn ngang giữa đường, không thấy hạt mưa rơi và người đi bộ chính vẫn lộ toàn thân ngay trước xe.
- Nhận xét nhãn: Xe buýt, người đi bộ và xe con bên trái đều bám sát và nhận diện rõ (xe con bị che một phần nhưng vẫn thấy rõ đầu xe) nên giữ cả ba. Riêng một nhãn xe con khác cạnh bánh sau xe buýt chỉ là chấm siêu nhỏ gần như không thấy gì nên lọc bỏ.
- Cần cải thiện kịch bản: Duy trì các tình huống xe con bị che một phần như thế này nhưng cần lọc bỏ các nhãn nhiễu quá nhỏ. Tăng hiệu ứng mưa, sương mù và cho xe buýt đặt theo góc hợp lý hơn.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Lại là bối cảnh bên trong đường hầm lặp lại giống ảnh 08 nên không hợp kịch bản đêm mưa ngoài trời. Đuôi xe buýt bị cột bê tông lớn bên trái che khuất một mảng, đầu xe sát tường gạch trắng trông rất phi thực tế. Đường hầm trống trơn, không có xe con hay người nào khác.
- Nhận xét nhãn: Mask và box của xe buýt cắt theo đúng phần nhìn thấy sau cột bê tông rất chuẩn, người đi bộ cũng sát và rõ nên nhãn đạt yêu cầu, tuy nhiên bối cảnh trong hầm không đúng kịch bản chính.
- Cần cải thiện kịch bản: Loại bỏ hoàn toàn đường hầm khỏi danh sách điểm sinh cảnh cho kịch bản mưa đêm. Nếu giữ cảnh hầm thì cần cho xe chạy dọc đúng làn và thêm các phương tiện khác.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới gầm cầu vượt có ghế gỗ bên trái và cửa kính nhà bên phải, đầu xe buýt leo hẳn lên vỉa hè sát mặt tiền tòa nhà trông rất bất hợp lý. Mặt đường hơi bóng nhưng không thấy mưa rơi hay sương mù, đường vắng không có xe khác, người đi bộ vẫn cùng mẫu cũ.
- Nhận xét nhãn: Đủ nhãn cho xe buýt và người đi bộ, box và mask ôm sát, rõ ràng nên giữ nguyên.
- Cần cải thiện kịch bản: Chỉnh lại giới hạn vị trí xe buýt để không trèo lên vỉa hè. Bổ sung thêm xe con, người đi bộ trên vỉa hè và tăng hiệu ứng mưa đêm cho rõ hơn.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Lỗi rất nặng trong đường hầm khi xe buýt đâm xuyên thẳng qua cột bê tông lớn, thân xe bị cột cắt làm đôi cực kỳ phi thực tế. Bối cảnh trong hầm cũng không phù hợp kịch bản đêm mưa, không có xe cộ xung quanh, người đi bộ đứng ngay trước mặt cột tối om.
- Nhận xét nhãn: Dù mask xe buýt tách chuẩn theo cột và nhãn người đi bộ ôm sát, box xe buýt vẫn bao trùm cả cột bê tông ở giữa. Vì ảnh hỏng nặng về mặt vật lý nên loại bỏ cả ảnh khỏi tập huấn luyện.
- Cần cải thiện kịch bản: Bỏ khu vực đường hầm và bắt buộc kiểm tra va chạm với cột, tường trước khi chụp. Đưa kịch bản ra ngoài trời có mưa rõ ràng và thêm giao thông xung quanh.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Bối cảnh ngã tư có vạch kẻ sang đường rất hợp lý cho tình huống người đi bộ băng qua, lại có thêm xe con đang ló đầu từ phía sau đầu xe buýt bên phải. Điểm trừ là vẫn không thấy rõ hạt mưa rơi hay sương mù và xe buýt vẫn nằm chắn ngang khá gần vạch.
- Nhận xét nhãn: Xe buýt, người đi bộ và xe con bên phải đều bám sát (xe con bị che một nửa nhưng vẫn nhận ra rõ nên giữ làm ca che khuất). Còn nhãn xe con dưới gầm đuôi xe buýt chỉ là một chấm siêu nhỏ không nhìn ra được nên lọc bỏ.
- Cần cải thiện kịch bản: Nên nhân rộng các góc có vạch sang đường và xe bị che một phần như ảnh này. Tăng hiệu ứng mưa đêm, thêm bộ lọc nhãn quá nhỏ và đa dạng hóa người đi bộ.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Cảnh dưới gầm cầu vượt khá giống ảnh 20, xe buýt chắn ngang đường với đầu xe sát vỉa hè phải. Mặt đường bóng mờ nhưng không thấy mưa rơi hay sương, người đi bộ vẫn lặp lại nhân vật cũ đi ngay trước thân xe. Tít phía xa bên trái chỉ có một xe con rất mờ.
- Nhận xét nhãn: Nhãn xe buýt và người đi bộ ôm sát, rõ nét nên giữ nguyên. Riêng nhãn xe con ở tít xa bên trái quá nhỏ và mờ, gần như không thể nhận ra là ô tô nên cần lọc bỏ.
- Cần cải thiện kịch bản: Lọc bỏ các vật thể ở quá xa có kích thước quá nhỏ khi xuất nhãn. Thêm xe chạy gần khu vực camera hơn, tăng mưa đêm và đổi góc xe buýt cho tự nhiên.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Đoạn đường kẹp giữa hai bức tường rất cao và tối, đuôi xe buýt bị bức tường tối bên trái che mất một mảng lớn như đâm sát vào tường, đầu xe cũng áp sát tường phải trông rất bí và phi thực tế. Không thấy hạt mưa rơi, xung quanh không có xe nào khác.
- Nhận xét nhãn: Mask và box của xe buýt ôm đúng phần còn nhìn thấy, nhãn người đi bộ cũng bám sát và rõ nên nhãn không sai. Tuy vậy bối cảnh quá tối và xe đặt bất hợp lý nên ít giá trị huấn luyện.
- Cần cải thiện kịch bản: Tránh sinh cảnh ở đoạn đường kẹp giữa tường cao hoặc cửa hầm tối. Chuyển ra khu phố thoáng hơn, tăng ánh sáng đèn đường, hiệu ứng mưa và bổ sung thêm giao thông nền.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Bối cảnh trước khu chung cư khá giống ảnh 12 nhưng có thêm một người đi bộ khác mặc áo kẻ đứng trên vỉa hè bên phải nên đa dạng hơn. Dù vậy xe buýt vẫn nằm chắn ngang giữa đường, không thấy mưa rơi hay sương mù và vẫn thiếu hẳn xe con xung quanh.
- Nhận xét nhãn: Đủ nhãn cho xe buýt và cả hai người đi bộ, không sót đối tượng nào. Box và mask đều bám rất sát, rõ ràng nên giữ nguyên cả ba nhãn.
- Cần cải thiện kịch bản: Bổ sung thêm xe con lưu thông trên đường để đúng mật độ S-01. Đổi vị trí và góc xe buýt tự nhiên hơn, đồng thời tăng rõ mưa rơi và sương mù.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư buổi tối có đèn giao thông và vạch dừng, xe buýt chắn ngang ngay giữa đường với gương chiếu hậu gần chạm cột đèn bên phải. Đường hơi ẩm nhưng không thấy mưa rơi hay sương mù, hoàn toàn vắng bóng xe con và người khác. Người đi bộ vẫn cùng mẫu cũ bước ngang ngay trước xe.
- Nhận xét nhãn: Đủ nhãn cho xe buýt và người đi bộ, box và mask bám sát và rõ nét nên giữ nguyên cả hai.
- Cần cải thiện kịch bản: Thêm xe đang dừng hoặc qua ngã tư để tăng mật độ giao thông. Tăng mưa đêm, đổi tạo hình người đi bộ và thêm trường hợp người bị xe buýt che một phần.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Tiếp tục lặp lại đúng đoạn đường có tường bê tông cao bên phải và dải phân cách bên trái giống các ảnh 02, 13, 15. Đầu xe buýt chiếu đèn sát tường, đuôi chạm dải phân cách trông rất gượng. Không thấy hạt mưa hay sương mù, người đi bộ vẫn lặp lại nhân vật cũ.
- Nhận xét nhãn: Nhãn xe buýt và người đi bộ sát, rõ nên giữ nguyên. Còn nhãn xe con dưới gầm đuôi xe buýt bị che gần hết, chỉ lộ một vệt rất mảnh không nhận diện được nên cần lọc bỏ.
- Cần cải thiện kịch bản: Tránh lặp lại quá nhiều khung cảnh giống nhau trên cùng một đoạn đường. Kiểm tra va chạm khi đặt xe buýt, lọc bỏ tự động các nhãn bị che quá nhiều và tăng hiệu ứng mưa đêm.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Xe buýt đặt chắn vuông góc quá gượng và hay lỗi va chạm:** Gần như ảnh nào xe buýt cũng nằm ngang cố định ngay trước mặt camera, nhiều ảnh bị leo vỉa hè, áp sát tường hoặc đâm xuyên thẳng qua thân cây và cột bê tông trong hầm.
  2. **Không thể hiện được thời tiết đêm mưa và cảnh quá đơn điệu:** Mặt đường chỉ hơi bóng nhẹ chứ không thấy hạt mưa rơi hay sương mù; phần lớn ảnh trống trơn, thiếu xe con và người xung quanh, nhiều đoạn đường (như tường bê tông, đường hầm) bị lặp lại và người đi bộ chính gần như chỉ dùng đúng một nhân vật.
  3. **Nhiều nhãn nhiễu từ xe bị che gần hết hoặc ở quá xa:** Hệ thống tự động gán nhãn cho cả những mẩu xe siêu nhỏ lọt dưới gầm xe buýt hoặc tít xa ngoài tầm nhìn, mắt thường không nhận ra được nên dễ làm hỏng quá trình huấn luyện nếu không lọc.
- Tình huống còn thiếu:
  - Người đi bộ (nhất là trẻ em, người mặc đồ tối màu, người đi xe hai bánh) ló ra bất ngờ từ **phía sau hoặc đầu xe buýt** (bị che khuất một phần) thay vì lúc nào cũng đi lộ rõ toàn thân ngay phía trước thân xe.
  - Thời tiết xấu thực sự như mưa nặng hạt, nước bắn, sương mù dày và đèn pha ngược chiều gây lóa.
  - Bối cảnh giao thông đông đúc giờ cao điểm, đường hẹp hoặc ngõ nhỏ nhiều xe đỗ, với góc nhìn và khoảng cách xe buýt đa dạng hơn.
- Đề xuất kịch bản cho lần chạy sau:
  - Loại bỏ các điểm sinh cảnh trong đường hầm, gần trụ cầu hoặc đường quá hẹp; bật kiểm tra va chạm để xe buýt không xuyên cây, xuyên cột hay leo lên vỉa hè, đồng thời thay đổi góc đỗ và khoảng cách xe buýt cho tự nhiên.
  - Tăng mạnh hiệu ứng mưa rơi, vũng nước phản chiếu và sương mù để đúng tinh thần đêm mưa; bổ sung thêm đèn pha xe ngược chiều.
  - Đa dạng hóa tạo hình người đi bộ, thêm các frame người bị xe buýt che một phần, kéo mật độ xe con và người lại gần vùng camera hơn, và đặt ngưỡng lọc tự động loại bỏ các nhãn quá nhỏ hoặc bị che gần hết trước khi xuất dữ liệu.
