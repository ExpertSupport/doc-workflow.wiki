When you mark a PR for merge, you must indicate where you want it merged. After it's merged, you'll need to verify that it was released to the appropriate public doc versions. 

The table below explains the relationship between Angular versions, PR targets, and published doc versions. It also describes the typical scenarios in which each option is used.  

| Past release | Current release | Future release | PR target                 | Published version | Typical use | 
| ----- | --- | --- | ------------------------------ | ------------------------- | ----------------- |
| no | yes | yes  | PR target: master & patch | stable and next   | fix for an open issue, doc rewrite, doc edit (note: cannot include content about unreleased features) | 
| no | no | yes  | PR target: master-only    | next    | new feature, changed feature or API, includes Beta and RC work | 
| no | yes | no | PR target: patch-only     | stable            | rare | 


| Angular release compatibility | PR target                 | Published version | Typical use | 
| ----- | ------------------------------ | ------------------------- | ----------------- |
| Current and future releases    | PR target: master & patch | stable and next   | fix for an open issue, doc rewrite, doc edit (note: cannot include content about unreleased features) | 
| Future releases only (Beta, RC, next major release) | PR target: master-only    | next    | new feature, changed feature or API | 
| Current release only    | PR target: patch-only     | stable            | rare | 
