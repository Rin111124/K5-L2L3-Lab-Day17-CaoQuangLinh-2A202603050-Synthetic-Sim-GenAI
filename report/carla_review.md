# Report review lô ảnh CARLA

Đối chiếu 30 ảnh với [kịch bản S-01](../SCENARIO.md). Trong mỗi cặp, ảnh đầu là ảnh gốc, ảnh sau hiển thị khung bao và mask (vùng pixel thuộc từng đối tượng). Kích thước khung tính theo chiều rộng × chiều cao. Chỉ số `visibility` là tỷ lệ diện tích đối tượng còn nhìn thấy theo [nhãn CARLA](../labels_carla/README.md).

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Xe buýt chắn ngang vạch đôi, người đi bộ hiện rõ giữa hai bánh xe. Trời tối nhưng mặt đường chỉ phản sáng nhẹ, khó nhận ra mưa đang rơi.
- Nhận xét nhãn: Mask người tách được chân khỏi mặt đường và thân khỏi sọc xanh trên xe. Chỉ hai đối tượng có phần nhìn thấy là người và xe buýt. Giữ ảnh làm mẫu người lộ toàn thân.
- Cần cải thiện kịch bản: Giữ nguyên góc máy, tăng mưa từ 42 lên 70 và chụp lại cùng vị trí để so dấu mưa trên mặt đường.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Xe buýt nằm ngang sát tường đá, bánh sau ở sát bó vỉa. Cành lá phủ lên dải cửa sổ, còn người đi bộ ở ngay trước bánh phía đầu xe. Có vệt phản chiếu đèn trên đường.
- Nhận xét nhãn: Mask xe buýt chừa khoảng lá cây che cửa sổ. Người chồng hình lên bánh xe nhưng vẫn thấy trọn, phù hợp với visibility 1,00.
- Cần cải thiện kịch bản: Dịch điểm đặt xe buýt ra khỏi bó vỉa và chụp thêm lúc người vừa ló qua đầu xe.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ở giao lộ có đèn tín hiệu, người đi bộ ngang vạch vàng phía trước sườn xe buýt. Đường sáng dưới đèn, viền người hơi nhòe, ít dấu hiệu để xác định cường độ mưa.
- Nhận xét nhãn: Khung người 40×120 px bao từ đầu đến chân. Mask và khung xe buýt tách được người dù màu quần gần với mặt đường.
- Cần cải thiện kịch bản: Lấy thêm hai thời điểm trên cùng quỹ đạo, một khi người mới lộ đầu và một khi đã qua hẳn sườn xe.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Thân cây bên trái chắn đuôi xe buýt. Người ở sát bánh sau, trên phần vỉa hè, trong khi xe con đỏ hiện rõ ở đường bên phải. Ảnh thể hiện tình huống sát mép đường hơn là giữa làn.
- Nhận xét nhãn: Overlay tách đủ ba đối tượng. Mask xe buýt dừng ở thân cây, khung xe con 129×39 px nằm gọn trên xe đỏ. Nên giữ cả ba.
- Cần cải thiện kịch bản: Cho điểm kết thúc quỹ đạo người nằm sâu hơn vào làn xe, chụp cả lúc rời vỉa hè và lúc đi tới giữa làn.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt chiếm gần hết chiều ngang trước khu lát gạch có chậu cây. Người hiện trọn giữa đường, còn chỗ trống dưới gầm chỉ để lộ một dải rất mảnh.
- Nhận xét nhãn: Nhãn car #4 có khung 77×5 px nhưng chỉ 55 pixel thuộc xe, tương ứng 1,2% diện tích tham chiếu. Giữ nhãn gốc, bỏ qua khung này khi đánh giá khả năng nhận diện xe con.
- Cần cải thiện kịch bản: Dịch xe con sang bên cho đến khi phần đầu xe ló khỏi thân xe buýt, rồi lấy thêm một ảnh để đối chiếu.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Xe buýt chắn đoạn đường cong cạnh ngôi nhà mái đỏ. Người đi bộ ở nửa phải của xe buýt, thấy rõ cả hai chân trên nền đường tối. Ánh đèn tạo một vệt sáng ở lề phải.
- Nhận xét nhãn: Khung người 44×138 px sát dáng đi, mask tách được hai chân. Gương nhô ra bên phải khiến khung xe buýt rộng hơn phần thân màu trắng.
- Cần cải thiện kịch bản: Đặt điểm bắt đầu của người phía sau đầu xe buýt, lấy thêm ảnh khi mới thấy vai và một chân.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Ngoài người và xe buýt còn có xe con ở mép trái và một phần xe khác dưới gầm buýt. Đây là cảnh có nhiều phương tiện cùng xuất hiện trong khung hình.
- Nhận xét nhãn: Giữ car #12 dù khung chạm biên trái. Với car #7 dưới gầm, chỉ 18,3% hiện ra trong khung 82×18 px. Tách trường hợp này khi đánh giá xe bị che nặng.
- Cần cải thiện kịch bản: Lấy thêm khung hình trước và sau lúc hai xe con đi ngang, để có cả xe nguyên hình ở mép trái và xe ló dần sau gầm.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Đèn trong hầm chiếu sáng tường gạch và phản xuống nền. Người đi ngang trước bánh sau, giữa trụ tối và thân xe sáng. Nền ướt phù hợp với bối cảnh, nhưng ở trong hầm khó quan sát mưa rơi.
- Nhận xét nhãn: Người hiện trọn trong khung 49×138 px. Ngay dưới đuôi xe buýt có nhãn car #2 chỉ 38×9 px, visibility 3,1%, quá ít chi tiết để nhận dạng bằng mắt.
- Cần cải thiện kịch bản: Chuyển điểm gặp nhau đến cửa hầm, giữ một ảnh trong vùng tối và một ảnh ngoài trời để thấy sự thay đổi ánh sáng và mưa.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Xe buýt chắn ngang đường cạnh dãy nhà trắng. Người ở làn bên phải, chân nằm ngay trên vạch trắng chéo. Mặt đường sáng gần bằng vỉa hè, mưa khó thấy.
- Nhận xét nhãn: Mask người kết thúc ở bàn chân, không lan theo vạch sơn. Hai nhãn nhìn thấy là người và xe buýt, đều đủ lớn để giữ.
- Cần cải thiện kịch bản: Giữ vị trí người và vạch sơn, hạ góc mặt trời từ −8° xuống −12° để có thêm cảnh tối hơn trên cùng nền sáng.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong, đầu xe buýt hướng về dải cỏ bên phải. Người chồng lên bánh sau tối màu, còn khoảng đường phía trước khá trống.
- Nhận xét nhãn: Khung người 45×129 px. Sự chồng hình có thể gây nhầm bằng mắt, nhưng mask vẫn tách được người ở phía trước bánh và visibility đạt 1,00.
- Cần cải thiện kịch bản: Xoay xe buýt theo tiếp tuyến của khúc cua thêm khoảng 20° để có góc nhìn chéo và vị trí dừng sát làn hơn.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Người ở gần giữa khung, trước xe buýt, phía sau là tường gạch và hàng cây. Mặt đường có từng mảng phản sáng, nhưng trời và nền khá đồng đều.
- Nhận xét nhãn: Người cao 115 px, thấy rõ từ đầu đến chân. Mask xe buýt đi theo hai bánh và chừa nền đường giữa chúng. Giữ hai nhãn.
- Cần cải thiện kịch bản: Cho một xe con đi qua khoảng trống phía sau đuôi xe buýt để bổ sung giao thông nền cho đoạn đường này.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt ở gần, đuôi gần mép trái ảnh. Người đi sát bánh sau ngay cạnh vạch vàng đôi, phía phải là dãy cửa gara. Không thấy xe con ở khoảng đường trống trước camera.
- Nhận xét nhãn: Người vẫn hiện trọn trong khung 52×146 px dù áo và bánh xe tối gần nhau. Khung xe buýt 680×302 px còn nằm trong ảnh.
- Cần cải thiện kịch bản: Lùi camera thêm khoảng 3 m, giữ vị trí người để thu được nhiều làn đường và đủ khoảng trống hai bên xe buýt.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đèn rọi thành một đốm trắng trên tường đá bên phải. Người đi bộ ở làn giữa, hai phần xe con chỉ ló ở bên trái xe buýt và dưới gầm.
- Nhận xét nhãn: Car #17 ló bên trái 23×29 px, còn 26,5%, có thể giữ cho nhóm che khuất. Car #2 dưới gầm chỉ cao 6 px, còn 2,8%, nên bỏ qua khi chấm phát hiện xe.
- Cần cải thiện kịch bản: Giãn khoảng cách giữa hai xe con theo hướng chạy để ít nhất một xe lộ trọn đầu hoặc bánh cạnh đuôi xe buýt.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Người đi bộ hiện rõ giữa lòng đường. Phía phải, một xe con đỏ đứng tách khỏi đầu xe buýt nhưng bị mép ảnh cắt mất một phần. Ánh đèn hắt lên tường phía sau.
- Nhận xét nhãn: Khung car #14 kết thúc đúng ở biên phải của ảnh rộng 960 px, mask vẫn bao được phần thân đỏ nhìn thấy. Giữ nhãn xe này cùng người và xe buýt.
- Cần cải thiện kịch bản: Mở FOV ngang từ 90° lên 100° ở lần chụp kế tiếp để thu cả chiếc xe đỏ, sau đó so với trường hợp bị cắt biên.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Người đi bộ ở sát đầu xe buýt bên tường đá, trên nền bánh xe tối. Đường có phản sáng ở giữa, xe buýt chắn ngang cả phần bó vỉa bên trái.
- Nhận xét nhãn: Dù màu quần gần với màu bánh xe, người vẫn gần như lộ hết (99,9%). Khung 38×122 px và mask đi theo dáng người. Giữ làm mẫu đối tượng ít tương phản.
- Cần cải thiện kịch bản: Dời điểm người xuất hiện sang phía khuất của đầu xe buýt, chụp ngay khi bước qua mép đầu xe để bổ sung ca người bị che.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Có hai người ở phía phải. Một người đi trước bánh xe buýt, người mặc áo xanh đứng trên vỉa hè cạnh ghế. Chỉ người thứ nhất đang ở sát làn xe.
- Nhận xét nhãn: Hai người có hai mask và hai khung riêng. Người trên vỉa hè cao 187 px, người trước bánh cao 145 px. Nên giữ cả hai để phân biệt người ở lề với người đang sang đường.
- Cần cải thiện kịch bản: Cho người trên vỉa hè bắt đầu bước xuống đường muộn hơn người thứ nhất để có thêm thời điểm hai quỹ đạo giao nhau.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Xe buýt lớn chắn đường trước bức tường gạch. Người đã đi sang nửa trái của ảnh, cạnh bánh sau và vạch đôi. Đường loang sáng ở trái, hầu như trống ở phải.
- Nhận xét nhãn: Khung người 53×148 px ôm được tư thế bước chân. Mask tách phần chân khỏi bánh sau, phù hợp với người nhìn thấy hoàn toàn.
- Cần cải thiện kịch bản: Đảo chiều băng qua đường và lấy ảnh ở cùng vị trí bánh sau để thay đổi hướng mặt và dáng bước trong mẫu.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt chiếm 726 trong 960 px bề ngang. Người nằm trước thân trắng, bên cạnh mũi tên rẽ phải trên đường. Tỷ lệ người và xe lớn, còn ít chỗ quan sát giao thông phía sau.
- Nhận xét nhãn: Khung người 52×163 px, mask theo tay và chân. Mũi tên sơn trắng nằm ngoài mask. Giữ ảnh làm ví dụ người ở gần camera.
- Cần cải thiện kịch bản: Tăng khoảng cách camera–xe buýt lên 15–18 m để thu nhiều hơn phần giao lộ mà vẫn thấy được người trước sườn xe.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Xe buýt chắn một giao lộ có đèn đỏ và hàng nhà gạch. Người nhìn nghiêng ngay trước thân xe, dáng hẹp, phần mặt đường trước người khá trống.
- Nhận xét nhãn: Khung người chỉ rộng 27 px nhưng cao 126 px. Mask và RGB cùng cho thấy dáng hẹp, toàn thân còn nhìn thấy nên giữ khung này.
- Cần cải thiện kịch bản: Thay đổi hướng băng qua khoảng 30° so với quỹ đạo hiện tại để bổ sung góc nhìn chếch vào thân người tại giao lộ.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Cảnh dưới kết cấu dầm trên cao, người đi trước bánh phía đầu xe, ngay bên trái một trụ lớn. Nền đường có phản sáng, còn mái phía trên làm dấu hiệu mưa khó đọc.
- Nhận xét nhãn: Khung người 41×128 px tách được chân khỏi bánh xe. Người và xe buýt đều có mask, trụ cạnh đầu xe nằm ngoài mask xe.
- Cần cải thiện kịch bản: Dời điểm giao cắt ra sát mép phần đường có mái, lấy thêm ảnh khi người chuyển từ vùng dưới dầm sang vùng ngoài trời.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Người đi cạnh vạch vàng trước bánh sau. Một xe con tối màu ló khỏi đuôi xe buýt ở bên trái, đèn xe phản chiếu lên mặt đường.
- Nhận xét nhãn: Car #4 lộ 58%, đủ hình dáng để giữ. Car #2 chỉ có 9 pixel trong khung 6×2 px, nên bỏ qua khi chấm phát hiện. Hai nhãn xe này có mức quan sát rất khác nhau.
- Cần cải thiện kịch bản: Điều chỉnh thời điểm xe con chạy qua để thu thêm lúc car #4 vừa ló đèn, rồi lúc toàn bộ đầu xe đã ra khỏi đuôi xe buýt.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm, trụ lớn bên trái che một phần đuôi xe buýt. Người đứng trước phần thân sáng gần bánh trước, còn nửa trái mặt đường khá tối.
- Nhận xét nhãn: Mask xe buýt dừng theo cạnh xiên của trụ, visibility còn 86,2%. Người không bị trụ chắn và có khung riêng 44×137 px. Giữ cả hai.
- Cần cải thiện kịch bản: Dịch camera ngang khoảng 1 m qua các vị trí an toàn trong làn để thay đổi phần đuôi xe bị trụ che, giữ nguyên vị trí người.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Xe buýt chắn đoạn đường dưới dầm, sát dãy cửa xanh và vỉa hè bên phải. Người ở ngay giữa lòng đường. Cảnh sáng đều, tương đối khó nhận ra điều kiện đêm mưa.
- Nhận xét nhãn: Khung người 49×153 px sát dáng bước, mask tách bàn chân khỏi nền xám. Xe buýt có khung rộng 683 px, bao cả gương phía đầu xe.
- Cần cải thiện kịch bản: Chụp thêm ở đầu đoạn dầm với đèn đường yếu hơn, giữ cùng khoảng cách để so độ rõ của người ở hai mức sáng.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trụ hầm che phần giữa thân xe buýt, chia xe thành hai mảng nhìn thấy. Người nằm ngay trước mặt trụ và rất tối, khó nhận ra nếu chỉ nhìn ảnh gốc.
- Nhận xét nhãn: Mask xe buýt chừa đúng vùng trụ dù một khung bao cả hai mảng, visibility còn 66%. Người vẫn lộ toàn thân (100%). Giữ làm mẫu người ít tương phản trên nền tối.
- Cần cải thiện kịch bản: Giữ vị trí trụ và xe, dịch quỹ đạo người từ vùng bóng sang vùng đèn bên phải rồi lấy ảnh ở cả hai vị trí.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Người đi ngay trên vạch sang đường, cạnh bánh trước xe buýt. Cảnh tối, nền ướt hắt ánh đèn, một phần xe đỏ ló ra sau đầu xe buýt bên phải. Đây là cảnh gần với S-01.
- Nhận xét nhãn: Car #6 ở bên phải lộ 45,7% trong khung 57×36 px, còn đủ để giữ. Car #2 chỉ chiếm 7 pixel trong khung 3×3 px, nên bỏ qua khi đánh giá. Mask người tách khỏi vạch trắng.
- Cần cải thiện kịch bản: Giữ nguyên vạch sang đường và ánh sáng, chụp thêm lúc người vừa ló khỏi đầu xe buýt để kết hợp nền tối với che khuất một phần.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới dãy dầm sáng, người đi ngang giữa hai bánh xe buýt. Ở rất xa phía trái có một chi tiết nhỏ trên làn đường, khó nhận ra là xe từ ảnh gốc.
- Nhận xét nhãn: Car #4 có visibility 100% nhưng khung chỉ 9×4 px với 27 pixel thuộc xe. Nên bỏ qua đối tượng quá nhỏ này khi chấm phát hiện, vẫn giữ người và xe buýt.
- Cần cải thiện kịch bản: Đưa điểm xuất hiện của xe con gần camera hơn cho đến khi khung đạt khoảng 20×20 px trở lên, rồi so với ảnh xe ở xa.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Mảng tường tối chiếm phần lớn bên trái, che đuôi xe buýt. Người sát mép tường, gần như lẫn vào bánh sau. Vệt sáng ở mặt đường giúp thấy chân rõ hơn thân.
- Nhận xét nhãn: Xe buýt còn 79,7% diện tích nhìn thấy. Người có khung hẹp 29×131 px nhưng visibility 100%, phù hợp với dáng tối trước bánh xe. Giữ làm ca khó do thiếu tương phản.
- Cần cải thiện kịch bản: Dịch điểm cắt của người sang phải khoảng 1 m để người đi từ nền bánh xe tối sang nền thân xe sáng trong cùng cảnh.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Một người đi ngay trước đầu xe buýt, người khác đứng xa hơn trên vỉa hè phải cạnh dãy nhà. Cả hai đều rõ hình, chỉ người gần xe đang ở dưới lòng đường.
- Nhận xét nhãn: Hai khung người tách biệt, lần lượt 53×152 và 40×92 px. Khung nhỏ sát mép phải vẫn trọn trong ảnh và mask không lẫn với cửa nhà. Giữ cả hai.
- Cần cải thiện kịch bản: Thay đổi điểm đứng của người thứ hai dọc vỉa hè, thêm thời điểm người đó bị đầu xe che một phần.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Xe buýt chắn giao lộ có đèn tín hiệu, người đứng trước bánh sau. Viền người và bánh xe hơi nhòe, có vệt phản sáng gần lề phải. Mưa kém rõ hơn hiệu ứng ánh đèn.
- Nhận xét nhãn: Khung người 40×131 px bao hết dáng dù ranh giới trên RGB hơi mờ. Mask tách riêng người khỏi bánh trùng phía sau, không có lý do loại vì che khuất.
- Cần cải thiện kịch bản: Chụp cặp ảnh ở cùng vị trí với thời gian phơi sáng ngắn hơn và bằng mức hiện tại, so độ rõ ở chân người và mép bánh xe.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Xe buýt chắn ngang làn sát tường đá, mảng sáng tròn trên tường nằm ngay bên phải đầu xe. Người đi giữa hai bánh, trong khi xe con phía sau gần như khuất hết.
- Nhận xét nhãn: Car #2 chỉ lộ dải 81×11 px dưới gầm, visibility 9,4%. Giữ thông tin che khuất, bỏ qua dải này khi chấm phát hiện xe thường. Người cao 117 px vẫn hiện trọn.
- Cần cải thiện kịch bản: Lùi xe con theo quỹ đạo đến khi đầu xe xuất hiện ngoài đuôi xe buýt, lấy thêm một ảnh xe con có hình dáng dễ nhận biết.

## Tổng kết cả lô

### Ba vấn đề lặp lại

1. **Người đi bộ gần như luôn hiện trọn.** Cả 30 ảnh đều có xe buýt chắn ngang, nhưng người chính (#3) còn nhìn thấy từ 99,9% đến 100% trong mọi ảnh. Ở ảnh 24 và 27, người khó nhận ra vì đứng trên nền tối. Hai ảnh này kiểm tra độ tương phản, còn tình huống người bất ngờ ló ra từ phía khuất của xe vẫn thiếu.
2. **Dấu hiệu mưa chủ yếu là mặt đường phản sáng.** Ảnh 02 có vệt đèn trên đường ướt, ảnh 25 có vạch sang đường sáng trên nền tối. Ở các ảnh trong hầm như 08, 22 và 24, đèn trần cũng tạo phản chiếu tương tự. Một ảnh tĩnh như vậy chưa đủ để xác nhận mức mưa 42 của kịch bản.
3. **Bố cục và mật độ đối tượng trong tầm nhìn ít thay đổi.** Có 18/30 ảnh chỉ thấy một xe buýt và một người. Trong 10 ảnh có pixel xe con, có trường hợp xe chỉ là một dải dưới gầm hoặc vài pixel ở xa. Hai ảnh còn lại (16, 28) có thêm người trên vỉa hè. Đây là số đối tượng nhìn thấy qua camera, chưa đủ để suy ra mật độ trên toàn bản đồ.

### Tình huống còn thiếu

Thiếu nhất là chuỗi ảnh cùng cảnh từ lúc người còn sau xe buýt, vừa lộ vai hoặc chân, cho tới lúc đi hẳn vào làn. Cũng cần thêm cảnh mưa nhìn rõ ngoài trời, người đi theo hai chiều, nhiều kiểu người đi bộ và xe con đi qua giao lộ với phần thân đủ lớn để nhận dạng.

### Đề xuất cho lần chạy sau

- **Ưu tiên thời điểm người xuất hiện.** Đặt người sau đầu hoặc đuôi xe buýt, cho đi ngang qua tầm nhìn của camera và lưu ảnh ở các mức nhìn thấy khoảng 0%, 25%, 50%, 75% và 100%. Với mức 0%, giữ ảnh làm mốc trước khi xuất hiện và để trống khung người.
- **Tách ảnh hưởng của mưa và ánh sáng.** Chọn một giao lộ ngoài trời có vạch sang đường như ảnh 25. Giữ cố định camera và quỹ đạo, lần lượt thử mức mưa 0, 42 và 70 ở góc mặt trời −8°. So sánh dấu mưa trên nền tối và phản chiếu trên vạch sơn ở cùng thời điểm người đi qua.
- **Đổi góc xe và thời điểm xe nền đi qua.** Thử xe buýt nằm ngang và lệch 20° ở hai khoảng cách 10–12 m và 15–18 m. Cho xe con lần lượt xuất hiện ở hai bên xe buýt. Khi chọn ảnh, ghi riêng trường hợp xe bị che, xe ở xa và xe bị cắt biên vì mỗi trường hợp đòi hỏi cách đánh giá khác nhau.
