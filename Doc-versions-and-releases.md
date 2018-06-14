When you mark a PR for merge, you must indicate where you want it merged. The table below explains how to choose the correct PR target, based on the Angular version with which the content changes are compatible. It also shows where the output will appear when it is published. 

| Angular version compatibility  | PR target                 | Published release | Typical use | 
| ----- | ------------------------------ | ------------------------- | ----------------- |
| Current and future releases    | PR target: master & patch | stable and next   | fix for an open issue, doc rewrite, doc edit (note: cannot include content about unreleased features) | 
| Future releases only (Beta, RC, next major release) | PR target: master-only    | next    | new feature, changed feature or API | 
| Current release only    | PR target: patch-only     | stable            | rare | 
