# NeoDesk-Wazuh Integration

## Table of Contents

* [Introduction](#introduction)
* [Prerequisites](#prerequisites)
* [Installation and Configuration](#installation-and-configuration)
    * [Installing NeoDesk](#installing-neodesk)
    * [Initial NeoDesk Configuration](#initial-neodesk-configuration)
    * [Installing Wazuh (if applicable)](#installing-wazuh-if-applicable)
    * [Initial Wazuh Configuration (if applicable)](#initial-wazuh-configuration-if-applicable)
    * [Using the Integration Files](#using-the-integration-files)
* [Integration Steps](#integration-steps)
* [Integration Testing](#integration-testing)
* [Rules](#rules)
* [Sources](#sources)
* [Provenance and Maintenance](#provenance-and-maintenance)

---

### Introduction

NeoDesk is open-source remote support software: a self-hosted server with a
web console, and an app on Windows, macOS and Linux devices for remote
sessions, file transfers and fleet tasks.

This folder has the rules, decoders and CDB lists for the events NeoDesk
sends to Wazuh 4.x, and five dashboards. Every NeoDesk event (a remote
session, a sign-in, a changed role, an audit log entry, a device report)
raises a rule of its own with a level, groups, compliance tags (PCI DSS,
GDPR, HIPAA, NIST 800-53, TSC) and, where it looks like an attack, a MITRE
ATT&CK technique. Correlation rules raise their own alert when several
events together look like an attack: failed sign-ins followed by one that
works, many devices deleted in a short time, a session outside working
hours. Endpoint rules join the NeoDesk app's device audit file with Wazuh's
own Windows and Linux rules on the same agent, for example an administrator
added on a device soon after a remote session was let in there.

This is content pack version 29. Rule ids 117000 to 117999.

---

### Prerequisites

* Wazuh manager 4.10.0 or later, below 5.0.0. Tested with 4.14.11 and 4.10.5.
* A NeoDesk server of version 4.0 or later, with events to Wazuh switched on.
* For the endpoint rules: a Wazuh agent on the devices that reads the NeoDesk
  app's device audit file, and for the rules on Wazuh's own rules the Windows
  Security, System, Defender and Firewall channels or the Linux authentication log.
* The rule ids 117000 to 117999 free on the manager. Where they are taken, NeoDesk
  exports the same files at another base: `neodesk-server wazuh pack export --base 101000 --out DIR`.

---

### Installation and Configuration

#### Installing NeoDesk

See NeoDesk's documentation: <https://docs.neode.sk/getting-started/>.

#### Initial NeoDesk Configuration

NeoDesk sends each event as one line of JSON that starts with
`{"integration":"neodesk","neodesk":{...}}`; Wazuh shows the fields under
`data.neodesk.*`. Connect NeoDesk to Wazuh and switch the events on, in the
console or with NeoDesk's command line:

```sh
neodesk wazuh events-update <connection> -F enabled=true
```

NeoDesk can send the events three ways, and the rules work with each:

* A file a Wazuh agent reads (the default): NeoDesk appends the lines to
  `wazuh/neodesk.json` in its data folder.
* Wazuh's API (`POST /events`).
* The manager's syslog receiver, with the program name `neodesk`. Wazuh's own
  JSON decoder doesn't take such a line, so this folder brings a decoder for it.

The pages on Wazuh in NeoDesk's documentation (<https://docs.neode.sk/operations/wazuh/>)
and the README of the pack (<https://github.com/neodeskapp/neodesk/blob/main/contrib/wazuh/README.md>) have the details.

#### Installing Wazuh (if applicable)

A standard Wazuh installation: <https://documentation.wazuh.com/current/installation-guide/index.html>.

#### Initial Wazuh Configuration (if applicable)

For the file, add this block inside `<ossec_config>` on the agent of the
NeoDesk server's host, with the path NeoDesk shows for the target:

```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/lib/neodesk/wazuh/neodesk.json</location>
  <only-future-events>no</only-future-events>
</localfile>
```

For syslog, the manager needs a `<remote>` block with `<connection>syslog</connection>`
that allows the NeoDesk server's address.

For the endpoint rules, add the device audit file on each device's agent
(`log_format` `json`): `/var/lib/neodesk-audit/device-audit.json` on Linux,
`C:\Program Files\NeoDesk Audit\device-audit.json` on Windows and
`/Library/Logs/NeoDesk Audit/device-audit.json` on macOS. The device rules
take a line only from these paths.

#### Using the Integration Files

| File | Goes to |
|---|---|
| `ruleset/decoders/0005-neodesk_device_decoders.xml` | `/var/ossec/etc/decoders/` |
| `ruleset/decoders/0011-neodesk_decoders.xml` | `/var/ossec/etc/decoders/` |
| `ruleset/rules/0011-neodesk_rules.xml` | `/var/ossec/etc/rules/` |
| `ruleset/rules/0012-neodesk_correlation.xml` | `/var/ossec/etc/rules/` |
| `ruleset/rules/1000-neodesk_endpoint.xml` | `/var/ossec/etc/rules/` |
| `ruleset/lists/neodesk-*` | `/var/ossec/etc/lists/`, declared in `ossec.conf` |
| `dashboards/neodesk-dashboards.ndjson` | Dashboard Management → Saved objects → Import |
| `neodesk.ini`, `neodesk_correlation.ini`, `sample_logs.txt` | Tests, stay here |

The numbers in front of the file names set the load order: the rules load
after Wazuh's rule templates and before `local_rules.xml`, the endpoint rules
after Wazuh's last rule file, and the device decoder before Wazuh's JSON
decoder. Keep the names.

On the manager, as root, from this folder:

```sh
sudo install -m 0660 -o wazuh -g wazuh ruleset/decoders/*.xml /var/ossec/etc/decoders/
sudo install -m 0660 -o wazuh -g wazuh ruleset/rules/*.xml /var/ossec/etc/rules/
for f in ruleset/lists/neodesk-*; do
    [ -e "/var/ossec/etc/lists/${f##*/}" ] || sudo install -m 0660 -o wazuh -g wazuh "$f" /var/ossec/etc/lists/
done
```

A list that is already there keeps its entries. Declare the lists inside the
existing `<ruleset>` section of `/var/ossec/etc/ossec.conf`; Wazuh reads only
declared lists:

```xml
<list>etc/lists/neodesk-servers</list>
<list>etc/lists/neodesk-critical-devices</list>
<list>etc/lists/neodesk-operators</list>
<list>etc/lists/neodesk-device-agents</list>
<list>etc/lists/neodesk-work-hours</list>
```

Then check the configuration and restart the manager:

```sh
sudo /var/ossec/bin/wazuh-analysisd -t
sudo systemctl restart wazuh-manager
```

On a cluster, install on the master, which copies the files to the workers,
and declare the lists in each worker's `ossec.conf`.

NeoDesk can also install and update these files itself through Wazuh's API,
and `install.sh` in NeoDesk's repository does it on the manager with a
check of every test event and a rollback when one fails: <https://github.com/neodeskapp/neodesk/tree/main/contrib/wazuh>.

The dashboards (NeoDesk overview, remote sessions, sign-ins and accounts,
administration and fleet, security events) use the existing `wazuh-alerts-*`
index pattern. Import `dashboards/neodesk-dashboards.ndjson` after the first
NeoDesk event reached Wazuh, under **Dashboard Management → Saved objects →
Import**, with overwrite for updates.

---

### Integration Steps

1. Install the files above and restart the manager.
2. Connect NeoDesk to Wazuh and switch the events on.
3. Point the agent on the NeoDesk server's host at NeoDesk's file (or use the API or syslog).
4. For the endpoint rules, add the device audit file on the devices' agents.
5. Fill the lists you use, then restart the manager.

The lists ship with one placeholder line each (`_neodesk_none:no entries yet`),
which never matches, so the rules that use a list stay quiet until it has
entries. Once NeoDesk is connected to Wazuh it keeps them in sync through
Wazuh's API. By hand: one line per entry, the key, a colon and the value;
a key with a colon (an IPv6 address) goes in double quotes.

| List | Key | Value | What it is for |
|---|---|---|---|
| `neodesk-servers` | host name or address of a NeoDesk server or relay (IPv6 in double quotes) | server or relay | The NeoDesk servers and relays of this installation, for the endpoint rules of the device audit file. |
| `neodesk-critical-devices` | NeoDesk device id | device name, for people reading the list | Devices whose remote sessions always raise an alert. |
| `neodesk-operators` | NeoDesk account id | user name, for people reading the list | Accounts that already started fleet tasks; a large task by an account not in it raises an alert. |
| `neodesk-device-agents` | Wazuh agent id | NeoDesk device id | Which Wazuh agent runs on which NeoDesk device. |
| `neodesk-work-hours` | NeoDesk device id | device name, for people reading the list | Devices that are used only in working hours; a session outside them raises an alert. |

The rules that look for a missing entry in `neodesk-servers` and `neodesk-operators` stay quiet until the list
also holds the line `neodesk:maintained`, which says someone keeps it.

A session started on a device, as NeoDesk sends it:

```json
{"integration":"neodesk","neodesk":{"schema":1,"event":{"type":"session.started","category":"session","action":"session_started"}}}
```

---

### Integration Testing

Paste an event into `wazuh-logtest` on the manager:

```sh
echo '{"integration":"neodesk","neodesk":{"schema":1,"event":{"type":"session.started","category":"session","action":"session_started"}}}' | sudo /var/ossec/bin/wazuh-logtest
```

The end of the output names the rule:

```
**Phase 3: Completed filtering (rules).
	id: '117063'
	level: '3'
	description: 'NeoDesk: Remote session started'
```

`neodesk.ini` has 501 cases, one per rule of an event type or audit action, and
`neodesk_correlation.ini` 17 tests of the correlation rules, each a sequence of
events in one logtest session. `sample_logs.txt` has the events of `neodesk.ini`,
one per line. On 4.14.11 and 4.10.5, with the files installed as above, every case raises
its rule at its level with its decoder, and `wazuh-analysisd -t` passes;
NeoDesk's CI checks that for every change to the pack, as well as the tests
that need list entries, an agent's events or Wazuh's own rules, and the
delivery through a file, the API and syslog.

Rules without a test in this folder, because a single logtest session can't
raise them: 117904, 117905, 117906, 117908, 117909, 117910, 117911, 117912, 117913, 117914, 117915, 117916 and 117917.

Wazuh 4.10 has no rule 2946. There `wazuh-analysisd -t` warns (7617, 7619) that it
leaves out 117911, which hangs on it; the other rules load.

---

### Rules

| Id | Level | Description | MITRE |
|---|---|---|---|
| 117000 | 0 | NeoDesk events |  |
| 117001 | 0 | NeoDesk remote sessions |  |
| 117002 | 0 | NeoDesk sign-ins |  |
| 117003 | 0 | NeoDesk administration |  |
| 117004 | 0 | NeoDesk fleet tasks |  |
| 117005 | 0 | NeoDesk devices |  |
| 117006 | 0 | NeoDesk security detections |  |
| 117007 | 0 | NeoDesk responses |  |
| 117008 | 0 | NeoDesk alerts |  |
| 117009 | 0 | NeoDesk support |  |
| 117010 | 0 | NeoDesk integration events |  |
| 117050 | 5 | NeoDesk: Alert raised |  |
| 117051 | 3 | NeoDesk: Alert acknowledged |  |
| 117052 | 3 | NeoDesk: Device came online |  |
| 117053 | 3 | NeoDesk: Device went offline |  |
| 117054 | 5 | NeoDesk: Device deleted |  |
| 117055 | 5 | NeoDesk: Device ID changed |  |
| 117056 | 5 | NeoDesk: Device asked to join |  |
| 117057 | 3 | NeoDesk: Help request opened |  |
| 117058 | 3 | NeoDesk: Help request closed |  |
| 117059 | 3 | NeoDesk: Ticket created |  |
| 117060 | 3 | NeoDesk: Ticket changed |  |
| 117061 | 3 | NeoDesk: Ticket commented |  |
| 117062 | 3 | NeoDesk: Ticket closed |  |
| 117063 | 3 | NeoDesk: Remote session started |  |
| 117064 | 3 | NeoDesk: Remote session ended |  |
| 117065 | 3 | NeoDesk: Quick support feedback given |  |
| 117066 | 3 | NeoDesk: Chat waiting for an answer |  |
| 117067 | 5 | NeoDesk: Workflow raised an alert |  |
| 117068 | 3 | NeoDesk: Workflow sent a message |  |
| 117069 | 3 | NeoDesk: Audit log entry |  |
| 117070 | 3 | NeoDesk: Signed in |  |
| 117071 | 5 | NeoDesk: Sign-in failed |  |
| 117072 | 10 | NeoDesk: Sign-in blocked: account or address locked | T1110 |
| 117073 | 10 | NeoDesk: Locked out after failed sign-ins | T1110 |
| 117074 | 3 | NeoDesk: Sign-in waiting for the second factor |  |
| 117075 | 5 | NeoDesk: Second factor of a sign-in wrong |  |
| 117076 | 3 | NeoDesk: Alerts recorded in quiet hours |  |
| 117077 | 3 | NeoDesk: Maintenance window started |  |
| 117078 | 3 | NeoDesk: Maintenance window ended |  |
| 117079 | 3 | NeoDesk: Test delivery of an integration |  |
| 117080 | 3 | NeoDesk: Files transferred in a remote session, as the device reported |  |
| 117081 | 7 | NeoDesk: The device raised an alarm in a remote session |  |
| 117082 | 5 | NeoDesk: The server refused a remote session request |  |
| 117083 | 5 | NeoDesk: A fleet task started on devices |  |
| 117084 | 3 | NeoDesk: A fleet task's run ended on a device |  |
| 117085 | 5 | NeoDesk: A blocked address or device ID tried to register |  |
| 117086 | 7 | NeoDesk: A banned device tried to register |  |
| 117087 | 8 | NeoDesk: A device's key or uuid didn't match what it registered with |  |
| 117088 | 5 | NeoDesk: Registrations of an address went past the limit |  |
| 117089 | 5 | NeoDesk: The relay refused a connection |  |
| 117090 | 5 | NeoDesk: A device joined without an admin's approval |  |
| 117091 | 3 | NeoDesk: A join request has waited longer than an hour |  |
| 117092 | 7 | NeoDesk: Device tokens refused again and again from one address |  |
| 117093 | 3 | NeoDesk: NeoDesk event delivery heartbeat |  |
| 117094 | 3 | NeoDesk: Device audit file: incoming session started |  |
| 117095 | 3 | NeoDesk: Device audit file: incoming session ended |  |
| 117096 | 5 | NeoDesk: Device audit file: incoming session refused |  |
| 117097 | 3 | NeoDesk: Device audit file: files transferred in a session |  |
| 117098 | 3 | NeoDesk: Device audit file: terminal opened |  |
| 117099 | 3 | NeoDesk: Device audit file: terminal closed |  |
| 117100 | 5 | NeoDesk: Device audit file: a caller asked for administrator rights |  |
| 117101 | 7 | NeoDesk: Device audit file: unattended access or the permanent password changed |  |
| 117102 | 7 | NeoDesk: Device audit file: the ID, relay or API server of the device changed |  |
| 117103 | 7 | NeoDesk: Device audit file: switched on or off, or file names switched |  |
| 117104 | 3 | NeoDesk: Device audit file: NeoDesk service started |  |
| 117105 | 3 | NeoDesk: Device audit file: NeoDesk service stopped |  |
| 117106 | 8 | NeoDesk: Device audit file: an administrator released a block of sessions or an isolation | T1562 |
| 117107 | 5 | NeoDesk: Device audit file: events could not be written |  |
| 117200 | 7 | NeoDesk: Two-factor sign-in turned off (written by older versions) |  |
| 117201 | 3 | NeoDesk: Two-factor sign-in turned on (written by older versions) |  |
| 117202 | 3 | NeoDesk: Signed in (written by older versions) |  |
| 117203 | 6 | NeoDesk: Access policy deleted |  |
| 117204 | 6 | NeoDesk: Access policy changed |  |
| 117205 | 3 | NeoDesk: Address book created |  |
| 117206 | 3 | NeoDesk: Address book deleted |  |
| 117207 | 5 | NeoDesk: Address book members changed |  |
| 117208 | 5 | NeoDesk: Address book owner changed |  |
| 117209 | 3 | NeoDesk: Address book changed |  |
| 117211 | 7 | NeoDesk: Configuration file access refused |  |
| 117212 | 5 | NeoDesk: Restart for advanced settings |  |
| 117213 | 7 | NeoDesk: Advanced settings saved |  |
| 117214 | 3 | NeoDesk: Alert acknowledged |  |
| 117215 | 3 | NeoDesk: Alert rule changed |  |
| 117216 | 3 | NeoDesk: Alert rule channels changed |  |
| 117217 | 3 | NeoDesk: Alert rule created |  |
| 117218 | 4 | NeoDesk: Alert rule deleted |  |
| 117219 | 4 | NeoDesk: Alert rule muted for a device |  |
| 117220 | 4 | NeoDesk: Alert rule paused |  |
| 117221 | 3 | NeoDesk: Quiet hours of an alert rule removed |  |
| 117222 | 3 | NeoDesk: Quiet hours of an alert rule set |  |
| 117223 | 3 | NeoDesk: Alert rule resumed |  |
| 117224 | 3 | NeoDesk: Alert rule turned itself back on |  |
| 117225 | 3 | NeoDesk: Alert rule unmuted itself for a device |  |
| 117226 | 3 | NeoDesk: Alert rule unmuted for a device |  |
| 117227 | 10 | NeoDesk: Client sign-in from a banned device |  |
| 117228 | 10 | NeoDesk: Client sign-in blocked: account or address locked | T1110 |
| 117229 | 5 | NeoDesk: Client sign-in failed |  |
| 117230 | 3 | NeoDesk: Client signed in |  |
| 117231 | 8 | NeoDesk: Client signed in with two-factor sign-in switched off on the server |  |
| 117232 | 3 | NeoDesk: Client sign-in needs two-factor code |  |
| 117233 | 3 | NeoDesk: Client signed out |  |
| 117234 | 5 | NeoDesk: Client two-factor code wrong |  |
| 117235 | 7 | NeoDesk: API token created |  |
| 117236 | 5 | NeoDesk: API token deleted |  |
| 117237 | 3 | NeoDesk: API token expired |  |
| 117238 | 6 | NeoDesk: API token refused |  |
| 117239 | 5 | NeoDesk: API token revoked |  |
| 117240 | 5 | NeoDesk: Change made with an API token |  |
| 117243 | 5 | NeoDesk: Audit log exported |  |
| 117244 | 7 | NeoDesk: Audit retention changed |  |
| 117245 | 3 | NeoDesk: Audit log chain checked |  |
| 117248 | 3 | NeoDesk: Availability history setting changed |  |
| 117249 | 4 | NeoDesk: Backup created |  |
| 117250 | 5 | NeoDesk: Backup deleted |  |
| 117251 | 5 | NeoDesk: Old backups removed |  |
| 117252 | 8 | NeoDesk: Backup restored |  |
| 117253 | 5 | NeoDesk: Backup retention changed |  |
| 117254 | 3 | NeoDesk: Billing clock settings changed |  |
| 117258 | 3 | NeoDesk: Background image deleted |  |
| 117259 | 3 | NeoDesk: Background image uploaded |  |
| 117260 | 3 | NeoDesk: Appearance imported |  |
| 117261 | 3 | NeoDesk: Logo uploaded |  |
| 117262 | 3 | NeoDesk: Appearance profile applied |  |
| 117263 | 3 | NeoDesk: Appearance profile created |  |
| 117264 | 3 | NeoDesk: Appearance profile deleted |  |
| 117265 | 3 | NeoDesk: Appearance profile changed |  |
| 117266 | 3 | NeoDesk: Appearance reset |  |
| 117267 | 3 | NeoDesk: Appearance changed |  |
| 117290 | 3 | NeoDesk: Chat conversation assigned |  |
| 117291 | 3 | NeoDesk: Chat conversation closed |  |
| 117293 | 3 | NeoDesk: Chat message deleted |  |
| 117294 | 3 | NeoDesk: Chat message edited |  |
| 117295 | 3 | NeoDesk: Chat conversation reopened |  |
| 117296 | 3 | NeoDesk: Chat settings changed |  |
| 117297 | 3 | NeoDesk: Chat team created |  |
| 117298 | 3 | NeoDesk: Chat team deleted |  |
| 117299 | 3 | NeoDesk: Chat team changed |  |
| 117300 | 6 | NeoDesk: Client session settings changed |  |
| 117301 | 3 | NeoDesk: Device clipboard set |  |
| 117303 | 3 | NeoDesk: Billing email settings changed |  |
| 117304 | 3 | NeoDesk: Automatic import of NeoDesk Companion releases paused |  |
| 117305 | 3 | NeoDesk: Automatic import of NeoDesk Companion releases resumed |  |
| 117306 | 3 | NeoDesk: Embedded NeoDesk Companion builds queued |  |
| 117308 | 3 | NeoDesk: Connection to a device ended |  |
| 117309 | 3 | NeoDesk: Connection to a device started |  |
| 117313 | 7 | NeoDesk: Connection mode changed |  |
| 117314 | 5 | NeoDesk: Restart for the connection mode |  |
| 117315 | 7 | NeoDesk: Allowed networks changed |  |
| 117316 | 8 | NeoDesk: Allowed networks cleared on the server |  |
| 117317 | 5 | NeoDesk: NeoDesk Desktop sign-in approved in the console |  |
| 117318 | 5 | NeoDesk: NeoDesk Desktop sign-in denied in the console |  |
| 117319 | 7 | NeoDesk: Sessions per account changed |  |
| 117320 | 3 | NeoDesk: Shared dashboards published |  |
| 117321 | 3 | NeoDesk: Device renamed |  |
| 117323 | 5 | NeoDesk: Device banned (written by older versions) |  |
| 117324 | 5 | NeoDesk: Device banned |  |
| 117325 | 6 | NeoDesk: Device connection mode changed |  |
| 117326 | 5 | NeoDesk: Device deleted (written by older versions) |  |
| 117327 | 5 | NeoDesk: Device deleted |  |
| 117328 | 5 | NeoDesk: Device enrolled |  |
| 117329 | 3 | NeoDesk: Device field changed |  |
| 117330 | 3 | NeoDesk: Device field created |  |
| 117331 | 3 | NeoDesk: Device field deleted |  |
| 117332 | 3 | NeoDesk: Device field presets changed |  |
| 117333 | 3 | NeoDesk: Device field value changed |  |
| 117334 | 3 | NeoDesk: Device fields reordered |  |
| 117335 | 6 | NeoDesk: Device group deleted |  |
| 117336 | 5 | NeoDesk: Device groups changed |  |
| 117337 | 5 | NeoDesk: Device group saved |  |
| 117338 | 5 | NeoDesk: Device ID changed |  |
| 117339 | 5 | NeoDesk: New device key approved |  |
| 117341 | 6 | NeoDesk: Device took the device password |  |
| 117342 | 6 | NeoDesk: Device passwords set for many devices |  |
| 117343 | 6 | NeoDesk: Device password changed at the device |  |
| 117344 | 5 | NeoDesk: Device removed the device password |  |
| 117345 | 6 | NeoDesk: Device password generated |  |
| 117346 | 4 | NeoDesk: Device did not take the device password |  |
| 117347 | 6 | NeoDesk: Device password policy changed |  |
| 117348 | 5 | NeoDesk: Device password action refused |  |
| 117349 | 6 | NeoDesk: Device password removed |  |
| 117350 | 6 | NeoDesk: Device password changed by policy |  |
| 117351 | 6 | NeoDesk: Device password set |  |
| 117352 | 6 | NeoDesk: Device password shown |  |
| 117353 | 5 | NeoDesk: Device password used to connect |  |
| 117356 | 5 | NeoDesk: Device restored |  |
| 117357 | 5 | NeoDesk: Device revoked |  |
| 117358 | 6 | NeoDesk: Default device visibility changed |  |
| 117359 | 3 | NeoDesk: Device site changed |  |
| 117360 | 5 | NeoDesk: Tag deleted |  |
| 117361 | 3 | NeoDesk: Tag renamed |  |
| 117362 | 3 | NeoDesk: Device tags changed |  |
| 117363 | 5 | NeoDesk: Device token issued |  |
| 117364 | 5 | NeoDesk: Device unbanned (written by older versions) |  |
| 117365 | 5 | NeoDesk: Device unbanned |  |
| 117366 | 5 | NeoDesk: Device unblocked |  |
| 117367 | 3 | NeoDesk: Device changed |  |
| 117368 | 5 | NeoDesk: Devices deleted |  |
| 117369 | 3 | NeoDesk: Devices moved |  |
| 117371 | 3 | NeoDesk: Email address change cancelled |  |
| 117372 | 3 | NeoDesk: Email address change asked for |  |
| 117373 | 5 | NeoDesk: Email address changed |  |
| 117374 | 5 | NeoDesk: Enrollment approved |  |
| 117377 | 3 | NeoDesk: Enrollment rejected |  |
| 117378 | 5 | NeoDesk: Enrollment rejection cleared |  |
| 117379 | 6 | NeoDesk: Enrollment settings changed |  |
| 117380 | 3 | NeoDesk: File deleted on device |  |
| 117381 | 3 | NeoDesk: Folder created on device |  |
| 117382 | 3 | NeoDesk: File renamed on device |  |
| 117383 | 3 | NeoDesk: File written on device |  |
| 117393 | 3 | NeoDesk: Folder created (written by older versions) |  |
| 117394 | 3 | NeoDesk: Folder created |  |
| 117395 | 3 | NeoDesk: Folder deleted |  |
| 117396 | 3 | NeoDesk: Folder site changed |  |
| 117397 | 3 | NeoDesk: Folder changed |  |
| 117398 | 3 | NeoDesk: Font deleted |  |
| 117399 | 3 | NeoDesk: Font downloaded |  |
| 117400 | 3 | NeoDesk: Font uploaded |  |
| 117401 | 6 | NeoDesk: NeoDesk Companion release activated |  |
| 117402 | 5 | NeoDesk: NeoDesk Companion release imported |  |
| 117405 | 3 | NeoDesk: File session ended |  |
| 117406 | 3 | NeoDesk: File session started |  |
| 117407 | 3 | NeoDesk: Help requested from a device |  |
| 117408 | 3 | NeoDesk: Help request accepted |  |
| 117409 | 3 | NeoDesk: Help request accepted |  |
| 117411 | 3 | NeoDesk: Help request resolved |  |
| 117412 | 3 | NeoDesk: Help request resolved |  |
| 117414 | 3 | NeoDesk: Viewing as another account ended by the server |  |
| 117415 | 7 | NeoDesk: Viewing as another account made longer |  |
| 117416 | 5 | NeoDesk: Request while viewing as another account |  |
| 117417 | 6 | NeoDesk: Notice mail for viewing as another account changed |  |
| 117418 | 7 | NeoDesk: Viewed NeoDesk as another account |  |
| 117419 | 3 | NeoDesk: Stopped viewing as another account |  |
| 117420 | 6 | NeoDesk: Inactive accounts rule changed |  |
| 117421 | 5 | NeoDesk: Integration changed |  |
| 117422 | 5 | NeoDesk: Integration created |  |
| 117423 | 6 | NeoDesk: Integration deleted |  |
| 117424 | 6 | NeoDesk: Integration turned off |  |
| 117425 | 5 | NeoDesk: Integration turned on |  |
| 117426 | 5 | NeoDesk: Integration delivery sent again |  |
| 117427 | 5 | NeoDesk: Integration secret renewed |  |
| 117428 | 3 | NeoDesk: Integration tested |  |
| 117429 | 5 | NeoDesk: Invitation created |  |
| 117430 | 5 | NeoDesk: Invitation used |  |
| 117431 | 5 | NeoDesk: Invitation revoked |  |
| 117434 | 7 | NeoDesk: Oldest key exchange changed |  |
| 117435 | 3 | NeoDesk: Language deleted |  |
| 117436 | 3 | NeoDesk: Language uploaded |  |
| 117437 | 7 | NeoDesk: LDAP settings changed |  |
| 117438 | 3 | NeoDesk: Signed in |  |
| 117439 | 10 | NeoDesk: Sign-in blocked: account or address locked | T1110 |
| 117440 | 5 | NeoDesk: Sign-in failed |  |
| 117441 | 10 | NeoDesk: Locked out after failed sign-ins | T1110 |
| 117442 | 5 | NeoDesk: Sign-in refused: network not allowed |  |
| 117443 | 3 | NeoDesk: Sign-in waiting for the second factor |  |
| 117444 | 3 | NeoDesk: Signed out |  |
| 117445 | 3 | NeoDesk: Mail sender and footer changed |  |
| 117446 | 5 | NeoDesk: Tickets by email: mailbox changed |  |
| 117447 | 5 | NeoDesk: Tickets by email: mailbox added |  |
| 117448 | 3 | NeoDesk: Tickets by email: mailbox deleted |  |
| 117449 | 3 | NeoDesk: Tickets by email: mailbox turned off |  |
| 117450 | 3 | NeoDesk: Tickets by email: mailbox turned on |  |
| 117451 | 3 | NeoDesk: Tickets by email: mailbox read on request |  |
| 117452 | 3 | NeoDesk: Tickets by email: connection tested |  |
| 117453 | 3 | NeoDesk: Sample mail sent to own address |  |
| 117454 | 3 | NeoDesk: Notification mails turned on again for an address |  |
| 117455 | 3 | NeoDesk: Maintenance window changed |  |
| 117456 | 3 | NeoDesk: Maintenance window created |  |
| 117457 | 3 | NeoDesk: Maintenance window deleted |  |
| 117458 | 3 | NeoDesk: Maintenance window ended |  |
| 117459 | 3 | NeoDesk: Maintenance window ended early |  |
| 117460 | 3 | NeoDesk: Maintenance window extended |  |
| 117461 | 3 | NeoDesk: Maintenance window started |  |
| 117462 | 6 | NeoDesk: Managed settings saved |  |
| 117463 | 7 | NeoDesk: OIDC settings changed |  |
| 117467 | 10 | NeoDesk: Join refused: no proof of the computer's key |  |
| 117468 | 3 | NeoDesk: Onboarding email sent |  |
| 117469 | 3 | NeoDesk: Operator signed in |  |
| 117470 | 5 | NeoDesk: Organization account changed |  |
| 117471 | 5 | NeoDesk: Organization account created |  |
| 117472 | 5 | NeoDesk: Organization account deleted |  |
| 117473 | 5 | NeoDesk: Organization address book saved |  |
| 117474 | 3 | NeoDesk: Organization saved |  |
| 117475 | 5 | NeoDesk: Organization created |  |
| 117476 | 5 | NeoDesk: Organization deleted |  |
| 117477 | 5 | NeoDesk: Device added to organization |  |
| 117478 | 5 | NeoDesk: Device removed from organization |  |
| 117479 | 5 | NeoDesk: Organization invitation created |  |
| 117480 | 5 | NeoDesk: Organization invitation used |  |
| 117481 | 3 | NeoDesk: Organization invitation revoked |  |
| 117486 | 3 | NeoDesk: Organization setting saved |  |
| 117487 | 5 | NeoDesk: Account added to organization |  |
| 117488 | 5 | NeoDesk: Account removed from organization |  |
| 117489 | 5 | NeoDesk: Pairing code created |  |
| 117491 | 5 | NeoDesk: Pairing code revoked |  |
| 117492 | 5 | NeoDesk: Passkey added |  |
| 117493 | 7 | NeoDesk: Passkey settings changed |  |
| 117494 | 5 | NeoDesk: Passkey removed |  |
| 117495 | 6 | NeoDesk: Passkeys removed by an admin |  |
| 117496 | 3 | NeoDesk: Passkey renamed |  |
| 117497 | 3 | NeoDesk: Password changed (written by older versions) |  |
| 117498 | 5 | NeoDesk: New password required at next sign-in |  |
| 117499 | 5 | NeoDesk: New password no longer required |  |
| 117500 | 3 | NeoDesk: Password changed |  |
| 117501 | 7 | NeoDesk: Password reset |  |
| 117502 | 5 | NeoDesk: Password set from a reset link |  |
| 117503 | 3 | NeoDesk: Password reset link cancelled |  |
| 117504 | 5 | NeoDesk: Password reset link sent |  |
| 117505 | 5 | NeoDesk: Password sign-in turned off for everyone |  |
| 117506 | 7 | NeoDesk: Password sign-in turned back on for everyone |  |
| 117516 | 6 | NeoDesk: Personal data exported |  |
| 117517 | 3 | NeoDesk: Profile changed |  |
| 117518 | 6 | NeoDesk: Public client endpoints changed |  |
| 117519 | 5 | NeoDesk: Quick support session allowed on the computer |  |
| 117520 | 3 | NeoDesk: Quick support caller confirmed |  |
| 117521 | 5 | NeoDesk: Quick support caller not confirmed |  |
| 117522 | 3 | NeoDesk: Quick support created |  |
| 117523 | 3 | NeoDesk: Quick support session declined on the computer |  |
| 117524 | 3 | NeoDesk: Quick support device connected |  |
| 117526 | 3 | NeoDesk: Quick support ended |  |
| 117527 | 3 | NeoDesk: Quick support feedback form changed |  |
| 117528 | 3 | NeoDesk: Quick support link opened |  |
| 117529 | 5 | NeoDesk: Quick support password taken |  |
| 117530 | 3 | NeoDesk: Offer to install after quick support changed |  |
| 117531 | 3 | NeoDesk: Quick support computer refused |  |
| 117532 | 5 | NeoDesk: Silent install of NeoDesk Companion downloaded |  |
| 117533 | 7 | NeoDesk: Recording deleted |  |
| 117534 | 5 | NeoDesk: Recording downloaded |  |
| 117535 | 3 | NeoDesk: Recording deleted after its retention |  |
| 117536 | 5 | NeoDesk: Legal hold reason changed |  |
| 117537 | 5 | NeoDesk: Legal hold lifted |  |
| 117538 | 5 | NeoDesk: Recording put on legal hold |  |
| 117539 | 4 | NeoDesk: Recording broken off |  |
| 117540 | 5 | NeoDesk: Session not recorded: the computer doesn't allow recording |  |
| 117541 | 6 | NeoDesk: Recording rule removed |  |
| 117542 | 6 | NeoDesk: Recording rule saved |  |
| 117543 | 3 | NeoDesk: Recording started |  |
| 117544 | 6 | NeoDesk: Recording storage changed |  |
| 117545 | 5 | NeoDesk: Session not started: recording unavailable |  |
| 117546 | 4 | NeoDesk: Recording watched |  |
| 117547 | 5 | NeoDesk: Recovery codes made unusable by an admin |  |
| 117548 | 5 | NeoDesk: Registration approved |  |
| 117549 | 3 | NeoDesk: Registration rejected |  |
| 117559 | 3 | NeoDesk: Relay node renamed |  |
| 117560 | 5 | NeoDesk: Relay node revoked |  |
| 117561 | 5 | NeoDesk: Relay node enrollment string created |  |
| 117562 | 5 | NeoDesk: Remote command sent |  |
| 117563 | 3 | NeoDesk: Remote session started |  |
| 117570 | 4 | NeoDesk: Scheduled report failed |  |
| 117571 | 3 | NeoDesk: Report schedule removed |  |
| 117572 | 3 | NeoDesk: Report schedule saved |  |
| 117573 | 3 | NeoDesk: Scheduled report sent |  |
| 117574 | 4 | NeoDesk: Report schedule stopped |  |
| 117575 | 7 | NeoDesk: Role changed |  |
| 117576 | 5 | NeoDesk: Role created |  |
| 117577 | 6 | NeoDesk: Role deleted |  |
| 117578 | 7 | NeoDesk: Role permissions changed |  |
| 117579 | 7 | NeoDesk: SAML settings changed |  |
| 117580 | 3 | NeoDesk: SAML test sign-in |  |
| 117581 | 5 | NeoDesk: User group made by SCIM |  |
| 117582 | 3 | NeoDesk: User group deleted by SCIM |  |
| 117583 | 5 | NeoDesk: User group changed by SCIM |  |
| 117584 | 5 | NeoDesk: Account made by SCIM |  |
| 117585 | 5 | NeoDesk: Account changed by SCIM |  |
| 117586 | 6 | NeoDesk: Security notice settings changed |  |
| 117587 | 3 | NeoDesk: Capacity test stopped |  |
| 117588 | 3 | NeoDesk: Sign-in page badge changed |  |
| 117589 | 3 | NeoDesk: Capacity test started |  |
| 117590 | 7 | NeoDesk: Server file read refused: the role may not open server files |  |
| 117591 | 7 | NeoDesk: Server key check changed |  |
| 117592 | 5 | NeoDesk: Server service controlled |  |
| 117595 | 3 | NeoDesk: Server terminal closed |  |
| 117596 | 7 | NeoDesk: Server terminal opened |  |
| 117597 | 3 | NeoDesk: Session ended |  |
| 117598 | 5 | NeoDesk: Session ended by an administrator |  |
| 117599 | 3 | NeoDesk: Session expired |  |
| 117600 | 5 | NeoDesk: Console session used from another address |  |
| 117601 | 3 | NeoDesk: Session ended by the session limit |  |
| 117602 | 5 | NeoDesk: Signed out: network not allowed |  |
| 117603 | 3 | NeoDesk: Session replaced by a new sign-in |  |
| 117604 | 5 | NeoDesk: Session secret replaced |  |
| 117605 | 3 | NeoDesk: Session signed out from another device |  |
| 117606 | 3 | NeoDesk: Session started |  |
| 117607 | 6 | NeoDesk: Settings changed (written by older versions) |  |
| 117608 | 3 | NeoDesk: Restart canceled |  |
| 117609 | 5 | NeoDesk: Restart confirmed |  |
| 117610 | 5 | NeoDesk: NeoDesk Companion rollout changed |  |
| 117611 | 5 | NeoDesk: Shell or file session refused |  |
| 117612 | 3 | NeoDesk: Shell session ended |  |
| 117613 | 3 | NeoDesk: Shell session started |  |
| 117614 | 5 | NeoDesk: Shell user changed |  |
| 117615 | 6 | NeoDesk: Saved device sign-in changed |  |
| 117616 | 6 | NeoDesk: Saved device sign-in cleared |  |
| 117617 | 6 | NeoDesk: Saved device sign-in refused |  |
| 117618 | 6 | NeoDesk: Saved device sign-in replaced |  |
| 117619 | 6 | NeoDesk: Saved device sign-in set |  |
| 117620 | 5 | NeoDesk: Saved device sign-in used |  |
| 117621 | 3 | NeoDesk: Site created |  |
| 117622 | 3 | NeoDesk: Site deleted |  |
| 117623 | 3 | NeoDesk: Site networks changed |  |
| 117624 | 3 | NeoDesk: Site changed |  |
| 117625 | 5 | NeoDesk: Email settings changed |  |
| 117627 | 3 | NeoDesk: Strategy assigned |  |
| 117628 | 3 | NeoDesk: Strategy created |  |
| 117629 | 3 | NeoDesk: Strategy deleted |  |
| 117630 | 3 | NeoDesk: Strategy changed |  |
| 117634 | 6 | NeoDesk: System restored |  |
| 117635 | 5 | NeoDesk: System update |  |
| 117639 | 3 | NeoDesk: Template created |  |
| 117640 | 3 | NeoDesk: Template deleted |  |
| 117641 | 7 | NeoDesk: Temporary password set |  |
| 117642 | 3 | NeoDesk: Tenant saved |  |
| 117643 | 5 | NeoDesk: Tenant created |  |
| 117644 | 5 | NeoDesk: Tenant deleted |  |
| 117645 | 3 | NeoDesk: Device removed from tenant |  |
| 117646 | 5 | NeoDesk: Devices assigned to tenant |  |
| 117647 | 6 | NeoDesk: Account assigned to tenant |  |
| 117648 | 3 | NeoDesk: Account removed from tenant |  |
| 117649 | 3 | NeoDesk: Command run on device |  |
| 117650 | 3 | NeoDesk: Theme applied |  |
| 117651 | 3 | NeoDesk: Theme changed |  |
| 117652 | 3 | NeoDesk: Ticket comment deleted |  |
| 117653 | 3 | NeoDesk: Ticket comment edited |  |
| 117654 | 3 | NeoDesk: Ticket created |  |
| 117655 | 3 | NeoDesk: Ticket deleted |  |
| 117656 | 3 | NeoDesk: Ticket reopened |  |
| 117657 | 3 | NeoDesk: Ticket changed |  |
| 117661 | 7 | NeoDesk: Two-factor sign-in turned off |  |
| 117662 | 8 | NeoDesk: Two-factor sign-in turned off by an admin |  |
| 117663 | 5 | NeoDesk: Two-factor sign-in turned on |  |
| 117664 | 5 | NeoDesk: Two-factor code wrong |  |
| 117665 | 5 | NeoDesk: New recovery codes made |  |
| 117666 | 5 | NeoDesk: Two-factor sign-in unavailable |  |
| 117667 | 7 | NeoDesk: Two-factor requirement changed |  |
| 117668 | 5 | NeoDesk: Two-factor sign-in required for an account |  |
| 117669 | 7 | NeoDesk: Two-factor sign-in no longer required for an account |  |
| 117670 | 8 | NeoDesk: Two-factor sign-in reset by an admin |  |
| 117671 | 5 | NeoDesk: Unattended session refused |  |
| 117672 | 3 | NeoDesk: Unattended session ended |  |
| 117673 | 5 | NeoDesk: Unattended session started |  |
| 117675 | 6 | NeoDesk: Panel access changed |  |
| 117676 | 5 | NeoDesk: User created (written by older versions) |  |
| 117677 | 5 | NeoDesk: User created |  |
| 117678 | 5 | NeoDesk: User deleted (written by older versions) |  |
| 117679 | 5 | NeoDesk: User deleted |  |
| 117680 | 5 | NeoDesk: Account disabled |  |
| 117681 | 3 | NeoDesk: Account disabled for inactivity |  |
| 117682 | 5 | NeoDesk: Account enabled |  |
| 117683 | 6 | NeoDesk: Account erased |  |
| 117684 | 3 | NeoDesk: Account reached its end date |  |
| 117685 | 5 | NeoDesk: End date set |  |
| 117686 | 6 | NeoDesk: Panel access of a user group changed |  |
| 117687 | 5 | NeoDesk: User group created |  |
| 117688 | 5 | NeoDesk: User group deleted |  |
| 117689 | 5 | NeoDesk: User group changed |  |
| 117690 | 5 | NeoDesk: Inactivity exception changed |  |
| 117691 | 5 | NeoDesk: Invite accepted |  |
| 117692 | 3 | NeoDesk: Invite withdrawn |  |
| 117693 | 5 | NeoDesk: Invite sent |  |
| 117694 | 5 | NeoDesk: Organization assigned |  |
| 117695 | 3 | NeoDesk: Profile changed |  |
| 117696 | 5 | NeoDesk: User renamed |  |
| 117697 | 7 | NeoDesk: Role changed |  |
| 117698 | 5 | NeoDesk: Account unlocked |  |
| 117699 | 5 | NeoDesk: User changed (written by older versions) |  |
| 117700 | 5 | NeoDesk: User changed |  |
| 117701 | 3 | NeoDesk: Wake-up packet sent |  |
| 117702 | 7 | NeoDesk: Wazuh connection changed |  |
| 117703 | 7 | NeoDesk: Wazuh connection added |  |
| 117704 | 7 | NeoDesk: Wazuh connection deleted |  |
| 117705 | 7 | NeoDesk: NeoDesk's users set up on a Wazuh server |  |
| 117706 | 3 | NeoDesk: Wazuh connection tested |  |
| 117707 | 3 | NeoDesk: Device tokens refused again and again from one address, recorded |  |
| 117708 | 7 | NeoDesk: Settings for sending events to Wazuh changed |  |
| 117709 | 3 | NeoDesk: Delivery of events to Wazuh tested |  |
| 117711 | 4 | NeoDesk: Wazuh content pack install failed |  |
| 117712 | 7 | NeoDesk: Wazuh content pack installed |  |
| 117713 | 4 | NeoDesk: Wazuh content pack removal failed |  |
| 117714 | 7 | NeoDesk: Wazuh content pack removed |  |
| 117715 | 5 | NeoDesk: Wazuh content pack staged, waiting for a restart |  |
| 117716 | 5 | NeoDesk: Wazuh agent linked to a device by hand |  |
| 117717 | 5 | NeoDesk: Wazuh agent unlinked from its device |  |
| 117718 | 5 | NeoDesk: Suggested links of Wazuh agents confirmed |  |
| 117719 | 3 | NeoDesk: Suggested links of Wazuh agents rejected |  |
| 117720 | 3 | NeoDesk: Wazuh agents synced by hand |  |
| 117721 | 5 | NeoDesk: A Wazuh connection keeps device fields |  |
| 117722 | 5 | NeoDesk: A Wazuh connection no longer keeps its device fields |  |
| 117723 | 10 | NeoDesk: Audit log hash chain broken | T1070 |
| 117724 | 5 | NeoDesk: Full backup or settings snapshot downloaded |  |
| 117725 | 7 | NeoDesk: NeoPBX link changed |  |
| 117726 | 3 | NeoDesk: Call started through NeoPBX |  |
| 117727 | 5 | NeoDesk: Settings for reading alerts from Wazuh changed |  |
| 117728 | 5 | NeoDesk: Wazuh agent install on a device requested |  |
| 117729 | 3 | NeoDesk: Wazuh agent install on a device ended |  |
| 117730 | 7 | NeoDesk: Response action on a device requested |  |
| 117731 | 3 | NeoDesk: Response action on a device ended |  |
| 117732 | 3 | NeoDesk: Wazuh configuration checks read again by hand |  |
| 117733 | 5 | NeoDesk: Wazuh agent rollout changed |  |
| 117734 | 5 | NeoDesk: Wazuh agent rollout resumed |  |
| 117735 | 7 | NeoDesk: Wazuh agent rollout stopped after failed installs |  |
| 117736 | 5 | NeoDesk: Wazuh agent upgrade requested |  |
| 117737 | 3 | NeoDesk: Wazuh agent upgrade ended |  |
| 117738 | 5 | NeoDesk: Wazuh agent removal from a device requested |  |
| 117739 | 5 | NeoDesk: Wazuh agent removed from a device |  |
| 117740 | 5 | NeoDesk: NeoDesk asked to manage a Wazuh agent |  |
| 117741 | 3 | NeoDesk: Wazuh agent managed by NeoDesk |  |
| 117742 | 3 | NeoDesk: Automatic response action recorded as a dry run |  |
| 117743 | 10 | NeoDesk: Automatic action stopped by its cap |  |
| 117744 | 8 | NeoDesk: Automatic isolation switched on or off, or the caps of automatic actions changed |  |
| 117745 | 8 | NeoDesk: Wazuh active response run on a device's agent |  |
| 117746 | 10 | NeoDesk: Address banned, or a ban proposed, by the rule on many failed sign-ins |  |
| 117747 | 10 | NeoDesk: Revoking an API token proposed after many deleted or banned devices |  |
| 117900 | 10 | NeoDesk: Many failed sign-ins from one address | T1110 |
| 117901 | 11 | NeoDesk: Signed in from an address right after many failed sign-ins from it | T1110 |
| 117902 | 7 | NeoDesk: Many devices deleted or banned by one account (a bulk delete counts once) |  |
| 117904 | 7 | NeoDesk: Remote session outside working hours to a device used only in them |  |
| 117905 | 7 | NeoDesk: Remote session on a weekend to a device used only in working hours |  |
| 117906 | 8 | NeoDesk: Remote session to a critical device |  |
| 117907 | 7 | NeoDesk: Two different audit entries with the same sequence number: check the audit log |  |
| 117908 | 12 | NeoDesk: A device let in a session that came through an ID server not in neodesk-servers | T1219 |
| 117909 | 12 | NeoDesk: A device let in a session that came through a relay not in neodesk-servers | T1219 |
| 117910 | 13 | NeoDesk: A member added to the Administrators group of a Windows device soon after a session let in there | T1098 |
| 117911 | 13 | NeoDesk: A user added to an admin group with usermod on a Linux device soon after a session let in there | T1098 |
| 117912 | 13 | NeoDesk: A Windows event log cleared on a device soon after a session let in there | T1070.001 |
| 117913 | 13 | NeoDesk: Defender protection switched off on a Windows device soon after a session let in there | T1562.001 |
| 117914 | 13 | NeoDesk: The Windows firewall switched off on a device soon after a session let in there | T1562.004 |
| 117915 | 13 | NeoDesk: A user added to an admin group with gpasswd on a Linux device soon after a session let in there | T1098 |
| 117916 | 5 | NeoDesk: A device let in a direct session to its own port, through no ID server or relay |  |
| 117917 | 10 | NeoDesk: A device let in a direct session that bypassed the servers in neodesk-servers | T1219 |

Level 0 rules group the events and raise no alert. MITRE techniques are only
on rules for something that looks like an attack.

---

### Sources

* NeoDesk: <https://github.com/neodeskapp/neodesk>
* The pack, its installer and its checks: <https://github.com/neodeskapp/neodesk/tree/main/contrib/wazuh>
* NeoDesk's documentation: <https://docs.neode.sk/>

## Provenance and Maintenance

* Original source: NeoDesk's repository, `contrib/wazuh`. The rules, decoders,
  lists and dashboards are generated from NeoDesk's event catalogue and were
  written from scratch; no other ruleset was adapted. The endpoint rules refer
  to Wazuh's own rules by id only.
* Adapted by: the NeoDesk maintainers (GitHub: neodeskapp).
* Tested versions: Wazuh manager 4.14.11 and 4.10.5; NeoDesk content pack version 29.
* Maintainer: the NeoDesk maintainers (GitHub: neodeskapp). Issues: <https://github.com/neodeskapp/neodesk/issues>.
* Support boundary: vendor-maintained, provided as is. Changes are made in
  NeoDesk's repository; this folder is regenerated from it for each pack version.
