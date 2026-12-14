# Subscription Duration, Usage Limits, and Capacity Procurement in AI Services

Replication materials for a study of subscription duration, usage allowances, and capacity procurement under synthetic demand and alternative reset calendars.

Download the version 1.0.0 ZIP from this repository or its Releases page. Extract it and open the README inside the archive for the full program and exhibit index.

| Directory inside the archive | Contents |
|---|---|
| `Benchmark` | Baseline model, synthetic parameter inputs, and benchmark results |
| `C01`, `R12.1`, `R12.4`, `W09` | Programs, frozen tables, and diagnostics for the four operating examples |
| `R02`, `R03`, `R12.3`, `replay` | Certificate implementations, frozen bounds, and replay logs |
| `Additional`, `environments` | Additional results, verification scripts, and dependency specifications |

From the extracted directory, run `python check_package.py` with Python 3.12 and assertions enabled. That command verifies SHA-256, parses Python source, and checks archived certificate records and the four example anchors. See the enclosed README for the pinned environments and paths to the individual certificates and figure data.

The release check passed on Python 3.12.3. The E.4, Q3, and E.9 replays matched their archived logs. The complete numerical runs and larger certification searches were outside the release check.

ZIP SHA-256: `614e969499fcb178a1d24bc187750726bbb26b2cbdd65768d9cd4320c9b1445f`.

For citation, use the study title, *replication materials*, version 1.0.0, and the tagged release URL. No additional reuse license is granted. Dependencies have their own licenses.

