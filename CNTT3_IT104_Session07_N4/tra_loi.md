1. **Khi chưa đặt `z-index` cho `.overlay`:** Phần tử được chọn là `<p class="site-name">Nha khoa Răng Xinh</p>`, vì `header` có `z-index: 10` lớn hơn `z-index: auto` của `.overlay` nên nằm đè lên trên.

2. **Khi bỏ `position` của `.dialog`:** Điểm tựa của nút "Đóng" là `<div class="overlay">`, vì `.dialog` về mặc định `static` nên nút `absolute` bám theo phần tử cha có định vị gần nhất là `.overlay` (`position: fixed`).
