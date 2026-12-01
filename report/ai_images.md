# Ảnh sinh bằng AI

## Cách sinh và chọn ảnh

Chạy một lượt notebook mẫu trong [GUIDE.md](../GUIDE.md) trên Google Colab, dùng Diffusers với Stable Diffusion v1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`). Mỗi prompt sinh 5 ảnh PNG ở kích thước 768 × 432 px. Tổng cộng sinh **25 ảnh**, giữ **20 ảnh** để gán nhãn và loại **5 ảnh**. Mỗi nhóm giữ 4 ảnh. Nhóm được xác định theo prompt lúc sinh. Mức độ thể hiện tình huống được ghi riêng dưới đây.

| Nhóm | Prompt đã chạy | Ảnh loại và lý do |
|---|---|---|
| G1 | `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus` | `g1_01.png` có xe xanh giữa ngõ và người ngồi trên xe hai bánh ở mép phải. Không thấy trẻ bước ra từ sau xe buýt. |
| G2 | `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections` | `g2_02.png` chủ yếu là các đốm sáng mất nét và ảnh phản chiếu. Không nhận diện được người hay bố cục làn đường. |
| G3 | `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime` | `g3_01.png` có hai hướng nhìn tách sang hai bên một mảng tường lớn giữa ảnh, khiến góc quan sát từ xe khó diễn giải. |
| G4 | `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside` | `g4_02.png` có sương nhưng phía trước gần như chỉ còn một đốm đèn đỏ. Ảnh bổ sung ít thông tin ngoài cảnh đường trống đã giữ. |
| G5 | `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians` | `g5_00.png` nhìn từ trên cao. Nhiều người và xe ở tiền cảnh dính vào nhau hoặc méo đến mức khó xác định đường bao. |

## Đối chiếu với kịch bản

| Nhóm | Quan sát trên ảnh giữ lại |
|---|---|
| G1 · Trẻ em và xe buýt | `g1_00.png` có xe buýt bên trái và trẻ đứng ở mép phải, cách xa xe. Trong `g1_02.png`, trẻ đang bước trên đường nhưng đã lộ toàn thân. Lô này có trẻ ở lòng đường, song chưa thể hiện rõ khoảnh khắc trẻ vừa ló ra từ sau xe buýt. |
| G2 · Đêm mưa | `g2_04.png` thể hiện rõ vệt mưa dưới đèn và ánh đèn xe phản xuống đường. Ở `g2_01.png` có một dáng người nhỏ gần mép vùng phản chiếu, khó kết luận người đang băng qua. Hai ảnh còn lại phù hợp để kiểm tra cảnh nhòe sáng hơn là nhận diện người. |
| G3 · Ngõ hẹp ban ngày | `g3_00.png` có người đội nón đi sát tường trái, người đi xe hai bánh và ô tô phía xa. Ở `g3_04.png` dễ thấy dãy ô tô đỗ dọc lề phải. Các chi tiết người đi bộ và xe đỗ nổi bật ở những ảnh khác nhau. |
| G4 · Tầm nhìn hạn chế | `g4_01.png` có một ô tô nhỏ trong sương. Ở `g4_04.png`, đuôi xe buýt và đèn đỏ phía trước vẫn nhận ra được. `g4_00.png` là cảnh đường trống trong sương. Người ở lề như mô tả trong prompt chưa hiện rõ. |
| G5 · Giờ tan tầm | `g5_01.png` có hai xe buýt giữa dòng xe, tiền cảnh có nhiều người đi xe hai bánh. `g5_03.png` cho thấy nhiều hàng ô tô sít nhau. Mật độ cao thể hiện rõ nhưng góc máy thường cao hơn camera gắn trên ô tô, một số xe và người ở xa hòa vào nhau. |

## Gán nhãn

Dùng YOLO26m để đề xuất khung ban đầu, sau đó rà ảnh gốc, sửa lớp và biên, bỏ khung trùng hoặc khung trên ảnh phản chiếu, bổ sung vật thể thấy rõ. Người lái xe hai bánh thuộc lớp `person`. Khung bao phần nhìn thấy, với cờ `occluded` cho vật bị che. Những vùng quá nhỏ hoặc không phân biệt được hình người hay xe được bỏ qua.

| Nhóm | Ảnh | person | car | bus |
|---|---:|---:|---:|---:|
| G1 | 4 | 14 | 10 | 2 |
| G2 | 4 | 1 | 7 | 0 |
| G3 | 4 | 11 | 10 | 0 |
| G4 | 4 | 0 | 2 | 1 |
| G5 | 4 | 31 | 121 | 3 |
| **Tổng** | **20** | **57** | **150** | **6** |

Khi rà lại trên ảnh gốc, người mặc đồ xanh ở lề phải của `g1_02.png` được gộp về một khung. Ở `g5_01.png`, xe vàng trước xe buýt có bánh trước và càng lái kiểu xe máy nên bỏ khung `car`. Một số ô tô ở hàng giữa của `g5_03.png` được bổ sung sau khi phóng to. Ở xa hơn, nhiều thân xe do AI sinh liền vào nhau, nên số đếm chỉ gồm những đối tượng còn phân biệt được trên ảnh.

Ba ảnh có danh sách khung trống trong [boxes.xml](../ai_images/boxes.xml). Ở `g2_00.png` và `g2_03.png`, các vệt sáng và bóng phản chiếu làm mất đường bao vật thể. Ở `g4_00.png`, mặt đường và hàng cây còn rõ nhưng không thấy người hay phương tiện đủ rõ để gán nhãn.

## So với lô CARLA

Ảnh AI bổ sung được những điều kiện ít gặp trong 30 ảnh CARLA. Mưa rơi thấy rõ hơn ở `g2_04.png`, sương làm mờ một chiếc ô tô đang đi phía trước ở `g4_01.png`, còn `g5_01.png` có nhiều người và xe cùng tranh chấp vùng nhìn. Đổi lại, prompt khó kiểm soát quan hệ giữa các vật thể. G1 có cả trẻ và xe nhưng chưa tái hiện thuyết phục tình huống che khuất cần bù cho CARLA. Các góc chụp cao ở G5 cũng hạn chế việc dùng lô này để đại diện cho tầm nhìn của người lái.

Với CARLA, có thể đối chiếu khung người tối trước trụ hầm với mask và chỉ số visibility để biết họ hiện trọn hay bị che. Với ảnh AI, đường biên phải đọc từ RGB. Khi đèn phản xuống nước hoặc hai người nhập vào nhau, mức độ che khuất và số đối tượng có thể xác định kém chắc chắn hơn. [Báo cáo review CARLA](carla_review.md)
