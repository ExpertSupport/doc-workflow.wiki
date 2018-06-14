When you mark a PR for merge, you must indicate where you want it merged. After it's merged, you'll need to verify that it was released to the appropriate public doc versions. 

The table below explains the relationship between Angular releases, PR targets, and published doc versions. It also describes the typical scenarios in which each option is used.  

<table>
<tr> <th colspan=3>Angular release compatibility</th><th width=150>PR target</th><th colspan=2>Published version</th><th>Typical use</th></tr>
<tr> <th>Past</th><th>Current</th><th>Future</th><th> </td><th>Stable</th><th>Next</th><th></th></tr>
<tr> <td>no</td><td>yes</td><td>yes</td><td>master & patch</td><td>yes</td><td>yes</td><td>fix for an open issue, doc rewrite, doc edit (note: cannot include content about unreleased features)</td></tr>
<tr> <td>no</td><td>no</td><td>yes</td><td>master-only</td><td>no</td><td>yes</td><td>new feature, upcoming changed feature or API, includes Beta and RC work</td></tr>
<tr> <td>no</td><td>yes</td><td>no</td><td>patch-only</td><td>yes</td><td>no</td><td>rare</td></tr>
</table>

As of June 2018:
* master = v7
* patch = v6 and its minor and and patch releases

We do not update documentation for the previous major versions (v5, v4, etc.) unless we are explicitly requested by the Angular management team. 
