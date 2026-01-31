🪟 Windows FaceID

Ứng dụng xác thực người dùng bằng khuôn mặt trên hệ điều hành Windows

Windows FaceID là một ứng dụng desktop cho phép xác thực và mở khóa người dùng thông qua nhận diện khuôn mặt bằng webcam. Dự án được xây dựng với mục tiêu nghiên cứu, học tập và minh họa các nguyên lý cơ bản của sinh trắc học, thị giác máy tính và bảo mật dữ liệu cục bộ trên Windows, đồng thời hướng tới sự đơn giản, riêng tư và khả năng triển khai thực tế.

🎯 Mục tiêu dự án

Dự án Windows FaceID hướng tới việc xây dựng một hệ thống xác thực người dùng bằng khuôn mặt hoạt động hoàn toàn offline, không phụ thuộc vào dịch vụ đám mây. Hệ thống giúp người dùng đăng nhập hoặc mở khóa ứng dụng mà không cần nhập mật khẩu truyền thống, từ đó nâng cao trải nghiệm người dùng, đồng thời minh họa cách áp dụng các thuật toán nhận diện khuôn mặt và cơ chế mã hóa dữ liệu trong môi trường Windows.

✨ Chức năng chính

Windows FaceID cho phép người dùng đăng ký khuôn mặt thông qua webcam với nhiều tư thế khác nhau nhằm tăng độ chính xác. Sau khi đăng ký, hệ thống thực hiện nhận diện khuôn mặt theo thời gian thực để xác thực người dùng. Dữ liệu sinh trắc học được xử lý và lưu trữ cục bộ dưới dạng đặc trưng đã mã hóa, không lưu ảnh gốc, đảm bảo quyền riêng tư. Ứng dụng cung cấp giao diện đồ họa trực quan, dễ sử dụng và phản hồi trạng thái xác thực theo thời gian thực.

🔐 Bảo mật & Quyền riêng tư

Dự án được thiết kế theo hướng “privacy-first”, toàn bộ quá trình nhận diện và lưu trữ dữ liệu đều diễn ra trên máy người dùng. Không có bất kỳ dữ liệu nào được gửi ra ngoài hay lưu trữ trên đám mây. Các mẫu khuôn mặt được mã hóa bằng cơ chế bảo mật cục bộ của Windows (DPAPI), giúp giảm thiểu nguy cơ rò rỉ dữ liệu sinh trắc học. Hệ thống cũng hỗ trợ xác thực đa khung hình và phát hiện liveness cơ bản nhằm hạn chế các hình thức giả mạo đơn giản.

🖥️ Công nghệ sử dụng

Dự án được phát triển bằng Python, sử dụng OpenCV cho xử lý ảnh và nhận diện khuôn mặt, Tkinter cho giao diện người dùng, cùng các thư viện hỗ trợ khác. Ứng dụng được tối ưu cho môi trường Windows và tương thích với hầu hết các webcam phổ biến hiện nay.

🏗️ Kiến trúc tổng thể

Hệ thống được chia thành các thành phần chính gồm giao diện người dùng, module xử lý webcam, module nhận diện khuôn mặt, module quản lý dữ liệu khuôn mặt và module bảo mật lưu trữ. Các thành phần này phối hợp với nhau theo luồng rõ ràng từ đăng ký khuôn mặt đến xác thực và phản hồi kết quả cho người dùng.

🚀 Cài đặt & Triển khai
Yêu cầu hệ thống

Windows 10 trở lên
Python 3.10 hoặc cao hơn
Webcam hoạt động bình thường

Cài đặt thư viện
pip install -r requirements.txt

Chạy chương trình
python FaceUnlock.py


Khi chạy lần đầu, hệ thống sẽ yêu cầu người dùng đăng ký khuôn mặt theo từng bước hướng dẫn hiển thị trên giao diện.

🧪 Quy trình đăng ký khuôn mặt

Người dùng sẽ thực hiện chụp khuôn mặt với nhiều trạng thái khác nhau như nhìn thẳng, mỉm cười, quay đầu sang trái, quay đầu sang phải và thay đổi phụ kiện như kính (nếu có). Quá trình này giúp hệ thống xây dựng tập đặc trưng khuôn mặt ổn định hơn khi xác thực trong điều kiện thực tế.

📊 So sánh với Windows Hello

So với Windows Hello, Windows FaceID có ưu điểm là mã nguồn mở, dễ tùy biến và phù hợp cho mục đích học tập, nghiên cứu. Tuy nhiên, hệ thống chưa đạt mức độ bảo mật phần cứng cao như Windows Hello, vốn sử dụng TPM, camera hồng ngoại và tích hợp sâu vào hệ điều hành. Windows FaceID tập trung vào tính minh họa, linh hoạt và khả năng triển khai nhanh trên các máy không hỗ trợ Windows Hello.

📚 Mục đích học tập

Dự án phù hợp cho sinh viên và người học trong các lĩnh vực an toàn thông tin, thị giác máy tính và phát triển phần mềm. Thông qua dự án, người học có thể hiểu rõ hơn về quy trình xây dựng một hệ thống xác thực sinh trắc học, các vấn đề liên quan đến bảo mật dữ liệu khuôn mặt và cách triển khai ứng dụng desktop trên Windows.

👤 Tác giả

Dũng Đỗ
(+84)852006086
doducdung0602@gmail.com
