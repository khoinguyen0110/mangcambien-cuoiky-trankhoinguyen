\# Nhận diện cử chỉ đếm ngón tay sử dụng Edge Impulse và FOMO



\*\*Học phần:\*\* Mạng cảm biến (ELE1421)

\*\*Giảng viên hướng dẫn:\*\* Hồ Nhựt Minh

\*\*Sinh viên thực hiện:\*\* Trần Khôi Nguyên (MSSV: N23DCCI051 - Lớp: D23CQCI01-N)



\## 1. Mô tả dự án

Dự án ứng dụng công nghệ TinyML và thuật toán FOMO (Faster Objects, More Objects) để nhận diện số lượng ngón tay (từ 1 đến 5) thông qua nền tảng Edge Impulse. Đề tài tập trung vào pha thiết kế mạng nơ-ron, tối ưu hóa dữ liệu (Data Augmentation) và kiểm thử thời gian thực (Live Classification) thông qua giả lập WebAssembly.



\## 2. Cấu trúc thư mục

Do giới hạn của đề tài tập trung vào việc thiết kế và kiểm thử mô hình học máy tại biên, kho lưu trữ này chứa gói thư viện C++ (Inferencing SDK) được xuất trực tiếp từ dự án Edge Impulse để chuẩn bị cho các bước tích hợp phần cứng trong tương lai.



\* `edge-impulse-export/`: Chứa toàn bộ mã nguồn thư viện.

&#x20; \* `edge-impulse-sdk/`: Thư viện lõi chứa các hàm xử lý tín hiệu số (DSP) và suy luận học máy (Inferencing).

&#x20; \* `model-parameters/`: Các file header định nghĩa siêu tham số của thuật toán FOMO.

&#x20; \* `tflite-model/`: Chứa mô hình nơ-ron đã được huấn luyện định dạng TensorFlow Lite Micro.

&#x20; \* `CMakeLists.txt`: Cấu hình build cho thư viện C++.



\## 3. Hướng phát triển phần cứng (Tương lai)

\* Triển khai thư viện C++ lên các vi điều khiển 32-bit (ESP32/STM32) tích hợp module Camera.

\* Phân tích tín hiệu hình ảnh tại biên và đẩy dữ liệu nhận diện qua giao thức MQTT để điều khiển thiết bị IoT.

