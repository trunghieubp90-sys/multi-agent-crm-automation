# Multi-Agent CRM Automation

Hệ thống CRM nhiều Agent cho spa, xây bằng n8n, Google Gemini và Google Sheets.
A multi-agent CRM system for a spa, built with n8n, Google Gemini and Google Sheets.

## Workflows

| File | Vai trò / Role |
|---|---|
| [multi-agent-crm-master.json](workflows/multi-agent-crm-master.json) | Điều phối các Agent / Orchestrator |
| [customer-agent.json](workflows/customer-agent.json) | Quản lý khách hàng / Customer management |
| [sales-agent.json](workflows/sales-agent.json) | Tư vấn dịch vụ, giá / Service and price advice |
| [booking-agent.json](workflows/booking-agent.json) | Đặt lịch hẹn / Appointment booking |
| [followup-agent.json](workflows/followup-agent.json) | Soạn nháp chăm sóc khách / Follow-up drafts |

Hướng dẫn cài đặt / Setup guide: [workflows/README.md](workflows/README.md)

## Screenshots

### Master Orchestrator
![Master Orchestrator](screenshots/01-master-orchestrator.png)

### Customer Agent
![Customer Agent](screenshots/02-customer-agent.png)

### Sales Agent
![Sales Agent](screenshots/03-sales-agent.png)

### Booking Agent
![Booking Agent](screenshots/04-booking-agent.png)

### Follow-up Agent
![Follow-up Agent](screenshots/05-followup-agent.png)

### End-to-End Testing
![End-to-End Testing](screenshots/06-e2e-testing.png)
