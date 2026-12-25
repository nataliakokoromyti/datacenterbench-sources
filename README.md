# DatacenterBench

This archive contains **424 public sources on data center operations**. A ticket shows the conversation between the operator and the technician. An incident report explains how a failure unfolded across teams. A manual describes the procedure a technician can follow.

Start with the **[54 hardware tickets with follow-up](index/repair-and-follow-up.md)** for problems with documented repairs. Each entry shows what went wrong, what the team did and what they checked afterward. The links take you to the original discussion.

**Coverage** · 406 sources have local files. The other [18 publications](index/publisher-links.md) have publisher links and checksums. The counts below include both.

## What each folder contains

| Folder | Sources | What you can learn |
| --- | ---: | --- |
| [Tickets](tickets/) | 144 | How Wikimedia staff reported faults, arranged work and confirmed the result. The collection includes [109 hardware tickets](tickets/hardware/), [19 maintenance jobs](tickets/maintenance/), [8 operations requests](tickets/operations/) and [8 incident follow-ups](tickets/incident-follow-up/). |
| [Incidents](incidents/) | 122 | How outages unfolded and when service returned. There are [98 operator reports](incidents/operator-reports/), [21 Google Cloud incidents](incidents/google-cloud/) and [3 alert archives](incidents/archives/). |
| [Manuals and procedures](manuals/) | 51 | [13 NVIDIA references](manuals/nvidia/) cover topics such as GPU diagnostics and servicing a DGX B300. The rest cover [fiber](manuals/fiber/), [cooling](manuals/cooling/), [power](manuals/power/), [colocation rules](manuals/colocation/) and [provider procedures](manuals/provider-procedures/) such as ordering a cross-connect. |
| [Case studies](case-studies/) | 38 | How operators and vendors handled specific jobs. In one [chiller repair](case-studies/vendors/108-ACES-Group-Liebert-Chiller-Fan-Replacement.html), a maintenance inspection found two failed fan motors. The contractor replaced both fans, tested the chiller and put it back into service. |
| [Audits and investigations](audits-and-investigations/) | 25 | What independent reviewers found after a failure. The [Hines power outage investigation](audits-and-investigations/354-US-Department-of-V-Evaluation-of-the-May-2023-Power-Outage-at-the-Hines-I.pdf) examines why restoring systems took about 22 hours and how the recovery plan fell short. |
| [Security](security/) | 24 | [12 physical access records](security/physical-access/), [6 procedures](security/procedures/), [5 equipment disposal cases](security/asset-disposal/) and [one incident report](security/incidents/). An [FDIC audit](security/physical-access/377-U-S-Government-Account-GAO-15-426-FDIC-physical-access-policy-corrective-ac.html) confirms that the agency updated its policy to require periodic access reviews at every data center. |
| [Datasets](datasets/) | 20 | Measurements, logs and links to larger collections. For example, [Purdue’s outage log](datasets/200-Purdue-University-Conte-Downtime-and-Unscheduled-Outage-Logs.csv) records which machine went down and when it came back. It has no field for the cause or repair. |

## What a documented solution looks like

The first two servers below both reported a loss of power supply redundancy. That warning means the server may no longer stay online if one supply fails. Only one of the two jobs required a replacement.

| Original ticket | What the team did | How they checked the result |
| --- | --- | --- |
| [Power supply failure on labsdb1009](https://phabricator.wikimedia.org/T233273) · [saved copy](tickets/hardware/T233273.html) | Operators took the database server out of service. A technician replaced the failed supply. | The logs showed both supplies healthy and in use. Operators returned the server to service. |
| [Power warning on dbproxy1012](https://phabricator.wikimedia.org/T228892) · [saved copy](tickets/hardware/T228892.html) | The status icon disagreed with the indicator lights and detailed readings. A technician reset the server’s management controller. | The warning cleared. The spare supply stayed on the shelf. |
| [Disk errors on db1069](https://phabricator.wikimedia.org/T205253) · [saved copy](tickets/hardware/T205253.html) | A technician replaced the disk in slot 7. The team waited for the disk array to rebuild. | The rebuild finished. The controller reported a healthy array and no bad blocks. |
| [Memory error on ml-serve2002](https://phabricator.wikimedia.org/T389472) · [saved copy](tickets/hardware/T389472.html) | A technician moved the memory modules between slots. The error followed one module, so the technician replaced it. | The server passed its startup test. The operator confirmed the repair. |

The 54 selected tickets are a subset of the 144 tickets in the archive. Some show exactly which part failed. Others confirm only that service returned. For example, [two network links came back after a reboot](tickets/hardware/T245520.html), but the ticket leaves the cause open.

## How records fit together

The [related records guide](index/related-records.md) groups 24 documents into seven sets. Each set covers one outage, machine or maintenance project. During [Wikimedia’s June 2024 storage outage](incidents/operator-reports/296-Wikimedia-Incidents-2024-06-11-WMCS-Ceph.html), the first alert concerned slow storage requests. The team moved traffic away from a faulty network link. Alerts began clearing **before** technicians replaced the optical module. A later ticket records the monitoring change.

A routine work order can also document a complete outcome. In [a request to remove three fiber cables](tickets/operations/T396603.html), the crew used cable IDs to identify unlabeled ports. The operator confirmed removal, reported no downtime and deleted the three connections from the inventory.

## Finding the original files

The [catalog](index/sources.csv) lists one row per source. The [file inventory](index/files.csv) maps 406 sources to **467 distinct files**, including attachments and shared incident feeds. For example, archive ID `223` points to Wikimedia ticket `T205253`, the disk repair above. The [import guide](index/README.md) shows how to join the two tables and open a ticket in Python.

The summaries link back to the published evidence. We removed temporary web tokens from some HTML pages and kept just the three relevant pages of one maintenance PDF. The [import guide](index/README.md#coverage) identifies other editions and partial downloads. If GitHub shows HTML code, open the downloaded file in a browser or follow the publisher link in the catalog.

Some datasets have only a partial download or a repository page. [Five unavailable sources](index/unavailable.csv) are listed separately and excluded from the counts above.

Original material belongs to its respective publishers. See the [source catalog](index/sources.csv), [dataset credits](index/Dataset-credits.txt) and [Zenodo credits](index/Zenodo-credits.txt) for provenance and attribution.
