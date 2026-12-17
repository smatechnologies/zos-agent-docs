---
sidebar_label: 'Components and Operation'
title: z/OS Agent components and operation
description: "Reference for the z/OS Agent's modules, run-time options, console commands, and Sysplex fail-over procedures."
tags:
  - Reference
  - System Administrator
  - Operations Staff
  - Agents
---

# z/OS Agent components and operation

## What is it?

This page describes the z/OS Agent's internal modules, how they fit together at run time, the operator commands you use to manage the agent, and the fail-over procedures used in a Sysplex environment.

Use this page when you want to:

- Identify which agent module performs a given function.
- Look up the syntax of an operator console command.
- Plan or recover from a primary LSAM fail-over to a PSAM.
- Configure the SMAFT file transfer server or agent.

## Agent components

The following table presents z/OS Agent components including module names, component locations within the architecture (the agent task, JES2, JES3, and so forth) and component functions.

|Module	|Location	|Function	|
|--- 	|--- 	|--- 	|
|XPSSUPV	|Agent task	|Initiates internal tracking queues, attaches XPSERVER, processes operator commands, logs completed SAM activity and calls XPSUBMIT as requested by XPSERVER.	|
|XPSPLEX	|XPSPLEX task	|SYSPLEX Management Module controls fault tolerance actions and global XCF interaction between LSAM and PSAMs.	|
|XPSFETCH	|All modules	|XPS Primary Control Block (XPCB) manager and XPS version control module.	|
|XPFTSRVR	|Batch Job<br/>Dynamic REXX <br/>Started Task	|SMA file transfer server.	|
|XPFTAGT	|Batch Job<br/>Dynamic REXX<br/>Started task	|SMA file transfer agent.	|
|XPSQMGR	|All modules	|Agent tracking and message queue manager.	|
|XPSERVER	|Agent task	|TCP/IP communications and SAM Request Client/Server gateway for the Primary LSAM. Communicates tracking info to the SMA Opcon SAM (via IP connection).	|
|XPSUBMIT	|Agent task	|JCL submission routine, Started Task (STC) initiation, operator command task and REXX task creation.	|
|XPSPARM	|Agent task	|Runtime parameter and operator command parse routine.	|
|XPSLOGQ	|Agent task	|Communications and message logging routine.	|
|XPSASCRE	|IEESYSAS (Dynamic)	|Address Space Create (ASCRE) initialization routine. It is used to initialize execution tracking of Started Task (STC), operator commands and REXX jobs.	|
|XPSEVENT	|IEESYSAS (Dynamic)	|REXX and system command task. Created by XPSUBMIT when a REXX procedure is to be run dynamically or an operator command is to be run. The USERID for each dynamic address space is assigned by SAF from the STARTED class — see [STARTED class — dynamic event address space USERID](./reference/saf-resources.md#started-class-dynamic-event-userid).	|
|XPSQLOAD	|Agent task (linked into XPSSUPV)	|Interruption recovery routine. Uses the RECLOG to determine jobs that were "in-process" at the time of a catastrophic machine failure and notifies SAM of job failures.	|
|XPSTATUS	|Agent task	|JES2 Converter Status Routine (capture converter JCL errors, etc.), Pre-run Tape Unit, File Trigger and dependent non-scheduled task processor.	|
|XPSELOAD	|Agent task	|Exit loader – establishes dynamic exits.	|
|XPSU83	|SYS.IEFU83 (Dynamic)	|SMF Interface for File Trigger management.	|
|XPSUJV	|SYS.IEFUJV (Dynamic)	|SMF Interface for Job Submission tracking.	|
|XPSU84	|SYS.IEFU84 (Dynamic)	|SMF Interface for Job Execution tracking and Step Control actions.	|
|XPSUSI	|SYS.IEFUSI (Dynamic)	|Step initiation exit interface for dataset processing.	|
|XPSWTOEX	|CNZ_WTOMDBEXIT	|Console message processing.	|
|XPSCOMM	|Batch Step<br/>REXX Call<br/>Started Task	|Batch update and OEM interface. Communicates MSGIN commands to SAM.	|
|XPSPF001	|TSO/ISPF	|ISPF Trigger table editor.	|
|XPSPAUTH	|TSO/ISPF	|TSO Authorized Command Interface (Entry in IKJTSOxx as Auth CMD).	|
|XPSISPF	|TSO/ISPF	|ISPLINK/ISPEXEC Call Interface.	|
|XPSAGENT	|Agent task	|Sysout viewing / JCL edit agent. Communicates with Enterprise Manager Host Window function.	|
|XPSAFAPI	|XPSAGENT	|SAF Security API for JCL Edit and SYSOUT Browse.	|
|XPSAUDIT	|Started Task	|Displays current agent usage information, storage allocations, etc.	|

:::note Exit module names and the XPSID
The module names shown for the dynamic exits (XPSUJV, XPSU83, XPSU84, XPSUSI, XPSWTOEX) are the names the exits are **registered** under with the z/OS dynamic exit facility, shown here for the default XPSID of "S". The third character of a registered exit name is the XPSID, so on an agent running with XPSID=T the same exits register as XPTUJV, XPTU83, XPTU84, XPTUSI and XPTWTOEX. Use these names with `D PROG,EXIT` and `SETPROG EXIT`.

The **load module** names in the product library are not the same thing, and one of them differs. The IEFUSI exit is shipped as load module **XPRUSI**; it is that member name that must be APF-authorized and available to the agent, and that member name is what appears in the XPS073E and XPS077I messages and in XPSAUDIT storage displays. The other exits ship under the names shown in the table. For the list of modules requiring APF authorization, refer to the [Installation checklist](installation/checklist.md).
:::

In addition to the functional components of XPS390, an API Macro Library \[highlevel.midlevel.MACLIB\] is distributed with the product, allowing a skilled assembler programmer the ability to write additional customized API interfaces to SMA Opcon.

### Agent options

The XPSPRMxx member of the installation library \[*highlevel.midlevel*.INSTLIB\] is a template for configurable customer options. Other options are available to the console operator or the schedule interface. The following options are configurable for each installation:

- Define default Batch job (// JOB) execution options such as Submit Library DD.
- Define default RACF security ID for JCL submission.
- Set Sysplex cross system communication options.
- Set Wake-up Interval for log and external job recognition.
- Set concurrent activity count (determines \#of jobs SAM queues to any agent).
- Redirect agent failover operations from one machine to another.
- Display and alter XPSPRMxx options from the operator console.
- Display active Event, WTO and DSN Trigger queues from the operator console.
- Enable and disable recording of SMF records required for DSN Triggering.
- Define Machine ID and IP Port assignments.

### Agent process flow

The first run of the agent after an IPL establishes the XPS390 storage and tracking queue assignments for the life of that IPL (for information on CSA storage allocation, refer to [CSA Storage Allocation](./advanced-features/csa-storage.md)). From that point on, all tracking is done "in-storage" and through Sysplex XCF. No file I/O is required to run the schedule functions. This architecture makes XPS390 one of the *lowest overhead* schedulers for IBM mainframes. A transaction-logging file \[RECLOG\] records the status of each "just completed" job and a copy of each communication buffer received from, or sent to, SAM.

Once the log is established and the storage allocations are validated, the agent attaches several subtasks to handle requests asynchronously. In this way, no major component is ever waiting on another component to complete a task before performing its task. This architecture makes XPS390 one of the *most responsive* schedulers for MVS. For instance, the XPSERVER communication task, the agent Supervisor, the XPSUBMIT Job submission and the XPSTATUS condition checking tasks are all asynchronous processes.

Even the XPSLOGQ transaction logger runs independent of other activities so that no lapses in logging can occur. At no point in the critical path of job submission, tracking or termination does your scheduled work wait on I/O, DB locks or dataset enqueues. The average time lapse between job termination and dependent job submission is 3 -- 5 seconds.

### Agent architecture

The LSAM on the Gateway machine is the message manager for the entire SYSPLEX environment. The Sysplex communications task, XPSPLEX, is activated by the LSAM if it is not already started.

Component Architecture Diagram

![Component Architecture Diagram](../static/img/Component-Architecture-Diagram.png "Component Architecture Diagram")

The SMF and console exits on each system provide all tracking and triggering data to the Gateway LSAM.

Tracking is provided through storage queues, control blocks and tables located in ECSA. The Coupling Facility is used to link these components throughout the Sysplex.

### XPSLOG logging function

The RECLOG DD in the OPCONxx Proc designates a sequential generation dataset that logs all significant traffic to and from the SAM. This log is a repository for current trigger table contents and provides a minute-by-minute status for system recovery after an outage. For this reason, the OPCONxx task(s) should always be one of the last tasks to terminate during planned shutdowns. If OPCONxx is terminated before all production processing is complete, or there are multiple intermediate IPLs (without starting the agent), it could cause SMA Opcon to post 'in-flight' jobs as errors when it is reinstated.

The log also takes "checkpoints" each hour to record changes to trigger tables and so forth. Each night, at the first wake-up interval after the date changes, the agent automatically spins off a new generation of the log, unless SPINOFF=N is set in XPSPRMxx. The operator can also request a spin-off (F *lsamname*,SPINLOG) at any time. The SPINLOG command can also be a scheduled job; however, SMA recommends that the number of generations retained should be sufficient for a full week of processing logs to be available.

:::note
A new generation of the XPSLOG is dynamically allocated at agent startup and after each SPINLOG command. The new dataset is allocated with the equivalent of SPACE=(CYL,(80,16)) and will be allocated on an available STORAGE volume using the default dynamic allocation UNITNAME specified by the system programmer.
 
SMA recommends using DFSMS or a third-party DASD management system to override the default allocation, if necessary, but the UNIT and/or VOLUME can be specified with the LOG-UNIT and LOG-VOLUME parameters in the XPSPRMxx member, if desired.
 
If the dynamic allocation fails with the specified UNIT or VOLUME, it will be retried using the system defaults to avoid stopping the agent.
:::

## Agent program operation

The OPCONxx and XPSPLEX tasks should be started as soon as possible after an IPL. No scheduled batch job submissions or runs function properly if SMA Opcon has not been initialized. If SYSPLEX=Y is coded in your XPSPRMxx member, the XPSPLEX task is automatically started by the OPCONxx task. The typical start command is:

```text
S lsamname[.taskname] 
```

The PSAM-LSAM communication architecture is dynamic. You do not have to identify any z/OS IP addresses or network connections to any XPS390 component, manually. The LSAMs and PSAMs find each other during the course of normal processing.

You can use the PARM option to pass configuration settings to the agent during startup.

:::tip Example
The following would override the current port setting or the setting in the startup member:

```text
S OPCON01,PARM='PORT=3200'
```

:::

A special case is to pass a two character parm (e.g., PARM=TT). In this form, the agent will read the parm member XPSPRMxx (where xx is the parm) to set or override the configuration for the agent.

## Operator console commands

Operator commands may be used to stop the agent task, display certain attributes of XPS390 or to request "temporary" parameter changes for that agent.

:::note
If you start the agent with an optional task name the lsamname in the commands below can be replaced by the task name that was used to start the agent. This will issue the command to each agent that was started with the same task name.
:::

| Command syntax       | Description          | Response or action   |
|--- |--- |--- |
|S lsamname[.*taskname*]|Starts the agent.|None.|
|F lsamname,DISP=PARMS|Returns a list of the current stored XPS parameters.|Refer to message XPS021I.|
|F lsamname,DISP=STOR|Displays storage usage on the LPAR SYSLOG.|Displayed by XPSAUDIT.|
|F lsamname,DISP=JOBS|Displays the agent job queue on the LPAR SYSLOG.|Displayed by XPSAUDIT.|
|F lsamname,DISP=DSNT|Displays the agent DSN trigger table on the LPAR SYSLOG.|Displayed by XPSAUDIT.|
|F lsamname,DISP=FI|Displays the dataset cleanup filter table on the LPAR SYSLOG.|Displayed by XPSAUDIT.|
|F lsamname,DISP=WTOT|Displays the agent WTO trigger table on the LPAR SYSLOG.|Displayed by XPSAUDIT.|
|F lsamname,DISP=EV|Displays the agent event table on the LPAR SYSLOG.|Displayed by XPSAUDIT.|
|F lsamname,DISP=ALL|Displays all internal parms and values.|Displayed by XPSAUDIT. XPSAUDIT checks only the first two characters of the operand (ST, JO, PR, DS, FI, WT, or EV); any other value, including ALL, displays everything.|
|F lsamname,SPINLOG|Spins off the current generation of the RECLOG.|Allocates a new generation of the RECLOG. By default, this also occurs automatically after midnight (SPINOFF=Y).|
|F lsamname,REPEXIT|Exits Reinit.|Releases ECSA, re-allocates and reloads SMF exits.|
|F lsamname,REPUSER1|User exit 1 reinit.|Resets submit user exit 1. REPUSER1 is the only user exit number the agent recognizes.|
|F lsamname,CLEARQ|Clears agent execution queues.|Use only as directed by SMA Support.|
|F lsamname,TRACE=Y&#124;N&#124;0&#124;[1-9]{1,9}|Sets SYSLOG trace options.|Use only as directed by SMA Support.|
|F lsamname,RESET=S[,NOPROMPT]<br/>F lsamname,RESET=C<br/>F lsamname,RESET=(ssss)<br/><br/>Caution: This command should only be entered during failover recovery.|Re-initializes the agent.|S= System RESET – completely removes agent internals and restarts all tasks. The agent issues message XPS105A to confirm the reset unless NOPROMPT is coded.<br/>C=Cycle agent – simply shuts down the agent and restarts it. No confirmation prompt is issued.<br/>If RESET=(ssss) is coded, the agent's Machine ID is set to ssss and, on a Sysplex, the agent is switched from LSAM to PSAM. No confirmation prompt is issued and no RESET=C is performed.|
|F lsamname,RESET=I|Resets the server and agent tasks.|Signals the XPSERVER and XPSAGENT tasks to reset. XPSERVER issues message XPS046A with the text `TCP/IP Re-Init:`.|
|F lsamname,SHUTDOWN|Shuts down the SMA Opcon agent.|Cycles down the agent and stop the XPSPLEX task.|
|F lsamname,REMOVEX[,NOPROMPT]<br/><br/>Caution: Do not use this command unless directed by SMA.|Removes the agent and internals.|Shuts down the agent and removes all exits and storage queues. The agent issues message XPS105A to confirm the request unless NOPROMPT is coded.|
|F lsamname,STOP|Stops the agent.|Same as `P lsamname`.|
|F lsamname,CMD=command|Issues a console command.|The agent issues the text that follows CMD= as a z/OS console command.|
|F lsamname,TRACE=?|Displays the trace levels.|Displays the available trace levels and the module each level traces.|
|F lsamname,PROCESS=0|Stops new jobs from starting.|Sets the active process count to zero and issues message XPS023W.|
|F lsamname,parm=value|Resets most parameters in XPSPRMxx.|The change persists until the next IPL only. Permanent changes should be made to XPSPRMxx. SETQUES= cannot be changed with this command and is rejected with message XPS024E. Refer to run-time parameters.|
|F lsamname,XPRLIST,DISPLAY|Displays the dataset cleanup filter table.|Refer to [Dataset cleanup filter table](advanced-features/xprlist.md).|
|F lsamname,XPRLIST,ADD,[I&#124;X]DSN=pattern<br/>F lsamname,XPRLIST,ADD,[I&#124;X]VOL=pattern|Adds an entry to the dataset cleanup filter table.|The change persists until the next IPL only. Permanent changes should be made to XPRLSTxx. Refer to [Dataset cleanup filter table](advanced-features/xprlist.md).|
|F lsamname,XPRLIST,DELETE,[I&#124;X]DSN=pattern<br/>F lsamname,XPRLIST,DELETE,[I&#124;X]VOL=pattern|Removes an entry from the dataset cleanup filter table.|The entry must match exactly. The change persists until the next IPL only.|
|F lsamname,XPRLIST=xx|Reloads the dataset filter table from member XPRLSTxx.|This completely replaces the in-memory table. Refer to [Dataset cleanup filter table](advanced-features/xprlist.md).|
|F lsamname,XPSPARM=xx|Resets parms from the settings in XPSPRMxx.|Persists until the next IPL. The xx value is not remembered.|
|P lsamname|Stops the agent.|Cycles down the agent but XPSPLEX remains.|

## Audit task commands

When the agent task is down or independent data is needed, the XPSAUDIT task can provide further operational data: the data is displayed on the system log, and appears in the job log of the XPSAUDIT job.

|  Command syntax	|Description	|
| --- 	| --- 	|
|S XPSAUDIT,PARM=STOR	|Displays the agent storage assignments on the running system.	|
|S XPSAUDIT,PARM=JOBS	|Displays the agent job queue on the running system.	|
|S XPSAUDIT,PARM=PRMS	|Displays the agent stored parms on the running system. XPSAUDIT checks only the first two characters of the parm, so the value must begin with PR. PARM=PARMS displays everything.	|
|S XPSAUDIT,PARM=DSNT	|Displays the agent DSN trigger table on the running system.	|
|S XPSAUDIT,PARM=WTOT	|Displays the agent WTO trigger table on the running system.	|
|S XPSAUDIT,PARM=FI	|Displays the dataset cleanup filter table on the running system.	|
|S XPSAUDIT,PARM=EV	|Displays the agent event table on the running system.	|
|S XPSAUDIT	|Displays the all the above.	|

## z/OS Agent fail-over, reconfiguration, and recovery

The z/OS Agent allows for various procedures for adopting the work of failing PSAMs or allowing a PSAM to adopt the processing of a failing LSAM. There are two basic rules for LSAM/PSAM reconfiguration:

1. Only a primary LSAM machine id can adopt the workload of a PSAM machine id.
2. A PSAM can take over the processing of an LSAM only if the ADOPT=Y parameter was set in XPSPRMxx at initiation.

The XPSPLEX task manages Adoption and Fail-Over reconfiguration. The primary LSAM always handles recovery from Fail-Over.

|  XPSPLEX command syntax|Description|
| --- | --- |
|F XPSPLEX,STATUS|Displays LSAM/PSAM status.|
|F XPSPLEX,\[ADOPTWKLD&#124;DROPWKLD\](ssss,nn)|Reassign/release Machine Ids.|
|F XPSPLEX,SHUTDOWN|Forces the XPSPLEX task to stop.|

  : Sysplex operator commands

For example, the command `F XPSPLEX,ADOPTWKLD(SYS2,20)` causes the LSAM on which the command was issued to add work scheduled for PSAM machine id SYS2 to the LSAM workload.

In the above example, up to 20 SYS2 processes can run at once. If you omit the count (for example, `F XPSPLEX,ADOPTWKLD(SYS2)`), the count defaults to 10. The count can be at most two digits. SYS2 must not have an XPSPLEX or OPCONxx task running or the command fails.

The command `F XPSPLEX,DROPWKLD(SYS2)` reverses the process, and runs automatically when an XPSPLEX task starts on SYS2.

### Fail-over procedure

If the Primary LSAM fails, the PSAM in the Sysplex designated as the adopting member (ADOPT=Y coded in XPSPRMxx) prompts the operator with message XPS113A asking if the PSAM should assume the duties of the failed LSAM. When the operator replies "Y" to this message, the following process takes place on the PSAM automatically:

The PSAM adopts the machine id of the failing LSAM.

1. The LSAM=Y State is set for the PSAM (the PSAM essentially becomes the primary LSAM, machine id included).
2. The Workload of the LSAM is added to the PSAM by Adoption (same effect as ADOPTWKLD command).

No in-flight processing on the PSAM is interrupted during this process. The SAM Server must be changed to define the IP Address of the machine on which the newly configured LSAM resides.

HOST file example - Fail-Over Preparation:

```text
192.0.2.1	SYS1	/* Normal Operation    */
*192.0.2.2	SYS1	/* Fail-Over Operation */
```

It is often the practice to simply comment out the Fail-Over IP address in normal operation and swap the comment notation if z/OS Fail-Over is initiated.

### Fail-over recovery

When the system on which the Primary LSAM normally resides is recovered, you need to fall back to primary mode. To do this, enter Command: `F LSAM,RESET=(ssss)` on the Fail-Over PSAM, where ssss is the normal machine id of the PSAM. No confirmation prompt is issued. When the operator enters this command, the following process takes place on the Fail-Over PSAM automatically:

1. The PSAM's machine id is changed to that of the command (ssss).
2. The LSAM=N State is set for the PSAM (the Fail-Over LSAM returns to a PSAM state).
3. The agent displays its current parameters (message XPS021I).

Now you may start the primary LSAM OPCONxx task. The HOST file on the SAM Server must be changed back to define the IP Address of the primary LSAM in normal operation.

## Defining the z/OS SMAFT server

The z/OS SMAFT server is distributed as compiled REXX, and relies on services provided by the TSO environment, so it must be run in a TMP. It can be run as a batch job, started task or SMA Opcon dynamic REXX job (Event Name=XPFTSRVR, EXEC Parm="PORT=*port*).

Sample JCL:

```jcl
//SMAFT EXEC PGM=IKJEFT1B,PARM='XPFTSRVR 3110'
//SYSTSIN DD DUMMY
//SYSTSPRT DD SYSOUT=*
//SYSEXEC DD DISP=SHR,DSN=OPCON.V4R03M01.INSTLIB
//TCPXLBIN DD DISP=SHR,DSN=TCPIP.STANDARD.TCPXLBIN (optional)
```

1. The SMAFT server listening port must be supplied on the command line.
2. Member XPFTSRVR must be in the SYSEXEC library. The server also calls the XPRXCRC load module, which is installed in *hlq.mlq.*LINKLIB. If that library is not in the link list, add a STEPLIB DD for it.
3. Security is determined using normal z/OS security server rules.

The installation copies the XPFTSRVR procedure to your procedure library. The procedure passes the port through the PORT symbolic parameter, which defaults to 3110:

```jcl
//XPFTSRVR PROC PORT=3110
// EXEC PGM=IKJEFT1B,PARM='XPFTSRVR &PORT'
```

### SMAFT server arguments

The PARM contains the program name, the port, and an optional list of options that starts with an opening parenthesis:

```jcl
//SMAFT EXEC PGM=IKJEFT1B,PARM='XPFTSRVR 3110 (NOSTREAM'
```

| Argument | Required? | Description |
|---|---|---|
| port | Yes | The TCP/IP port on which the server listens for connections. The value must be a whole number. If the port is missing or is not a whole number, the server writes the message `Invalid port number:` followed by the value and ends with return code 12. |
| NOSTREAM | No | By default, the server sends a text file as a stream of records, each followed by a record separator. With NOSTREAM, the server sends the file as records instead: fixed-length records when the RECFM of the source dataset is fixed, and variable-length records, each preceded by its length, otherwise. The server always sends binary transfers as records. |

The server listens on an IPv6 socket. If the TCP/IP stack does not support IPv6, the server listens on an IPv4 socket. The `XPFTSRVR: Connection from` message shows an IPv6 address in brackets.

If a TCP/IP error ends the server, it writes a message in the format `===> Error: RXSSRVnnnE text` and ends with return code `nnn`:

| Return code | Meaning |
|---|---|
| 32  | The server cannot create the socket, bind it to the port, or listen on it. |
| 36  | The server cannot set the socket mode or wait for network activity. |
| 200 | The server cannot initialize the TCP/IP socket interface. |

Stop the server with a z/OS cancel command.

## Defining the z/OS SMAFT agent

The z/OS SMAFT agent is distributed as compiled REXX, and relies on services provided by the TSO environment, so it must be run in a TMP. It is distributed as a started task procedure: XPFTAGT.

Sample JCL:

```jcl
//SMAFT EXEC PGM=IKJEFT1B,PARM='XPFTAGT'
//SYSTSIN DD DUMMY
//SYSTSPRT DD SYSOUT=*
//XPSIN DD DUMMY
//SYSEXEC DD DISP=SHR,DSN=OPCON.V210004.INSTLIB
//TCPXLBIN DD DISP=SHR,DSN=TCPIP.STANDARD.TCPXLBIN (optional)
```

1. For File Transfer jobs scheduled through OpCon, the target SMAFT server name and port come from the OpCon job definition — XPSIN is left as `DUMMY`. To run the agent standalone (outside an OpCon schedule), populate XPSIN with `SERVER name:port` and the transfer keywords; see [Standalone file transfer](reference/standalone-file-transfer.md).
2. Members XPFTAGT and XPFTPARM must be in the SYSEXEC library. The agent also calls the XPRXCRC load module, which is installed in *hlq.mlq.*LINKLIB. If that library is not in the link list, add a STEPLIB DD for it.
3. Security is determined using normal z/OS security server rules.

If "Backup then Overwrite" or "Backup then Append" is set on the File Transfer job in SMA Opcon and the target machine is a z/OS machine, the SMAFT agent attempts to call a REXX program named XPFTBACK, with the name of the target dataset. XPFTBACK is responsible for whatever actions are appropriate to back up the dataset. If it exists, and returns with a zero, the file transfer continues. If XPFTBACK is not found or it returns a non-zero value, the transfer is terminated. A sample member is included in the INSTLIB dataset, with examples of using DFSMS/hsm or SMCOPY to backup the dataset.
