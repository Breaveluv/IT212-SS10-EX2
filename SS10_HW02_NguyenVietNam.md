# Bài 2: Tối Ưu Hóa Prompt Đặc Tả Yêu Cầu Chức Năng

## 1. Prompt tối ưu (Cấu trúc 5 thành phần)

```text
Vai trò: Bạn là một Chuyên viên Phân tích Nghiệp vụ (Business Analyst) có kinh nghiệm về bảo mật hệ thống và kiến thức sâu về cơ chế xác thực JWT/RBAC.

Mục tiêu: Hãy soạn thảo tài liệu Yêu cầu Chức năng (Functional Requirements) chi tiết cho module Đăng nhập của dự án Shop AI.

Ngữ cảnh: Hệ thống đang vận hành trên kiến trúc Microservices, sử dụng JSON Web Token (JWT) để quản lý phiên làm việc và Role-Based Access Control (RBAC) để phân quyền. Dữ liệu tài khoản được lưu trữ trong cơ sở dữ liệu tập trung với các trạng thái: Active, Inactive, và Locked.

Ràng buộc & Xử lý ngoại lệ (Edge Cases): Tài liệu phải đặc tả chi tiết cách hệ thống phản hồi và xử lý trong 3 kịch bản sau:
1. Brute-force Prevention: Người dùng nhập sai mật khẩu quá 5 lần liên tiếp. Đặc tả cơ chế khóa tạm thời hoặc vĩnh viễn và thông báo phản hồi.
2. Token Lifecycle: Xử lý trường hợp Token JWT hết hạn (expired) khi người dùng đang thao tác. Quy trình Refresh Token hoặc chuyển hướng đăng nhập.
3. Account Status: Xử lý trường hợp tài khoản có trạng thái "Inactive" hoặc bị quản trị viên khóa, nhưng người dùng vẫn cố tình thực hiện hành động đăng nhập.

Định dạng: Trình bày theo cấu trúc chuẩn SRS bao gồm:
- Mã yêu cầu (ID)
- Tên chức năng
- Mô tả chi tiết
- Tác nhân (Actor)
- Tiền điều kiện (Pre-conditions)
- Luồng xử lý chính (Main Flow)
- Các kịch bản ngoại lệ (Exceptions/Edge Cases)
- Hậu điều kiện (Post-conditions)
```

## 2. Tài liệu Functional Requirements do AI sinh ra (Demo)

```markdown
# TÀI LIỆU YÊU CẦU CHỨC NĂNG (FUNCTIONAL REQUIREMENTS) - MODULE ĐĂNG NHẬP

## 1. Thông tin chung
- **ID:** FR-AUTH-01
- **Tên chức năng:** Đăng nhập hệ thống (Login)
- **Actor:** Người dùng (Khách hàng, Nhân viên, Admin)
- **Mô tả:** Cho phép người dùng truy cập vào hệ thống Shop AI bằng tài khoản email/mật khẩu, cấp phát token JWT và phân quyền dựa trên RBAC.

## 2. Tiền điều kiện (Pre-conditions)
- Người dùng đã có tài khoản trên hệ thống Shop AI.
- Hệ thống (Auth Service) đang hoạt động bình thường.

## 3. Luồng xử lý chính (Main Flow)
1. Người dùng truy cập trang Login, nhập Email và Password.
2. Hệ thống kiểm tra định dạng email và tính hợp lệ của dữ liệu đầu vào.
3. Hệ thống kiểm tra thông tin đăng nhập trong Cơ sở dữ liệu.
4. Hệ thống kiểm tra trạng thái tài khoản và quyền hạn (Roles).
5. Nếu hợp lệ:
   - Hệ thống khởi tạo cặp Access Token và Refresh Token (JWT).
   - Trả về thông tin cơ bản của User cùng Token.
   - Chuyển hướng người dùng về Dashboard tương ứng với Role.

## 4. Các kịch bản ngoại lệ & Xử lý Edge Cases (Bắt buộc)

### EX-01: Người dùng nhập sai mật khẩu quá 5 lần (Brute-force)
- **Tình huống:** Người dùng nhập sai mật khẩu liên tiếp từ lần thứ 5 trở đi.
- **Xử lý:**
  - Sau lần thứ 5 sai, hệ thống tự động đổi trạng thái tài khoản thành `Locked` tạm thời trong 30 phút.
  - Gửi email cảnh báo đăng nhập bất thường cho người dùng.
  - Phản hồi API: `403 Forbidden` - "Tài khoản của bạn đã bị khóa tạm thời do nhập sai mật khẩu quá nhiều lần. Vui lòng thử lại sau 30 phút hoặc liên hệ Admin."

### EX-02: Token JWT hết hạn trong phiên làm việc
- **Tình huống:** Người dùng gửi request kèm Access Token đã hết hạn.
- **Xử lý:**
  - Hệ thống kiểm tra tính hợp lệ của Refresh Token đi kèm.
  - Nếu Refresh Token còn hạn: Tự động cấp mới Access Token và thực hiện tiếp request (Silent Refresh).
  - Nếu cả hai đều hết hạn hoặc không hợp lệ: Hủy phiên làm việc hiện tại, xóa token ở Client (LocalStorage/Cookie) và chuyển hướng về trang Login.
  - Phản hồi API: `401 Unauthorized` - "Phiên làm việc đã hết hạn. Vui lòng đăng nhập lại."

### EX-03: Tài khoản ở trạng thái Inactive/Locked đăng nhập
- **Tình huống:** Người dùng nhập đúng Email/Password nhưng field `status` trong DB là `Inactive` hoặc `Disabled`.
- **Xử lý:**
  - Hệ thống từ chối cấp phát JWT.
  - Ghi nhận nhật ký (Log) hành vi cố gắng đăng nhập này.
  - Phản hồi API: `403 Forbidden` - "Tài khoản của bạn hiện đang bị khóa hoặc chưa được kích hoạt. Vui lòng kiểm tra email kích hoạt hoặc liên hệ bộ phận hỗ trợ."

## 5. Hậu điều kiện (Post-conditions)
- Token được lưu trữ an toàn tại Client.
- Các yêu cầu tiếp theo (API calls) được đính kèm Header Authorization: Bearer <JWT>.
```
