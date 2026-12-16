# Chưa nộp quỹ Implementation Plan

> Plan lập từ spec đã duyệt (`docs/specs/unpaid-dues.md`). Mỗi bước có ô đánh dấu (`- [ ]`); làm xong mỗi task thì dừng để Nam đọc diff và tự commit, chưa sang task sau.

**Goal:** Thêm lệnh `node src/app.js unpaid <YYYY-MM>` in danh sách người chưa nộp đủ quỹ của một tháng kèm số còn thiếu để chị Linh nhắn nhắc.

**Architecture:** Tạo `src/dues.js` chứa hàm `unpaidLines(entries, members, month)` xử lý tính toán và định dạng các dòng cần in. `src/app.js` chỉ đọc đối số, kiểm tra tháng bằng `parseMonth`, gọi `unpaidLines`, in kết quả và đặt mã thoát. Dữ liệu trong `data/` chỉ đọc, không sửa.

**Tech Stack:** Node 22, CommonJS (không thêm gói npm).

**Spec:** `docs/specs/unpaid-dues.md`

## Global Constraints

- CommonJS (`require`, `module.exports`); không cài thêm gói npm.
- Dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson`, `MONTHLY_DUES`, `entriesOfMonth`, `loadEntries`, `loadMembers` có sẵn; không viết hàm mới thay thế.
- Logic tính toán đặt trong `src/dues.js`; `src/app.js` chỉ nối lệnh, in kết quả và đặt mã thoát.
- Thông báo lỗi in bằng `console.error`, mã thoát 1.
- Không sửa `data/` (sổ quỹ thật của nhóm), kể cả khi chạy thử.
- `npm test` phải qua hết sau mỗi task.
- Agent không tự commit: xong mỗi task thì dừng để Nam xem diff và tự commit.

---

### Task 1: Tạo `src/dues.js` tính người chưa nộp đủ quỹ và viết test cơ bản

**Files:**
- Create: `src/dues.js`
- Create: `test/dues.test.js`

**Interfaces:**
- Consumes: `MONTHLY_DUES`, `entriesOfMonth` từ `src/ledger.js`; `monthLabel` từ `src/month.js`; `vnd` từ `src/format.js`; `samePerson` từ `src/people.js`.
- Produces: `unpaidLines(entries, members, month) -> string[]` trong `src/dues.js`.

- [ ] **Step 1: Tạo `src/dues.js`**

Viết hàm `unpaidLines(entries, members, month)` theo CommonJS:
- Lọc các khoản của tháng bằng `entriesOfMonth(entries, month)`.
- Chỉ cộng dồn các khoản nộp (`amount > 0`), bỏ qua khoản chi (`amount < 0`), so khớp tên người nộp với thành viên bằng `samePerson`.
- Chỉ xét thành viên có `active === true`, giữ nguyên thứ tự trong `members`.
- Với mỗi thành viên nộp ít hơn `MONTHLY_DUES`, tạo dòng ``- ${member.name}: còn thiếu ${vnd(MONTHLY_DUES - paid)}``.
- Dòng đầu là ``Tháng ${monthLabel(month)}: ${missing.length} người chưa nộp đủ (mức ${vnd(MONTHLY_DUES)})``.

- [ ] **Step 2: Tạo `test/dues.test.js`**

Thêm unit test dùng `node:test` và `node:assert` kiểm tra `unpaidLines(loadEntries(), loadMembers(), parseMonth('2026-11'))` trả đúng mảng 3 dòng:
- `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`
- `- Nam: còn thiếu 100.000 đ`
- `- Hà: còn thiếu 50.000 đ`

- [ ] **Step 3: Kiểm**

Run: `npm test`
Expected (mã thoát 0):
```text
# pass 7
# fail 0
```

- [ ] **Step 4: Dừng để Nam duyệt**

Kiểm tra `git status` xác nhận chỉ tạo `src/dues.js` và `test/dues.test.js`, không đụng `data/`; dừng lại để Nam đọc diff và tự commit.

---

### Task 2: Nối lệnh `unpaid` vào `src/app.js` và xử lý lỗi đối số tháng

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `unpaidLines` từ `src/dues.js`; `parseMonth` từ `src/month.js`; `loadEntries`, `loadMembers` từ `src/ledger.js`.
- Produces: lệnh `node src/app.js unpaid <YYYY-MM>` in danh sách ra stdout (mã thoát 0) hoặc báo lỗi ra stderr (mã thoát 1).

- [ ] **Step 1: Sửa `src/app.js`**

Import `loadMembers` từ `./ledger` và `unpaidLines` từ `./dues`. Thêm nhánh `command === 'unpaid'`:
- Nếu `monthText === undefined`: in `Cách dùng: node src/app.js unpaid <YYYY-MM>` bằng `console.error`, trả `1`.
- Gọi `parseMonth(monthText)`; nếu `null`, in ``Tháng không hợp lệ: ${monthText} (cần dạng YYYY-MM, ví dụ 2026-11)`` bằng `console.error`, trả `1`.
- Gọi `unpaidLines(loadEntries(), loadMembers(), month)` và in từng dòng bằng `console.log`, trả `0`.
- Cập nhật thông báo lệnh không có để liệt kê `total, unpaid`.

- [ ] **Step 2: Kiểm lệnh `unpaid` trường hợp thiếu quỹ và báo lỗi**

Run: `node src/app.js unpaid 2026-11`
Expected (mã thoát 0): `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ`

Run: `node src/app.js unpaid`
Expected (mã thoát 1): `Cách dùng: node src/app.js unpaid <YYYY-MM>`

Run: `node src/app.js unpaid 2026-13`
Expected (mã thoát 1): `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)`

Run: `npm test`
Expected (mã thoát 0):
```text
# pass 7
# fail 0
```

- [ ] **Step 3: Dừng để Nam duyệt**

Kiểm tra `git status` xác nhận chỉ sửa `src/app.js`, không đụng `data/`; dừng lại để Nam đọc diff và tự commit.

---

### Task 3: Xử lý hai trường hợp biên trong `src/dues.js` và kiểm chứng toàn bộ spec

**Files:**
- Modify: `src/dues.js`
- Modify: `test/dues.test.js`

**Interfaces:**
- Consumes: `unpaidLines(entries, members, month)` trong `src/dues.js`.
- Produces: `unpaidLines` trả dòng báo riêng khi tháng chưa có khoản nộp nào hoặc khi mọi người đang trong nhóm đã nộp đủ.

- [ ] **Step 1: Cập nhật `src/dues.js`**

Trong `unpaidLines(entries, members, month)`:
- Nếu trong tháng không có khoản nộp nào (`amount > 0`), trả về ``[`Tháng ${monthLabel(month)} chưa có khoản nộp nào trong sổ quỹ.`]``.
- Nếu danh sách thành viên `active` chưa nộp đủ rỗng, trả về ``[`Tháng ${monthLabel(month)}: mọi người đã nộp đủ.`]``.

- [ ] **Step 2: Bổ sung test trong `test/dues.test.js`**

Thêm 2 unit test trên dữ liệu thật:
- Tháng `2026-10`: trả về `['Tháng 10/2026: mọi người đã nộp đủ.']`.
- Tháng `2026-12`: trả về `['Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.']`.

- [ ] **Step 3: Kiểm hai trường hợp biên và phần cũ không đổi**

Run: `node src/app.js unpaid 2026-10`
Expected (mã thoát 0): `Tháng 10/2026: mọi người đã nộp đủ.`

Run: `node src/app.js unpaid 2026-12`
Expected (mã thoát 0): `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.`

Run: `node src/app.js total 2026-11`
Expected (mã thoát 0): `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)`

Run: `npm test`
Expected (mã thoát 0):
```text
# pass 9
# fail 0
```

Run: `git diff -- data/`
Expected (mã thoát 0):
```text
```

- [ ] **Step 4: Dừng để Nam duyệt**

Kiểm tra `git status` xác nhận chỉ sửa `src/dues.js` và `test/dues.test.js`, không đụng `data/`; dừng lại để Nam đọc diff và tự commit.
