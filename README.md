# n8n Workflows

Five workflows of the Multi-Agent CRM system for a spa.

| File | Role |
|---|---|
| [multi-agent-crm-master.json](multi-agent-crm-master.json) | Orchestrator: routes requests to sub-agents and logs results |
| [customer-agent.json](customer-agent.json) | Looks up and creates customers, updates phone numbers |
| [sales-agent.json](sales-agent.json) | Advises on services and prices |
| [booking-agent.json](booking-agent.json) | Checks available slots and books appointments |
| [followup-agent.json](followup-agent.json) | Drafts follow-up messages for staff approval (never sends) |

## Setup
1. Import all five files into n8n.
2. Create Google Gemini and Google Sheets credentials and select them in each node.
3. Replace `YOUR_SPREADSHEET_ID` by selecting your own sheet in each Google Sheets node.
4. Activate the four sub-agents first, then the master workflow.

> Credentials and spreadsheet IDs have been removed from these exports.
## Workflows

| File | Vai trò / Role |
|---|---|
| [multi-agent-crm-master.json](workflows/multi-agent-crm-master.json) | Điều phối các Agent / Orchestrator |
| [customer-agent.json](workflows/customer-agent.json) | Quản lý khách hàng / Customer management |
| [sales-agent.json](workflows/sales-agent.json) | Tư vấn dịch vụ, giá / Service and price advice |
| [booking-agent.json](workflows/booking-agent.json) | Đặt lịch hẹn / Appointment booking |
| [followup-agent.json](workflows/followup-agent.json) | Soạn nháp chăm sóc khách / Follow-up drafts |

Hướng dẫn cài đặt / Setup guide: [workflows/README.md](workflows/README.md)
