# Mô phỏng máy giặt bằng logic mờ

Đồ án mô phỏng bộ điều khiển máy giặt. Từ độ bẩn, loại vết bẩn, độ nhạy của vải và khối lượng đồ giặt, mô hình suy ra thời gian giặt, tốc độ vắt, lượng nước, lượng chất giặt và nhiệt độ nước.

## Chạy mô phỏng

Từ thư mục gốc trong môi trường Python tương thích với các phiên bản của [requirements.txt](requirements.txt), chạy:

```sh
python -m pip install -r requirements.txt
python -m streamlit run wash_app.py
```

Thay đổi giá trị đầu vào trên giao diện để quan sát năm thông số đầu ra. [fuzzy_washing.py](fuzzy_washing.py) định nghĩa hệ luật và hàm `predict_wash`. [Input/test_cases.csv](Input/test_cases.csv) chứa các ca thử. [Output](Output/) lưu bảng kết quả và biểu đồ.

## Báo cáo và phân công

[Báo cáo đồ án](Report/report.pdf) mô tả cách chọn tham số, xây dựng hệ luật và đánh giá mô phỏng. Theo bảng phân công, Võ Minh Tiến khảo sát thông số nguyên mẫu máy giặt LG, hỗ trợ kiểm thử, thiết kế slide, viết phần hướng phát triển và phụ lục, đồng thời chuẩn hóa định dạng báo cáo nhóm.
