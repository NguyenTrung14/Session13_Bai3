# Phân tích

## 1. Tại sao thiếu CascadeType.ALL lại gây ra lỗi?

Trong quan hệ giữa Prescription và PrescriptionDetail:

- Một Prescription chứa nhiều PrescriptionDetail
- Khi gọi session.save(prescription), Hibernate chỉ lưu object cha

Nếu danh sách details chứa các object PrescriptionDetail chưa được lưu:

- Các object này đang ở trạng thái transient
- Hibernate không tự động lưu chúng nếu không có cascade

→ Dẫn đến lỗi:
TransientObjectException: object references an unsaved transient instance

👉 Giải pháp:
Sử dụng:
cascade = CascadeType.ALL

→ Khi lưu/xóa Prescription, Hibernate sẽ tự động lưu/xóa toàn bộ PrescriptionDetail liên quan.

---

## 2. Tại sao nên dùng FetchType.LAZY?

FetchType.LAZY giúp:

- Không load danh sách details ngay lập tức
- Chỉ load khi thực sự cần dùng
- Tối ưu hiệu năng và bộ nhớ

Nếu dùng EAGER:

- Luôn load toàn bộ details mỗi lần lấy Prescription
- Gây chậm hệ thống nếu dữ liệu lớn

👉 Vì quan hệ OneToMany thường có nhiều dữ liệu → nên dùng LAZY.