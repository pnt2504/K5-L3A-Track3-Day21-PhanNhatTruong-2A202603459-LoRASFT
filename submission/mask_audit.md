# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Ở mẫu A-0002, loss chỉ tính trên lệnh `assign_vehicle` của lượt hiện tại và token kết thúc lượt `<|im_end|>`. Kết quả `find_vehicles` và lịch sử hội thoại vẫn là đầu vào để model chọn xe, còn việc mask các token này giữ cho SFT chỉ dạy model dự đoán phần nó cần sinh. Chế độ `everything` đặt mục tiêu dự đoán lên cả lời người dùng và dữ liệu trả về từ tool, có thể dạy model sinh giả quan sát. Tách mỗi quyết định thành một dòng cũng giúp giữ đúng tiền tố suy luận, vì chat template Qwen3 chèn khối `<think>` rỗng ở lượt assistant cuối.
