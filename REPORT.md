# Báo cáo Day 18

Mã số: Lê Duy Bảo - 2A202603257.
Link fork GitHub: https://github.com/baodu1204/K5-L2L3-Lab-Day18-LeDuyBao-2A202603257-DomainGap-Augmentation.
Nơi train và thiết bị: Máy local, CPU (theo metadata của các lượt train), Colab (day18.ipynb).

## 1. Dữ liệu và rà nhãn

Lệnh `labels` ghi nhận ở `real_train` (30 ảnh): 146 box giữ nguyên, 2 chỉnh, 6 thêm và 29 xóa; ở `test_real` (24 ảnh): 118 giữ nguyên, 5 chỉnh, 5 thêm và 20 xóa. Nhãn gán sẵn có box thừa, box thiếu và một số box cần chỉnh vị trí. Hai trường hợp khó là `r024.jpg` và `r026.jpg`: xe ở xa, nhỏ và người đi bộ gần/che khuất một phần khiến ranh giới box khó xác định. Sau rà, `real_train` có 140 car, 14 person; `test_real` có 103 car, 25 person.

## 2. Baseline và domain gap

`synth_only` đạt AP50 99.8 trên ảnh mô phỏng nhưng chỉ 31.5 trên ảnh thật, domain gap là **68.3 điểm AP50**. Trong `results/synth_only_misses.jpg`, các ảnh `r028.jpg` và `r029.jpg` có nhiều box đỏ bị bỏ sót. Ảnh thật có xe ở xa, kích thước đa dạng và che khuất; ảnh mô phỏng khác về phong cách dựng cảnh và phân bố vật thể.

Domain gap (điểm AP50): 68.3

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 49.5 | 61.6 | 37.5 | 78.2 |
| synth_only | 31.5 | 46.7 | 16.2 | 99.8 |

Baseline chỉ dùng ảnh thật tốt hơn rõ rệt trên tập test thật. Baseline chỉ dùng synthetic gần như hoàn hảo trên synthetic nhưng giảm mạnh trên ảnh thật, cho thấy khả năng tổng quát hóa giữa hai miền còn hạn chế.

## 3. Quá trình thử nghiệm

Tất cả lượt dùng seed 0, 30 ảnh thật, 400 iterations, `imgsz: 480`, `freeze: 10` và chạy trên CPU. Không đặt bộ lọc thời tiết hay `synth.exclude`; các lượt lấy số ảnh synthetic đã ghi trong cấu hình từ tập 448 ảnh. `thu1` dùng 200 synthetic (AP50 thật 47.4), `thu2` dùng 100 (48.4): giả thuyết thêm synthetic sẽ cải thiện kết quả không được xác nhận so với baseline thật 49.5, nên không tăng số lượng một cách mặc định.

`thu3` dùng 50 synthetic và đạt 45.5; `thu4` dùng 150 và đạt 46.9. Tăng số ảnh từ 50 lên 150 cải thiện 1.4 điểm, nhưng cả hai vẫn thấp hơn baseline thật. `thu5` chỉ bật lật ngang `fliplr: 0.5`, đạt 53.2; đây là kết quả tốt nhất. `thu2_fliplr` có cùng số liệu và cùng phép lật nên là lượt trùng cấu hình về mặt thử nghiệm. `thu6` bật mosaic 0.5, đạt 49.9: cao hơn `thu2` không augmentation nhưng chỉ hơn baseline thật 0.4 điểm.

Đã kiểm tra ảnh huấn luyện sau biến đổi: `results/thu5_batch.jpg` cho thấy phép lật vẫn giữ box quanh vật thể; `results/thu6_batch.jpg` cho thấy mosaic ghép nhiều cảnh, nhưng vật thể/box nhỏ hoặc sát mép cần được kiểm tra kỹ. Mosaic không vượt được lật ngang trên tập test thật.

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 49.5 | 61.6 | 37.5 | 54.7 | 70.0 | 78.2 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 31.5 | 46.7 | 16.2 | 30.5 | 86.7 | 99.8 |
| thu2_fliplr | 30+100+0 | 400 | 480 | 10 | 53.2 | 70.0 | 36.5 | 55.5 | 68.9 | 99.8 |
| thu5 | 30+100+0 | 400 | 480 | 10 | 53.2 | 70.0 | 36.5 | 55.5 | 68.9 | 99.8 |
| thu6 | 30+100+0 | 400 | 480 | 10 | 49.9 | 64.0 | 35.8 | 54.7 | 68.0 | 99.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 48.4 | 66.5 | 30.2 | 56.2 | 70.6 | 99.8 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 47.4 | 67.9 | 26.9 | 56.2 | 72.0 | 100.0 |
| thu4 | 30+150+0 | 400 | 480 | 10 | 46.9 | 66.4 | 27.4 | 55.5 | 70.3 | 99.8 |
| thu3 | 30+50+0 | 400 | 480 | 10 | 45.5 | 63.3 | 27.8 | 55.5 | 70.3 | 99.7 |

Trong các cấu hình đã chạy, chọn `thu5` (100 synthetic cùng lật ngang): AP50 thật 53.2, tăng **3.7 điểm** so với `real_only` 49.5; AP50 car tăng 8.4 điểm, còn person giảm 1.0 điểm. Kết luận này chỉ dựa trên 24 ảnh test thật, nên kết quả có thể dao động theo mẫu và seed; cần xem đây là cấu hình hứa hẹn để thử tiếp, không phải bằng chứng chắc chắn rằng augmentation luôn cải thiện.
