This page documents the unit testing process for this service. It includes both the estimated execution timeline and the detailed test matrix with coverage and statuses.
# Contents
- [Estimated Timeline](#estimated-timeline)
- [Test Matrix](#test-matrix)

## Estimated Timeline
The following chart provides a high-level view of the expected test execution schedule for September 2025. It shows which domains are prioritized (Critical, High, Normal) and the planned testing windows.

```mermaid
gantt
  title Test Execution Timeline (by Domain)
  dateFormat  YYYY-MM-DD
  axisFormat  %d-%b

  section Critical Domains
  Server Account                   :a1, 2025-09-01, 3d
  Device                           :a2, 2025-09-04, 3d
  Vehicle                          :a3, 2025-09-08, 2d

  section High Domains
  Video Evidence                   :b1, 2025-09-10, 5d

  section Normal Domains
  Quota                            :c3, 2025-09-16, 3d
  Video                            :c4, 2025-09-20, 2d
  Incidents                        :c2, 2025-09-22, 3d
  Alarms                           :c1, 2025-09-25, 5d
```
## Test Matrix
The following table provides detailed test coverage for each domain. It tracks the scope (API or Service), priority level, and current execution status. This matrix is updated regularly as testing progresses.

<table width="1200" height="400" display = "inline">
<tr>
  <th width="200">Domain</th>
  <th width="150">Type</th>
  <th>Priority</th>
  <th width="150">Status</th>
</tr>

<tr>
  <td rowspan="2"><b>Server Account</b></td>
  <td>API</td>
  <td><img alt="Critical" src="https://img.shields.io/badge/-Critical-d73a49?style=flat-square" /></td>
  <td>Passed</td>
</tr>
<tr>
  <td>Service</td>
  <td><img alt="Critical" src="https://img.shields.io/badge/-Critical-d73a49?style=flat-square" /></td>
  <td>Passed</td>
</tr>

<tr>
  <td rowspan="2"><b>Device</b></td>
  <td>API</td>
  <td><img alt="Critical" src="https://img.shields.io/badge/-Critical-d73a49?style=flat-square" /></td>
  <td>Passed</td>
</tr>
<tr>
  <td>Service</td>
  <td><img alt="Critical" src="https://img.shields.io/badge/-Critical-d73a49?style=flat-square" /></td>
  <td>Not Started</td>
</tr>

<tr>
  <td rowspan="2"><b>Vehicle</b></td>
  <td>API</td>
  <td><img alt="Critical" src="https://img.shields.io/badge/-Critical-d73a49?style=flat-square" /></td>
  <td>Passed</td>
</tr>
<tr>
  <td>Service</td>
  <td><img alt="Critical" src="https://img.shields.io/badge/-Critical-d73a49?style=flat-square" /></td>
  <td>Not Started</td>
</tr>

<tr>
  <td rowspan="2"><b>Video Evidence</b></td>
  <td>API</td>
  <td><img alt="High" src="https://img.shields.io/badge/-High-fbca04?style=flat-square" /></td>
  <td>Not Started</td>
</tr>
<tr>
  <td>Service</td>
  <td><img alt="High" src="https://img.shields.io/badge/-High-fbca04?style=flat-square" /></td>
  <td>Not Started</td>
</tr>

<tr>
  <td rowspan="2"><b>Alarms</b></td>
  <td>API</td>
  <td><img alt="Normal" src="https://img.shields.io/badge/-Normal-0366d6?style=flat-square" /></td>
  <td>Not Started</td>
</tr>
<tr>
  <td>Service</td>
  <td><img alt="Normal" src="https://img.shields.io/badge/-Normal-0366d6?style=flat-square" /></td>
  <td>Not Started</td>
</tr>

<tr>
  <td rowspan="2"><b>Incidents</b></td>
  <td>API</td>
  <td><img alt="Normal" src="https://img.shields.io/badge/-Normal-0366d6?style=flat-square" /></td>
  <td>Not Started</td>
</tr>
<tr>
  <td>Service</td>
  <td><img alt="Normal" src="https://img.shields.io/badge/-Normal-0366d6?style=flat-square" /></td>
  <td>Not Started</td>
</tr>

<tr>
  <td rowspan="2"><b>Quota</b></td>
  <td>API</td>
  <td><img alt="Normal" src="https://img.shields.io/badge/-Normal-0366d6?style=flat-square" /></td>
  <td>Not Started</td>
</tr>
<tr>
  <td>Service</td>
  <td><img alt="Normal" src="https://img.shields.io/badge/-Normal-0366d6?style=flat-square" /></td>
  <td>Not Started</td>
</tr>

<tr>
  <td rowspan="2"><b>Video</b></td>
  <td>API</td>
  <td><img alt="Normal" src="https://img.shields.io/badge/-Normal-0366d6?style=flat-square" /></td>
  <td>Not Started</td>
</tr>
<tr>
  <td>Service</td>
  <td><img alt="Normal" src="https://img.shields.io/badge/-Normal-0366d6?style=flat-square" /></td>
  <td>Not Started</td>
</tr>
<tr>
  <td rowspan="2"><b>Driver</b></td>
  <td>API</td>
  <td><img alt="Minor" src="https://img.shields.io/badge/-Minor-28a745?style=flat-square" /></td>
  <td>Passed</td>
</tr>
<tr>
  <td>Service</td>
  <td><img alt="Minor" src="https://img.shields.io/badge/-Minor-28a745?style=flat-square" /></td>
  <td>Deferred</td>
</tr>
</table>