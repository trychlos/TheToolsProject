# TheToolsProject - Tools System and Working Paradigm for IT Production

## ChangeLog

### 4.34.0

    Release date: 2026-11-29

    - Add an optional -broker argument to all mqtt.pl verbs

### 4.33.1

    Release date: 2026-11-29

    - Improve telemetry.pl ping to distinguish latency alert from error alert, deprecating (while still supporting) --alert-<medium> options

### 4.33.0

    Release date: 2026-11-21

    - Integrate maintainer/release.sh to automatize TheToolsProject release process
    - ovh.pl list now also lists invoices, thus bumping minor candidate version number
    - Fix RunnerVerb.pm module to expose compilation errors correctly instead of reporting stale '\$!' messages
    - video.pl check: new command, new verb to check and repair videos consistency
    - audio.pl list is renamed audio.pl check to be consistent with video.pl
    - audio.pl check: replace --source-path argument by positional ones
    - Have valuable error messages when unable to bootstrap

### 4.32.2

    Release date: 2026- 9- 9

    - SMTP::send() now distinguish and manage local files and URI-addressed attachments
    - SqlServer::restoreDatabase() is improved to always finish with a 'RESTORE WITH RECOVERY' instruction

### 4.32.1

    Release date: 2026- 5- 2

    - sh/bootstrap, sh/switch: replace 'export VAR=value' single lines by distincts 'VAR=value' plus 'export VAR'
    - sh/bootstrap: guard against user not of 'ttp' group and against running too early

### 4.32.0

    Release date: 2026- 5- 1

    - Display the starting version in all deprecation messages
    - DBMS.host is deprecated in favor of 'host'
    - dbms.pl telemetry -text: check the existance of the .prom file before reading it
    - TTP::DBMS::newDbms() no more tries to load ':all' as there is not exported method in our DBMS packages
    - Warns when trying to publish a telemetry to both 'http' and 'text' media
    - services.pl by-property new verb, thus bumping minor candidate version number
    - Deprecate 'ttp.pl writejson' in favor of 'ttp.pl writefile' (todo #61)
    - TTP::commandExec() now honors <ENVIRONMENT> macro (todo #177)
    - daemon.pl status publishes its telemetry to MQTT and as text (todo #55, #57)
    - daemon.pl sql has a --force option to skip all safety checks
    - DBMS::getCredentials() searches for the credentials in the hosting node
    - meteor.pl deploy warns when 'versioning' key is missing
    - ttp.pl writejson protects the '"' double quotes against shell interpretation
    - meteor.pl publish better handles separate publications (todo #180)
    - dbms.pl restore improves its arguments checks
    - Define backup-monitor-daemon code and its configuration schema (todo #78)
    - meteor.pl deploy detects the url of the running mongo

### 4.31.0

    Release date: 2026- 2- 7

    - Restore TTP::Credentials::findWithFile(), updating OVH::conect() accordingly
    - services.pl live is improved to no more depend of the command semantic, but just take the outputed result
    - dbms.pl restore finds and honors the live MonitorDB current node
    - Deprecate workloadSummary.perPeriod in favor of workloadSummary.sinceRun
    - Deprecate workloadSummary.perWorkload in favor of workloadSummary.workloadRun
    - services.pl workload-summary: fix errors management
    - TTP::execRemote() improve message readibility
    - services.pl commands: improve hash detection
    - telemetry.pl ping: have the same help string whatever be the device
    - dbms.pl restore fix access to ttpMonitor database after rename

### 4.30.0

    Release date: 2026- 2- 1

    - New TTP::Meteor::isDevel() function, thus bumping minor candidate version number
    - meteor.pl deploy honors '--dummy' option
    - meteor.pl list --applications has '--dirs' and '--diffs' new options to list the directory when it is doesn't correspond to the name of the application
    - Fix meteor.pl publish to have the right per-day termination
    - Define new TTP::IRunnable->runnableOptionsCount() method
    - meteor.pl deploy --first option displays an help to prepare the first deployment to a new target
    - meteor.pl list --packages displays publication informations as a JSON-like string
    - daemon.pl restore -monitor: only insert if previous delete has been successful
    - Node::findByService(): fix the inhibition detection

### 4.29.0

    Release date: 2026 -1-21

    - TTP::Meteor::getApplication() now also checks the ability to run a Meteor command, and returns the Meteor version to the caller
    - Define new meteor.pl deploy verb, thus bumping minor candidate version number
    - services.pl workload-summary fix

### 4.28.1

    Release date: 2026- 1-19

    - services.pl workload-summary fix

### 4.28.0

    Release date: 2026- 1-18

    - Fix Text metric publication when several differents labels are used
    - Fix JSON schemas
    - Define new bottomSummary and topSummary attributes, both defaulting to true, thus bumping minor candidate version number

### 4.27.1

    Release date: 2026- 1- 5

    - Fix the shell workload execution to only filter 'services.pl list' lines, aligning it on the cmd version

---
P. Wieser
- Last updated on 2026, November 29th
