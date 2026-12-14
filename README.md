# Creation100x-platform
AI-powered content strategy, storytelling, and distribution systems that help founders turn attention into customers.

## My Claude HQ

`claude-hq/index.html` is a single-file app for exploring your own Claude history: an activity dashboard, full-text search with a chat reader, a projects hub (instructions, knowledge files, linked chats), and an Ideas view that pulls the questions you asked and the frameworks Claude gave you into a saveable content backlog.

1. On claude.ai, open **Settings → Privacy → Export data** and download the zip from the email.
2. Open `claude-hq/index.html` in a browser and click **Import**.
3. Drop the zip (or `conversations.json` + `projects.json`).

Data is parsed and stored in your browser (IndexedDB). Nothing is uploaded. It opens with fictional sample data until you import.
