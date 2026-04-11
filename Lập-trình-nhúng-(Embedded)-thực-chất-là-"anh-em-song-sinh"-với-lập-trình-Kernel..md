### 1. Sự tương đồng giữa Embedded và Kernel
Cả hai môi trường này đều có chung những đặc điểm khắc nghiệt:

* **Không có sự bảo vệ (No Safety Net):** Một lỗi pointer trong Web chỉ làm sập 1 request, nhưng trong Embedded hay Kernel, nó làm "treo" toàn bộ hệ thống (HardFault/Kernel Panic).

* **Tài nguyên hữu hạn:** Bạn phải tính toán từng byte RAM và từng chu kỳ CPU.

* **Giao tiếp trực tiếp với phần cứng:** Bạn phải hiểu cách thanh ghi (Register) hoạt động, cách ngắt (Interrupt) ưu tiên lẫn nhau.
###  2. Embedded chính là "Vườn ươm" cho Kernel Engineer
Ở Việt Nam, lộ trình khả thi nhất để một người tiến tới trình độ làm Kernel chính là đi lên từ **Embedded Low-level**:

1. **Level 1 (Bare-metal):** Viết code trực tiếp trên MCU, tự tạo Event Loop, tự quản lý Ring Buffer cho UART/SPI. (Đây là lúc bạn rèn luyện Mechanical Sympathy).

2. **Level 2 (RTOS):** Sử dụng FreeRTOS, Zephyr. Hiểu về lập lịch (Scheduling), Mutex, Semaphore, Mailbox.

3. **Level 3 (Linux Driver):** Bắt đầu viết Driver cho các thiết bị ngoại vi trên Linux (I2C, GPIO). Đây là bước đệm trực tiếp vào Kernel.

4. **Level 4 (Kernel Core):** Tối ưu hóa bộ nhớ, lập lịch, hoặc network stack bên trong lõi Linux.