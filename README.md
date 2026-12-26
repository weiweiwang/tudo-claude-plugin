# Tudo - AI Task Manager

Connect Tudo for iPhone to Claude to find saved tasks, read task details and notes, create tasks from a work conversation, update selected fields, and mark tasks complete. Review the saved result in the same Tudo task list on your iPhone.

## Try it in Claude

- Find my unfinished tasks about the client demo.
- Create a task called Prepare the project meeting agenda, with a note to collect team updates.
- Mark the task we selected complete.

Select the intended task before changing or completing it. For dates or times, establish your timezone with Claude and check the saved date and time. If a creation result is unknown, search before retrying to avoid duplicate tasks. Each execution of the completion tool updates its completion time. Task deletion is not exposed.

## Connect Tudo

Install the plugin and choose Connect for the Tudo connector. On your iPhone, open Tudo, then Settings → AI Assistant Access, and generate a pairing code. Enter it on the Tudo authorization page, review the requested access and allow access. Do not paste the code into an ordinary chat message. Pairing codes expire after approximately 2 minutes; generate a new one if needed.

This plugin uses the same HTTPS MCP endpoint as the published Tudo connector. It does not run local code, install dependencies or add another service. Its five tools are `query_tasks`, `get_task`, `create_task`, `update_task` and `complete_task`.

## Data and access

The declared Tudo connector processes your requests and returns full saved task fields. These may include task titles, notes, user or device data identifiers, original source content and attachment links. Requested records and saved results are shared with Claude through the authorized connection. The plugin bundle has no separate data store or additional data destinations. The service retains tasks and connection information as described in the privacy policy.

Authorization lasts up to 90 days and can be revoked in Tudo’s AI Assistant Access settings. Revocation stops future access; it does not erase data already shared with Claude or undo saved changes. Saving reminder settings does not confirm that an iPhone notification has been scheduled or delivered. Open Tudo to review the reminder and notification permissions.

Keyword searches cover the most recent 1000 records. Date filters apply to due dates and exclude undated tasks. Archived tasks are excluded and recurring records are not expanded into calendar occurrences.

[Setup guide](https://tudo.blynkai.app/integrations/claude/) · [Privacy policy](https://tudo.blynkai.app/privacy/) · [Terms](https://tudo.blynkai.app/terms/) · [Support](https://tudo.blynkai.app/support/)
