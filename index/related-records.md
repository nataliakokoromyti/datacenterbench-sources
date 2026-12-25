# How to follow an incident across several records

[Back to the archive](../README.md) · [Hardware repairs](repair-and-follow-up.md)

A monitoring system may open one ticket while a technician records the repair in another. An incident report can explain how the two fit together. The seven groups below link records about the same outage, machine or maintenance project. Read each group from the top. Some projects cover more than one event.

## When a storage alert led to a network repair

On June 11, 2024, Wikimedia received an alert about slow requests in Ceph, its storage system. **The alerts began clearing before the hardware was replaced.** The four sources below explain the difference between restoring service and repairing the faulty part.

| Read in this order | What to look for | Read online |
| --- | --- | --- |
| [1. Initial alert](../tickets/incident-follow-up/T367191.html) (ID 304) | Monitoring reported slow storage operations that could block writes. | [T367191](https://phabricator.wikimedia.org/T367191) |
| [2. Draft incident report](../incidents/operator-reports/296-Wikimedia-Incidents-2024-06-11-WMCS-Ceph.html) (ID 296) | Traffic moved to other links. Alerts started recovering at 15:23. The report places the hardware work between 16:40 and 17:10. | [Wikitech](https://wikitech.wikimedia.org/wiki/Incidents/2024-06-11_WMCS_Ceph) |
| [3. Network repair](../tickets/hardware/T367199.html) (ID 244) | The technician recorded the optical module swap. A network engineer later reported more than an hour without errors on the link. | [T367199](https://phabricator.wikimedia.org/T367199) |
| [4. Monitoring change](../tickets/incident-follow-up/T367336.html) (ID 305) | The follow-up explains why the team needed to see error counts at both ends of the link. | [T367336](https://phabricator.wikimedia.org/T367336) |

**What the evidence supports.** Moving traffic restored service before the physical repair. The repair ticket records an hour without errors, but the technician’s comment and the follow-up name different ends of the link. The thread alone cannot establish which end had the faulty module.

## Database server db1128

Read the outage report first, then compare the hardware investigation with the work to move the databases.

| Archive ID | Saved document | Read online |
| --- | --- | --- |
| 292 | [Incidents/2022-05-26 Database hardware failure](../incidents/operator-reports/292-Wikimedia-Incidents-2022-05-26-Database-hardware-failure.html) | [Wikimedia](https://wikitech.wikimedia.org/wiki/Incidents/2022-05-26_Database_hardware_failure) |
| 236 | [T309286 db1128 host (containing m1 databases) crashed](../tickets/hardware/T309286.html) | [Wikimedia](https://phabricator.wikimedia.org/T309286) |
| 237 | [T309291 db1128 faulty memory](../tickets/hardware/T309291.html) | [Wikimedia](https://phabricator.wikimedia.org/T309291) |
| 300 | [T309296 Failover m1 primary db from db1128 to db1164](../tickets/incident-follow-up/T309296.html) | [Wikimedia](https://phabricator.wikimedia.org/T309296) |
| 301 | [T309303 Move db1128 from m1 (misc) to s1 (mediawiki)](../tickets/incident-follow-up/T309303.html) | [Wikimedia](https://phabricator.wikimedia.org/T309303) |

## Database server db1131

Follow the database failure, the memory check and the switch to another server.

| Archive ID | Saved document | Read online |
| --- | --- | --- |
| 295 | [Incidents/2022-10-15 s6 master failure](../incidents/operator-reports/295-Wikimedia-Incidents-2022-10-15-s6-master-failure.html) | [Wikimedia](https://wikitech.wikimedia.org/wiki/Incidents/2022-10-15_s6_master_failure) |
| 238 | [T320990 s6 master failure](../tickets/hardware/T320990.html) | [Wikimedia](https://phabricator.wikimedia.org/T320990) |
| 239 | [T320994 Check DIMM A6 on db1131](../tickets/hardware/T320994.html) | [Wikimedia](https://phabricator.wikimedia.org/T320994) |
| 303 | [T320879 Switchover s6 master (db1131 -> db1173)](../tickets/incident-follow-up/T320879.html) | [Wikimedia](https://phabricator.wikimedia.org/T320879) |

## Power maintenance in row A

The work order covers new power distribution units. The reports describe separate interruptions in the same row.

| Archive ID | Saved document | Read online |
| --- | --- | --- |
| 302 | [T309957 (Need By:TBD) rack/setup/install row A new PDUs](../tickets/incident-follow-up/T309957.html) | [Wikimedia](https://phabricator.wikimedia.org/T309957) |
| 293 | [Incidents/2022-06-21 asw-a2-codfw accidental power cycle](../incidents/operator-reports/293-Wikimedia-Incidents-2022-06-21-asw-a2-codfw-accidental-power-cyc.html) | [Wikimedia](https://wikitech.wikimedia.org/wiki/Incidents/2022-06-21_asw-a2-codfw_accidental_power_cycle) |
| 294 | [Incidents/2022-06-30 asw-a4-codfw accidental power cycle](../incidents/operator-reports/294-Wikimedia-Incidents-2022-06-30-asw-a4-codfw-accidental-power-cyc.html) | [Wikimedia](https://wikitech.wikimedia.org/wiki/Incidents/2022-06-30_asw-a4-codfw_accidental_power_cycle) |
| 095 | [Incidents/2022-07-12 codfw A5 powercycle](../incidents/operator-reports/095-Wikimedia-Incidents-2022-07-12-codfw-A5-powercycle.html) | [Wikimedia](https://wikitech.wikimedia.org/wiki/Incidents/2022-07-12_codfw_A5_powercycle) |

## Power outage in rack A3

The report describes the power event. The two tickets show how the database and event logging teams responded.

| Archive ID | Saved document | Read online |
| --- | --- | --- |
| 288 | [Incidents/20190115-PDU-fuses-blown](../incidents/operator-reports/288-Wikimedia-Incidents-20190115-PDU-fuses-blown.html) | [Wikimedia](https://wikitech.wikimedia.org/wiki/Incident_documentation/20190115-PDU-fuses-blown) |
| 298 | [T213858 s3 master emergency failover (db1075)](../tickets/incident-follow-up/T213858.html) | [Wikimedia](https://phabricator.wikimedia.org/T213858) |
| 299 | [T215744 Grafana shows zero EventLogging events for around 44 hours around January 15](../tickets/incident-follow-up/T215744.html) | [Wikimedia](https://phabricator.wikimedia.org/T215744) |

## Two power supply alerts in one cabinet

Compare the two server records. A shared location alone cannot establish a common cause.

| Archive ID | Saved document | Read online |
| --- | --- | --- |
| 266 | [T422309 Power Supply - Status - issue on cirrussearch2080:9290](../tickets/hardware/T422309.html) | [Wikimedia](https://phabricator.wikimedia.org/T422309) |
| 267 | [T422310 Power Supply - Status - issue on logstash2036:9290](../tickets/hardware/T422310.html) | [Wikimedia](https://phabricator.wikimedia.org/T422310) |

## Switch replacement in rack C4

Read the incident report alongside the hardware ticket for the switch.

| Archive ID | Saved document | Read online |
| --- | --- | --- |
| 287 | [Incidents/20150324-Eqiad-Rack-C4](../incidents/operator-reports/287-Wikimedia-Incidents-20150324-Eqiad-Rack-C4.html) | [Wikimedia](https://wikitech.wikimedia.org/wiki/Incidents/20150324-Eqiad-Rack-C4) |
| 282 | [T93730 asw-c4-eqiad hardware fault?](../tickets/hardware/T93730.html) | [Wikimedia](https://phabricator.wikimedia.org/T93730) |
