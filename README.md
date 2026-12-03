# AI Industrial Defect Inspection

**Dự án ứng dụng Trí tuệ nhân tạo và Thị giác máy tính trong phát hiện, phân vùng và phân tích lỗi bề mặt sản phẩm công nghiệp từ hình ảnh.**

## 1. Giới thiệu

Dự án xây dựng hệ thống hỗ trợ phát hiện và phân vùng các lỗi xuất hiện trên bề mặt sản phẩm công nghiệp thông qua hình ảnh. Nhóm nghiên cứu và triển khai nhiều phương pháp xử lý ảnh, học sâu và mô hình AI nhằm nhận diện, định vị và phân tích các vùng lỗi.

Dự án tập trung vào xử lý ảnh tĩnh, không triển khai nhận diện video hoặc camera thời gian thực.

## 2. Các chức năng chính

| Phương pháp | Chức năng |
|---|---|
| Otsu Thresholding | Phân đoạn ảnh bằng phương pháp ngưỡng tự động |
| YOLOv8s Detection | Phát hiện và định vị lỗi bằng bounding box |
| U-Net Segmentation | Phân vùng các khu vực lỗi trên ảnh |
| Web Application | Tích hợp các phương pháp vào ứng dụng giao diện web |

### Các lớp lỗi

**NEU-DET – Object Detection (6 lớp):**
- Crazing
- Inclusion
- Patches
- Pitted Surface
- Rolled-in Scale
- Scratches

**NEU-Seg – Image Segmentation:**
- Background
- In
- Pa
- Sc

## 3. Dữ liệu sử dụng

Dự án sử dụng hai bộ dữ liệu chính:

- **NEU-DET:** Bộ dữ liệu phục vụ bài toán phát hiện lỗi bề mặt sản phẩm công nghiệp.
- **NEU-Seg:** Bộ dữ liệu phục vụ bài toán phân vùng ảnh lỗi bề mặt.

Ngoài ra, `demo_set_60` chứa các mẫu ảnh phục vụ minh họa và kiểm tra ứng dụng.

Thông tin mô tả và kiểm toán dữ liệu được lưu tại:
- `docs/DATA_CARD.md`
- `docs/DATA_AUDIT_REPORT.md`
- `data/NEU_DET_metadata/`

## 4. Cấu trúc thư mục

```text
AI-Industrial-Defect-GitHub/
│
├── assets/                  # Tài nguyên và hình ảnh thiết kế
│
├── baseline_otsu/           # Phương pháp phân đoạn Otsu
│
├── data/
│   ├── NEU_DET/             # Dữ liệu phát hiện lỗi
│   ├── NEU_DET_metadata/    # Metadata và thông tin chia tập
│   ├── NEU_Seg/             # Dữ liệu phân vùng
│   └── demo_set_60/         # Bộ ảnh demo
│
├── data_preprocessing/      # Tiền xử lý dữ liệu
│
├── docs/                    # Báo cáo, tài liệu và minh chứng
│
├── outputs/                 # Kết quả thực nghiệm
│
├── segmentation/
│   └── unet/                # Mã nguồn và trọng số U-Net
│
├── web_app/
│   ├── models/              # Các mô hình tích hợp
│   ├── modules/             # Các module xử lý
│   ├── app.py               # Ứng dụng Streamlit
│   └── requirements.txt     # Thư viện cho Web App
│
└── yolov8-detection/        # Pipeline phát hiện lỗi YOLOv8
```

## 5. Công nghệ sử dụng

- Python
- PyTorch và Torchvision
- Ultralytics YOLOv8
- U-Net
- OpenCV
- NumPy
- Pillow
- Pandas
- Streamlit

## 6. Hướng dẫn chạy Web Application

### Yêu cầu

- Python 3.10 hoặc 3.11
- Các thư viện được khai báo trong `web_app/requirements.txt`

### Bước 1: Tạo môi trường ảo

**Linux:**

```bash
python -m venv .venv
source .venv/bin/activate
```

**Windows PowerShell:**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### Bước 2: Cài đặt thư viện

```bash
python -m pip install --upgrade pip
python -m pip install -r web_app/requirements.txt
```

Lưu ý: PyTorch có thể cần cách cài đặt khác nhau tùy hệ điều hành và cấu hình CPU/GPU.

### Bước 3: Khởi chạy ứng dụng

```bash
python -m streamlit run web_app/app.py
```

Mở trình duyệt tại:

`http://localhost:8501`

### Các checkpoint được sử dụng trong Web App

- `web_app/models/yolo_best.pt`
- `web_app/models/unet_best.pth`

## 7. Tài liệu dự án

| Đường dẫn | Nội dung |
|---|---|
| `docs/phancong.md` | Phân công nhiệm vụ thành viên |
| `docs/research/` | Tài liệu nghiên cứu đề tài |
| `docs/DATA_CARD.md` | Mô tả bộ dữ liệu |
| `docs/DATA_AUDIT_REPORT.md` | Báo cáo kiểm toán dữ liệu |
| `docs/evidence/` | Minh chứng và kết quả kiểm tra |
| `yolov8-detection/specs/` | Đặc tả và kế hoạch triển khai YOLOv8 |

## 8. Lưu ý

- Các checkpoint mô hình được lưu trong repository để phục vụ chạy ứng dụng và thực nghiệm.
- Không đưa môi trường ảo, cache Python hoặc thông tin bí mật lên repository.
- Cần giữ lại thông tin nguồn gốc và giấy phép của các bộ dữ liệu.
- Tham khảo README riêng trong từng module để biết thêm cách sử dụng và thực nghiệm.

---

**Group 7 – AI Industrial Defect Inspection**