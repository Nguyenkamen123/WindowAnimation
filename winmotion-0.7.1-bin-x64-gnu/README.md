# WinMotion

Ứng dụng hiệu ứng và quản lý cửa sổ cho Windows, tương tự Stardock WindowFX, viết bằng Rust.
Mã, hiệu ứng và tên là của riêng dự án, không dùng script hay tài nguyên của Stardock.

## Kiến trúc

Chạy hoàn toàn ngoài tiến trình, không inject DLL:
`SetWinEventHook` nhận sự kiện cửa sổ, `PrintWindow` chụp nội dung, một overlay layered
click-through (DirectComposition) vẽ hiệu ứng bằng Direct3D 11, đồng bộ theo vsync, tự chuyển
sang WARP nếu không có GPU. Cửa sổ thật được hạ xuống alpha 1 trong lúc overlay thay thế nó.
Animation mở/đóng của DWM được tắt cho các cửa sổ đang theo dõi và bật lại khi thoát.
Mỗi animation chạy hay bị bỏ qua (kèm lý do) đều được ghi vào `winmotion.log`.

| Crate | Nội dung |
|---|---|
| `crates/core` | Cấu hình, hiệu ứng, wobble, flick/shake/throw, ảnh chụp (độc lập nền tảng, có test) |
| `crates/app` | `winmotion.exe`: engine chạy ở khay hệ thống |
| `crates/settings` | `winmotion-settings.exe`: cửa sổ cấu hình (egui) |

## Build

Windows 11 x64, Rust 1.95 trở lên, Visual Studio 2022 Build Tools (MSVC + Windows SDK):

```
cargo build --release
cargo test -p winmotion-core -p winmotion-settings
```

Kết quả nằm trong `target\release\`. Đặt hai file `.exe` cùng một thư mục.
Phiên bản phụ thuộc được khoá trong `Cargo.lock` (windows 0.62.2, windows-sys 0.61.2, eframe 0.37.0).

## Sử dụng

Chạy `winmotion.exe`. Chuột phải icon khay để bật/tắt, mở Settings, chọn preset, thoát.
Nhấp đúp icon để mở Settings. Thay đổi được nạp lại trong khoảng 1 giây.

| Phím | Chức năng |
|---|---|
| Ctrl+Alt+T | Luôn trên cùng |
| Ctrl+Alt+R | Cuộn / mở cuộn cửa sổ |
| Ctrl+Alt+PageUp / PageDown | Tăng / giảm độ đục |
| Ctrl+Alt+W | Menu cửa sổ |
| Ctrl+Alt+D | Ẩn / hiện icon desktop |
| Ctrl+Alt+Q | Thoát |
| Ctrl + chuột phải trên thanh tiêu đề | Menu cửa sổ |

File trong `%APPDATA%\WinMotion\`: `config.toml`, `winmotion.log`, `journal.txt`.

## Hiệu ứng kiểu MyDockFinder

Chọn preset **MyDockFinder style** (menu khay > Animation preset, hoặc tab Animations).

- **Mở (Dock zoom, 650 ms):** cửa sổ phóng nhanh từ khoảng 20% lên đủ cỡ rồi tiếp tục rõ dần.
- **Đóng (Collapse, 500 ms):** cửa sổ ép dẹt thành một vạch rồi vạch ngắn dần.
- **Thu nhỏ và khôi phục:** macOS Genie.

Nhịp hiệu ứng được đo từ video quay màn hình, không dùng mã của MyDockFinder. Đừng để MyDockFinder và WinMotion cùng chạy hiệu ứng
cửa sổ. Đích icon chỉ đọc từ taskbar Windows, không đọc được dock của MyDockFinder.

## Hiệu ứng kiểu macOS

Chọn preset **macOS** (menu khay > Animation preset, hoặc tab Animations > Preset rồi **Save**).

| Hiệu ứng | Dùng cho | Mô tả |
|---|---|---|
| macOS Genie | Thu nhỏ, khôi phục | Hai cạnh cong thành phễu, cửa sổ trượt vào taskbar |
| macOS Scale | Thu nhỏ, khôi phục | Thu dần về điểm trên taskbar |
| macOS window open/close | Mở, đóng | Phóng nhẹ 90% đến 100% kèm mờ dần |
| Pop | Mở, đóng | Nảy nhẹ một lần |
| Rise | Mở, đóng | Trồi lên nhẹ |
| Tilt back | Mở, đóng | Ngả ra sau |

Đây là hiệu ứng viết lại theo cảm giác của macOS, không phải mã hay tham số của Apple.

Cửa sổ bay về đúng icon của nó trên taskbar (tùy chọn **Fly to and from the program's own taskbar
icon**, mặc định bật). Vị trí nút được đọc bằng UI Automation trên một luồng riêng, nên taskbar đã
chỉnh ra giữa vẫn dùng được miễn là vẫn là taskbar của Explorer. Nút được ghép với cửa sổ theo app id,
tiêu đề rồi đường dẫn chương trình. Không ghép được thì dùng chỗ bạn bấm gần nhất, cuối cùng là giữa
cạnh taskbar; log ghi `no taskbar button matched` kèm danh sách nút để dò.

## Nhớ kích thước cửa sổ

Bật trong tab **Window controls** (mặc định tắt). Kích thước được lưu khi bạn kéo viền để đổi cỡ, và
được áp dụng khi chương trình đó mở cửa sổ mới. Dữ liệu nằm trong `window-sizes.toml`.

- Chỉ lưu kích thước, không lưu vị trí. Cửa sổ chỉ bị dời nếu tràn ra ngoài vùng làm việc.
- Bỏ qua cửa sổ phóng to, đang snap, toàn màn hình, không đổi cỡ được và hộp thoại.
- Nhận diện theo tên file exe và lớp cửa sổ. Các web app Edge dùng chung `msedge.exe` và cùng lớp, nên
  dùng chung một kích thước với cửa sổ Edge thường.
- Đổi cỡ bằng menu `Resize to`, flick hoặc snap không được lưu.

Mặc định bật: hiệu ứng mở/đóng/thu nhỏ/khôi phục, wobbly, menu và phím tắt.
Mặc định tắt: flick, shake, làm tối, trong suốt, tự thu nhỏ, ẩn icon desktop.

## Khôi phục khi sự cố

Mọi thay đổi lên cửa sổ khác (độ trong suốt, cuộn) và thiết lập animation thu nhỏ của hệ thống
được ghi vào `journal.txt` trước khi áp dụng. Nếu tiến trình bị kill, chạy lại `winmotion.exe`
hoặc `winmotion.exe --restore` để hoàn tác. Cờ "luôn trên cùng" do bạn bật được giữ nguyên.

## Giới hạn của kiến trúc

- Cửa sổ chạy quyền admin không đổi được độ trong suốt nếu WinMotion chạy quyền thường (UIPI).
- Cửa sổ dùng `WS_EX_NOREDIRECTIONBITMAP` hoặc per-pixel layered bị bỏ qua phần cần ẩn cửa sổ thật.
- Đóng và thu nhỏ dùng ảnh chụp gần nhất (mặc định tối đa khoảng 1 giây tuổi với cửa sổ đang dùng).
  Chỉ giữ ảnh của 12 cửa sổ.
- Để không chớp hình, cửa sổ mới được ẩn ngay khi được tạo và cửa sổ thu nhỏ được ẩn cho tới khi khôi phục.
  Ứng dụng tạo rồi hiện cửa sổ tức thì vẫn có thể chớp một khung hình khi mở.
- Thu nhỏ chỉ liền mạch khi bấm nút thu nhỏ mà cửa sổ báo là `HTMINBUTTON`. Thu nhỏ bằng taskbar,
  phím tắt hay thanh tiêu đề tự vẽ không báo nút này vẫn có thể chớp một khung hình.
- Nút đóng và phóng to chỉ được WinMotion xử lý khi cửa sổ đang được chọn; bấm trên cửa sổ nền thì
  Windows xử lý như bình thường.
- Phóng to / thu về chỉ mượt khi bấm nút phóng to hoặc nhấp đúp thanh tiêu đề. `Win`+mũi tên, kéo
  lên cạnh màn hình và lệnh do ứng dụng tự gọi vẫn đổi kích thước ngay.
- Đóng cửa sổ chỉ liền mạch khi bấm nút đóng mà cửa sổ báo là `HTCLOSE`. `Alt+F4`, `Ctrl+W` hay đóng
  từ taskbar vẫn có thể chớp một khung hình.
- Ứng dụng web của Edge/Chrome và Electron tải trang sau khi mở cửa sổ. WinMotion giữ cửa sổ vô hình
  tới khi trang có nội dung, tối đa `web_wait_ms` (mặc định 3500 ms), nên có thể hiện chậm hơn. Ứng
  dụng UWP/Store có cửa sổ không ẩn được vẫn hiển thị màn hình khởi động của chính nó.
- Cửa sổ mới được giữ vô hình cho tới khi vẽ xong (tối đa `open_wait_ms`, mặc định 900 ms). Cửa sổ
  gần như trống sẽ hiện chậm hơn; giảm giá trị này nếu khó chịu.
- Game: không inject và không đọc bộ nhớ game, nhưng có hook chuột toàn cục và lớp phủ khi chạy hiệu
  ứng. Không bảo đảm tương thích với anti-cheat; thoát WinMotion khi chơi game cạnh tranh.
- Khởi động cùng Windows (mặc định tắt): bật trong menu khay hệ thống hoặc cửa sổ cài đặt. App ghi giá
  trị `WinMotion` vào `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`. Nếu chuyển thư mục, hãy
  tick lại. Nếu đã tắt WinMotion trong Task Manager > Startup apps thì phải bật lại ở đó. Hãy bỏ tick
  trước khi xóa app.
- Ảnh xem trước của cửa sổ đang thu nhỏ (taskbar, Alt+Tab) có thể bị mờ hoặc trống; tắt hiệu ứng
  khôi phục nếu gặp.
  Nếu Windows từ chối tắt animation của một cửa sổ thì hai hiệu ứng có thể chồng nhau.
- Game fullscreen không viền không bị đụng tới. Game chạy cửa sổ nên thêm vào danh sách loại trừ.
- Tìm icon được viết cho taskbar Windows 10 (`MSTaskListWClass`). Taskbar Windows 11 hoặc taskbar thay
  thế có thể không đọc được. Nhiều cửa sổ cùng tiêu đề khi taskbar không gộp nút có thể bay nhầm nút.

## Tính năng WindowFX chưa có

Hiệu ứng cho menu và Start menu; làm mờ (blur) nền; kéo ra cạnh màn hình để đổi kích thước
(dùng Snap của Windows); nhấp đúp viền để giãn; thao tác nút chuột giữa; skin thanh tiêu đề
và thanh cuộn; mục trong system menu gốc (thay bằng menu riêng); ẩn nhãn, mũi tên shortcut và
độ trong suốt icon desktop; chọn danh sách hiệu ứng cho chế độ ngẫu nhiên; chỉnh tốc độ chung.
