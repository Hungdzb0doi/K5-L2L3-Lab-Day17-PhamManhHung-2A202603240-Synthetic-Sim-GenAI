# Ảnh sinh bằng AI

- **Model / công cụ:** Stable Diffusion v1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`) chạy trên Google Colab (T4 GPU) qua thư viện `diffusers`, kích thước ảnh `768×432`.
- **Prompt (ghi các prompt đã dùng):**
  - `G1`: `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus, realistic`
  - `G2`: `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections, realistic`
  - `G3`: `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime, realistic`
  - `G4`: `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside, realistic`
  - `G5`: `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians, realistic`
  - `negative_prompt` dùng chung: `cartoon, anime, drawing, painting, blurry, deformed, extra limbs, distorted car`
- **Số ảnh sinh ra:** 30 (6 ảnh mỗi nhóm) — **Số ảnh giữ lại:** 21 (`G1`: 4, `G2`: 4, `G3`: 5, `G4`: 4, `G5`: 4; đã loại 9 ảnh lỗi/trống/sai góc nhìn).
- **Lỗi thường gặp ở ảnh AI:**
  - Hay sai góc nhìn camera hoặc bỏ sót vật thể trong prompt: nhóm `G5` dễ ra góc chụp từ trên cao xuống thay vì góc dashcam; nhóm `G4` có ảnh đường trống hoàn toàn không có xe hay người; nhóm `G1` có ảnh không có xe buýt hoặc chụp quá cận.
  - Vật thể và bối cảnh dễ bị biến dạng: ở cảnh đông đúc (`G5`) ô tô hay bị méo và dính liền vào nhau; ở cảnh đêm mưa (`G2`) mặt đường dễ bị biến thành mặt sông ngập nước, bóng người nhòe; biển số và biển hiệu ra chữ vô nghĩa.
  - Khó kiểm soát bố cục chi tiết: ví dụ trong ngõ hẹp (`G3`) model chủ yếu sinh xe máy, xe đạp và người đi bộ thay vì ô tô đỗ; ở `G1` trẻ em thường đi tách hẳn khỏi xe buýt thay vì ló ra ngay phía sau xe.
- **So với ảnh CARLA, ảnh AI hơn gì và kém gì:**
  - **Hơn CARLA:** Bối cảnh phong phú và sát đường phố Việt Nam hơn rất nhiều (ngõ nhỏ, nhà ống, dây điện, biển hiệu, xe máy, nón lá). Thể hiện tốt các điều kiện thời tiết khó như sương mù dày (`G4`) và đường đêm mưa phản chiếu đèn (`G2`), đồng thời tạo hình người và xe đa dạng, không bị lặp đi lặp lại một nhân vật hay một góc đỗ xe buýt gượng gạo.
  - **Kém CARLA:** Không có sẵn nhãn tự động (box, mask, visibility) nên phải tự lọc ảnh và gán nhãn thủ công rất tốn thời gian. Khó kiểm soát chính xác vị trí đối tượng, khoảng cách và góc đặt camera; tỷ lệ ảnh lỗi, méo hình cao nên phải sinh dư rồi loại bớt.
