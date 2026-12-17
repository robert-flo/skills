---
"mattpocock-skills": patch
---

`code-review` sub-agents now review only what they are handed: the diff, the commit list, the spec and its acceptance criteria. They no longer explore the repo, except for a targeted line range of a file in the diff, and the Standards sub-agent gets the repo's standards as a checklist instead of searching for them.
