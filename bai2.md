# BÀI 2: TỐI ƯU PROMPT TÓM TẮT & HỆ THỐNG HÓA TÀI LIỆU HỌC TẬP (GARBAGE COLLECTION)

## 1. Nội dung Prompt sau khi tối ưu

```text
Hãy đóng vai trò là một Giảng viên Java giàu kinh nghiệm giảng dạy trực quan. Nhiệm vụ của bạn là giúp tôi tóm tắt và hệ thống hóa kiến thức về cơ chế hoạt động của Garbage Collection (GC) trong Java dựa trên tài liệu dưới đây.

[Tài liệu đầu vào]
Java Garbage Collection (GC) là quá trình tự động giải phóng bộ nhớ bằng cách tìm và xóa các đối tượng không còn được sử dụng trong bộ nhớ Heap. Bộ nhớ Heap được chia thành hai vùng chính: Young Generation và Old Generation. Vùng Young Generation lại được chia thành Eden Space và hai không gian Survivor (S0, S1).Khi một đối tượng mới được tạo ra bằng từ khóa new, nó sẽ được cấp phát tại Eden Space. Khi Eden Space đầy, một đợt dọn rác Minor GC sẽ được kích hoạt. Các đối tượng còn sống sót sau Minor GC sẽ được chuyển sang vùng Survivor. Sau nhiều lần sống sót qua các đợt Minor GC (đạt ngưỡng tuổi nhất định), đối tượng sẽ được thăng cấp (promoted) sang Old Generation. Vùng Old Generation lưu trữ các đối tượng có thời gian sống dài. Khi vùng này đầy, Major GC (hoặc Full GC) sẽ được kích hoạt để dọn dẹp. Quá trình Full GC thường tốn thời gian hơn rất nhiều so với Minor GC vì nó phải duyệt qua toàn bộ bộ nhớ Heap và có thể làm dừng toàn bộ ứng dụng (Stop-the-world).

Yêu cầu định dạng đầu ra:
1. Hãy tóm tắt đoạn văn bản trên thành một Bảng so sánh phân biệt rõ 2 vùng bộ nhớ: Young Generation và Old Generation theo các tiêu chí sau:
   - Các vùng con bên trong
   - Loại đối tượng lưu trữ
   - Điều kiện kích hoạt GC
   - Tốc độ thực thi của GC
2. Cung cấp một sơ đồ ASCII đơn giản để trực quan hóa đường đi (vòng đời) của một đối tượng từ khi được khởi tạo bằng "new" cho tới khi được thăng cấp lên vùng Old Generation.
3. Giải thích ngắn gọn bằng tiếng Việt các bước trong sơ đồ để tôi dễ học và ghi nhớ.
```

---

## 2. Phản hồi giả định từ AI sau khi chạy thử prompt tối ưu

Chào bạn! Với vai trò là một Giảng viên Java, tôi sẽ giúp bạn hệ thống hóa cơ chế Garbage Collection (GC) một cách trực quan, dễ nhớ nhất. Dưới đây là bảng so sánh và sơ đồ vòng đời đối tượng.

### 2.1. Bảng so sánh: Young Generation vs Old Generation

| Tiêu chí | Young Generation (Vùng thế hệ trẻ) | Old Generation (Vùng thế hệ già) |
| :--- | :--- | :--- |
| **Các vùng con bên trong** | Chia thành 3 vùng: **Eden Space**, **Survivor S0** và **Survivor S1**. | Là một vùng duy nhất lưu trữ tập trung, không phân chia nhỏ như vùng Young. |
| **Loại đối tượng lưu trữ** | Các đối tượng mới được tạo ra, có thời gian sống ngắn (hầu hết sẽ chết đi nhanh chóng). | Các đối tượng sống lâu, đã vượt qua nhiều đợt dọn rác ở vùng Young và được "thăng cấp" lên. |
| **Điều kiện kích hoạt GC** | Kích hoạt khi vùng **Eden Space** bị đầy. Quá trình này gọi là **Minor GC**. | Kích hoạt khi vùng **Old Generation** bị đầy. Quá trình này gọi là **Major GC (hoặc Full GC)**. |
| **Tốc độ thực thi của GC** | **Rất nhanh**, diễn ra thường xuyên vì kích thước vùng nhỏ và hầu hết đối tượng đã chết. | **Rất chậm**, vì phải quét qua toàn bộ bộ nhớ Heap. Có thể kích hoạt cơ chế **Stop-the-world** làm dừng ứng dụng. |

---

### 2.2. Sơ đồ ASCII trực quan hóa vòng đời đối tượng

Dưới đây là hành trình di chuyển của một đối tượng Java từ lúc sinh ra đến khi sang vùng Old Generation:

```text
 [ Bắt đầu: new Object() ]
            │
            ▼
┌───────────────────────┐
│      Eden Space       │ ◄─── Đối tượng mới tạo nằm ở đây
└──────────┬────────────┘
           │
           │ (Eden đầy -> Kích hoạt Minor GC)
           ▼
┌───────────────────────┐
│     Survivor S0       │ ◄─── Nếu đối tượng còn sống, chuyển sang S0 (hoặc S1)
│       hoặc S1         │      Mỗi lần sống sót qua Minor GC, tuổi (age) tăng thêm 1
└──────────┬────────────┘
           │
           │ (Đạt ngưỡng tuổi quy định - ví dụ: 15 lần sống sót)
           ▼
┌───────────────────────┐
│    Old Generation     │ ◄─── Đối tượng được thăng cấp (Promoted) lên đây
└───────────────────────┘
```

---

### 2.3. Giải thích các bước trong sơ đồ:
1. **Khởi tạo (`new`)**: Khi bạn dùng từ khóa `new` để tạo đối tượng, nó luôn được đặt vào **Eden Space** (vùng Young).
2. **Kích hoạt Minor GC**: Khi Eden đầy, Minor GC quét qua. Đối tượng nào hết hạn sử dụng (không còn tham chiếu) sẽ bị xóa bỏ. Đối tượng nào còn sống sót sẽ được chuyển sang một trong hai vùng **Survivor (S0 hoặc S1)**.
3. **Tăng tuổi**: Sau mỗi đợt Minor GC tiếp theo, các đối tượng sống sót sẽ di chuyển qua lại giữa S0 và S1, đồng thời tuổi của chúng được cộng thêm 1.
4. **Thăng cấp (Promoted)**: Khi đối tượng sống sót qua nhiều đợt GC và đạt đến một độ tuổi nhất định (ngưỡng Tenuring Threshold), hệ thống nhận định đây là đối tượng sống dài hạn và sẽ chuyển (thăng cấp) nó sang vùng **Old Generation**.
