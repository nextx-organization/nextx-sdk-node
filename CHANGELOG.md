# Nhật ký thay đổi

Theo [Semantic Versioning](https://semver.org/lang/vi/). Chính sách phiên bản: [VERSIONING.md](VERSIONING.md).

## 0.5.3 (2026-12-30)

### Thêm mới

- `GET /api/v1/crm/lifecycle/gaps/{key}`: Danh sách hồ sơ đang kẹt ở một khâu, ví dụ khách chưa có người phụ trách hoặc báo giá quá hạn chưa đóng.
- `GET /api/v1/crm/orders/stats`: Số đơn hàng theo trạng thái, doanh thu và tỷ lệ hoàn tất, so với tháng trước.
- `GET /api/v1/crm/orders`: Danh sách đơn hàng của khách, lọc theo khách, chi nhánh, nhân viên, trạng thái và khoảng tiền.
- `GET /api/v1/crm/orders/{id}`: Chi tiết một đơn hàng: tiền, thuế và từng dòng hàng.
- `GET /api/v1/gym/contracts/stats`: Số hợp đồng theo tình trạng và doanh thu tháng này.
- `GET /api/v1/gym/contracts/totals`: Tổng số hợp đồng và tổng tiền theo cùng bộ lọc với danh sách hợp đồng.
- `GET /api/v1/gym/members/totals`: Tổng số hội viên và tổng tiền theo cùng bộ lọc với danh sách hội viên.
- `#/PagedResultOfLifecycleGapItemDto`: Thêm kiểu
- `#/LifecycleGapItemDto`: Thêm kiểu
- `#/CrmOrdersOrderStatsDto`: Thêm kiểu
- `#/OrdersOrderStatsSnapshotDto`: Thêm kiểu
- `#/PagedResultOfOrderSummaryResultDto`: Thêm kiểu
- `#/OrderSummaryResultDto`: Thêm kiểu
- `#/OrderDetailResultDto`: Thêm kiểu
- `#/OrderDetailLineItemDto`: Thêm kiểu
- `#/ContractStatsDto`: Thêm kiểu
- `#/ContractListTotalsDto`: Thêm kiểu
- `#/MemberTotalsDto`: Thêm kiểu

## 0.5.2 (2026-12-30)

### Sửa mô tả

- `(chung)`: Đổi mô tả/ví dụ

## 0.5.1 (2026-12-30)

### Thêm mới

- `POST /api/v1/crm/pipelines`: Tạo quy trình bán hàng.
- `POST /api/v1/mrp/boms`: Tạo định mức nguyên liệu cho một sản phẩm. Định mức mới ở trạng thái nháp.
- `PUT /api/v1/mrp/boms/{id}`: Sửa định mức nguyên liệu. Danh sách nguyên liệu gửi lên thay hẳn danh sách cũ.
- `POST /api/v1/crm/customer-groups`: Tạo nhóm khách hàng.
- `PUT /api/v1/crm/customer-groups/{id}`: Sửa nhóm khách hàng.
- `PATCH /api/v1/crm/pipelines/{id}`: Đổi tên hoặc lưu trữ một quy trình bán hàng.
- `GET /api/v1/crm/products/search`: Tìm sản phẩm theo tên hoặc mã để đưa vào báo giá, hợp đồng hoặc cơ hội.
- `GET /api/v1/crm/quotations/stats`: Số báo giá theo trạng thái, tổng giá trị và tỷ lệ khách đồng ý.
- `GET /api/v1/crm/reports/v2/support`: Báo cáo phiếu hỗ trợ trong kỳ: số phiếu tạo, đã xử lý, còn tồn và thời gian phản hồi.
- `POST /api/v1/crm/tags`: Tạo nhãn khách hàng.
- `PUT /api/v1/crm/tags/{id}`: Sửa nhãn khách hàng.
- `GET /api/v1/crm/tickets/stats`: Số phiếu hỗ trợ theo trạng thái, so với tháng trước.
- `GET /api/v1/comm/settings/notifications`: Các loại thông báo tin nhắn đang bật hoặc tắt.
- `GET /api/v1/golf/settings/checkin`: Cài đặt nhận khách tại sân golf: tự xác nhận, giới hạn lượt trong ngày và các ô chọn nhanh.
- `GET /api/v1/gym/workout/exercises/{id}`: Chi tiết một bài tập: cách tập, nhóm cơ, dụng cụ và mức độ.
- `GET /api/v1/gym/reports/goal-outcomes`: Số hội viên đạt mục tiêu tập ở mức tốt, trung bình hoặc chưa đạt, theo từng kỳ.
- `GET /api/v1/gym/reports/customer-analytics`: Phân tích hội viên theo nguồn khách và theo giá trị hợp đồng.
- `GET /api/v1/gym/settings/inactivity-reminder`: Cài đặt nhắc hội viên lâu không đến tập: bật hay tắt và số ngày.
- `GET /api/v1/gym/settings/staff-notify-routes`: Vai trò nhân viên nhận từng loại thông báo của phòng tập.
- `GET /api/v1/hrm/allowance-types`: Danh mục loại phụ cấp: mã, tên và cách tính theo kỳ hoặc theo ngày công.
- `POST /api/v1/hrm/allowance-types`: Tạo loại phụ cấp.
- `PUT /api/v1/hrm/allowance-types/{id}`: Sửa loại phụ cấp.
- `GET /api/v1/hrm/recruitment/candidates`: Danh sách ứng viên, có phân trang.
- `GET /api/v1/hrm/recruitment/candidates/{id}`: Chi tiết một ứng viên và các vị trí đã ứng tuyển.
- `PUT /api/v1/hrm/recruitment/candidates/{id}`: Sửa thông tin ứng viên.
- `GET /api/v1/hrm/shifts`: Danh sách ca làm việc: giờ vào, giờ ra, giờ nghỉ và số giờ công.
- `POST /api/v1/hrm/shifts`: Tạo ca làm việc.
- `GET /api/v1/hrm/shifts/{id}`: Chi tiết một ca làm việc.
- `PUT /api/v1/hrm/shifts/{id}`: Sửa ca làm việc. Mã ca không đổi được.
- `GET /api/v1/marketing/tracking-links/campaign-names`: Tên các chiến dịch đã dùng cho link theo dõi.
- `GET /api/v1/mrp/calendars`: Danh sách lịch làm việc của xưởng: ca trong tuần và ngày nghỉ.
- `POST /api/v1/mrp/calendars`: Tạo lịch làm việc cho xưởng.
- `PUT /api/v1/mrp/calendars/{id}`: Sửa lịch làm việc của xưởng.
- `GET /api/v1/mrp/reasons`: Danh mục lý do dùng khi báo phế, hạ loại, làm lại hoặc dừng máy.
- `POST /api/v1/mrp/reasons`: Thêm lý do báo phế, hạ loại, làm lại hoặc dừng máy.
- `PUT /api/v1/mrp/reasons/{id}`: Sửa một lý do.
- `GET /api/v1/mrp/routings`: Danh sách quy trình sản xuất, có phân trang.
- `POST /api/v1/mrp/routings`: Tạo quy trình sản xuất gồm nhiều công đoạn.
- `GET /api/v1/mrp/routings/{id}`: Chi tiết một quy trình sản xuất và các công đoạn.
- `PUT /api/v1/mrp/routings/{id}`: Sửa quy trình sản xuất. Danh sách công đoạn gửi lên thay hẳn danh sách cũ.
- `GET /api/v1/mrp/equipment`: Danh sách máy móc: chi nhánh, tình trạng và giờ máy đã chạy.
- `POST /api/v1/mrp/equipment`: Thêm máy móc.
- `PUT /api/v1/mrp/equipment/{id}`: Sửa thông tin máy móc.
- `GET /api/v1/mrp/order-statuses`: Các trạng thái riêng của lệnh sản xuất và những bước bị khoá ở mỗi trạng thái.
- `POST /api/v1/mrp/order-statuses`: Tạo trạng thái riêng cho lệnh sản xuất.
- `PUT /api/v1/mrp/order-statuses/{id}`: Sửa trạng thái riêng của lệnh sản xuất.
- `GET /api/v1/mrp/quality/plans`: Danh sách kế hoạch kiểm tra chất lượng.
- `POST /api/v1/mrp/quality/plans`: Tạo kế hoạch kiểm tra chất lượng.
- `GET /api/v1/mrp/quality/plans/{id}`: Chi tiết một kế hoạch kiểm tra chất lượng và các tiêu chí đo.
- `PUT /api/v1/mrp/quality/plans/{id}`: Sửa kế hoạch kiểm tra chất lượng.
- `GET /api/v1/mrp/quality/instruments`: Danh sách dụng cụ đo và hạn hiệu chuẩn.
- `POST /api/v1/mrp/quality/instruments`: Thêm dụng cụ đo.
- `PUT /api/v1/mrp/quality/instruments/{id}`: Sửa dụng cụ đo.
- `GET /api/v1/mrp/tools`: Danh sách khuôn, dao và đồ gá: số lượng, vị trí và tuổi thọ còn lại.
- `POST /api/v1/mrp/tools`: Thêm khuôn, dao hoặc đồ gá.
- `GET /api/v1/mrp/tools/{id}`: Chi tiết một khuôn, dao hoặc đồ gá.
- `PUT /api/v1/mrp/tools/{id}`: Sửa khuôn, dao hoặc đồ gá.
- `GET /api/v1/sales/settings/categories`: Danh sách nhóm hàng và số sản phẩm trong mỗi nhóm.
- `GET /api/v1/sales/settings/categories/tree`: Cây nhóm hàng nhiều cấp.
- `GET /api/v1/sales/settings/categories/{id}`: Chi tiết một nhóm hàng.
- `GET /api/v1/sport/pro-shop/product-categories`: Nhóm hàng bán tại quầy của sân thể thao.
- `GET /api/v1/venue/fnb/dining/products`: Sản phẩm bán hàng có thể gắn vào thực đơn nhà hàng, kèm giá và thuế.
- `#/CreateCustomerGroupRequest`: Thêm kiểu
- `#/CustomerGroupDto`: Thêm kiểu
- `#/UpdateCustomerGroupRequest`: Thêm kiểu
- `#/CreatePipelineRequest`: Thêm kiểu
- `#/UpdatePipelineRequest`: Thêm kiểu
- `#/ProductSearchResultDto`: Thêm kiểu
- `#/CatalogVariantDto`: Thêm kiểu
- `#/QuotationStatsDto`: Thêm kiểu
- `#/SupportReportDto`: Thêm kiểu
- `#/SupportSummaryDto`: Thêm kiểu
- `#/SupportDayDto`: Thêm kiểu
- `#/SupportGroupRowDto`: Thêm kiểu
- `#/CreateTagRequest`: Thêm kiểu
- `#/ClassificationTagDto`: Thêm kiểu
- `#/UpdateTagRequest`: Thêm kiểu
- `#/TicketStatsDto`: Thêm kiểu
- `#/TicketStatsSnapshotDto`: Thêm kiểu
- `#/NotificationSettingsDto`: Thêm kiểu
- `#/NotificationConfig`: Thêm kiểu
- `#/CheckinConfigDto`: Thêm kiểu
- `#/ExerciseDto`: Thêm kiểu
- `#/GoalOutcomesByPeriodDto`: Thêm kiểu
- `#/GoalOutcomePeriodPointDto`: Thêm kiểu
- `#/CustomerAnalyticsReportDto`: Thêm kiểu
- `#/CustomerSourceBreakdownDto`: Thêm kiểu
- `#/CustomerSourceRowDto`: Thêm kiểu
- `#/ContractSizeBreakdownDto`: Thêm kiểu
- `#/ContractSizeRowDto`: Thêm kiểu
- `#/MonthlyTrainingRateDto`: Thêm kiểu
- `#/MonthlyTrainingRateRowDto`: Thêm kiểu
- `#/ContractKindBreakdownDto`: Thêm kiểu
- `#/ContractKindRowDto`: Thêm kiểu
- `#/RepeatCustomerRatioDto`: Thêm kiểu
- `#/InactivityReminderConfigDto`: Thêm kiểu
- `#/StaffNotifyRouteDto`: Thêm kiểu
- `#/AllowanceTypeDto`: Thêm kiểu
- `#/CreateAllowanceTypeRequest`: Thêm kiểu
- `#/UpdateAllowanceTypeRequest`: Thêm kiểu
- `#/PagedResultOfCandidateDto`: Thêm kiểu
- `#/CandidateDto`: Thêm kiểu
- `#/CandidateDetailDto`: Thêm kiểu
- `#/CandidateApplicationSummaryDto`: Thêm kiểu
- `#/UpdateCandidateRequest`: Thêm kiểu
- `#/PagedResultOfShiftDto`: Thêm kiểu
- `#/ShiftDto`: Thêm kiểu
- `#/CreateShiftRequest`: Thêm kiểu
- `#/CreateShiftResult`: Thêm kiểu
- `#/UpdateShiftRequest`: Thêm kiểu
- `#/CreateBomRequest`: Thêm kiểu
- `#/BomLineInput`: Thêm kiểu
- `#/BomByproductInput`: Thêm kiểu
- `#/RecipeInput`: Thêm kiểu
- `#/UpdateBomRequest`: Thêm kiểu
- `#/MrpCalendarDto`: Thêm kiểu
- `#/CalendarShift`: Thêm kiểu
- `#/CalendarHoliday`: Thêm kiểu
- `#/CalendarRequest`: Thêm kiểu
- `#/ReasonDto`: Thêm kiểu
- `#/ReasonItemRequest`: Thêm kiểu
- `#/RoutingSummaryDtoPagedResult`: Thêm kiểu
- `#/RoutingSummaryDto`: Thêm kiểu
- `#/CreateRoutingRequest`: Thêm kiểu
- `#/OperationSpec`: Thêm kiểu
- `#/OperationTool`: Thêm kiểu
- `#/RoutingDto`: Thêm kiểu
- `#/UpdateRoutingRequest`: Thêm kiểu
- `#/EquipmentDtoPagedResult`: Thêm kiểu
- `#/EquipmentDto`: Thêm kiểu
- `#/EquipmentRequest`: Thêm kiểu
- `#/OrderStatusTagDto`: Thêm kiểu
- `#/OrderStatusTagRequest`: Thêm kiểu
- `#/InspectionPlanDto`: Thêm kiểu
- `#/InspectionCriterion`: Thêm kiểu
- `#/SamplingRule`: Thêm kiểu
- `#/SamplingBand`: Thêm kiểu
- `#/InspectionPlanSpec`: Thêm kiểu
- `#/InstrumentDto`: Thêm kiểu
- `#/InstrumentRequest`: Thêm kiểu
- `#/ToolDtoPagedResult`: Thêm kiểu
- `#/ToolDto`: Thêm kiểu
- `#/ToolUsedForDto`: Thêm kiểu
- `#/ToolRunningAtDto`: Thêm kiểu
- `#/ToolRequest`: Thêm kiểu
- `#/CategoryDto`: Thêm kiểu
- `#/CategoryTreeDto`: Thêm kiểu
- `#/CategoryDetailDto`: Thêm kiểu
- `#/SalesProductCategoryDto`: Thêm kiểu
- `#/DiningProductDto`: Thêm kiểu

## 0.5.0 (2026-12-30)

### Không tương thích ngược

- `PATCH /api/v1/comm/conversations/{id}/app-fields (thân)`: ConversationAppFieldsControllerSetAppFieldsRequest → SetAppFieldsRequest
- `GET /api/v1/office/directives`: Tham số query:box thành bắt buộc
- `GET /api/v1/office/events`: Tham số query:from thành bắt buộc
- `GET /api/v1/office/events`: Tham số query:to thành bắt buộc
- `GET /api/v1/call/reports/missed-followup`: Tham số query:dateFrom thành bắt buộc
- `GET /api/v1/call/reports/missed-followup`: Tham số query:dateTo thành bắt buộc
- `GET /api/v1/call/reports/queues`: Tham số query:dateFrom thành bắt buộc
- `GET /api/v1/call/reports/queues`: Tham số query:dateTo thành bắt buộc
- `PATCH /api/v1/crm/contacts/{id}/app-fields (thân)`: ContactsControllerSetAppFieldsRequest → SetAppFieldsRequest
- `GET /api/v1/crm/reports/v2/leads/stages`: Tham số query:from thành bắt buộc
- `GET /api/v1/crm/reports/v2/leads/stages`: Tham số query:to thành bắt buộc
- `GET /api/v1/crm/reports/v2/leads/stages/contacts`: Tham số query:from thành bắt buộc
- `GET /api/v1/crm/reports/v2/leads/stages/contacts`: Tham số query:to thành bắt buộc
- `GET /api/v1/crm/reports/v2/leads/notes`: Tham số query:from thành bắt buộc
- `GET /api/v1/crm/reports/v2/leads/notes`: Tham số query:to thành bắt buộc
- `GET /api/v1/hrm/attendance/shifts/range`: Tham số query:from thành bắt buộc
- `GET /api/v1/hrm/attendance/shifts/range`: Tham số query:to thành bắt buộc
- `GET /api/v1/hrm/attendance/raw`: Tham số query:date thành bắt buộc
- `GET /api/v1/hrm/attendance/leaves/monthly-balance`: Tham số query:year thành bắt buộc
- `GET /api/v1/hrm/attendance/leaves/monthly-balance`: Tham số query:month thành bắt buộc
- `GET /api/v1/hrm/attendance/clock-history/daily`: Tham số query:from thành bắt buộc
- `GET /api/v1/hrm/attendance/clock-history/daily`: Tham số query:to thành bắt buộc
- `GET /api/v1/hrm/attendance/clock-history/timeline/{employeeId}`: Tham số query:from thành bắt buộc
- `GET /api/v1/hrm/attendance/clock-history/timeline/{employeeId}`: Tham số query:to thành bắt buộc
- `#/ConversationAppFieldsControllerSetAppFieldsRequest`: Gỡ kiểu
- `#/ContactsControllerSetAppFieldsRequest`: Gỡ kiểu

### Thêm mới

- `#/RecordOrderPaymentResultDto`: Thêm trường paidAmount
- `#/UpdateEmployeeRequest.dateOfBirth`: Có thể null
- `#/UpdateEmployeeRequest.gender`: Có thể null

## 0.4.3 (2026-12-30)

### Thêm mới

- `GET /api/v1/call/audio-files/tts/voices`: Các giọng đọc có thể dùng để tạo tệp âm thanh từ văn bản.
- `GET /api/v1/comm/settings/appointments`: Cài đặt nhắc lịch hẹn: thời điểm nhắc khách, nhắc nhân viên và nội dung tin mẫu.
- `GET /api/v1/comm/reports/channels`: So sánh các kênh chat: số hội thoại, thời gian phản hồi đầu, tỷ lệ đã xử lý và doanh thu.
- `GET /api/v1/comm/reports/agents/kpis`: Số liệu chung của đội trực chat: số người đang trực tuyến, số hội thoại mở bình quân và điểm hài lòng.
- `GET /api/v1/comm/settings/broadcast`: Giới hạn gửi tin hàng loạt: giờ yên lặng, số tin mỗi khách và số tin mỗi tài khoản trong ngày.
- `GET /api/v1/comm/settings/general`: Cấu hình chung của chat: tự chia hội thoại, giờ làm việc và số hội thoại tối đa mỗi người.
- `GET /api/v1/comm/settings/chat-visibility`: Quy tắc nhân viên nào được xem hội thoại nào.
- `GET /api/v1/comm/settings/zalo-personal`: Cài đặt kênh Zalo cá nhân: lời chào, trả lời ngoài giờ và xử lý lời mời kết bạn.
- `GET /api/v1/comm/settings/sla-policies`: Thời hạn phản hồi và thời hạn xử lý đang áp dụng cho từng kênh.
- `GET /api/v1/comm/settings/auto-resolve`: Số giờ im lặng trước khi hội thoại tự đóng.
- `GET /api/v1/comm/tags/conversations`: Danh sách hội thoại kèm nhãn đang gắn, lọc theo nhãn hoặc tên khách.
- `GET /api/v1/crm/assignment/settings`: Cấu hình phân bổ lead tự động: đang bật hay tắt, cách chia theo đội và thời hạn xử lý.
- `GET /api/v1/crm/care-reminders/settings`: Cài đặt nhắc chăm sóc khách: nhắc sinh nhật, nhắc kỷ niệm hợp đồng và báo trước mấy ngày.
- `GET /api/v1/crm/contacts/stats`: Tổng số khách hàng, chia theo hạng, giai đoạn vòng đời và trạng thái.
- `GET /api/v1/crm/lead-scoring/settings`: Ngưỡng điểm để xếp lead vào nhóm nóng hoặc ấm.
- `GET /api/v1/crm/reports/v2/revenue/series`: Doanh thu theo thời gian, mỗi mốc gồm số tiền và số chứng từ.
- `GET /api/v1/crm/reports/v2/revenue/breakdown`: Doanh thu trong kỳ chia theo một chiều, ví dụ nhân viên hoặc nguồn khách.
- `GET /api/v1/crm/reports/v2/customers`: Báo cáo khách hàng: tổng số, khách mới, khách nguội, mức tăng theo tháng và cơ cấu theo nhóm.
- `GET /api/v1/crm/reports/v2/care`: Báo cáo chăm sóc trong kỳ: việc đúng hạn, việc trễ và lịch hẹn, chia theo tuần và theo nhân viên.
- `GET /api/v1/crm/reports/v2/team-activity`: Hoạt động của từng nhân viên trong kỳ: khách đã chạm, tin nhắn, cuộc gọi, ghi chú, việc đã xong và lịch hẹn.
- `GET /api/v1/crm/reports/v2/leads/speed`: Tốc độ xử lý lead: thời gian đến lần liên hệ đầu, số lead chưa ai chạm tới và số lead quá hạn.
- `GET /api/v1/crm/reports/v2/leads/interactions`: Các lead có tương tác trong kỳ, gồm ghi chú, bình luận và đổi giai đoạn, kèm tổng hợp theo nhân viên.
- `GET /api/v1/crm/reports/v2/retention`: Báo cáo mua lại: tỷ lệ khách quay lại, số ngày giữa hai lần mua và danh sách khách nguội.
- `GET /api/v1/crm/reports/v2/conversations/revenue`: Doanh thu đến từ hội thoại: số cuộc hội thoại, số khách trả tiền và số tiền, chia theo chiều bạn chọn.
- `GET /api/v1/crm/tags/usage`: Số khách hàng đang gắn từng nhãn.
- `GET /api/v1/einvoice/invoices/paid-not-invoiced`: Các khoản đã thu tiền nhưng chưa phát hành hoá đơn, kèm lý do còn vướng.
- `GET /api/v1/einvoice/reports/timeseries`: Số hoá đơn, giá trị và tiền thuế theo từng ngày.
- `GET /api/v1/einvoice/reports/top-buyers`: Khách mua có tổng giá trị hoá đơn cao nhất trong kỳ.
- `GET /api/v1/gym/contracts/{id}/remaining-value`: Giá trị còn lại của hợp đồng tại một ngày: phần đã dùng, số ngày và số buổi còn lại.
- `GET /api/v1/gym/contracts/{id}/cancel-wallet-preview`: Tính trước số tiền hoàn vào ví nếu huỷ hợp đồng. Lệnh này chỉ tính, không huỷ hợp đồng.
- `GET /api/v1/gym/workout/exercises`: Thư viện bài tập, lọc theo nhóm cơ, dụng cụ và mức độ.
- `GET /api/v1/gym/workout/exercises/muscle-groups`: Danh sách nhóm cơ dùng để lọc thư viện bài tập.
- `GET /api/v1/gym/workout/exercises/equipments`: Danh sách dụng cụ dùng để lọc thư viện bài tập.
- `GET /api/v1/gym/nutrition/foods`: Thư viện món ăn kèm lượng calo, tìm theo tên hoặc nhóm.
- `GET /api/v1/gym/members/stats`: Số hội viên: tổng, mới hôm nay, đang tập, sắp hết hạn và chưa có hợp đồng.
- `GET /api/v1/gym/members/{id}/subscriptions/{subscriptionId}/time-slots`: Khung giờ và ngày trong tuần hội viên được tập theo gói, kèm lúc này có được vào hay không.
- `GET /api/v1/gym/programs`: Danh sách chương trình tập nhiều bước dành cho hội viên.
- `GET /api/v1/gym/programs/{id}`: Chi tiết một chương trình tập, kèm các bước, người thực hiện và hạn của từng bước.
- `GET /api/v1/gym/reports/registrations`: Số hội viên mới theo tháng, quý hoặc năm.
- `GET /api/v1/gym/reports/checkin/by-period`: Số lượt vào tập theo tháng, quý hoặc năm, tách lượt hợp lệ và không hợp lệ.
- `GET /api/v1/gym/reports/service-frequency`: Mức độ sử dụng từng loại dịch vụ, tính theo lượt vào tập.
- `GET /api/v1/gym/reports/revenue-by-service`: Doanh thu và lượt vào tập theo từng loại dịch vụ.
- `GET /api/v1/gym/settings/staff-attendance/weekly-off`: Ngày nghỉ hằng tuần của nhân viên phòng tập.
- `GET /api/v1/gym/settings/contract-expiring`: Hợp đồng còn bao nhiêu ngày thì được coi là sắp hết hạn.
- `GET /api/v1/gym/settings/team-scope`: Phạm vi dữ liệu nhân viên được xem: theo chi nhánh hay theo đội.
- `GET /api/v1/gym/settings/goal-tracking`: Các ngưỡng dùng để đánh giá tiến độ mục tiêu của hội viên.
- `GET /api/v1/gym/settings/contract-approval-queue`: Quy định duyệt hợp đồng: có bật hay không, loại nào phải duyệt và thời hạn duyệt.
- `GET /api/v1/gym/settings/action-discount-base`: Giảm giá khi gia hạn hoặc đổi gói được tính trên số tiền nào.
- `GET /api/v1/gym/settings/overflow-cancel`: Quy định huỷ khi đặt vượt giới hạn: có cho gửi yêu cầu huỷ hay không và khi nào chặn huỷ lịch.
- `GET /api/v1/gym/staff/status-counts`: Số nhân viên phòng tập đang làm, tạm ngưng và đã nghỉ.
- `GET /api/v1/hrm/attendance/symbol-legend`: Ý nghĩa các ký hiệu trên bảng chấm công.
- `GET /api/v1/hrm/contract-code-config`: Quy tắc đặt mã hợp đồng lao động và mã sẽ cấp tiếp theo.
- `GET /api/v1/hrm/employee-code-config`: Quy tắc đặt mã nhân viên và mã sẽ cấp tiếp theo.
- `GET /api/v1/hrm/recruitment/pipeline-stages`: Các bước trong quy trình tuyển dụng, theo thứ tự.
- `GET /api/v1/marketing/settings/compliance`: Quy định gửi email: bắt buộc có link huỷ đăng ký, xác nhận hai bước và thời gian lưu dữ liệu.
- `GET /api/v1/marketing/settings/automation`: Giới hạn của kịch bản tự động: số email mỗi khách mỗi ngày và múi giờ mặc định.
- `GET /api/v1/marketing/settings/branding`: Logo, màu sắc, chân trang và chữ ký dùng trong email.
- `GET /api/v1/office/docs/storage-usage`: Dung lượng kho tài liệu đã dùng và hạn mức của công ty.
- `GET /api/v1/office/orgchart`: Sơ đồ tổ chức: các phòng ban, thành viên từng phòng và người chưa xếp phòng.
- `GET /api/v1/sales/care-milestones/settings`: Cài đặt mốc chăm sóc sau bán: nhắc trước mấy ngày và quá bao lâu thì tính là trễ.
- `GET /api/v1/sales/cashier-shifts/variance-settings`: Mức chênh lệch tiền két phải có người duyệt khi đóng ca.
- `GET /api/v1/sales/customers/stats`: Số khách mua hàng: tổng, khách mới trong 30 ngày, tổng nợ và doanh thu tháng này.
- `GET /api/v1/sales/customers/deleted`: Danh sách khách hàng đã xoá, tìm theo tên hoặc số điện thoại.
- `GET /api/v1/sales/locations/provinces`: Danh sách tỉnh, thành dùng cho địa chỉ giao hàng.
- `GET /api/v1/sales/settings/branches`: Các chi nhánh kèm cách tính giá vốn và quy định bán khi hết hàng.
- `GET /api/v1/sales/settings/display`: Cách hiển thị số tiền: loại tiền, dấu phân cách và cách làm tròn.
- `GET /api/v1/sales/settings/settings/return-policy`: Quy định trả hàng: số ngày được trả theo loại hàng và loại nào cần kiểm hàng.
- `GET /api/v1/sales/settings/loyalty`: Quy định tích điểm: tỷ lệ tích, tỷ lệ đổi, điểm tối thiểu và hạn dùng.
- `GET /api/v1/sales/settings/membership`: Quy định hạng thành viên: cách xét hạng, thời gian xét và giới hạn dùng điểm.
- `GET /api/v1/sales/settings/pricing-policy`: Chính sách giá: có tự áp bảng giá hay không và mức giảm giá tay tối đa.
- `GET /api/v1/sales/shipping/carriers/capabilities`: Các hãng vận chuyển và tính năng mỗi hãng hỗ trợ, ví dụ in nhãn hoặc theo dõi đơn.
- `GET /api/v1/sales/shipping/config`: Cấu hình giao hàng: hãng mặc định, thu hộ, khổ nhãn in và thông báo.
- `GET /api/v1/sales/stock-reasons`: Danh mục lý do nhập kho và xuất kho.
- `GET /api/v1/sport/settings/booking-policy`: Chính sách đặt sân: thời gian giữ chỗ và nhắc khách trước giờ chơi.
- `GET /api/v1/venue/fnb/dining/settings`: Cài đặt nhà hàng của một chi nhánh: phục vụ tại bàn, phí dịch vụ, gọi món bằng mã QR và giữ bàn.
- `GET /api/v1/venue/automotive/rules`: Quy định của gara: đặt cọc, hạn huỷ lịch, giảm giá tối đa và chữ ký khách.
- `GET /api/v1/venue/clinic/rules`: Quy định của phòng khám: đặt cọc, hạn huỷ lịch, giảm giá tối đa và chữ ký khách.
- `GET /api/v1/venue/spa/rules`: Quy định của spa: đặt cọc, hạn huỷ lịch, giảm giá tối đa và chữ ký khách.
- `GET /api/v1/venue/clinic/reviews/criteria`: Các tiêu chí khách chấm sao tại phòng khám.
- `GET /api/v1/venue/spa/reviews/criteria`: Các tiêu chí khách chấm sao tại spa.
- `GET /api/v1/venue/hotel/stay/settings`: Cài đặt lưu trú: giờ nhận phòng, giờ trả phòng, tính giờ và phụ thu.
- `#/TtsVoicesResult`: Thêm kiểu
- `#/AppointmentSettingsDto`: Thêm kiểu
- `#/AppointmentTemplateDefaultsDto`: Thêm kiểu
- `#/ChannelsReportDto`: Thêm kiểu
- `#/ChannelReportDto`: Thêm kiểu
- `#/ChannelAccountReportDto`: Thêm kiểu
- `#/AgentsKpisDto`: Thêm kiểu
- `#/BroadcastSettingsDto`: Thêm kiểu
- `#/GeneralSettingsDto`: Thêm kiểu
- `#/ChatVisibilitySettings`: Thêm kiểu
- `#/ZaloPersonalSettingsDto`: Thêm kiểu
- `#/QuickReplyItemDto`: Thêm kiểu
- `#/GreetingImageDto`: Thêm kiểu
- `#/SlaPolicyListDto`: Thêm kiểu
- `#/SlaPolicyDto`: Thêm kiểu
- `#/EffectiveSlaPreviewDto`: Thêm kiểu
- `#/AutoResolveDto`: Thêm kiểu
- `#/TaggableConversationPageDto`: Thêm kiểu
- `#/TaggableConversationDto`: Thêm kiểu
- `#/TagBriefDto`: Thêm kiểu
- `#/LeadAssignmentSettingsDto`: Thêm kiểu
- `#/BranchManager`: Thêm kiểu
- `#/CareReminderSettings`: Thêm kiểu
- `#/ContactListStatsDto`: Thêm kiểu
- `#/LeadScoringSettingsDto`: Thêm kiểu
- `#/RevenuePointDto`: Thêm kiểu
- `#/RevenueBreakdownRowDto`: Thêm kiểu
- `#/CustomerBaseDto`: Thêm kiểu
- `#/CustomerBaseSummaryDto`: Thêm kiểu
- `#/CustomerGrowthPointDto`: Thêm kiểu
- `#/CustomerBaseRowDto`: Thêm kiểu
- `#/CareReportDto`: Thêm kiểu
- `#/CareSummaryDto`: Thêm kiểu
- `#/CareWeekDto`: Thêm kiểu
- `#/CareStaffRowDto`: Thêm kiểu
- `#/TeamActivityDto`: Thêm kiểu
- `#/TeamActivitySummaryDto`: Thêm kiểu
- `#/TeamActivityRowDto`: Thêm kiểu
- `#/HeatCellDto`: Thêm kiểu
- `#/LeadSpeedDto`: Thêm kiểu
- `#/LeadSpeedSummaryDto`: Thêm kiểu
- `#/LeadSpeedRowDto`: Thêm kiểu
- `#/LeadSpeedBucketDto`: Thêm kiểu
- `#/LeadInteractionsDto`: Thêm kiểu
- `#/LeadInteractionSummaryDto`: Thêm kiểu
- `#/LeadInteractionStaffDto`: Thêm kiểu
- `#/LeadInteractionStageDto`: Thêm kiểu
- `#/LeadInteractionStatusDto`: Thêm kiểu
- `#/LeadInteractionItemDto`: Thêm kiểu
- `#/LeadInteractionContactDto`: Thêm kiểu
- `#/LeadInteractionProjectDto`: Thêm kiểu
- `#/RetentionDto`: Thêm kiểu
- `#/RetentionSummaryDto`: Thêm kiểu
- `#/RetentionCohortDto`: Thêm kiểu
- `#/ColdBucketDto`: Thêm kiểu
- `#/ColdCustomerDto`: Thêm kiểu
- `#/ConversationRevenueDto`: Thêm kiểu
- `#/ConversationRevenueRowDto`: Thêm kiểu
- `#/ConversationRevenueContactDto`: Thêm kiểu
- `#/TagUsageDto`: Thêm kiểu
- `#/PaidNotInvoicedPageDto`: Thêm kiểu
- `#/PaidNotInvoicedItemDto`: Thêm kiểu
- `#/DailyPointDto`: Thêm kiểu
- `#/TopBuyerDto`: Thêm kiểu
- `#/ContractRemainingValueDto`: Thêm kiểu
- `#/ContractCancelWalletPreviewDto`: Thêm kiểu
- `#/PagedResultOfExerciseSummaryDto`: Thêm kiểu
- `#/ExerciseSummaryDto`: Thêm kiểu
- `#/PagedResultOfFoodSummaryDto`: Thêm kiểu
- `#/FoodSummaryDto`: Thêm kiểu
- `#/MemberStatsDto`: Thêm kiểu
- `#/SubscriptionTimeSlotsDto`: Thêm kiểu
- `#/SubscriptionTimeSlotDto`: Thêm kiểu
- `#/ProgramDto`: Thêm kiểu
- `#/ProgramDetailDto`: Thêm kiểu
- `#/ProgramStepDto`: Thêm kiểu
- `#/RegistrationsByPeriodDto`: Thêm kiểu
- `#/RegistrationPeriodPointDto`: Thêm kiểu
- `#/CheckinsByPeriodDto`: Thêm kiểu
- `#/CheckinPeriodPointDto`: Thêm kiểu
- `#/ServiceFrequencyReportDto`: Thêm kiểu
- `#/ServiceFrequencyItemDto`: Thêm kiểu
- `#/ServiceFrequencyTrendDto`: Thêm kiểu
- `#/RevenueByServiceReportDto`: Thêm kiểu
- `#/RevenueByServiceFullItemDto`: Thêm kiểu
- `#/RevenueByServiceTimeDto`: Thêm kiểu
- `#/StaffWeeklyOffDto`: Thêm kiểu
- `#/ExpiringWarningDaysDto`: Thêm kiểu
- `#/TeamScopeModeDto`: Thêm kiểu
- `#/GoalTrackingConfigDto`: Thêm kiểu
- `#/ContractApprovalQueueSettingsDto`: Thêm kiểu
- `#/ActionDiscountBaseSettingsDto`: Thêm kiểu
- `#/OverflowCancelSettingsDto`: Thêm kiểu
- `#/StaffStatusCountsDto`: Thêm kiểu
- `#/AttendanceSymbolLegendItemDto`: Thêm kiểu
- `#/ContractCodeConfigDto`: Thêm kiểu
- `#/EmployeeCodeConfigDto`: Thêm kiểu
- `#/PipelineStageDto`: Thêm kiểu
- `#/ComplianceSettingsDto`: Thêm kiểu
- `#/AutomationSettingsDto`: Thêm kiểu
- `#/BrandingSettingsDto`: Thêm kiểu
- `#/DocStorageUsageDto`: Thêm kiểu
- `#/OrgChartDto`: Thêm kiểu
- `#/OrgUnitNodeDto`: Thêm kiểu
- `#/OrgMemberDto`: Thêm kiểu
- `#/CareMilestoneSettings`: Thêm kiểu
- `#/CashierVarianceSettingsDto`: Thêm kiểu
- `#/CustomerStatsDto`: Thêm kiểu
- `#/PagedResultOfDeletedCustomerDto`: Thêm kiểu
- `#/DeletedCustomerDto`: Thêm kiểu
- `#/BranchListDto`: Thêm kiểu
- `#/SettingsDisplaySettingsDto`: Thêm kiểu
- `#/ReturnPolicyDto`: Thêm kiểu
- `#/LoyaltySettingsDto`: Thêm kiểu
- `#/MembershipSettingsDto`: Thêm kiểu
- `#/PricingPolicyDto`: Thêm kiểu
- `#/CarrierCapabilityDto`: Thêm kiểu
- `#/ShippingConfigDto`: Thêm kiểu
- `#/StockReasonDto`: Thêm kiểu
- `#/BookingPolicyDto`: Thêm kiểu
- `#/DiningSettingDto`: Thêm kiểu
- `#/DiningExtras`: Thêm kiểu
- `#/DiningPrinting`: Thêm kiểu
- `#/VenueRulesDto`: Thêm kiểu
- `#/CriterionDto`: Thêm kiểu
- `#/StaySettingDto`: Thêm kiểu
- `#/StayDeskDto`: Thêm kiểu
- `#/StayAccountingDto`: Thêm kiểu

## 0.4.2 (2026-12-01)

### Thêm mới

- `#/ConversationSummaryDto`: Thêm trường zaloConsentStatus
- `#/ConversationSummaryDto`: Thêm trường zaloConsentUntil
- `#/ConversationSummaryDto`: Thêm trường zaloConsentExpiresAt
- `#/ConversationSummaryDto`: Thêm trường zaloPhoneOnly
- `#/OpenApiOrderShipmentDto`: Thêm trường statusText
- `#/OpenApiOrderShipmentDto`: Thêm trường trackingUrl
- `#/OpenApiOrderShipmentDto`: Thêm trường events
- `#/CustomerListDto`: Thêm trường invoiceName
- `#/OpenApiShipmentEventDto`: Thêm kiểu

## 0.4.1 (2026-11-29)

### Thêm mới

- `#/CampaignSummaryDto`: Thêm trường connectMode

## 0.4.0 (2026-11-28)

### Không tương thích ngược

- `PUT /api/v1/office/tables/{tableId}/records/batch`: Gỡ endpoint chưa từng đánh dấu ngừng hỗ trợ
- `DELETE /api/v1/office/tables/{tableId}/records/batch`: Gỡ endpoint chưa từng đánh dấu ngừng hỗ trợ
- `GET /api/v1/dms/daily-plans/unassigned-employees`: Gỡ endpoint chưa từng đánh dấu ngừng hỗ trợ
- `GET /api/v1/dms/daily-plans/today`: Gỡ endpoint chưa từng đánh dấu ngừng hỗ trợ
- `GET /api/v1/dms/daily-plans/my-visits`: Gỡ endpoint chưa từng đánh dấu ngừng hỗ trợ
- `GET /api/v1/dms/daily-plans/my-week`: Gỡ endpoint chưa từng đánh dấu ngừng hỗ trợ
- `GET /api/v1/dms/daily-plans/suggestions`: Gỡ endpoint chưa từng đánh dấu ngừng hỗ trợ
- `GET /api/v1/einvoice/invoices/by-reference-code`: Gỡ endpoint chưa từng đánh dấu ngừng hỗ trợ
- `GET /api/v1/marketing/email-campaigns/merge-variables`: Gỡ endpoint chưa từng đánh dấu ngừng hỗ trợ
- `GET /api/v1/payment/intents/completed`: Gỡ endpoint chưa từng đánh dấu ngừng hỗ trợ
- `GET /api/v1/crm/contacts/enrichment-suggestions`: Gỡ endpoint chưa từng đánh dấu ngừng hỗ trợ
- `GET /api/v1/crm/contacts/branch-transfer-targets`: Gỡ endpoint chưa từng đánh dấu ngừng hỗ trợ
- `GET /api/v1/crm/contacts/branch-lookup`: Gỡ endpoint chưa từng đánh dấu ngừng hỗ trợ
- `GET /api/v1/crm/contacts/facets`: Gỡ endpoint chưa từng đánh dấu ngừng hỗ trợ
- `GET /api/v1/crm/contacts/stats`: Gỡ endpoint chưa từng đánh dấu ngừng hỗ trợ
- `GET /api/v1/crm/opportunities/forecast`: Gỡ endpoint chưa từng đánh dấu ngừng hỗ trợ
- `GET /api/v1/crm/opportunities/pipeline-stages`: Gỡ endpoint chưa từng đánh dấu ngừng hỗ trợ
- `GET /api/v1/crm/opportunities/stale`: Gỡ endpoint chưa từng đánh dấu ngừng hỗ trợ
- `GET /api/v1/sales/reports/export/{jobId}`: Gỡ tham số header:Accept-Language
- `GET /api/v1/sales/reports/export/{jobId} → 200`: Reports_ReportExportStatusDto → ReportExportStatusDto
- `GET /api/v1/sales/reports/export/{jobId} → 404`: Mvc_ProblemDetails → ProblemDetails
- `GET /api/v1/sales/reports/export/{jobId} → 409`: Mvc_ProblemDetails → ProblemDetails
- `#/BatchDeleteRecordsRequest`: Gỡ kiểu
- `#/BatchUpdateRecordsRequest`: Gỡ kiểu
- `#/BatchUpdateItemRequest`: Gỡ kiểu
- `#/DailyPlanSuggestionDto`: Gỡ kiểu
- `#/MyWeekScheduleDto`: Gỡ kiểu
- `#/MyWeekDayDto`: Gỡ kiểu
- `#/MyWeekRouteDto`: Gỡ kiểu
- `#/MyVisitDto`: Gỡ kiểu
- `#/DmsMyDayPlanDto`: Gỡ kiểu
- `#/DmsMyDayStopDto`: Gỡ kiểu
- `#/UnassignedEmployeeDto`: Gỡ kiểu
- `#/EmailMergeVariableGroupDto`: Gỡ kiểu
- `#/EmailMergeVariableDto`: Gỡ kiểu
- `#/CompletedIntentDto`: Gỡ kiểu
- `#/GoodsReceiptListSummaryDto`: Gỡ trường totalImportCost
- `#/GoodsReceiptListDto`: Gỡ trường importCostTotal
- `#/StaleOpportunitiesDto`: Gỡ kiểu
- `#/StaleOpportunityItemDto`: Gỡ kiểu
- `#/PipelineStageDto`: Gỡ kiểu
- `#/OpportunityForecastStripDto`: Gỡ kiểu
- `#/ContactListStatsDto`: Gỡ kiểu
- `#/ContactBranchLookupDto`: Gỡ kiểu
- `#/BranchDto`: Gỡ kiểu
- `#/EnrichmentSuggestionDto`: Gỡ kiểu
- `#/BookableClassMemberDto`: Gỡ kiểu
- `#/BookableClassSubscriptionDto`: Gỡ kiểu
- `#/PtEligibleMemberDto`: Gỡ kiểu
- `#/PtMemberServiceLineDto`: Gỡ kiểu
- `#/MemberDuplicateCheckDto`: Gỡ kiểu
- `#/MemberLookupDto`: Gỡ kiểu
- `#/MemberByContactDto`: Gỡ kiểu
- `#/MemberDetailDto`: Trường id thành bắt buộc
- `#/MemberDetailDto`: Trường branchId thành bắt buộc
- `#/MemberDetailDto`: Trường contactId thành bắt buộc
- `#/MemberDetailDto`: Trường memberCode thành bắt buộc
- `#/MemberDetailDto`: Trường fullName thành bắt buộc
- `#/MemberDetailDto`: Trường phone thành bắt buộc
- `#/MemberDetailDto`: Trường joinedDate thành bắt buộc
- `#/MemberDetailDto`: Trường isActive thành bắt buộc
- `#/MemberDetailDto`: Trường subscriptions thành bắt buộc
- `#/MemberDetailDto`: Trường createdAt thành bắt buộc
- `#/MemberDetailDto`: Trường updatedAt thành bắt buộc
- `#/SubscriptionSummaryDto`: Trường id thành bắt buộc
- `#/SubscriptionSummaryDto`: Trường contractCode thành bắt buộc
- `#/SubscriptionSummaryDto`: Trường packageName thành bắt buộc
- `#/SubscriptionSummaryDto`: Trường packageType thành bắt buộc
- `#/SubscriptionSummaryDto`: Trường status thành bắt buộc
- `#/SubscriptionSummaryDto`: Trường pricePaid thành bắt buộc
- `#/SubscriptionSummaryDto`: Trường createdAt thành bắt buộc
- `#/SubscriptionSummaryDto`: Trường isGroup thành bắt buộc
- `#/SubscriptionSummaryDto`: Trường maxMembers thành bắt buộc
- `#/SubscriptionSummaryDto`: Trường approvalStatus thành bắt buộc
- `#/SubscriptionSummaryDto`: Trường activationStatus thành bắt buộc
- `#/SubscriptionSummaryDto`: Trường debtRemaining thành bắt buộc
- `#/SubscriptionSummaryDto`: Thêm trường totalPaid (bắt buộc)
- `#/MemberStatsDto`: Gỡ kiểu
- `#/MemberTotalsDto`: Gỡ kiểu
- `#/MemberSummaryDto`: Trường id thành bắt buộc
- `#/MemberSummaryDto`: Trường branchId thành bắt buộc
- `#/MemberSummaryDto`: Trường contactId thành bắt buộc
- `#/MemberSummaryDto`: Trường memberCode thành bắt buộc
- `#/MemberSummaryDto`: Trường fullName thành bắt buộc
- `#/MemberSummaryDto`: Trường phone thành bắt buộc
- `#/MemberSummaryDto`: Trường joinedDate thành bắt buộc
- `#/MemberSummaryDto`: Trường isActive thành bắt buộc
- `#/MemberSummaryDto`: Trường createdAt thành bắt buộc
- `#/MemberSummaryDto`: Trường isGroupMembership thành bắt buộc
- `#/MemberSummaryDto`: Trường trainingAllBranches thành bắt buộc
- `#/MemberSummaryDto`: Trường totalSales thành bắt buộc
- `#/MemberSummaryDto`: Trường totalPaid thành bắt buộc
- `#/MemberSummaryDto`: Trường totalDebt thành bắt buộc
- `#/MemberSummaryDto`: Trường hasCardCredential thành bắt buộc
- `#/MemberSummaryDto`: Trường hasFaceCredential thành bắt buộc
- `#/MemberSummaryDto`: Trường hasFingerprintCredential thành bắt buộc
- `#/ContractSummaryDto`: Gỡ trường branchId
- `#/ContractSummaryDto`: Gỡ trường branchName
- `#/ContractSummaryDto`: Gỡ trường contractCode
- `#/ContractSummaryDto`: Gỡ trường gymProfileId
- `#/ContractSummaryDto`: Gỡ trường memberCode
- `#/ContractSummaryDto`: Gỡ trường memberName
- `#/ContractSummaryDto`: Gỡ trường packageName
- `#/ContractSummaryDto`: Gỡ trường packageType
- `#/ContractSummaryDto`: Gỡ trường scheduledStartDate
- `#/ContractSummaryDto`: Gỡ trường saleStaffId
- `#/ContractSummaryDto`: Gỡ trường saleStaffName
- `#/ContractSummaryDto`: Gỡ trường startDate
- `#/ContractSummaryDto`: Gỡ trường endDate
- `#/ContractSummaryDto`: Gỡ trường sessionsTotal
- `#/ContractSummaryDto`: Gỡ trường sessionsUsed
- `#/ContractSummaryDto`: Gỡ trường totalPaid
- `#/ContractSummaryDto`: Gỡ trường debtRemaining
- `#/ContractSummaryDto`: Gỡ trường contractDate
- `#/ContractSummaryDto`: Gỡ trường discountPercent
- `#/ContractSummaryDto`: Gỡ trường totalDiscountAmount
- `#/ContractSummaryDto`: Gỡ trường activationStatus
- `#/ContractSummaryDto`: Gỡ trường category
- `#/ContractSummaryDto`: Gỡ trường originalPrice
- `#/ContractSummaryDto`: Gỡ trường durationMonths
- `#/ContractSummaryDto`: Gỡ trường durationDays
- `#/ContractSummaryDto`: Gỡ trường isRenewal
- `#/ContractSummaryDto`: Gỡ trường ptId
- `#/ContractSummaryDto`: Gỡ trường ptStaffName
- `#/ContractSummaryDto`: Gỡ trường orderChannel
- `#/ContractSummaryDto`: Gỡ trường memberUrl
- `#/ContractSummaryDto`: Gỡ trường registrationDate
- `#/ContractSummaryDto`: Gỡ trường trainingBranchNames
- `#/ContractSummaryDto`: Gỡ trường trainingAllBranches
- `#/ContractSummaryDto`: Gỡ trường saleStaffCode
- `#/ContractSummaryDto`: Gỡ trường ptStaffCode
- `#/ContractSummaryDto`: Gỡ trường searchMatches
- `#/ContractSummaryDto`: Gỡ trường packageUnitSnapshot
- `#/ContractSummaryDto`: Gỡ trường bonusMonths
- `#/ContractSummaryDto`: Gỡ trường bonusDays
- `#/ContractSummaryDto`: Gỡ trường bonusSessions
- `#/ContractSummaryDto`: Gỡ trường serviceValue
- `#/ContractSummaryDto`: Gỡ trường carriedValueAmount
- `#/ContractSummaryDto`: Gỡ trường pureDiscountAmount
- `#/ContractSummaryDto`: Gỡ trường carriedFromContractCode
- `#/ContractSummaryDto`: Gỡ trường relationFrom
- `#/ContractSummaryDto`: Gỡ trường relationTo
- `#/ContractSummaryDto`: Gỡ trường extensionValue
- `#/ContractSummaryDto`: Gỡ trường isBranchTransfer
- `#/ContractSummaryDto`: Gỡ trường isBranchTransferTarget
- `#/ContractSummaryDto`: Gỡ trường isSessionExhausted
- `#/ContractSummaryDto`: Gỡ trường approvalStatus
- `#/ContractSummaryDto`: Gỡ trường memberDateOfBirth
- `#/ContractSummaryDto`: Gỡ trường memberPhone
- `#/ContractSummaryDto`: Gỡ trường memberEmail
- `#/ContractSummaryDto`: Gỡ trường memberAddress
- `#/ContractSummaryDto`: Gỡ trường memberGender
- `#/ContractSummaryDto`: Gỡ trường memberGroupName
- `#/ContractSummaryDto`: Gỡ trường memberSource
- `#/ContractSummaryDto`: Gỡ trường memberDevicePin
- `#/ContractSummaryDto`: Gỡ trường memberCardCode
- `#/ContractSummaryDto`: Gỡ trường contractKind
- `#/ContractSummaryDto`: Gỡ trường activatedAt
- `#/ContractSummaryDto`: Gỡ trường notes
- `#/ContractSummaryDto`: Gỡ trường promotionName
- `#/ContractSummaryDto`: Gỡ trường isSigned
- `#/ContractSummaryDto`: Gỡ trường signedAt
- `#/ContractSummaryDto`: Gỡ trường signedByName
- `#/ContractSummaryDto`: Gỡ trường createdByName
- `#/ContractSummaryDto`: Gỡ trường updatedByName
- `#/ContractSummaryDto`: Gỡ trường updatedAt
- `#/ContractSummaryDto`: Gỡ trường maxMembers
- `#/ContractSummaryDto`: Gỡ trường groupMemberNames
- `#/ContractSummaryDto`: Gỡ trường remainingValue
- `#/ContractSummaryDto`: Gỡ trường usedValue
- `#/ContractSummaryDto`: Gỡ trường consumedFreezeDays
- `#/ContractSummaryDto`: Gỡ trường invoiceRequested
- `#/ContractSummaryDto`: Gỡ trường invoiceTaxCode
- `#/ContractSummaryDto`: Gỡ trường invoiceCompanyName
- `#/ContractSummaryDto`: Gỡ trường invoiceAddress
- `#/ContractSummaryDto`: Gỡ trường invoiceBuyerName
- `#/ContractSummaryDto`: Gỡ trường invoiceEmail
- `#/ContractSummaryDto`: Gỡ trường autoRenewStatus
- `#/ContractSummaryDto`: Gỡ trường memberForeignPhone
- `#/ContractRelationDto`: Trường kind thành bắt buộc
- `#/ContractRelationDto`: Trường contractId thành bắt buộc
- `#/ContractRelationDto`: Trường contractCode thành bắt buộc
- `#/ContractSearchMatchDto`: Trường memberName thành bắt buộc
- `#/ContractSearchMatchDto`: Trường memberCode thành bắt buộc
- `#/ContractSearchMatchDto`: Trường matchedField thành bắt buộc
- `#/ContractSearchMatchDto`: Trường isGroupMember thành bắt buộc
- `#/ContractCategoryDto`: Trường id thành bắt buộc
- `#/ContractCategoryDto`: Trường name thành bắt buộc
- `#/ContractCategoryDto`: Trường isSystem thành bắt buộc
- `#/CheckInDto`: Trường id thành bắt buộc
- `#/CheckInDto`: Trường gymProfileId thành bắt buộc
- `#/CheckInDto`: Trường memberCode thành bắt buộc
- `#/CheckInDto`: Trường memberName thành bắt buộc
- `#/CheckInDto`: Trường checkinType thành bắt buộc
- `#/CheckInDto`: Trường checkinTime thành bắt buộc
- `#/CheckInDto`: Trường isValid thành bắt buộc
- `#/CheckInDto`: Trường isManualOverride thành bắt buộc
- `#/CheckInDto`: Trường createdAt thành bắt buộc
- `#/CheckInDto`: Trường hasPhoto thành bắt buộc
- `#/CheckInDto`: Thêm trường countForCommission (bắt buộc)
- `#/Mvc_ProblemDetails`: Gỡ kiểu
- `#/Reports_ReportExportStatusDto`: Gỡ kiểu

### Thêm mới

- `GET /api/v1/sales/orders/export`: Thêm tham số query:hasVat
- `GET /api/v1/sales/orders/export`: Thêm tham số query:vatExportStatus
- `GET /api/v1/crm/contacts`: Thêm tham số query:interactedFrom
- `GET /api/v1/crm/contacts`: Thêm tham số query:interactedTo
- `GET /api/v1/crm/contacts`: Thêm tham số query:importBatchId
- `GET /api/v1/sales/open/address-codes/provinces/{provinceCode}/districts`: Đánh dấu ngừng hỗ trợ
- `GET /api/v1/office/tasks`: Danh sách việc theo phạm vi và bộ lọc
- `GET /api/v1/comm/conversations`: Danh sách hội thoại (cursor pagination)
- `GET /api/v1/crm/contracts`: Lấy danh sách hợp đồng
- `GET /api/v1/crm/quotations`: Lấy danh sách báo giá
- `GET /api/v1/crm/tasks`: Lấy danh sách task
- `GET /api/v1/crm/tickets`: Lấy danh sách ticket
- `#/CampaignSummaryDto`: Thêm trường queueId
- `#/CampaignSummaryDto`: Thêm trường queueName
- `#/CampaignSummaryDto`: Thêm trường doneContacts
- `#/CampaignSummaryDto`: Thêm trường activeRunId
- `#/CampaignSummaryDto`: Thêm trường needsUpdate
- `#/CallSummaryDto`: Thêm trường channel
- `#/LotExpiryReportDto`: Thêm trường imageUrl
- `#/ProductDetailDto`: Thêm trường invoiceName
- `#/ProductDetailDto`: Thêm trường purchasePrice
- `#/ProductListDto`: Thêm trường purchasePrice
- `#/OrderDetailDto`: Thêm trường vouchers
- `#/OrderDetailDto`: Thêm trường discountBreakdown
- `#/OrderShippingPlanDto`: Thêm trường senderName
- `#/OrderShippingPlanDto`: Thêm trường senderPhone
- `#/OrderShippingPlanDto`: Thêm trường pickupAddressId
- `#/OrderVatDto`: Thêm trường discountAfterVat
- `#/OrderItemDto`: Thêm trường promoDiscountAmount
- `#/OrderItemDto`: Thêm trường totalBeforeOrderDiscount
- `#/OrderItemDto`: Thêm trường taxBeforeOrderDiscount
- `#/OrderItemDto`: Thêm trường conversionToBase
- `#/ContactSummaryDto`: Thêm trường importBatches
- `#/ContactDetailDto`: Thêm trường campaignId
- `#/ContactDetailDto`: Thêm trường campaignName
- `#/ContactDetailDto`: Thêm trường campaignTouchpointId
- `#/ContactDetailDto`: Thêm trường campaignTouchpointName
- `#/ContactDetailDto`: Thêm trường campaignTouchedAt
- `#/ContactDetailDto`: Thêm trường provinceSource
- `#/ContactDetailDto`: Thêm trường region
- `#/ContactFirstTouchDto`: Thêm trường adPlatform
- `#/ContactFirstTouchDto`: Thêm trường adCampaignId
- `#/ContactFirstTouchDto`: Thêm trường adsetId
- `#/ContactFirstTouchDto`: Thêm trường adId
- `#/ContractSummaryDto`: Thêm trường code
- `#/ContractSummaryDto`: Thêm trường name
- `#/ContractSummaryDto`: Thêm trường contactId
- `#/ContractSummaryDto`: Thêm trường contactName
- `#/ContractSummaryDto`: Thêm trường assigneeId
- `#/ContractSummaryDto`: Thêm trường assigneeName
- `#/ContractSummaryDto`: Thêm trường totalValue
- `#/ContractSummaryDto`: Thêm trường effectiveDate
- `#/ContractSummaryDto`: Thêm trường expiryDate
- `#/ContractSummaryDto`: Thêm trường convertedOrderCode
- `#/ContractSummaryDto`: Thêm trường convertedOrderId
- `#/ContractSummaryDto`: Thêm trường eSignStatus
- `#/ContractSummaryDto`: Thêm trường eSignMethod
- `#/ContractSummaryDto`: Thêm trường eSignDeadline
- `#/ContractSummaryDto`: Thêm trường allowedActions
- `#/ContractSummaryDto`: Thêm trường blockedReasons
- `#/ContractSummaryDto`: Thêm trường printTemplateName
- `#/ContractSummaryDto`: Thêm trường ourSignerName
- `#/ContractSummaryDto`: Thêm trường customerSignerName
- `#/ContractSummaryDto`: Thêm trường documentCount
- `#/CheckInDto`: Thêm trường subscriptionStartDate
- `#/CheckInDto`: Thêm trường commissionRemovedReason
- `#/CheckInDto`: Thêm trường commissionChangedAt
- `#/CheckInDto`: Thêm trường commissionChangedByName
- `#/CheckInDto`: Thêm trường activeRentals
- `#/PagedResultOfTaskDto`: Thêm kiểu
- `#/TaskDto`: Thêm kiểu
- `#/TaskLinkDto`: Thêm kiểu
- `#/CursorResultOfConversationSummaryDto`: Thêm kiểu
- `#/ConversationSummaryDto`: Thêm kiểu
- `#/ConversationAdContextDto`: Thêm kiểu
- `#/ConversationTagSummaryDto`: Thêm kiểu
- `#/PagedResultOfTicketSummaryDto`: Thêm kiểu
- `#/TicketSummaryDto`: Thêm kiểu
- `#/PagedResultOfTaskSummaryDto`: Thêm kiểu
- `#/TaskSummaryDto`: Thêm kiểu
- `#/PagedResultOfQuotationSummaryDto`: Thêm kiểu
- `#/QuotationSummaryDto`: Thêm kiểu
- `#/ImportBatchRefDto`: Thêm kiểu
- `#/ContractsPagedResultOfContractSummaryDto`: Thêm kiểu
- `#/ContractsContractSummaryDto`: Thêm kiểu
- `#/CheckInActiveRentalDto`: Thêm kiểu
- `#/ReportExportStatusDto`: Thêm kiểu
- `#/OrderDiscountBreakdownDto`: Thêm kiểu
- `#/OrderVoucherDto`: Thêm kiểu

### Sửa mô tả

- `GET /api/v1/sales/reports/export/{jobId}`: Đổi mô tả
- `GET /api/v1/sales/open/address-codes/provinces`: Đổi mô tả
- `GET /api/v1/sales/open/address-codes/provinces/{provinceCode}/districts`: Đổi mô tả

## 0.3.8 (2026-11-11)

### Sửa mô tả

- `(chung)`: Đổi mô tả/ví dụ

## 0.3.7 (2026-11-07)

### Thêm mới

- `POST /api/v1/sales/open/orders`: đẩy đơn từ hệ thống bên ngoài (idempotent theo `externalOrderId`).
- `GET /api/v1/sales/open/orders/{externalOrderId}`: tra trạng thái đơn theo mã đơn ngoài.

## 0.3.6 (2026-11-07)

### Thêm mới

- `#/CreateContactRequest`: Thêm trường industryId
- `#/CreateContactRequest`: Thêm trường customerGroupId
- `#/CreateContactRequest`: Thêm trường tagIds
- `#/CreateContactRequest`: Thêm trường provinceCode
- `#/CreateContactRequest`: Thêm trường districtCode
- `#/CreateContactRequest`: Thêm trường wardCode
- `#/CreateContactRequest`: Thêm trường notes
- `#/CreateContactRequest`: Thêm trường contactPersonName
- `#/CreateContactRequest`: Thêm trường contactPersonPhone
- `#/CreateContactRequest`: Thêm trường contactPersonRelationship

## 0.3.5

- Sửa quyền của API trả hàng thành `sales.customer_returns.view`.

## 0.3.4 (2026-11-05)

### Sửa mô tả

- `(chung)`: Đổi mô tả/ví dụ

## 0.3.3 (2026-11-05)

### Thêm mới

- `GET /api/v1/einvoice/invoices`: Thêm tham số query:branchId
- `GET /api/v1/einvoice/reports/summary`: Thêm tham số query:branchId
- `GET /api/v1/hrm/attendance/clock-history/daily`: Thêm tham số query:branchId
- `GET /api/v1/hrm/attendance/clock-history/daily`: Thêm tham số query:allBranches
- `GET /api/v1/hrm/attendance/raw-punches`: Thêm tham số query:branchId
- `GET /api/v1/hrm/attendance/raw-punches`: Thêm tham số query:allBranches
- `GET /api/v1/sales/orders`: Thêm tham số query:approved
- `#/OrderListDto`: Thêm trường receivingBankLabel
- `#/OrderPaymentEntryDto`: Thêm trường bankAccountId
- `#/OrderPaymentEntryDto`: Thêm trường bankAccountLabel

## 0.3.2 (2026-11-04)

### Sửa mô tả

- `(chung)`: Đổi mô tả/ví dụ

## 0.3.1 (2026-11-02)

### Thêm mới

- `#/MemberLookupDto`: Thêm trường foreignPhone
- `#/ContractSummaryDto`: Thêm trường memberForeignPhone

## 0.3.0 (2026-10-31)

### Thêm mới

- Kiểm chữ ký webhook theo chuẩn Standard Webhooks: Node `@nextxai/sdk/webhooks` (`verifyWebhook`, `signWebhook`, kiểu sự kiện `call.*` · `agent.status_changed`), Python `nextx_sdk.webhooks` (`verify_webhook`, `sign_webhook`).
- `NextXPhone.answer()`: nhấc cuộc đang đổ chuông từ phần mềm của bạn (ví dụ nút "Nghe" trên màn khách hàng khi nhận sự kiện `incoming`). Chuyển máy dùng REST `POST /api/v1/call/partner/calls/{id}/transfer`.
- `GET /api/v1/call/calls/{id}/transcript`: Transcript STT
- `GET /api/v1/call/calls/{id}/summary`: AI summary + sentiment
- `POST /api/v1/call/partner/calls`: Bấm gọi thay tổng đài viên (click-to-call)
- `GET /api/v1/call/partner/calls/{id}`: Chi tiết một cuộc gọi
- `POST /api/v1/call/partner/calls/{id}/hangup`: Gác máy
- `POST /api/v1/call/partner/calls/{id}/transfer`: Chuyển máy
- `GET /api/v1/call/partner/calls/{id}/recording`: Link tải ghi âm (15 phút)
- `GET /api/v1/call/partner/active-calls`: Cuộc gọi đang diễn ra
- `GET /api/v1/call/partner/agents/status`: Trạng thái tổng đài viên
- `PUT /api/v1/call/partner/agents/status`: Đặt trạng thái tổng đài viên
- `#/ContractSummaryDto`: Thêm trường autoRenewStatus
- `#/PartnerSetAgentStatusRequest`: Thêm kiểu
- `#/PartnerAgentStatusDto`: Thêm kiểu
- `#/PartnerAgentDto`: Thêm kiểu
- `#/PartnerRecordingLinkDto`: Thêm kiểu
- `#/PartnerTransferRequest`: Thêm kiểu
- `#/PartnerAgentRefRequest`: Thêm kiểu
- `#/PartnerCallDto`: Thêm kiểu
- `#/PartnerOriginateRequest`: Thêm kiểu
- `#/CallSummaryAiDto`: Thêm kiểu
- `#/ActionItemDto`: Thêm kiểu
- `#/CallTranscriptDto`: Thêm kiểu
- `#/TranscriptSegmentDto`: Thêm kiểu

## 0.2.0 (2026-10-30)

### Thêm mới

- `@nextxai/sdk/phone` (chỉ Node): `NextXPhone` — nhúng softphone NextX vào phần mềm của bạn trên trình duyệt (`init`, `call`, `hangup`, `logout`, `destroy`, sự kiện `ready` · `auth-required` · `status` · `incoming` · `answered` · `ended` · `error`). Cùng mã với bản `<script src="https://developers.nextx.vn/phone/v1/phone.js">`.

## 0.1.2 (2026-10-30)

### Thêm mới

- `#/MemberDetailDto`: Thêm trường tagIds
- `#/MemberDetailDto`: Thêm trường tagSyncWarning

## 0.1.1 (2026-10-28)

- Viết lại README, VERSIONING, CONTRIBUTING và SECURITY cho dễ đọc. Mã không đổi so với 0.1.0.

## 0.1.0 (2026-10-28)

- Bản đầu tiên. Hỗ trợ 10 nhóm API: CRM, Bán hàng, Chat đa kênh, Tổng đài, DMS, Nhân sự, Marketing, Office, Thanh toán, Hoá đơn điện tử.
