# Thao tác điều khiển bằng chuột và camera

Tài liệu mô tả khi nào dashboard/Core tạo lệnh điều khiển từ chuột hoặc camera, điều kiện lệnh được chấp nhận và dữ liệu được gửi sang Unity.

## 1. Luồng xử lý chung

```text
Chuột trên dashboard ─┐
                      ├─> InputEvent ─> Interaction Layer ─> Command ─> Unity
Camera + nhận diện tay ┘
```

Unity nhận các lệnh nghiệp vụ như `SELECT`, `GRAB`, `MOVE`, `RELEASE`; Unity không nhận sự kiện chuột thô hoặc landmarks bàn tay. Trường `source` dùng cho log/thống kê, không dùng để rẽ nhánh xử lý.

## 2. Điều khiển bằng chuột

Chuột được thao tác trên vùng canvas của dashboard. Tọa độ `x`, `y` được chuẩn hóa trong khoảng `0..1` theo vùng canvas; payload thường có `z: 0`.

| Thao tác | Thời điểm phát lệnh | Payload chính |
|---|---|---|
| Click trái ngắn, không di chuyển | Khi nhả chuột: `SELECT` | `position` tại điểm click |
| Nhấn giữ yên | Nếu giữ quá 250 ms: `GRAB` tại vị trí nhấn. Khi nhả: `RELEASE` | `position` |
| Kéo trái bình thường | Khi di chuyển xa hơn 6 px: phát `GRAB` tại điểm nhấn; trong lúc kéo phát `MOVE` mỗi hơn 40 ms; khi nhả phát `RELEASE` | `position` hiện tại, `dx`, `dy` |
| Ctrl + kéo | Trong lúc kéo phát `ROTATE` mỗi hơn 40 ms. Không phát `GRAB`/`RELEASE` cho thao tác này | `position`, `dx`, `dy` |
| Lăn bánh xe | Mỗi nấc phát `SCALE` | `delta: +0.08` khi lăn lên, `-0.08` khi lăn xuống |
| Nhấp đúp | `CONFIRM` | `position` |
| Chuột phải | `CANCEL` | `position` |
| Phím `M` hoặc nút đổi mode | `SWITCH_MODE` | Không cần |
| Phím `R` | `RESET` | Không cần |
| Phím `Esc` | `CANCEL` | Không cần |

`dx`, `dy` là độ dịch chuyển tương đối theo pixel giữa các lần gửi. Kéo trái gửi `GRAB` một lần tại điểm nhấn, sau đó gửi các bản cập nhật `MOVE`; không gửi `SELECT` khi thao tác kéo.

## 3. Điều khiển bằng camera

Camera dùng landmarks bàn tay để nhận diện cử chỉ. Cử chỉ tĩnh phải ổn định ít nhất 4 khung hình liên tiếp theo cấu hình hiện tại. Tọa độ là tọa độ chuẩn hóa của khung camera; một số lệnh dùng điểm khác nhau:

- `SELECT`: đầu ngón trỏ.
- `GRAB`/`RELEASE`: trung điểm giữa đầu ngón cái và đầu ngón trỏ (điểm chụm).
- `MOVE`: điểm chụm đã lọc.
- Các cử chỉ khác: thường dùng điểm giữa lòng bàn tay.

| Cử chỉ/trạng thái | Thời điểm phát lệnh | Payload chính |
|---|---|---|
| Xòe bàn tay (`OPEN_PALM`) | Khi được xác nhận và chuyển vào tư thế này: `ACTIVATE` | `position`, `hand`, `gesture` |
| Chỉ ngón trỏ (`POINTING`) | Khi được xác nhận: `SELECT` | `position` tại đầu ngón trỏ, `hand`, `gesture` |
| Chụm ngón cái và ngón trỏ (`PINCH`) | Khi được xác nhận: `GRAB` tại điểm chụm | `position`, `hand`, `gesture` |
| Di chuyển trong khi đang chụm | Sau `GRAB`, khi vẫn nhận diện `PINCH` và điểm chụm dịch chuyển đủ xa: `MOVE`, tối đa khoảng 20 lần/giây | `position` tuyệt đối đã lọc, `dx`, `dy` |
| Rời tư thế chụm | Khi tư thế mới ổn định: `RELEASE`. Nếu tư thế mới là xòe tay, Core phát tiếp `ACTIVATE` | `position` tại điểm chụm |
| Mất tracking khi đang chụm | Sau 8 khung hình liên tiếp không thấy tay: `RELEASE` với `reason: "tracking_lost"` | Có thể không có `position` |
| Vuốt khi đang xòe tay | Khi chuyển động đủ xa/nhanh và xác định được hướng: một trong `MOVE_LEFT`, `MOVE_RIGHT`, `MOVE_UP`, `MOVE_DOWN` | `dist` |
| Hai ngón (`TWO_FINGERS`) | Khi được xác nhận: `SWITCH_MODE` | `position`, `hand`, `gesture` |
| Nắm tay (`FIST`) | Khi được xác nhận: `CANCEL`. Nếu chuyển từ `PINCH` sang `FIST`, phát `RELEASE` rồi `CANCEL` | `position`, `hand`, `gesture` |

### Điều kiện nhận diện đang cấu hình

- Ngưỡng confidence cử chỉ: `0.6`.
- Cử chỉ tĩnh cần ổn định: `4` khung hình.
- Khi rời `PINCH`, cần `5` khung hình; chuyển từ `PINCH` sang `FIST` cần `8` khung hình để tránh hủy nhầm khi đang kéo.
- Mất tay cần `8` khung hình trước khi xác nhận tracking bị mất.
- Vuốt được xét trong cửa sổ `0.35` giây; dịch chuyển tối thiểu `0.18`, tốc độ tối thiểu `0.9` đơn vị chuẩn hóa/giây, và cần có hướng chủ đạo rõ ràng.
- `MOVE` từ camera có khoảng gửi tối thiểu `0.05` giây giữa các lần; chuyển động dưới deadzone `0.004` bị bỏ qua.

Các ngưỡng trên lấy từ `config.json` và có thể thay đổi theo hiệu chỉnh camera/cử chỉ.

## 4. Lọc chung trước khi gửi Unity

Sau khi thiết bị tạo sự kiện, Interaction Layer kiểm tra:

1. Nguồn và action hợp lệ; sự kiện không trùng `event_id`.
2. Nguồn sự kiện phải là nguồn điều khiển đang active.
3. Sự kiện không cũ hơn `event_ttl_s` (hiện tại 1 giây).
4. Confidence tối thiểu là `0.5` ở Interaction Layer. Chuột gửi confidence `1.0`; camera còn áp dụng ngưỡng nhận diện cử chỉ riêng.
5. `MOVE`, `ROTATE`, `SCALE` bị throttle nếu đến dày hơn khoảng 30 ms/lệnh.
6. Các lệnh rời rạc có cooldown chung 250 ms; `RELEASE`, `CANCEL`, `RESET` không bị cooldown.

Đổi nguồn trên dashboard bằng nút CAMERA/GLOVE/MOUSE hoặc phím `1`/`2`/`3`. Nguồn mặc định hiện tại là `mouse`. Sự kiện từ nguồn không active bị từ chối, không chuyển thành lệnh gửi Unity.

### Cơ chế giúp tương tác ổn định

- **Khử rung cử chỉ:** Cử chỉ camera phải giữ nguyên `stable_frames` khung hình trước khi đổi trạng thái. Lối ra khỏi `PINCH` cần nhiều khung hơn để tránh thả/nắm liên tục.
- **Hysteresis cho chụm:** `PINCH` dùng ngưỡng vào chặt và ngưỡng ra lỏng hơn. Điều này giữ trạng thái đang nắm ổn định, nhưng vẫn cho phép chuyển sang cử chỉ khác sau khi hình dạng tay thay đổi đủ rõ.
- **Lọc vị trí:** Điểm chụm được làm mượt bằng bộ lọc One-Euro; tay đứng yên ít rung, tay di chuyển nhanh vẫn ít trễ.
- **Deadzone và khoảng gửi:** Lệnh `MOVE` camera bỏ qua dịch chuyển dưới ngưỡng deadzone và chỉ gửi theo chu kỳ tối thiểu. `MOVE`, `ROTATE`, `SCALE` ở Core cũng được throttle.
- **Kích hoạt theo cạnh:** Cử chỉ tĩnh chỉ phát lệnh rời rạc khi chuyển sang trạng thái mới, không phát lặp trong suốt thời gian giữ tư thế. Các lệnh thường gặp còn có cooldown riêng.
- **Bảo vệ trạng thái nắm:** Khi cử chỉ rời khỏi `PINCH`, chuyển sang `FIST`, hoặc tracking mất tay, Core phát `RELEASE` trước khi phát lệnh tiếp theo hoặc chuyển sang `NO_HAND`.
- **Chống trùng và dữ liệu cũ:** `event_id` trùng bị loại, sự kiện quá TTL bị loại, và dữ liệu có confidence thấp không được tạo thành command.
- **Chuyển nguồn có kiểm soát:** Chỉ nguồn đang active mới được xử lý. Khi nguồn hiện tại mất kết nối quá timeout, Core có thể failover theo thứ tự `priority`.
- **ACK và lệnh an toàn:** Unity xác nhận từng command bằng `message_id`. `RELEASE`, `CANCEL`, `RESET` không bị cooldown và có thể nhận lặp khi cần đưa hệ thống về trạng thái an toàn.

## 5. Lệnh gửi sang Unity

Mọi lệnh được chấp nhận đều có envelope dạng:

```json
{
  "type": "interaction",
  "message_id": "cmd_000012",
  "source": "camera",
  "command": "GRAB",
  "timestamp": 1730000000.123,
  "payload": {
    "position": [0.52, 0.41, 0.0],
    "hand": "right",
    "gesture": "PINCH"
  }
}
```

Unity cần xử lý theo `command`, không theo `source`. Các lệnh kéo nên lưu độ lệch vị trí tại `GRAB`; khi nhận `MOVE`, ưu tiên `position` tuyệt đối nếu có, dùng `dx`/`dy` khi không có `position`. Tọa độ chuột và camera đều chuẩn hóa nhưng thuộc khung tham chiếu đầu vào khác nhau; Unity cần quy đổi chúng sang vùng tương tác của scene.

Các command được định nghĩa:

| Command | Ý nghĩa |
|---|---|
| `ACTIVATE` | Kích hoạt tương tác/chế độ |
| `SELECT` | Chọn mục tiêu tại `position` |
| `GRAB` | Bắt đầu nắm mục tiêu |
| `MOVE` | Cập nhật vị trí hoặc chuyển động liên tục |
| `RELEASE` | Thả mục tiêu; có thể kèm `reason: "tracking_lost"` |
| `ROTATE` | Xoay mục tiêu; hiện có từ chuột Ctrl + kéo |
| `SCALE` | Thay đổi kích thước; hiện có từ chuột lăn |
| `MOVE_LEFT`, `MOVE_RIGHT`, `MOVE_UP`, `MOVE_DOWN` | Di chuyển một bước, hiện có từ vuốt camera |
| `SWITCH_MODE` | Chuyển chế độ |
| `CONFIRM` | Xác nhận |
| `CANCEL` | Hủy |
| `RESET` | Đặt lại scene |

Camera hiện chưa phát `ROTATE` hoặc `SCALE`; muốn hỗ trợ hai thao tác đó bằng tay cần bổ sung cử chỉ và mapping ở Core. Core không thực hiện kéo thả/vật lý trong scene; Unity chịu trách nhiệm áp dụng command lên đối tượng.

## 6. ACK và xử lý an toàn

Unity phải phản hồi `interaction_ack` cho từng `interaction`, với `message_id` khớp. Phản hồi thành công có thể gửi ngay khi Unity nhận/xếp hàng lệnh; thời hạn ACK hiện tại là 1 giây. Nên để `RELEASE`, `CANCEL` và `RESET` an toàn khi nhận lặp.

```json
{
  "type": "interaction_ack",
  "message_id": "cmd_000012",
  "status": "ok",
  "timestamp": 1730000000.140
}
```

## 7. Tham chiếu mã nguồn

- Chuột/dashboard: `dashboard/app.js`
- Nhận diện và chuyển landmarks thành sự kiện: `backend/kineverse/hand_pipeline.py`, `backend/kineverse/gesture.py`
- Lọc nguồn và tạo command: `backend/kineverse/interaction.py`, `backend/kineverse/events.py`
- Giao thức Core ↔ Unity: `docs/INTEGRATION_CONTRACT.md`
