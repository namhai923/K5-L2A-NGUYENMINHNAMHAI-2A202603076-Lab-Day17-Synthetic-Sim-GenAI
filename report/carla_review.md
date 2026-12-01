# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Đêm, đường gần như khô, không thấy mưa. Người đi qua trước cửa xe buýt, thấy rõ. Không có xe con phía trước như kịch bản.
- Nhận xét nhãn: Box và mask xe buýt, người đều sát. Không thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mưa và độ ướt mặt đường cho thấy rõ; đặt một xe con ngay trong làn phía trước.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Cành cây phía trước che một góc nóc xe buýt, tường đá bên phải, đường hơi ướt. Không thấy mưa rơi.
- Nhận xét nhãn: Mask xe buýt chừa đúng phần cành cây. Người nhãn tốt.
- Cần cải thiện kịch bản: Giữ làm ca che khuất nhẹ; cho xe chạy ở làn đối diện để cảnh bớt trống.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư có đèn tín hiệu, đường khô. Người ở giữa trước xe buýt. Không có xe nào khác.
- Nhận xét nhãn: Nhãn sát, không thiếu.
- Cần cải thiện kịch bản: Ngã tư nên có vài xe dừng chờ đèn; bật mưa rõ hơn.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Thân cây che đuôi xe buýt; người đứng trước cây, khó thấy vì nền tối. Có một xe con bật đèn chạy bên phải.
- Nhận xét nhãn: Mask xe buýt cắt đúng quanh thân cây. Xe con và người nhãn tốt, giữ.
- Cần cải thiện kịch bản: Thêm vài frame người đi ra từ sau thân cây, bị che một phần.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt quá gần, chiếm gần hết khung hình, có vẻ gần hơn 10–12 m của kịch bản. Không thấy mưa.
- Nhận xét nhãn: Có một nhãn xe con chỉ là vệt mỏng dưới gầm xe buýt, nên lọc. Xe buýt và người giữ.
- Cần cải thiện kịch bản: Giữ đúng khoảng cách xe buýt như kịch bản.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Khu nhà trắng, đường khô, cảnh trống. Bố cục gần giống hệt ảnh 01.
- Nhận xét nhãn: Nhãn sát, không thiếu.
- Cần cải thiện kịch bản: Đổi vị trí người (gần đầu hoặc đuôi xe) để bớt lặp.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Có xe con bên trái bị cắt ở mép ảnh. Một xe khác sau xe buýt chỉ thấy bánh, đèn hậu hắt đỏ xuống đường, trông khá thật.
- Nhận xét nhãn: Xe bên trái giữ. Xe sau xe buýt chỉ thấy gầm, nhãn gần như vô ích, nên lọc.
- Cần cải thiện kịch bản: Thêm frame xe đó ló đầu ra khỏi đuôi xe buýt.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh trong hầm, đèn trắng chói. Trong hầm mà có vũng nước là vô lý, không đúng đêm mưa ngoài trời.
- Nhận xét nhãn: Người tách rõ khỏi xe buýt. Nhãn xe con sau buýt gần như không thấy, lọc.
- Cần cải thiện kịch bản: Bỏ các vị trí trong hầm khỏi kịch bản này.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Khu nhà trắng, đường khô. Người đứng sát bánh trước.
- Nhận xét nhãn: Mask xe buýt phủ cả phần kính nhìn xuyên được, chấp nhận được. Người nhãn tốt.
- Cần cải thiện kịch bản: Thêm người đứng chờ trên vỉa hè bên phải.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Ngoại ô, xe buýt đỗ chéo ở khúc cua, vị trí khá lạ. Có sương nhẹ, không có xe khác.
- Nhận xét nhãn: Nhãn sát, không thiếu.
- Cần cải thiện kịch bản: Chọn đoạn đường thẳng, đông xe hơn.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường rộng, tường gạch, cây lá đỏ. Rất vắng, chỉ có xe buýt và một người.
- Nhận xét nhãn: Nhãn sát, không thiếu.
- Cần cải thiện kịch bản: Vị trí này quá vắng so với mật độ yêu cầu; đổi chỗ hoặc thêm xe, người.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt gần, chắn gần hết khung hình, phía sau là chung cư. Chỉ thấy một người.
- Nhận xét nhãn: Nhãn sát. Nhiều xe và người có trong nhãn nhưng bị che hoàn toàn, cần lọc.
- Cần cải thiện kịch bản: Đặt xe buýt lệch sang một bên để thấy được phố phía sau.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đốm đèn pha rất chói trên tường đá bên phải, trông không thật. Có một xe nhỏ ở xa bên trái.
- Nhận xét nhãn: Xe ở xa quá nhỏ và bị che nhiều, lọc; vệt xe dưới gầm buýt cũng lọc. Người giữ.
- Cần cải thiện kịch bản: Giảm độ chói đèn chiếu lên tường.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Lại là đoạn tường đá (giống ảnh 02, 04, 15, 30). Xe con bên phải bị cắt ở mép ảnh. Góc dưới phải có một vật tối ló vào.
- Nhận xét nhãn: Xe con giữ. Vật tối ở góc phải không có nhãn, cần xem lại có phải xe không.
- Cần cải thiện kịch bản: Hạn chế số ảnh ở cùng một vị trí.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Người vừa ló ra ở đầu xe buýt, sắp bước vào làn xe: đúng tình huống nguy hiểm của kịch bản. Đường ướt rõ.
- Nhận xét nhãn: Nhãn sát, không thiếu.
- Cần cải thiện kịch bản: Thêm frame ngay trước đó, khi người còn bị đầu xe che một nửa.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Có thêm một người phụ nữ đứng trên vỉa hè cạnh ghế đá, khác hẳn người chính. Ảnh đa dạng nhất về người.
- Nhận xét nhãn: Cả hai người nhãn tốt, giữ.
- Cần cải thiện kịch bản: Thêm người phụ kiểu này ở nhiều ảnh hơn.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Xe buýt gần, hơi chéo. Sương thấy rõ ở nền. Không có mưa, cảnh vắng.
- Nhận xét nhãn: Nhãn sát, không thiếu.
- Cần cải thiện kịch bản: Giữ mức sương này, thêm mưa và xe.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Hàng rào gỗ bên phải, đường khô. Chỉ thấy người chính.
- Nhận xét nhãn: Nhãn sát. Nhiều người trong nhãn bị che hoàn toàn, lọc.
- Cần cải thiện kịch bản: Đưa vài người ra vỉa hè trước hàng rào cho thấy được.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư đèn đỏ nhưng không có xe nào chờ, thiếu tự nhiên. Mặt đường phản chiếu đẹp nhất trong các cảnh ngoài trời.
- Nhận xét nhãn: Người đứng nghiêng nên box hẹp nhưng vẫn sát. Giữ.
- Cần cải thiện kịch bản: Thêm xe dừng chờ đèn; dùng mức ướt này cho cả lô.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới cầu cạn mà mặt đường vẫn ướt, hơi vô lý. Không có xe khác.
- Nhận xét nhãn: Nhãn sát, không thiếu.
- Cần cải thiện kịch bản: Tránh đặt cảnh dưới cầu khi chạy mưa.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Xe con bên trái bị đuôi xe buýt che khoảng một nửa, bật đèn pha. Đường ướt. Ca che khuất tốt.
- Nhận xét nhãn: Xe con bị che một phần giữ. Có một nhãn xe chỉ vài pixel, lọc.
- Cần cải thiện kịch bản: Thêm nhiều frame xe đi ra từ sau xe buýt kiểu này.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm, tường bên trái che đuôi xe buýt. Không có mưa, sai bối cảnh.
- Nhận xét nhãn: Mask xe buýt cắt đúng theo mép tường. Người giữ.
- Cần cải thiện kịch bản: Như ảnh 08, bỏ cảnh hầm.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới đường ray trên cao, có ghế đá và cửa hàng. Đường ướt. Vắng người.
- Nhận xét nhãn: Nhãn sát, không thiếu.
- Cần cải thiện kịch bản: Thêm người ngồi ghế đá hoặc đứng trước cửa hàng.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Bãi đỗ ngầm, một cột lớn che giữa xe buýt. Người gần như chìm vào nền tối.
- Nhận xét nhãn: Mask xe buýt tách đúng hai phần, nhưng box bao luôn cái cột. Người giữ làm ca khó.
- Cần cải thiện kịch bản: Tạo kiểu che bởi cột này ở đường ngoài trời thay vì trong hầm.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Tối, có sương, người băng qua trên vạch qua đường, có xe khuất sau đầu xe buýt. Gần đúng kịch bản nhất, chỉ thiếu mưa.
- Nhận xét nhãn: Xe bị che một nửa giữ. Có một nhãn xe chỉ vài pixel, lọc. Người giữ.
- Cần cải thiện kịch bản: Lấy cảnh này làm mẫu, thêm mưa và người chờ ở đầu vạch.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới đường ray trên cao, đường ướt. Có một xe rất nhỏ ở xa.
- Nhận xét nhãn: Xe ở xa quá nhỏ, lọc. Người giữ.
- Cần cải thiện kịch bản: Cho xe chạy gần hơn để đủ lớn.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Rất tối, người đứng sát đuôi xe buýt, chỉ thấy rõ chân. Đúng ca nguy hiểm, khó nhìn.
- Nhận xét nhãn: Box người sát, giữ làm ca thiếu sáng. Mask xe buýt cắt đúng theo tường.
- Cần cải thiện kịch bản: Thêm vài frame người bị đuôi xe che một phần.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Có thêm một người áo caro đỏ trên vỉa hè xa. Đường khô.
- Nhận xét nhãn: Cả hai người nhãn tốt, giữ.
- Cần cải thiện kịch bản: Thêm mưa và xe ở làn đối diện.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư, đường khô, không có xe khác.
- Nhận xét nhãn: Nhãn sát, không thiếu.
- Cần cải thiện kịch bản: Thêm xe chờ đèn; cho người đi theo hướng ngược lại.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đèn pha chói trên tường đá, giống ảnh 13. Xe sau xe buýt chỉ thấy gầm.
- Nhận xét nhãn: Nhãn xe dưới gầm nên lọc. Người giữ.
- Cần cải thiện kịch bản: Đổi vị trí vì nền này lặp nhiều; giảm độ chói đèn.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. Không thấy mưa rơi ở ảnh nào; chỉ một phần ảnh có mặt đường ướt.
  2. Thiếu đa dạng: cùng một xe buýt, cùng hướng, cùng một người đi bộ; nhiều ảnh chung một nền.
  3. Cảnh vắng: nhãn có nhiều xe và người nhưng gần như đều bị xe buýt che hết; có nhiều nhãn rác (vệt dưới gầm, vật quá nhỏ).
- Tình huống còn thiếu: người bị xe buýt che một phần; xe con phía trước trong làn; xe chờ ở ngã tư; trẻ em, người cầm ô, nhóm người.
- Đề xuất kịch bản cho lần chạy sau:
  - Tăng mưa và độ ướt mặt đường cho thấy rõ.
  - Bỏ cảnh trong hầm, bãi đỗ, dưới cầu; mỗi vị trí chỉ vài ảnh.
  - Đổi hướng và góc xe buýt; giữ đúng khoảng cách 10–12 m.
  - Dùng nhiều kiểu người, có trẻ em; chụp lúc người đang ló ra từ sau xe buýt.
  - Thêm xe con phía trước và người trên vỉa hè trong tầm nhìn.
  - Lọc bỏ nhãn bị che gần hết hoặc quá nhỏ.
