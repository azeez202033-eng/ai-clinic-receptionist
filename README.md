# AI Clinic Receptionist Prototype

Original workflow name: موظف استقبال العيادة الذكي

## What it does

A main receptionist agent delegates booking to a booking agent with Google Calendar tools and recording to an agent with a Google Sheets tool. A Telegram tool is configured for notifications. Prompts specify collecting booking details, checking availability, creating a 30-minute event, recording the confirmed booking, and notifying the doctor.

## Tools

n8n nodes: chatTrigger, agent, lmChatGoogleGemini, memoryBufferWindow, agentTool, googleCalendarTool, googleSheetsTool, telegramTool.

## Setup

1. Import `workflow.json` into a compatible n8n instance.
2. Reconnect credentials on the relevant nodes; account references were removed for sharing.
3. Gemini, Google Calendar, Google Sheets and Telegram credentials; replace calendar, spreadsheet, sheet and chat placeholders. Sheet columns: name, phone, service, date, time, created_at. Review Gemini model selections for your account. Test with fictional data and test resources. This is a training prototype, separate from employment duties; the export alone does not establish reliable booking validation or successful end-to-end execution.
4. Keep the workflow inactive until you have tested it with sample data and checked the output.

## Review status

Prepared from the supplied n8n backup. JSON syntax, node references and connection targets were checked locally. The workflow was not imported into a live n8n instance or executed here. Prompt instructions describe intended behavior, not guaranteed tool behavior. Model access, node compatibility and external service permissions must be checked after import.

## Publication changes

Removed credential references, instance metadata, webhook IDs, pinned/static execution data and account resource selections. Personal recipient addresses were replaced. Calendar, Drive, Sheets and Telegram targets use setup placeholders where relevant. Workflow logic and prompts were retained.
