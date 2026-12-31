# FOX AI Agent

FOX is a conversational, general-purpose personal AI agent built on [n8n](https://n8n.io). You talk to it in free text through n8n Chat. It answers questions, researches the web, writes and edits, helps with code, offers a listening ear, and manages your tasks as one capability among many.

## Features
- Free-form chat with conversation memory
- Web research (native model web search)
- Writing, editing, brainstorming and creative work
- Technical and coding help
- Supportive, non-judgmental conversation
- Task management in natural language: create, list, update and delete (deletion requires approval)

## Architecture
```
User -> n8n Chat -> FOX (n8n Agent, Claude Sonnet 5.5 + memory + web search)
                      |-- list_tasks   -> n8n Data table "Tasks"
                      |-- insert_task  -> n8n Data table "Tasks"
                      |-- update_task  -> n8n Data table "Tasks"
                      `-- delete_task  -> n8n Data table "Tasks" (approval required)
```
The model decides which tool to use. A separate legacy form workflow writes to the same table and has an email error alert.

## Technology stack
- n8n (Agents, Data tables, workflows, Gmail node)
- Anthropic Claude Sonnet 5.5 (configurable)
- n8n Chat as the user interface

## Repository layout
```
agent/       FOX agent configuration (reference export)
workflows/   Supporting n8n workflows (task form, error alert)
docs/        Setup guide
```
See [docs/setup.md](docs/setup.md) to reproduce it.

## Notes on the exports
- `agent/fox-agent.config.json` is a readable export of the agent's settings, not an n8n import file. Re-create the agent in n8n from it.
- IDs, the LLM credential and the alert email are replaced with `<PLACEHOLDERS>`.

## Development status
Early stage. In a preview run, chat, task creation and task listing worked against the real table. Update and delete through chat, and the live n8n Chat page, are not yet tested. The error alert email has not been triggered by a real failure.

## License
MIT
