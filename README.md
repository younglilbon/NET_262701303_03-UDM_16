# NET_262701303_03-UDM_16

## Đồ án môn Lập trình mạng

- **Nhóm:** NET_262701303_03
- **Đề tài UDM_16:** Game Caro trực tuyến

---

## 1. Giới thiệu đề tài

Đề tài xây dựng trò chơi Caro trực tuyến theo mô hình **Client–Server**. Người chơi có thể kết nối qua mạng, đăng nhập, tạo hoặc tham gia phòng đấu và chơi theo lượt. Hệ thống đồng bộ trạng thái bàn cờ theo thời gian thực, đồng thời xử lý các tình huống mất kết nối.

## 2. Thành phần hệ thống

- **Server:** Tiếp nhận kết nối, quản lý người chơi trực tuyến và các phòng đấu, đồng bộ trạng thái trận đấu giữa các Client, đồng thời kiểm tra tính hợp lệ của trò chơi.
- **Client:** Cung cấp giao diện để đăng nhập, xem sảnh chờ (Lobby), tạo hoặc tham gia phòng đấu, thực hiện nước đi và nhận kết quả.

## 3. Chức năng chính

- Kết nối Client–Server, gửi và nhận thông điệp, xử lý lỗi mạng hoặc tình huống người chơi mất kết nối.
- Đăng nhập, quản lý trạng thái người chơi, xem danh sách người chơi trực tuyến và gửi hoặc nhận lời mời đấu.
- Tạo, tham gia hoặc rời phòng; quản lý trạng thái phòng và tự động phân chia quân X/O.
- Hiển thị bàn cờ, xác thực nước đi, đổi lượt và kiểm tra điều kiện thắng, thua hoặc hòa.
- Đồng bộ bàn cờ, gửi thông báo, hỗ trợ chế độ người xem (Spectator) và lưu lịch sử nước đi.
- Cung cấp giao diện (GUI) cho các màn hình đăng nhập, sảnh chờ, phòng đấu và bàn cờ.

## 4. Các chức năng cần đáp ứng

- Client kết nối Server và xem danh sách người chơi đang online.
- Người chơi gửi, chấp nhận hoặc từ chối lời mời thách đấu.
- Server quản lý nhiều trận đấu đồng thời trong các phòng riêng biệt.
- Server kiểm tra tính hợp lệ của nước đi và xác định kết quả thắng, thua hoặc hòa.
- Mỗi lượt có giới hạn thời gian; hết giờ được xử lý theo luật nhóm công bố.
- Người chơi có thể kết nối lại và tiếp tục trận đấu trong khoảng thời gian cho phép.
- Server lưu lịch sử và kết quả các trận đấu.
- Người dùng xem được danh sách trận đang diễn ra và tham gia phòng với vai trò khán giả.
- Khán giả vào giữa trận nhận trạng thái hiện tại, sau đó nhận cập nhật bàn cờ và thời gian theo thời gian thực.
- Server phân biệt người chơi và khán giả; khán giả chỉ được xem, không được đi nước hoặc thay đổi trạng thái trận đấu.
- Khán giả có thể rời phòng mà không ảnh hưởng đến trận đấu.

---

## 5. Cấu trúc repository

```text
UDM_16 — Game Caro trực tuyến
├── Code/
│   ├── Client/
│   │   ├── GUI/
│   │   └── Network/
│   ├── Server/
│   │   ├── Application/
│   │   ├── Game_Engine/
│   │   ├── History/
│   │   ├── Network/
│   │   ├── Room_Match/
│   │   ├── Synchronization/
│   │   └── User_Lobby/
│   ├── Shared/
│   │   └── Protocol/
│   └── Tests/
│       ├── Unit/
│       ├── Integration/
│       └── Performance/
├── DOCX/
│   └── Design/
├── Extra/
│   └── Assign tasks-Test plan/
└── PPTX/
```

Các thư mục test được nhóm theo mục đích: **Unit**, **Integration** và **Performance**. Tài liệu thiết kế và báo cáo nằm trong `DOCX/Design`.

## 6. Cài đặt môi trường

Yêu cầu **Python 3.10 trở lên**. Thực hiện các lệnh sau tại thư mục gốc repository để tạo môi trường ảo và cài các dependency được khai báo trong `requirements.txt`.

**Windows (PowerShell)**

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Hiện tại `requirements.txt` chưa khai báo package bên ngoài. Nếu Python trên Linux không có Tkinter, cài thêm gói Tkinter theo package manager của bản phân phối (ví dụ `python3-tk` trên Debian/Ubuntu).

## 7. Chạy thử

Tại thư mục gốc dự án, mở terminal thứ nhất và khởi động Server:

```bash
python -m Code.Server.Network.tcp_server
```

Sau đó, mở terminal thứ hai để chạy Client:

```bash
python -m Code.Client.GUI.app
```

Nếu Client và Server chạy trên cùng máy, nhập `127.0.0.1` khi đăng nhập. Nếu chạy trên hai máy khác nhau, hãy nhập địa chỉ IP của máy đang chạy Server. Cổng mặc định là `8888`.

### 7.1 Chạy toàn bộ kiểm thử tự động

```bash
python -m unittest discover -s Code/Tests -t . -q
```

Kích hoạt môi trường ảo, sau đó chạy lệnh trên từ thư mục gốc để thực hiện các kiểm thử Unit, Integration và Performance. Hai kịch bản tải chuyên biệt cần được chạy riêng khi Server đang hoạt động; `test_testcase_performance_02.py` cần cài thêm `psutil`.

---

## 8. Danh sách thành viên

| STT |      Họ và tên          |     MSSV     |
|----:|-------------------------|-------------:|
|   1 | Lê Văn Khải             | 051206008834 |
|   2 | Trần Nguyễn Hoàng Minh  | 083206001369 |
|   3 | Phạm Minh Hiếu          | 054206004641 |
|   4 | Trần Quang Huy          | 054206009272 |
|   5 | Trần Gia Khiêm          | 054206009756 |
|   6 | Lê Minh Như             | 077306006704 |

## 9. Phân chia công việc

| STT |       Thành viên        |    Phần phụ trách   | Công việc chính |
|----:|-------------------------|---------------------|-----------------|
|   1 | Lê Văn Khải             | Network & Protocol  | Phân tích và xây dựng kết nối Socket Client–Server; thiết kế Protocol, Message và mã thông điệp; xử lý gửi/nhận dữ liệu, timeout, mất kết nối và lỗi mạng. |
|   2 | Trần Nguyễn Hoàng Minh  | User & Lobby         | Phân tích và xây dựng chức năng người chơi, đăng nhập, trạng thái Online/Offline, danh sách người chơi trực tuyến và lời mời đấu (gửi, chấp nhận hoặc từ chối). |
|   3 | Phạm Minh Hiếu          | Room & Match         | Phân tích và xây dựng chức năng tạo, tham gia, rời phòng; danh sách và trạng thái phòng; quản lý người chơi trong phòng, phân chia quân X/O và hỗ trợ người xem. |
|   4 | Trần Quang Huy          | Game Engine          | Xây dựng bàn cờ và xử lý nước đi, lượt chơi, kiểm tra nước đi hợp lệ, thời gian và kết quả thắng/thua/hòa. |
|   5 | Trần Gia Khiêm          | Synchronization      | Xây dựng trạng thái trận đấu, đồng bộ và phát thông tin bàn cờ giữa các Client; hỗ trợ người xem, kết nối lại và lưu lịch sử nước đi. |
|   6 | Lê Minh Như             | GUI & Testing        | Thiết kế giao diện đăng nhập, sảnh chờ, phòng đấu và bàn cờ; hiển thị trạng thái kết nối; lập và thực hiện kiểm thử chức năng, dữ liệu không hợp lệ và hiệu năng. |

Các thành viên cùng phối hợp tích hợp và kiểm thử toàn hệ thống; mỗi người chịu trách nhiệm kiểm thử, sửa lỗi trong phần việc của mình.

## 10. Chức năng chính

- Link Demo đề tài: https://www.youtube.com/watch?v=MwIAeguCLT4