---
name: Feature Request (FEAT)
about: Đề xuất một tính năng sản phẩm mới
title: '[FEAT] '
labels: ['feature', 'needs-analysis']
assignees: ''
---

## NEED liên quan
NEED ID: <!-- vd: NEED-01 -->
Mô tả NEED: <!-- tóm tắt 1-2 câu -->

## Mô tả FEAT
<!-- Mô tả tính năng: hệ thống cần có khả năng gì? -->

## Stakeholder được hưởng lợi
<!-- Ai sẽ dùng tính năng này? -->

## Tiêu chí chấp nhận (Acceptance Criteria)
- [ ] <!-- Tiêu chí 1 -->
- [ ] <!-- Tiêu chí 2 -->

## Phân loại Kano
<!-- Basic / Performance / Delighter -->

## Phụ thuộc (Dependencies)
<!-- FEAT này phụ thuộc vào FEAT nào khác? -->
```[cite: 15, 16]

#### File 2: `.github/ISSUE_TEMPLATE/user-story.md`
```markdown
---
name: User Story (UC)
about: Mô tả một ca sử dụng (Use Case) của hệ thống
title: '[UC] '
labels: ['use-case', 'needs-analysis']
assignees: ''
---

## User Story
**Là một** <!-- [actor] -->,
**tôi muốn** <!-- [hành động] -->,
**để** <!-- [mục tiêu / giá trị] -->.

## FEAT liên quan
FEAT ID: <!-- vd: FEAT-01 -->

## Acceptance Criteria
- [ ] <!-- Tiêu chí 1 -->
- [ ] <!-- Tiêu chí 2 -->
- [ ] <!-- Tiêu chí 3 -->

## Main Flow (Happy Path)
1. <!-- bước 1 -->
2. <!-- bước 2 -->

## Exception Flows
1. **[Tên exception]:** <!-- mô tả -->

## Pre-conditions
<!-- điều kiện tiên quyết -->

## Post-conditions
<!-- kết quả sau khi UC thành công -->

## Special Requirements (FURPS+)
<!-- SUPL liên quan, nếu có -->
```[cite: 16, 17]

#### File 3: `.github/ISSUE_TEMPLATE/bug-report.md`
```markdown
---
name: Bug Report
about: Báo cáo lỗi hoặc hành vi không mong muốn
title: '[BUG] '
labels: ['bug']
assignees: ''
---

## Mô tả lỗi
<!-- Mô tả ngắn gọn lỗi -->

## Các bước tái hiện (Steps to Reproduce)
1.
2.
3.

## Hành vi mong đợi (Expected Behavior)
<!-- Hành vi đúng theo yêu cầu -->

## Hành vi thực tế (Actual Behavior)
<!-- Hành vi đang xảy ra -->

## UC liên quan
UC ID: <!-- nếu có -->

## Môi trường
- Browser/OS:
- Version:
```[cite: 17]

#### File 4: `.github/ISSUE_TEMPLATE/change-request.md`
```markdown
---
name: Change Request
about: Đề xuất thay đổi một yêu cầu đã được phê duyệt
title: '[CR] '
labels: ['change-request']
assignees: ''
---

## Yêu cầu bị ảnh hưởng
UC/FEAT ID:

## Mô tả thay đổi
<!-- Thay đổi từ A -> B -->

## Lý do thay đổi
<!-- Tại sao cần thay đổi? -->

## Phân tích tác động (Impact Analysis)
- [ ] Ảnh hưởng đến yêu cầu khác: <!-- liệt kê -->
- [ ] Ảnh hưởng đến thiết kế: <!-- có/không -->
- [ ] Ảnh hưởng đến test case: <!-- có/không -->
- [ ] Tác động đến lịch trình: <!-- ước tính -->

## Đề xuất
- [ ] Chấp nhận
- [ ] Từ chối
- [ ] Hoãn đến phiên bản sau

## Quyết định của CCB
<!-- Điền sau khi CCB họp -->
- Người phê duyệt:
- Ngày:
- Quyết định:
```[cite: 17, 18]

#### File 5: `.github/ISSUE_TEMPLATE/config.yml`
```yaml
blank_issues_enabled: false
contact_links:
  - name: Xem Kanban Board
    url: https://github.com/mathihien356-web/-tms-requirements/projects/1
    about: Xem trạng thái các yêu cầu trên Kanban board
  - name: Xem Traceability Matrix
    url: https://github.com/mathihien356-web/-tms-requirements/wiki/Traceability
    about: Xem ma trận traceability NEED-FEAT-UC-SUPL
  - name: Câu hỏi về quy trình RE
    url: https://github.com/mathihien356-web/-tms-requirements/discussions
    about: Đặt câu hỏi về quy trình RE trong GitHub Discussions
```[cite: 18, 19]

*(Mẹo: Sau khi tạo xong file đầu tiên, bạn sẽ thấy thư mục `.github/ISSUE_TEMPLATE` hiện ra. Lúc này bạn chỉ cần mở vào thư mục đó rồi nhấn **Add file** → **Create new file** và gõ tên file tiếp theo cho nhanh.)*

Khi tạo xong cả 5 file, bạn có thể vào tab **Issues** → **New issue** để kiểm tra thành quả. Xong bước này nhắn mình để sang **Bước 3: Thiết lập Labels (mục 5.3.4)** nhé!
