# Tudo - AI Task Manager

## Your iPhone tasks, in Claude

Turn a conversation into a clear next step with Tudo, the AI task manager for iPhone. Work with the same saved tasks and notes you review on your phone.

## What you can do

- **Find tasks:** Search by keyword, status, or due date.
- **Read details:** Open a task and review its notes.
- **Create tasks:** Save an action item with a note and due date.
- **Update tasks:** Change the title, note, due date, or other supported fields.
- **Complete tasks:** Mark a selected task complete.

## Try asking

- “Find my unfinished tasks about the client proposal and show their notes.”
- “Create a task called ‘Prepare the project meeting agenda’ with a note to collect team updates.”
- “Add ‘Confirm the revised pricing’ to the note on my client proposal task.”
- “Mark the task we selected complete.”

## Connect Tudo

1. Install Tudo on your iPhone.
2. Open Settings → AI Assistant Access and generate a pairing code.
3. Connect Tudo in Claude and enter the code on the authorization page.
4. Review the requested access and choose Allow access.

Pairing codes expire after approximately 2 minutes. Enter the code only on the authorization page, not in an ordinary chat message.

## Access and privacy

The connection can read and modify the Tudo tasks you authorize, including saved source content and attachment links when present. Revoke access at any time in the Tudo app.

Saving reminder settings through this connection does not confirm that an iPhone notification has been scheduled or delivered.

Authorization lasts up to 90 days. Revocation stops future access; it does not erase data already shared with Claude or undo saved changes. Returned task fields may include user or device data identifiers. The plugin bundle has no separate data store or additional data destinations.

## Usage notes

Select the intended task before changing or completing it. For dates or times, establish your timezone with Claude and check the saved date and time. If a creation result is unknown, search before retrying to avoid duplicate tasks. Each execution of the completion tool updates its completion time. Task deletion is not exposed.

Keyword searches cover the most recent 1000 records. Date filters apply to due dates and exclude undated tasks. Archived tasks are excluded and recurring records are not expanded into calendar occurrences.

This plugin uses the same HTTPS MCP endpoint as the published Tudo connector. It does not run local code, install dependencies or add another service. Its five tools are `query_tasks`, `get_task`, `create_task`, `update_task` and `complete_task`.

[Setup guide](https://tudo.blynkai.app/integrations/claude/) · [Privacy policy](https://tudo.blynkai.app/privacy/) · [Terms](https://tudo.blynkai.app/terms/) · [Support](https://tudo.blynkai.app/support/)
