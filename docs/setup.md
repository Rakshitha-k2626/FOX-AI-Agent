# Setup

1. Create a data table named `Tasks` in n8n with string columns: `title`, `details`, `priority`, `due_date`, `status`.
2. Import `workflows/personal-task-tracker-error-alert.workflow.json`, then connect your own Gmail credential and replace `<YOUR_ALERT_EMAIL>`.
3. Import `workflows/personal-task-tracker.workflow.json`; replace `<YOUR_TASKS_DATA_TABLE_ID>` and `<YOUR_ERROR_WORKFLOW_ID>` with your own IDs.
4. Create an n8n Agent named FOX and apply `agent/fox-agent.config.json`. The file is a reference of the agent's settings; set your own model and LLM credential in place of `<YOUR_LLM_CREDENTIAL>` and replace `<YOUR_TASKS_DATA_TABLE_ID>` in each tool.
5. Publish the agent with the n8n Chat channel enabled.

No credentials, API keys or tokens are stored in this repository. Add them only inside n8n.
