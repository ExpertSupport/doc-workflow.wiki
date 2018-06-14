When you mark a PR for merge, you must indicate where you want it merged. After it's merged, you'll need to verify that it was released to the appropriate public doc versions. 

The table below explains the relationship between Angular releases, PR targets, and published doc versions. It also describes the typical scenarios in which each option is used.  

| Angular release compatibility | 
| Past release | Current release | Future release | PR target                 | Published version | Typical use | 
| ----- | --- | --- | ------------------------------ | ------------------------- | ----------------- |
| no | yes | yes  | PR target: master & patch | stable and next   | fix for an open issue, doc rewrite, doc edit (note: cannot include content about unreleased features) | 
| no | no | yes  | PR target: master-only    | next    | new feature, changed feature or API, includes Beta and RC work | 
| no | yes | no | PR target: patch-only     | stable            | rare | 

<table>
<tr> <th colspan=3>Angular release compatibility</th><th>PR target</th><th>Published version</th><th>Typical use</th></tr>
<tr> <th>Past</th><th>Current</th><th>Future</th><th colspan=3> </th></tr>
<tr> <td>no</td><td>yes</td><td>yes</td><td>PR target: master & patch</td><td>stable and next</td><td>fix for an open issue, doc rewrite, doc edit (note: cannot include content about unreleased features)</td></tr>
<tr> <td>no</td><td>no</td><td>yes</td><td>PR target: master-only</td><td>next</td><td>new feature, changed feature or API, includes Beta and RC work</td></tr>
<tr> <td>no</td><td>yes</td><td>no</td><td>PR target: patch-only</td><td>stable</td><td>rare</td></tr>
</table>

