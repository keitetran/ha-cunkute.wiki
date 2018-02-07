# Không khuyến khích các bạn dùng cách này. Nên đọc thêm phần cho dev để học thêm. 

# Cài đặt trên raspi 
- Clone git này về máy `git clone https://github.com/keitetran/ha-cunkute.git`
- Chạy lệnh `npm install --production` để cài gói node module
- Sửa ip và port của HA trong file `config.js`
- Chạy lệnh `npm start` để chạy app (có thể thay port chạy app trong file server.js mặc định là 3001)

# Chỉnh sửa
- Không sửa fille nào thư mục `./src`
- Xóa toàn bộ nội dung file `./dist/assets/css/core.min.js` -> copy tất cả nội dung trong các file js ở thư mục `./src/js` vào.
- Mở file `./dist/assets/css/all.min.css` copy nội dung trong đó. Dùng trang https://www.cleancss.com/css-beautify/ để định dạng lại css cho dễ sửa. Rồi copy ngược lại file `all.min.css`

# Lưu ý
- Mỗi lần f5 mà ko thấy thay đổi gì thì bấm shift+f5 để xóa cache.
- Đọc thêm phần hướng dẫn cho DEV, bỏ qua cái gì liên quan đến thư mục `./src`