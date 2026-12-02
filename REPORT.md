# Báo cáo Day 18

Mã số: 2A202603274

Link fork GitHub: https://github.com/sd-ocean/K5-L2L3-Lab-Day18-TranThuHuyen-2A202603274-DomainGap-Augmentation

Nơi train và thiết bị: Windows, NVIDIA GeForce RTX 3070 Ti Laptop GPU, Ultralytics 8.4.214.

## 1. Dữ liệu và rà nhãn

| Tập | Ảnh | Box car | Box person | Giữ nguyên | Chỉnh | Thêm | Xóa |
|---|---:|---:|---:|---:|---:|---:|---:|
| test_real | 24 | 94 | 30 | 85 | 38 | 1 | 20 |
| real_train | 30 | 128 | 13 | 125 | 14 | 2 | 38 |

Ở `r047.jpg` trong tập train, hai khung `car` rộng sát đáy ảnh trong nhãn gán sẵn đã được bỏ. Ở `r011.jpg` trong tập so cấu hình, một khung `car` cỡ 17×16 px được bỏ. Khung nhỏ này là trường hợp khó vì kích thước vượt ngưỡng tham khảo 12×12 px nhưng nằm gần ngưỡng. Khi rà những trường hợp như vậy, cần xét cả khả năng nhận dạng vật và phần thực sự nhìn thấy. [Nhãn train đã rà](results/train_labels.jpg) · [Nhãn test đã rà](results/test_labels.jpg)

## 2. Baseline và domain gap

Domain gap (điểm AP50): 59.1

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 55.7 | 68.1 | 43.3 | 76.2 |
| synth_only | 38.2 | 48.2 | 28.3 | 97.3 |

`synth_only` đạt 97,3 AP50 trên ảnh mô phỏng và 38,2 trên ảnh thật. Ở `r020.jpg`, mô hình bỏ sót người ở vỉa hè bên phải và nhiều xe nhỏ ở ngã tư theo ngưỡng tin cậy 0,25 và IoU 0,5 của ảnh minh họa. Cảnh thật có nhiều xe nhỏ nằm sát nhau ở xa. Trong ảnh mô phỏng `train-s-01-0056.jpg`, người đi bộ đứng rõ trước một xe buýt chiếm phần lớn khung hình. Khác biệt về kích thước và mức che khuất giữa hai ví dụ có thể góp phần làm việc phát hiện trên cảnh thật khó hơn. [Ảnh bỏ sót](results/synth_only_misses.jpg) · [Ảnh batch có cảnh mô phỏng](results/thu4_batch.jpg)

## 3. Quá trình thử nghiệm

Mọi lượt dùng seed 0, cấu hình 400 bước, kích thước đầu vào 480 và freeze 10. Các lượt trộn giữ 30 ảnh train thật. Ảnh synthetic được lấy mẫu từ danh mục có sẵn theo seed, với số lượng 200 hoặc 100. Các cấu hình không đặt bộ lọc thời tiết, số vật thể hay danh sách loại ảnh. Danh sách ảnh cụ thể nằm trong `datasets/<tên>/train.txt`.

- **thu1.** Giả thuyết là thêm 200 ảnh synthetic giúp mô hình học thêm ví dụ phát hiện vật thể. AP50 thật tăng từ 55,7 lên 57,6. AP50 xe tăng 4,8 điểm, còn AP50 người giảm 1,1 điểm. Kết quả dẫn đến thử giảm lượng synthetic ở lượt tiếp theo.
- **thu2.** Giảm xuống 100 ảnh synthetic để xem tỷ trọng ảnh thật cao hơn có cải thiện kết quả. AP50 thật đạt 60,4, tăng 2,8 điểm so với `thu1`. Chọn cấu hình này làm mốc để thử riêng từng phép augmentation.
- **thu3.** Giữ danh sách ảnh của `thu2` và bật lật ngang với xác suất 0,5. AP50 thật đạt 60,3. AP50 người tăng từ 44,6 lên 51,2, còn xe giảm từ 76,2 xuống 69,4. Trong ô `train-s-01-0056.jpg`, chữ trên xe bị đảo sau phép lật và box vẫn bám theo người đi bộ. Kết quả cho thấy cần xem thay đổi theo từng lớp, sau đó thử mosaic riêng trên mốc `thu2`. [Ảnh batch thu3](results/thu3_batch.jpg)
- **thu4.** Giữ danh sách ảnh của `thu2` và bật mosaic với xác suất 0,5 để thử thay đổi vị trí và tỷ lệ vật thể trong ảnh ghép. AP50 thật đạt 61,9. Trong ô mang tên `r059.jpg`, đường ghép cắt cảnh ở mép trái, còn người đi bộ vẫn nhận ra được và box bám theo người. Ô `r046.jpg` có dải cảnh ghép ở phía trên và các box xe nhỏ vẫn nằm trên vùng đường có xe. Chọn `thu4` vì có AP50 thật cao nhất trong các lượt đã chạy. [Ảnh batch thu4](results/thu4_batch.jpg)

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 55.7 | 68.1 | 43.3 | 58.1 | 78.3 | 76.2 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 38.2 | 48.2 | 28.3 | 29.0 | 85.7 | 97.3 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 61.9 | 73.2 | 50.6 | 62.9 | 80.4 | 99.9 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 60.4 | 76.2 | 44.6 | 58.1 | 84.7 | 99.8 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 60.3 | 69.4 | 51.2 | 60.5 | 79.8 | 99.6 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 57.6 | 72.9 | 42.2 | 57.3 | 85.5 | 100.0 |

Cấu hình đã chọn là **`thu4`**. AP50 thật đạt **61,9**, tăng **6,2 điểm** so với `real_only`. So với `thu2` có cùng danh sách train, AP50 chung tăng 1,5 điểm và AP50 người tăng 6,0 điểm, trong khi AP50 xe giảm 3,0 điểm. Cả sáu lượt đều được so trên cùng 24 ảnh thật và dùng một seed. Việc chọn cấu hình có điểm cao nhất trên chính tập này có thể làm mức tăng ước lượng lạc quan. Mức cải thiện trên tập chấm riêng của Coach chưa được đo.
