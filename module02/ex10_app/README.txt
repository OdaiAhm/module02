Magrathea Moving Planner

HOW TO USE IT
Double-click index.html to open it in a browser. No installation or internet connection is needed. The countdown targets 16 January 2027 at 8 am local time, 35 days after 12 December 2026. Type a task and click Add task. Tick or untick its checkbox, or click Delete. The progress bar updates automatically. Tasks are stored using localStorage in the same browser and file location.

WHAT I HAD TO ASK THE AI TO FIX
- The initial version lost keyboard focus when a task was ticked because the list was rebuilt. The AI changed the checkbox handler to restore focus after rendering.
- Automated JavaScript tests with a simulated DOM and storage verified adding, ticking, unticking, deleting, 0/33/67/100% progress, blank input, countdown date and restoring tasks after script reload. The page contains no external dependencies and has responsive CSS. Direct browser navigation was blocked by the test environment, so offline file opening, real browser persistence and visual mobile layout have not been independently confirmed there.
