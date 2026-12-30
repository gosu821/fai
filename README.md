# FAI Import

Mở tại: https://gosu821.github.io/fai/

Web dựng báo cáo FAI từ một báo cáo mẫu (.docx) và một thư mục ảnh: AI xếp ảnh đúng ô, cắt và xoay giống mẫu, rồi xuất file Word.

## Dùng

1. **Cài đặt AI**: thêm API key của bạn (Claude, hoặc dịch vụ theo chuẩn OpenAI với Base URL).
2. **Khung mẫu**: tải lên một báo cáo FAI đã hoàn chỉnh (.docx).
3. **Tạo báo cáo**: thả folder ảnh hoặc file .zip, chọn máy dùng SIM hay eSIM.
4. Kiểm tra các ô "Cần xem", điền thông tin, rồi **Xuất Word**.

Chọn mức suy nghĩ Nhanh, Cân bằng hoặc Kỹ trước khi chạy. Thả nhiều folder hoặc nhiều .zip cùng lúc thì mỗi cái thành một báo cáo. Nhiều báo cáo có thể chạy cùng lúc, chuyển qua lại bằng thanh tab phía trên.

## Ảnh mờ và mã vuông

Sau khi xếp ảnh, web đo độ nét từng ô và thử quét mã vuông (QR, Data Matrix) trong ảnh:

- **Nét**: giữ nguyên.
- **Đã làm nét**: ảnh hoặc vùng mã bị mờ nhẹ, web khử nhòe rồi thay vào ô, và để ô ở mục "Cần xem". Bấm vào ô để so trước và sau, hoặc bấm "Dùng lại ảnh gốc".
- **Nên chụp lại**: ảnh quá mờ, hoặc mã không quét được. Có nút lọc riêng để biết cần chụp lại ảnh nào.

"Quét được 63%, từ mức phóng 200%" nghĩa là: trong 8 mức phóng trang Word từ 100% đến 500%, 63% số mức đọc được mã, và phải phóng ít nhất 200%. Đây là số do phần mềm đọc, chỉ hiện trên web để kiểm tra, không in vào báo cáo; quét bằng điện thoại có thể khác đôi chút.

Web chỉ làm rõ những gì có trong ảnh, không vẽ lại mã. Mã vạch sọc như IMEI không tính phần trăm. Báo cáo cũ thì bấm "Kiểm tra độ nét". Từng ô có thể chọn "Phải quét được" hoặc "Không cần quét".

## Dữ liệu

- Không có máy chủ. Khung mẫu, ảnh, báo cáo và API key được lưu trong trình duyệt của bạn.
- Khi chạy AI, bản thu nhỏ của ảnh được gửi tới dịch vụ AI bạn chọn.
- Xóa dữ liệu duyệt web sẽ mất hết. Hãy xuất file Word để giữ.
- Không dùng máy tính chung, hoặc xóa key sau khi dùng.

Repo này chỉ chứa bản web đã build, không chứa báo cáo, ảnh hay key.

## Thư viện dùng kèm

React, GSAP, Lucide, JSZip, exifr, Anthropic SDK, zxing-wasm, OpenCV.js (Apache-2.0), phông Inter (OFL).
