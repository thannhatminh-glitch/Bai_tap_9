
---

# STM32F103 ADC + DMA + UART Demo

Đo giá trị điện áp **Analog** từ chân **PA0** của STM32F103C8T6, truyền kết quả qua UART với tốc độ 115200 baud.
Sử dụng **DMA** để chuyển dữ liệu từ ADC sang bộ nhớ mà không cần CPU liên tục đọc.

---

## 🛠 Tính năng

* Đọc giá trị ADC 12-bit (0–4095) từ kênh **ADC1 Channel 0**.
* Tự động truyền dữ liệu ADC sang RAM bằng **DMA1 Channel1**.
* Chuyển đổi sang điện áp (0–3.3 V).
* Gửi kết quả dạng chuỗi qua **UART1** để hiển thị trên terminal.

---

## ⚙️ Phần cứng

* **MCU**: STM32F103C8T6 (hoặc dòng STM32F1 tương đương).
* **Nguồn đo**: Điện áp 0–3.3 V đưa vào **PA0**.
* **UART**: PA9 (TX) → USB-TTL / ST-Link VCP.

---


## 🔑 Cấu hình chính trong code

* **DMA**

  * Peripheral: `&ADC1->DR`
  * Memory: `adc_buffer[1]`
  * Chế độ: `Circular`
* **ADC**

  * Độ phân giải: 12-bit
  * Kênh: `ADC_Channel_0` (PA0)
  * Chế độ: `Continuous Conversion`
* **UART**

  * Baudrate: 115200
  * 8N1, TX only

---

## 🖥 Kết quả hiển thị mẫu

```
ADC: 2048 | Voltage: 1.650 V
ADC: 3000 | Voltage: 2.416 V
```

Mỗi 500 ms một dòng.

---

