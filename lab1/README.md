# 🖼️ Bài Thực Hành Chương 1 – Xử Lý Ảnh Cơ Bản với OpenCV & Pillow

Hướng dẫn từng bước thực hiện các bài tập xử lý ảnh cơ bản bằng Python, sử dụng thư viện **OpenCV** và **Pillow**.

---

## 📋 Mục Lục

1. [Yêu Cầu Hệ Thống](#1-yêu-cầu-hệ-thống)
2. [Cài Đặt Thư Viện](#2-cài-đặt-thư-viện)
3. [Cấu Trúc Thư Mục](#3-cấu-trúc-thư-mục)
4. [Đọc và Hiển Thị Ảnh](#4-đọc-và-hiển-thị-ảnh)
5. [Chuyển Đổi Không Gian Màu](#5-chuyển-đổi-không-gian-màu)
6. [Cắt Xén và Thay Đổi Kích Thước](#6-cắt-xén-và-thay-đổi-kích-thước)
7. [Vẽ Hình Cơ Bản](#7-vẽ-hình-cơ-bản)
8. [Chạy Toàn Bộ Notebook](#8-chạy-toàn-bộ-notebook)

---

## 1. Yêu Cầu Hệ Thống

| Thành phần | Phiên bản khuyến nghị |
|---|---|
| Python | ≥ 3.8 |
| pip | ≥ 21.0 |
| Jupyter Notebook / JupyterLab | Mới nhất |
| Ảnh đầu vào | `data/cat.jpg` (hoặc ảnh bất kỳ) |

---

## 2. Cài Đặt Thư Viện

### Bước 2.1 – Cài đặt OpenCV và Pillow

Mở terminal (hoặc Anaconda Prompt) và chạy lệnh:

```bash
pip install opencv-python pillow matplotlib
```

> **Lưu ý:** Nếu bạn dùng môi trường ảo (virtual environment), hãy kích hoạt nó trước khi cài đặt.

### Bước 2.2 – Kiểm tra cài đặt

```python
import cv2
from PIL import Image
import matplotlib.pyplot as plt

print("OpenCV version:", cv2.__version__)
print("Pillow version:", Image.__version__)
```

✅ Nếu không có lỗi, bạn đã cài đặt thành công.

---

## 3. Cấu Trúc Thư Mục

```
lab1/
├── data/
│   └── cat.jpg          ← Ảnh đầu vào
├── outputs/             ← Thư mục lưu kết quả (tự tạo khi chạy)
├── index.ipynb          ← Notebook chính
└── README.md            ← File này
```

### Bước 3.1 – Cấu hình đường dẫn (Cell đầu tiên của notebook)

```python
from pathlib import Path
import cv2
from PIL import Image, ImageDraw
import matplotlib.pyplot as plt

# Cấu hình đường dẫn
BASE_DIR = Path.cwd()
DATA_DIR = BASE_DIR / 'data'
OUTPUT_DIR = BASE_DIR / 'outputs'
IMAGE_PATH = DATA_DIR / 'cat.jpg'

# Tự động tạo thư mục outputs nếu chưa tồn tại
OUTPUT_DIR.mkdir(exist_ok=True)

print("Thư mục gốc:", BASE_DIR)
print("Đường dẫn ảnh đầu vào:", IMAGE_PATH)
print("Thư mục lưu file đầu ra:", OUTPUT_DIR)
```

---

## 4. Đọc và Hiển Thị Ảnh

Yêu cầu:
- Đọc một hình ảnh bất kỳ từ máy tính
- Hiển thị hình ảnh đó lên màn hình
- Hiển thị ảnh đã xử lý với định dạng khác

### Bước 4.1 – Đọc ảnh bằng OpenCV

```python
import cv2
import matplotlib.pyplot as plt

# Đọc ảnh (OpenCV đọc theo định dạng BGR)
img_bgr = cv2.imread(str(IMAGE_PATH))

if img_bgr is None:
    raise FileNotFoundError(f"Không tìm thấy ảnh tại: {IMAGE_PATH}")

print("Đọc ảnh thành công")
print("Kích thước ảnh (H x W x C):", img_bgr.shape)
```

### Bước 4.2 – Hiển thị ảnh lên màn hình

```python
# Chuyển BGR → RGB để hiển thị đúng màu với matplotlib
img_rgb = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2RGB)

plt.figure(figsize=(8, 6))
plt.imshow(img_rgb)
plt.title("Ảnh gốc (RGB)")
plt.axis('off')
plt.show()
```

### Bước 4.3 – Đọc ảnh bằng Pillow

```python
from PIL import Image

img_pil = Image.open(str(IMAGE_PATH))
print("Mode:", img_pil.mode)       # Ví dụ: RGB
print("Size:", img_pil.size)       # (Width, Height)

img_pil.show()                     # Mở ảnh bằng trình xem mặc định
```

---

## 5. Chuyển Đổi Không Gian Màu

Yêu cầu:
- Chuyển đổi ảnh từ RGB sang **Grayscale**
- Chuyển đổi ảnh sang các không gian màu khác như **HSV**, **LAB**

### Bước 5.1 – Chuyển đổi sang Grayscale

```python
# Cách 1: Dùng OpenCV
img_gray = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2GRAY)

plt.figure(figsize=(8, 6))
plt.imshow(img_gray, cmap='gray')
plt.title("Ảnh Grayscale")
plt.axis('off')
plt.show()

# Lưu kết quả
cv2.imwrite(str(OUTPUT_DIR / 'gray.jpg'), img_gray)
print("Đã lưu ảnh grayscale.")
```

```python
# Cách 2: Dùng Pillow
img_gray_pil = img_pil.convert('L')
img_gray_pil.save(str(OUTPUT_DIR / 'gray_pil.jpg'))
print("Pillow - Grayscale:", img_gray_pil.mode)
```

### Bước 5.2 – Chuyển đổi sang HSV

```python
img_hsv = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2HSV)

plt.figure(figsize=(12, 4))
channels = ['Hue (H)', 'Saturation (S)', 'Value (V)']
for i, name in enumerate(channels):
    plt.subplot(1, 3, i + 1)
    plt.imshow(img_hsv[:, :, i], cmap='gray')
    plt.title(name)
    plt.axis('off')
plt.suptitle("Không gian màu HSV")
plt.tight_layout()
plt.show()

cv2.imwrite(str(OUTPUT_DIR / 'hsv.jpg'), img_hsv)
print("Đã lưu ảnh HSV.")
```

### Bước 5.3 – Chuyển đổi sang LAB

```python
img_lab = cv2.cvtColor(img_bgr, cv2.COLOR_BGR2LAB)

plt.figure(figsize=(12, 4))
channels = ['L (Lightness)', 'A (Green-Red)', 'B (Blue-Yellow)']
for i, name in enumerate(channels):
    plt.subplot(1, 3, i + 1)
    plt.imshow(img_lab[:, :, i], cmap='gray')
    plt.title(name)
    plt.axis('off')
plt.suptitle("Không gian màu LAB")
plt.tight_layout()
plt.show()

cv2.imwrite(str(OUTPUT_DIR / 'lab.jpg'), img_lab)
print("Đã lưu ảnh LAB.")
```

---

## 6. Cắt Xén và Thay Đổi Kích Thước

Yêu cầu:
- Cắt một vùng hình ảnh bất kỳ
- Thay đổi kích thước hình ảnh theo tỷ lệ hoặc kích thước cố định

### Bước 6.1 – Cắt (Crop) một vùng ảnh

```python
h, w = img_bgr.shape[:2]
print(f"Kích thước gốc: {w} x {h}")

# Cắt vùng trung tâm (ví dụ: 50% chiều rộng và chiều cao)
x1 = w // 4
y1 = h // 4
x2 = 3 * w // 4
y2 = 3 * h // 4

img_cropped = img_bgr[y1:y2, x1:x2]

plt.figure(figsize=(10, 5))
plt.subplot(1, 2, 1)
plt.imshow(cv2.cvtColor(img_bgr, cv2.COLOR_BGR2RGB))
plt.title("Ảnh gốc")
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(cv2.cvtColor(img_cropped, cv2.COLOR_BGR2RGB))
plt.title(f"Ảnh đã cắt [{x1}:{x2}, {y1}:{y2}]")
plt.axis('off')
plt.tight_layout()
plt.show()

cv2.imwrite(str(OUTPUT_DIR / 'cropped.jpg'), img_cropped)
print("Đã lưu ảnh đã cắt.")
```

### Bước 6.2 – Thay đổi kích thước theo tỷ lệ

```python
scale = 0.5  # Thu nhỏ còn 50%
new_w = int(w * scale)
new_h = int(h * scale)

img_resized_ratio = cv2.resize(img_bgr, (new_w, new_h))
print(f"Kích thước mới (tỷ lệ {scale}): {new_w} x {new_h}")

plt.imshow(cv2.cvtColor(img_resized_ratio, cv2.COLOR_BGR2RGB))
plt.title(f"Resize theo tỷ lệ ({scale}x)")
plt.axis('off')
plt.show()

cv2.imwrite(str(OUTPUT_DIR / 'resized_ratio.jpg'), img_resized_ratio)
```

### Bước 6.3 – Thay đổi kích thước theo kích thước cố định

```python
fixed_w, fixed_h = 300, 300  # Kích thước cố định

img_resized_fixed = cv2.resize(img_bgr, (fixed_w, fixed_h))
print(f"Kích thước cố định: {fixed_w} x {fixed_h}")

plt.imshow(cv2.cvtColor(img_resized_fixed, cv2.COLOR_BGR2RGB))
plt.title(f"Resize cố định ({fixed_w}x{fixed_h})")
plt.axis('off')
plt.show()

cv2.imwrite(str(OUTPUT_DIR / 'resized_fixed.jpg'), img_resized_fixed)
```

---

## 7. Vẽ Hình Cơ Bản

Yêu cầu:
- Vẽ các hình cơ bản như đường thẳng, hình tròn, hình chữ nhật lên hình ảnh
- Thêm văn bản vào hình ảnh

### Bước 7.1 – Vẽ bằng OpenCV

```python
import numpy as np

# Tạo canvas trắng 500x500
canvas = np.ones((500, 500, 3), dtype=np.uint8) * 255

# 1. Vẽ đường thẳng
#    cv2.line(ảnh, điểm_đầu, điểm_cuối, màu_BGR, độ_dày)
cv2.line(canvas, (50, 50), (450, 50), (255, 0, 0), 3)        # Đường ngang - màu xanh dương

# 2. Vẽ hình chữ nhật
#    cv2.rectangle(ảnh, góc_trên_trái, góc_dưới_phải, màu_BGR, độ_dày)
cv2.rectangle(canvas, (50, 100), (250, 250), (0, 255, 0), 3)  # Hình chữ nhật - màu xanh lá

# 3. Vẽ hình tròn
#    cv2.circle(ảnh, tâm, bán_kính, màu_BGR, độ_dày)
cv2.circle(canvas, (350, 175), 75, (0, 0, 255), 3)            # Hình tròn - màu đỏ

# 4. Thêm văn bản
#    cv2.putText(ảnh, text, góc_trái_dưới, font, tỷ_lệ, màu, độ_dày)
cv2.putText(
    canvas,
    "OpenCV Drawing",
    (100, 350),
    cv2.FONT_HERSHEY_SIMPLEX,
    1.0,
    (50, 50, 50),
    2
)

plt.figure(figsize=(6, 6))
plt.imshow(cv2.cvtColor(canvas, cv2.COLOR_BGR2RGB))
plt.title("Vẽ hình bằng OpenCV")
plt.axis('off')
plt.show()

cv2.imwrite(str(OUTPUT_DIR / 'drawing_opencv.jpg'), canvas)
print("Đã lưu ảnh vẽ hình (OpenCV).")
```

### Bước 7.2 – Vẽ và thêm văn bản bằng Pillow

```python
from PIL import Image, ImageDraw, ImageFont

# Tạo canvas trắng 500x500
canvas_pil = Image.new('RGB', (500, 500), color=(255, 255, 255))
draw = ImageDraw.Draw(canvas_pil)

# 1. Vẽ đường thẳng
draw.line([(50, 50), (450, 50)], fill=(0, 0, 255), width=3)

# 2. Vẽ hình chữ nhật
draw.rectangle([(50, 100), (250, 250)], outline=(0, 180, 0), width=3)

# 3. Vẽ hình tròn (ellipse với bounding box vuông)
draw.ellipse([(275, 100), (425, 250)], outline=(255, 0, 0), width=3)

# 4. Thêm văn bản (dùng font mặc định)
draw.text((100, 320), "Pillow Drawing", fill=(50, 50, 50))

plt.figure(figsize=(6, 6))
plt.imshow(canvas_pil)
plt.title("Vẽ hình bằng Pillow")
plt.axis('off')
plt.show()

canvas_pil.save(str(OUTPUT_DIR / 'drawing_pillow.jpg'))
print("Đã lưu ảnh vẽ hình (Pillow).")
```

---

## 8. Chạy Toàn Bộ Notebook

### Cách 1 – Chạy từng cell

1. Mở terminal tại thư mục `lab1/`:
   ```bash
   jupyter notebook index.ipynb
   ```
2. Trong Jupyter, nhấn **Shift + Enter** để chạy từng cell theo thứ tự.

### Cách 2 – Chạy toàn bộ notebook

Trong menu Jupyter: **Kernel → Restart & Run All**

### Cách 3 – Chạy bằng dòng lệnh

```bash
jupyter nbconvert --to notebook --execute index.ipynb --output index_executed.ipynb
```

---

## 📁 Kết Quả Đầu Ra

Sau khi chạy xong, thư mục `outputs/` sẽ chứa:

| File | Mô tả |
|---|---|
| `gray.jpg` | Ảnh grayscale (OpenCV) |
| `gray_pil.jpg` | Ảnh grayscale (Pillow) |
| `hsv.jpg` | Ảnh không gian màu HSV |
| `lab.jpg` | Ảnh không gian màu LAB |
| `cropped.jpg` | Ảnh đã cắt vùng trung tâm |
| `resized_ratio.jpg` | Ảnh resize theo tỷ lệ 50% |
| `resized_fixed.jpg` | Ảnh resize cố định 300×300 |
| `drawing_opencv.jpg` | Ảnh vẽ hình bằng OpenCV |
| `drawing_pillow.jpg` | Ảnh vẽ hình bằng Pillow |

---

## ❗ Lỗi Thường Gặp

| Lỗi | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `ModuleNotFoundError: No module named 'cv2'` | Chưa cài OpenCV | `pip install opencv-python` |
| `ModuleNotFoundError: No module named 'PIL'` | Chưa cài Pillow | `pip install pillow` |
| `FileNotFoundError` khi đọc ảnh | Không tìm thấy file ảnh | Đặt ảnh vào `data/cat.jpg` |
| Ảnh hiển thị màu sai (xanh thay vì đỏ) | OpenCV dùng BGR, matplotlib dùng RGB | Dùng `cv2.cvtColor(img, cv2.COLOR_BGR2RGB)` trước khi hiển thị |
| Ảnh quá lớn / quá nhỏ | Kích thước resize sai | Kiểm tra lại tham số `scale` hoặc `(fixed_w, fixed_h)` |

---

## 📚 Tài Liệu Tham Khảo

- [OpenCV Documentation](https://docs.opencv.org/)
- [Pillow Documentation](https://pillow.readthedocs.io/)
- [Matplotlib Documentation](https://matplotlib.org/stable/index.html)
