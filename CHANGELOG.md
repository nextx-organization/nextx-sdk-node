# Nhật ký thay đổi

Theo [Semantic Versioning](https://semver.org/lang/vi/). Chính sách phiên bản: [VERSIONING.md](VERSIONING.md).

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
