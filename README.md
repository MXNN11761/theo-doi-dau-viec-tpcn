# Theo dõi đầu việc TPCN

Trang theo dõi đầu việc theo hạn và theo mục tiêu BSC, có giao diện sáng và tối. Một file HTML, không cần cài đặt.

Danh sách xếp theo nhóm mục tiêu, trong nhóm việc gần hạn nhất đứng trước. **+ Ghi ý tưởng mới** ở Kho ý tưởng tạo mục có tag đỏ, không bắt buộc có hạn và không tính vào phần trăm tiến độ; **Bắt tay làm** biến ý tưởng thành đầu việc. **Mục tiêu và màu tag** dùng để thêm mục tiêu riêng.

**+ Hợp đồng thuê** theo dõi NCC, hạng mục, số store, thời gian thuê, trị giá chưa VAT, thanh toán và 7 việc nhỏ có thể thêm bớt. **Xuất Excel HĐ thuê** tạo file báo cáo. Một hợp đồng có thể có nhiều hạng mục, trị giá = số store x đơn giá x số tháng. Hình ghi chú dán, chụp hoặc chọn từ máy; khi bật đồng bộ, mỗi hình lưu ở một Gist bí mật riêng.

## Bật trang web (làm một lần)
1. Vào **Settings → General**, kéo xuống **Danger Zone → Change repository visibility**, chọn **Public**. Gói GitHub miễn phí chỉ mở được trang web từ repository công khai.
2. Vào **Settings → Pages**. Ở **Source** chọn **Deploy from a branch**, chọn nhánh **main**, thư mục **/ (root)**, bấm **Save**.
3. Chờ 1–2 phút rồi mở https://mxnn11761.github.io/theo-doi-dau-viec-tpcn/
4. Trên điện thoại Android, mở bằng Chrome rồi bấm nút **Cài app** ở đầu trang. Nếu không hiện hộp cài đặt, bấm menu ⋮ và chọn **Thêm vào màn hình chính**.

## Dùng chung điện thoại và máy tính
1. Bấm nút **Đồng bộ** ở đầu trang.
2. Nếu trình duyệt đã kết nối Nitro Lãi Kép, bấm **Dùng token đã lưu ở Nitro Lãi Kép**. Nếu chưa, tạo token GitHub chỉ có quyền `gist` rồi dán vào.
3. Làm lại trên máy kia. Trang tự tìm đúng dữ liệu và tự đồng bộ mỗi khi có thay đổi.

Khi kết nối, các đầu việc ví dụ sẽ tự được bỏ đi.

## Theo dõi khai trương
Bấm tab **Khai trương**, rồi **Thêm cửa hàng**. Mỗi cửa hàng có tên, mã store (cập nhật khi có), mail, ngày khai trương và bốn bước sẵn: DMHH, CTKM khai trương, Đặt hàng, Tủ đông, tủ mát về. Có thể thêm, đổi tên hoặc bỏ bước, và thêm thông tin tùy ý. Mỗi bước chứa được các việc nhỏ có ô tick riêng (**+ Việc nhỏ**); bước CTKM có sẵn: duyệt CTKM, đặt hàng CTKM, gửi Marketing, cài giá, kiểm tra giá. Tiến độ của bước tự tính theo việc nhỏ. Bấm **+ Hạn** ở bước hoặc việc nhỏ để chọn ngày trên lịch.

Nút **Nạp từ file lịch khai trương** đọc file Excel có cột tên cửa hàng, ngày khai trương, địa chỉ, khu vực, ghi chú (và mã store, mail nếu có) rồi tự điền. Cửa hàng trùng mã, tên hoặc địa chỉ sẽ được hỏi trước khi ghi.

## Danh bạ
Bấm tab **Danh bạ**, rồi **Nạp từ file Excel** để đưa file danh bạ vào máy đang dùng. Tìm theo tên, số, nhà cung cấp; bấm số để gọi; bấm **Sửa** để cập nhật. Số thiếu số 0 ở đầu, cách nhau bằng dấu cách hoặc dấu chấm được tự sửa; số không đủ chữ số giữ nguyên như đã ghi. Nút **Tải file cho điện thoại** tạo file `.vcf` để nhập vào ứng dụng Danh bạ.

Danh bạ chỉ nằm trên máy đã nạp. Muốn dùng chung nhiều máy, mở **Đồng bộ** và tích **Đồng bộ cả danh bạ** trên từng máy. **Không đưa file danh bạ lên repository này.**

## Dữ liệu nằm ở đâu
- Đầu việc và cửa hàng bạn nhập nằm trong trình duyệt và trong một Gist bí mật (`dau-viec-tpcn.json` và `khai-truong-tpcn.json`), không nằm trong repository này.
- Gist bí mật không hiện công khai, nhưng ai có đường link đều xem được. Không chia sẻ link đó.
- Token chỉ lưu trên từng trình duyệt. **Không đưa token hay tệp sao lưu lên repository.**

## Cập nhật phiên bản
1. Sửa `index.html`, đổi `VER`.
2. Đổi `version` trong `version.json` cho khớp.
3. Đổi `CACHE` trong `sw.js`.
4. Đẩy lên nhánh `main`. Sau 1–2 phút trang tự cập nhật, các máy đang mở sẽ hiện "Có phiên bản mới". Dữ liệu đã nhập được giữ nguyên.

**Tab CNMS** theo dõi các kỳ cẩm nang mua sắm. Mỗi kỳ có ngày chạy, hạn từng bước tự tính theo số ngày trước ngày chạy và chỉnh được ở **Cài đặt mốc tiến độ**. Các kỳ tự chia nhóm màu: đang setup, setup xong chờ chạy, đang chạy. Kỳ đã kết thúc gập lại ở cuối.

**Tab Cho thuê** là CSDL cho thuê vị trí trưng bày. Tải form có công thức gửi nhân viên, nạp file trả về. File được soát lỗi trước, CSDL chỉ thay đổi khi bấm nạp, và gỡ được từng lần nạp.

**Biểu đồ Gantt** có ở các tab Đầu việc, Mục tiêu BSC, Khai trương, CNMS, Cho thuê. Chọn tỷ lệ Tuần, Tháng, Quý; bấm tên để sửa, bấm mũi tên để xem việc con. Thanh của đầu việc tính từ Ngày bắt đầu, chưa nhập thì từ ngày tạo việc.

**Chờ nạp CSDL**: đầu việc thuộc mục tiêu Doanh thu cho thuê tự hiện trong tab Cho thuê, xếp theo người phụ trách. Nạp file và chọn đầu việc thì việc nhỏ Nạp CSDL tự tick; gỡ lần nạp thì quay lại danh sách chờ.
