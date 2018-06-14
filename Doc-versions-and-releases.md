When you mark a PR for merge, you must indicate where you want it merged. The table below explains how to choose the correct PR target, based on the Angular version with which the content changes are compatible. It also shows where the output will appear when it is published. 

| Doc work | Angular version compatibility  | PR target                 | Published release |
| ----- | ------------------------------ | ------------------------- | ----------------- |
| issue resolution, doc rewrite, doc edit (no content about unreleased features) | Current and future releases    | PR target: master & patch | stable and next   |
| new feature, changed feature or API | Future releases only 
  (Beta, RC, next major release) | PR target: master-only    | next              |
| special | Current release only (rare)    | PR target: patch-only     | stable            |

General practices:
* If you are addressing an open issue, use `PR target: master & patch`.
* If you are working on a new feature that is not yet released, use PR target `master-only`.
* If you are working on documentation rewrite or edit that does not include any unreleased features, use `PR target: master & patch`