Sơ đồ luồng

Prescription (cha)
↓
Hibernate thấy cascade = ALL
↓
Duyệt từng detail trong List
↓
Insert Prescription trước (tạo id)
↓
Insert từng PrescriptionDetail (gán prescription_id)
↓
Hoàn tất transaction