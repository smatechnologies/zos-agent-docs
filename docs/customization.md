---
sidebar_label: 'Customization'
title: z/OS Agent customization
description: "Configure the z/OS Agent's system, security, JES, and run-time parameters required before starting and testing the agent."
tags:
  - Configure
  - System Administrator
  - Agents
---

# Customization process

## What is it?

The z/OS Agent customization process configures the system, security, JES, and agent run-time parameters that must be in place before you start and test the z/OS Agent.

Before continuing, complete the following:

- Review the agent JCL procedure and the XPSPRMxx run-time parameters.
- Define security profiles that allow the agent to submit batch jobs and use TCP/IP.
- Configure SMF recording for dataset and job tracking exits.
- Configure the TSO environment so authorized commands and ISPF libraries are available.
- If applicable, plan a Sysplex configuration that uses a primary LSAM and one or more PSAMs.

## Agent options and JCL procedures

Before continuing on, review the agent JCL procedure in your system PROCLIB and the XPSPRMxx definition in INSTLIB. The following is a typical agent JCL procedure.

```jcl
//OPCON01  PROC LOGEN='(-0)' 
//* 
//*******************************************************************
//*                                                                 *
//*                                                                 *
//*******************************************************************
//OPCONXPS EXEC PGM=XPSSUPV,REGION=0M,TIME=1440 
//*STEPLIB DD DSN=OPCON.V210003.LINKLIB,DISP=SHR 
//*
//*******************************************************************
//* XPSPARMS default is to use XPSPRM00 
//* Optionally, specify an explicit XPSPARM member 
//* If XPSPARMS is omitted, OpCon will use the system parmlib 
//XPSPARMS DD DSN=OPCON.V210003.INSTLIB,DISP=SHR 
//*******************************************************************
//*
//XPSJCL   DD DSN=OPCON.V210003.INSTLIB,DISP=SHR  <= FOR IVP 
//TEMPJCL  DD DSN=OPCON.V210003.TEMPJCL,DISP=SHR  <= FOR IVP 
//SYSEXEC  DD DSN=OPCON.V210003.INSTLIB,DISP=SHR  <= FOR IVP 
//RECLOG   DD DSN=OPCON.V210003.ZOS1.LSAMLOG&LOGEN,DISP=OLD 
```

During Installation Verification Procedures (IVP), several DD statements are used to access IVP Jobs and REXX procedures. These DD statements are clearly marked ("FOR IVP") and may be removed or modified when XPS390 is ready for production.

The **XPSPARMS** DD statement, if present, specifies the library containing the XPSPARM members. If it is not present, the agent will read the parms from the system PARMLIB. If the XPSPARMS DD statement includes a member name that begins with XPSPRM, that member will be used to initialize the agent configuration. A member name that does not begin with XPSPRM is ignored. If the statement or the member is not included, that agent will default to member XPSPRM00. (An agent started with a non-default XPSID will use member XPSPRM0x, where **x** is the XPSID.)

The optional **TCPXLBIN** DD statement specifies a dataset of ASCII and EBCDIC translation tables, for example `//TCPXLBIN DD DISP=SHR,DSN=your.translat.table`. The agent reads it in the components that communicate with OpCon, submit jobs, and serve job output (JORS), when each component starts. The dataset must meet the following requirements:

- The record length (LRECL) is 256
- The first record begins with the text `*TCP/IP translate tables`
- The second record is the ASCII-to-EBCDIC table, and the third record is the EBCDIC-to-ASCII table

If the TCPXLBIN DD statement is not present, or the dataset does not meet these requirements, the agent uses its built-in tables, which translate between code pages 819 and 1047. For the tables used by the SMAFT server and agent, refer to [Translation tables in SMAFT server and agent](reference/translation-tables.md).

Next, you should review your installation agent run-time options in XPSPRM00.

The XPSPRM00 member that the installation creates in INSTLIB sets MACHINEID and contains a commented-out line for most of the other parameters. The agent uses the built-in default for any parameter that is not specified, so apart from MACHINEID a new installation runs with the defaults shown in [Run-time parameters](#run-time-parameters). To override a default, uncomment that parameter's line and change its value. Uncomment only the parameters you need to change.

The following example shows the current parameter settings that the agent displays in message XPS021I:

:::note
If you are planning to use the step restart capability of SMA Opcon, you should change the RESTART parameter to RESTART=Y and review the defaults assigned to the parameters in the Restart section.
:::

```text
XPS021I - CURRENT STORED PARMS FOR ZOS1                       
MACHINEID=ZOS1                OPCON/XPS MACHINE NAME      
PORT=3100                     LSAM PORT                   
JORSPORT=+1 (3101)            JORS PORT                   
PROCESS=30                    PROCESS COUNT               
USEJMR=NO                     JMR USER FIELD              
INTV=00.00.20                 WAKE UP INTERVAL            
SPINOFF=Y                     Spin Log Each Night         
TRIGGER-RETPD=045             Trigger retention days
JCLDD=XPSJCL                  DEFAULT JCL LIBRARY         
OVERRIDE-DD=TEMPJCL           DEFAULT OVERRIDE LIBRARY    
JOBRC=MAXRC                   RC for failure check        
QUEUED-IS-RUNNING=N           Show queued jobs as running 
FORCE-SYS-AFF=N               Force System affinity       
RESTART=Y                     Step restart active?          
RESTORE-COND-CODES=Y          Return codes for skipped steps
GDGOPT=A                      GDG option                    
DUPDSNACT=N                   Dup Dataset Action            
RESDSNACT=S                   Dup Dataset Action on restart 
XPRLIST=00                    Dataset exclude list          
AUTOSTEP=Y                    Automatic step selection      
SYSPLEX=N                     LSAM on SYSPLEX?            
TCPIP=                        TCP/IP Task Name            
SMF15=K                       SMF Type 15 Disposition     
SMF64=K                       SMF Type 64 Disposition     
TRACLASS=                     Dynamic Tracking Classes    
TRACLAS8=                     Dynamic Tracking Class Mask 
TRACMASK=                     Dynamic Tracking Mask       
TRACSCHD=                     Dynamic Tracking Schedule   
USERID=                       Default USER                
XPSDYNAM=IEESYSAS             Dynamic task proc           
MSGCLASS=A                    REXX SYSOUT CLASS           
MLWTO=Y                       Multi-line WTO Triggers     
SPFAUDIT=N                    Log ISPF User Chgs          
LOG-UNIT=                     LSAMLOG allocation unit     
LOG-VOLUME=                   LSAMLOG allocation volume   
RECOVERY=PROMPT               Recovery Option             
SUBSYS=JES2                   JES Subsystem               
TRACE=N                       Trace Status                
SETQUES=(JOB=120;MSG=3840;DSN=480;WTO=480;EVT=240)        
```

:::note
- Leading spaces are ignored, but a line that begins with 16 or more spaces is skipped
- Lines that begin with `*`, `#`, or `;` are treated as comments and ignored
- All characters after the first space following an entry on the line are considered comments
- Multiple parameters on a single line must be separated by commas. Commas may be used for continuation, but they are optional between lines
- Parameter names are not case sensitive. The agent translates parameter names to uppercase, so `machineid=ZOS1` and `MACHINEID=ZOS1` are equivalent
- Hyphens and underscores in parameter names are equivalent. For example, `TRIGGER-RETPD=45` and `TRIGGER_RETPD=45` set the same parameter. This documentation uses hyphens
:::

### Syntax

[@systemname ]parameter=[option][,parameter=[option]]...

The optional *@systemname* prefix can be used to filter the input records. Any records beginning with an **@systemname** will be skipped, unless **systemname** matches the current system name, as defined in the static system symbol SYSNAME.

### Run-time parameters

|Parameter |Default |Details |
|--- |--- |--- |
|ADOPT|*Blank*|Determines if the agent can become the primary LSAM authority during failover.<ul><li>Valid values are Y (yes) and N (no) or a system name.</li><li>The named system will be eligible to become the primary LSAM.</li></ul>|
|EVENTPASS|20 asterisks ********************|Sets the event control password to be used for all external messages to the SAM, regardless of Userid.|
|FORCE-SYS-AFF|No|If Yes, the jobs will be submitted with affinity for submitting system.<ul><li>This is useful in a test environment with a MAS, but with OpCon on only one system.</li></ul>|
|INTV|00.00.20|This value determines the maximum delay for external resource recognition (batch triggers, Pre-run Data Triggers, and so forth).<br /><br/>A valid value must use the following syntax: `hh.mm.ss`.|
|JCLDD|XPSJCL|Sets the default DDNAME in the agent JCL Proc. It is used to locate JCL for any batch Job Start request from the SAM that does NOT have a DDNAME assigned.|
|LSAM|Y|In a Sysplex environment, determines which agent is running as the primary LSAM.<ul><li>This parameter has no affect if SYSPLEX=N is coded. For information on the SYSPLEX parameter, refer to SYSPLEX.</li><li>Valid values are Y (yes), N (no) or a system name.</li></ul>|
|LOG-UNIT|*Blank*|Specifies a generic or esoteric name for a group of DASD devices for LSAMLOG allocation.<br /><br />1 - 8 character name or blank.|
|LOG-VOLUME|*Blank*|Specifies a specific volume serial for LSAMLOG allocation.<br/><br/>1 - 6 character name or blank.|
|MACHINEID|*|Defines the name of the agent.<ul><li>If set to an asterisk (*), the agent uses the system name from SYSNAME.</li></ul>The name may be up to 8 characters long and must match the name entered for the Machine in the SMA Opcon Enterprise Manager.<br/>Valid characters are A through Z, 0 through 9, `#`, `$`, and `@`. The agent translates the value to uppercase.|
|MSGCLASS|A|Defines the MSGCLASS allocated to dynamic REXX tasks.<br/>The class is one character, A through Z or 0 through 9, and must be a valid output class specified at JES initialization.|
|MLWTO|YES|Determines if the agent should process minor lines of multi-line console messages.<br/>Valid values are YES and NO.|
|OVERRIDE-DD|TEMPJCL|The name of a DD statement in the agent JCL to use as the default override DD, if one is not specified in the job definition.<br/>A blank value means that there is no default.|
|XPSDYNAM|IEESYSAS|Identifies the cataloged procedure to use for dynamic tasks (REXX and Operator Command events).<br/><br/>The value also forms the procedure portion of the STARTED-class key SAF uses to assign a USERID to each dynamic address space. See [STARTED class — dynamic event address space USERID](reference/saf-resources.md#started-class-dynamic-event-userid).|
|PORT|3100|The port for the TCPIP HOST IP address.<br/>This value must be a valid TCP/IP port number and cannot be used by any other process.|
|JORSPORT|+1|Port number for JORS, expressed as an offset from PORT or as an absolute port number.<br/>This is always stored as a relative offset, so it changes when PORT changes.<br/>JORSPORT=+0 disables the JORS server. JORSPORT=0 does not disable JORS; the agent keeps the previous offset.|
|PROCESS|030|A number defining the maximum number of jobs the agent can simultaneously manage (1 – 512).<br/>This value is used during the agent's first initialization after an IPL to determine CSA usage. Refer to [CSA storage allocation](advanced-features/csa-storage.md) to determine the impact of this parameter. After initialization, the maximum process count allowed will be limited by the initial allocation.<br/>The operator command `F lsamname,PROCESS=0` can be used to prevent jobs from starting, similar to setting the machine to LIMITED. PROCESS=0 in XPSPRMxx is ignored.<br/>PROCESS=RESET will cause the agent to reset the process count to the value it had before PROCESS=0 was used.|
|RECOVERY|PROMPT|Determines the agent's behavior during recovery from a system failure.<br/>Upon reactivation, the agent searches the RECLOG for jobs that were running at the time the system went down.<br/>If any are found, the operator may be prompted or the agent automatically sends termination messages to the SMANetCom.<br/>If prompted, the operator may select to ignore executing job terminations (for instance, if they were already terminated by the Scheduler and restarts are waiting).<br/>Valid values are PROMPT and AUTO.|
|RESTORE-COND-CODES|YES|Determines whether captured condition codes are restored to the steps that a restart skips.<br/><br/>The agent captures the condition code and abend code of every step on every run. That capture is unconditional and is not controlled by this parameter. This parameter determines only what is done with the captured values when the job is restarted.<br/><br/>If YES, the agent restores the captured codes to the skipped steps, so that backward references in `COND=` and `IF/THEN/ELSE` logic evaluate as though the full job had run.<br/><br/>Setting this parameter to "NO" will leave the skipped steps in "not run" status.|
|SETQUES|Automatic calculations using PROCESS=|Raises the default queue limits. Refer to CSA Storage Allocation prior to setting these values.<br/>Extended CSA (ECSA) is consumed in proportion to these values.<br/>Valid queues include: (JOB=nnn [;MSG=nnn] [;DSN=nnn] [;WTO=nnn] [;EVT=nnn]). Separate the operands with semicolons (`;`).<br/><br/>SETQUES can only raise a limit. The default for each of the JOB, MSG, DSN, and WTO queues is the larger of its size at PROCESS=30 (JOB=120, MSG=3840, DSN=480, WTO=480) and a size calculated from PROCESS (JOB=4×PROCESS, MSG=64×PROCESS, DSN=16×PROCESS, WTO=16×PROCESS). The EVT default is 240. A value lower than the default is ignored.<br/><br/>Note: These must be defined in XPSPRMxx since they are not dynamic. The queues are sized only when the agent control block is first built, and the MODIFY command rejects SETQUES= with message XPS024E.|
|SPINOFF|Y|Determines if the agent automatically spins off a new LSAM LOG dataset each day at midnight.<br/>If set to N, a SPINLOG command (F lsamname,SPINLOG) should be scheduled each day to ensure the log does not exceed allocated space.<br/>If set to Y, the agent automatically manages the log.<br/>Valid values are Y (yes) and N (no).|
|SYSPLEX|N|Determines if the agent is running in a SYSPLEX environment.<br/>If Y, the XPSPLEX task is automatically started when the agent is started.<br/>Valid values are Y (yes) and N (no).|
|XPSPLEX|XPSPLEX|The name of the started task PROC for SYSPLEX communication.|
|PLEXGRP|*Blank*|The Sysplex XCF group name. The XPSPLEX task sets this value from the agent version when it joins the XCF group, so a value you code is replaced when XPSPLEX starts.|
|SUBSYS|JES2|The JES subsystem name the agent uses.<br/>Specify `*` to use the subsystem that the agent task is running under.|
|SMF15|K|Determines if the dataset trigger records are deleted or left in the SMF Data Sets.<br/>SMF must be recording record type 15 for JOB, STC and TSU SUBSYS for all dataset triggers.<br/>If D, the XPS390 SMF exit XPSU83 deletes the records after DSN trigger filtering.|
|SMF64|K|Determines if the VSAM trigger records are deleted or left in the SMF Data Sets.<br/>SMF must be recording record type 64 for JOB, STC and TSU SUBSYS for all VSAM triggers.<br/>If D, the XPS390 SMF exit XPSU83 deletes the records after DSN trigger filtering.|
|SPFAUDIT|N|Determines if the agent issues XPS083I messages for ISPF Users that update or delete DSN Table entries.<br/>Valid values are Y (yes) and N (no).|
|TCPIP|*Blank*|Identifies the Host TCPIP application name on the z/OS machine.|
|TRACLASS|*Blank*|Defines an optional list of one to eight JES single character execution classes to monitor for external job tracking (e.g., TRACLASS=PR places all jobs in JES execution classes 'P' and 'R' in the current SAM schedule and will track them to completion).<br/><br/>Note: The continuation character C, in column 72 of the job card, bypasses this option.|
|TRACLAS8|*Blank*|When using 2-8 character job classes, this parameter will be used as a mask to match the class. The syntax is the same as used with TRACMASK.|
|TRACMASK|*Blank*|Defines a job name mask of eight characters (e.g., **PROD\*\*\*\***) for SMA Opcon external job tracking.<br/><br/>Note: The continuation character C, in column 72 of the job card, bypasses this option.|
|TRACSCHD|AdHoc|Defines the default schedule name for external job tracking.|
|TRACE|N|Defines the trace level for the agent.<br/>Valid values include: <ul><li>Up to nine digits 1 – 9.</li><li>Y sets tracing for all levels.</li><li>N or 0 disables tracing.</li></ul> Note: This parameter is used for debugging purposes only.|
|TRIGGER-RETPD|45|Sets the number of days to retain unreferenced "passive" triggers.<br/><ul><li>Must be between 7 and 365, or 0.</li><li>If set to '0', no triggers will be expired.</li></ul>|
|USEJMR|NO|Controls the use of the JMRUSEID field by the agent tracking exits.<br/>If YES, the agent uses the entire field.<br/>If NO, the agent does not use the field at all.<br/>A number from 0 – 63 can be used to specify the offset within the field that is used for a single bit flag.<br/><br/>Note: USEJMR=NO is normally required to coexist with TWS. Enabling USEJMR may improve performance in some cases.|
|USERID|*Blank*|Installation default for the USER= parameter on the JOB card.<br/>The agent uses this value only when the OpCon job has no **Batch User** set **and** the submitted JCL does not already specify USER=.<br/><br/>Specify NONE to disable — the agent then emits no USER= and JES applies installation defaults.<br/><br/>See [Security setup](#security-setup) for the full precedence order.|
|VERBOSE|N|If `VERBOSE` or `VERBOSE=Y` is coded, the agent displays the current parameters (message XPS021I) after it processes the parameter input.|
|RUNMODE|Prod|When set to RUNMODE=TEST, batch jobs will be submitted with TYPRUN=SCAN and success or failure will be determined by the JCL scanner.|
|JOBRC|MAXRC|Determines how the job failure criteria are applied.<br/>Valid values are MAXRC, LASTRC, or JCL.<ul><li>MAXRC - The highest return code in the job is tested.</li><li>LASTRC - The return code from the last step that ran is tested.</li><li>JCL - On z/OS 1.13 or higher, uses the test specified by JES defaults or the jobcard JOBRC parameter.</li></ul>|
|QUEUED-IS-RUNNING|NO|By default, z/OS batch jobs show "Pre-run" status after submission to JES, then switch to "Running" when they start running. Setting this parameter to "Yes" will make the job show that it is running as soon as it is submitted.<br/>This may effect automation triggers based on job status changes.|
|RESTART|NO|If YES, Restart support is active.<br/><br/>If NO, the Restart support is not active.<br/><br/>Note: If a user requests a Step restart when this support is disabled, the job status is set to 'Prerun failed' with message 'Restart not Active.'|
|GDGOPT|ABSOLUTE|Method used to reset the base generation for Generation Data Groups during a restart.<br/>Valid values include:<ul><li>NONE: Do nothing.</li><li>ABSOLUTE: Reset to the base recorded during the last run.</li><li>RELATIVE: Reset to the highest base that allows all the remaining references to resolve successfully without skipping generations.</li><li>CATALOG RESYNC: Set the base so that the highest relative generation created in bypassed steps references the current generation.</li></ul>|
|DUPDSNACT|NONE|Action to take when a dataset to be created is already cataloged during a normal run.<br/>Valid values include:<ul><li>NONE: Do nothing.</li><li>SCRATCH: Scratch the dataset.</li><li>REUSE: Convert DISP=NEW to DISP=OLD to reuse the existing allocation.</li></ul>|
|RESDSNACT|SCRATCH|Action to take when a dataset to be created is already cataloged during a restart.<br/>Valid values include:<ul><li>NONE: Do nothing.</li><li>SCRATCH: Scratch the dataset.</li><li>REUSE: Convert DISP=NEW to DISP=OLD to reuse the existing allocation.</li></ul>|
|AUTOSTEP|YES|Automatic restart step selection. As the job runs, the agent evaluates each completed step and records the nearest step from which the job can safely be restarted, so that a restart does not require an operator to work out the restart point. The recorded step is reset to null when the job ends normally.<br/>Valid values include:<ul><li>YES: Select and record the nearest recoverable restart step as the job runs - reset to null if good EOJ.</li><li>NO: Do not select a restart step automatically. The restart step must be supplied with the restart request.</li></ul>|
|XPRLIST|00|Two-character suffix for the XPRLSTxx member to load as the dataset cleanup filter table. Refer to [Dataset Cleanup Filter Table](advanced-features/xprlist.md) for filter entry syntax, wildcard patterns, and operator commands.|

The agent accepts the `PROTOCOL`, `STEPMSGS`, and `JOB-CARD-RESTART` keywords but ignores them; they have no effect. If a keyword is not recognized, the agent issues message [XPS024A](machine-messages.md), ignores the keyword, and continues with the next parameter.

:::note
The agent reads the XPSPRMxx member when it builds its control blocks: at the first start after an IPL, and at the restart that follows a RESET=S command. The member is also read when you enter `F lsamname,XPSPARM=xx`. A normal stop and start of the agent does not re-read the member. Changes to Parameters after IPL should be done using the operator command [F lsamname,parm=option]. If the parameter change is to be permanent, it should also be made to XPSPRMxx so it is not rolled back at the next IPL.
:::

:::caution SMF15=D and SMF64=D delete SMF records permanently
Setting `SMF15=D` or `SMF64=D` causes the XPSU83 exit to delete records after dataset trigger filtering, so those records never reach `SYS1.MANx` and never appear in an SMF offload. This reduces SMF volume, which is why the option exists, but the deletion is not recoverable and it affects more than triggering:

- **SMF type 15** records non-VSAM dataset closes. Deleting them affects dataset-level audit trails, chargeback and capacity reporting, and any security monitoring that consumes type 15.
- **SMF type 64** records VSAM dataset closes, with the same consequences for VSAM activity.

The shipped default for both parameters is `K`, which keeps the records. Before changing either to `D`, get agreement from whoever owns SMF consumption at your site — typically the capacity planning, chargeback, or security teams — because the records cannot be recovered afterwards.
:::

## Security setup

Security for batch job submission and file permissions is provided through the Security Access Facility (SAF) that is used by all z/OS Security Packages. Every security package has the ability to "authorize" a submitter for a given job. Once you have set up your base installation security definitions for OPCON01 (STARTED CLASS), you must provide for job submission and OMVS communications or define the agent as a "Trusted User." Standard RACF commands are used to define the *lsamname* agent as a *surrogate* submitter for batch jobs. This must be done for each userid the agent will submit jobs under.

### USER= assignment on the JOB card

When the agent submits a batch job, it determines the USER= value on the JOB card in this order:

1. If the OpCon job specifies a **Batch User**, the agent forces that value onto the JOB card and replaces any USER= already present in the JCL.
2. Otherwise, if the submitted JCL contains USER=, the agent keeps that value.
3. Otherwise, if the [USERID](#run-time-parameters) parameter is set in XPSPRMxx, the agent uses that value.
4. If none of the above apply, the agent emits no USER= and JES applies the installation defaults.

:::note
Setting the **Batch User** to `NONE` is a special case: the agent skips step 1, keeps any USER= already in the JCL, and otherwise defers to the installation defaults. Setting `USERID=NONE` in XPSPRMxx disables step 3.
:::

Example RACF commands allowing agent submission of batch jobs:

1. Define resource profiles in the SURROGAT class for each user who needs to allow others to be surrogate users.

        RDEFINE SURROGAT execution-userid.SUBMIT UACC(NONE) OWNER(execution-userid)

2. Specify that another user can act as a surrogate.

        PE execution-userid.SUBMIT CLASS(SURROGAT) ID(OPCON01) ACCESS(READ)

3. Validate that an execution-userid can be submitted by OPCON01.

        RLIST SURROGAT execution-userid.SUBMIT AUTHUSER

4. Activate the SURROGAT class.

        SETROPTS RACLIST(SURROGAT) REFRESH

In addition to SURROGAT authority, your agent task also needs an OMVS Segment defined. This is a particular requirement of RACF that authorizes the agent to use the z/OS TCP/IP API. All that is needed is a unique UID value. No other OMVS options are required. The RACF Command is **ALU OPCON01 OMVS(UID(nnnnnnnn))** where nnnnnnnn is any number from 0 to 2147483647.

For what this does and does not imply about running UNIX System Services work from OpCon, refer to [UNIX System Services and zFS](reference/uss-and-zfs.md).

## OpCon userid in the z/OS Agent

The JCL editor in the z/OS Job Details allows the OpCon user to save JCL to the mainframe file system. To enforce z/OS security, the OpCon userid is mapped to a z/OS userid for access testing. There are two basic strategies for defining the userids.

### Matching userids

If the OpCon userid matches a z/OS userid exactly, then the mapping is trivial.

### Partial matching without Windows domain

If the OpCon userid is longer than eight characters, the first eight characters will be used as the z/OS userid.

### Partial matching with Windows domain

If the OpCon userid is in the form domain\user, as when Windows authentication is used, the first eight characters following the separator will be used as the z/OS userid.

For example, if the OpCon user is "CORP\johndoe", the z/OS userid will be "JOHNDOE".

### Distributed identity mapping

The agent will attempt to map the full OpCon userid to a z/OS userid through distributed identity mapping, with registry name "OPCON", using a standard SAF call. If the identity mapping fails, then the z/OS userid will be obtained using the previous rules.

Distributed identity mapping is defined and enabled by the z/OS security administrator.

#### Defining distributed userids to the z/OS security system

##### RACF

Distributed identity mapping in RACF is enabled by activating and RACLISTing the IDIDMAP class:

    SETROPTS CLASSACT(IDIDMAP) RACLIST(IDIDMAP)
Ids are mapped with the RACMAP command:

    RACMAP id(ZOSUSER) map userdidfilter(name('OpConUser')) registry(name('OPCON'))

    RACMAP id(SYSPROG) map userdidfilter(name('ocadm')) registry(name('OPCON'))

Full Windows userids, with domain, are supported:

     RACMAP id(ZOSUSER) map userdidfilter(name('Domain\OpConUser')) registry(name('OPCON'))

Wildcard mapping can be used to assign a default:

     RACMAP id(ZOSUSER) map userdidfilter(name('*')) registry(name('OPCON'))

Changes to the identity mapping will become active when the IDIDMAP class is refreshed:

     SETROPTS RACLIST(IDIDMAP) REFRESH

For more details, consult the *Distributed Identity Filters* section in the **z/OS Security Server RACF Security Administrator's Guide**.

##### CA-Top Secret and CA-ACF2

The CA-Top Secret and CA-ACF2 products also support distributed identity mapping.

Consult the appropriate product manuals for details.

## CA-Top Secret requirements

In the following figure, we use standard TOP SECRET commands to define the necessary permissions to OPCON datasets, and then add *lsamname* to the Started Task Class. We then define the *lsamname* agent as a *surrogate* submitter for Batch Jobs. We then give *lsamname* an OMVS segment descriptor allowing native IP communication.

Top Secret definition examples:

```text
TSS PER(lsamname) DSN(OPCON.) ACC(ALL)
TSS ADD(STC) PROC(lsamname) ACID(lsamname)
TSS ADD(OPER) SURROGAT(lsamname.SUBMIT)
TSS ADD(lsamname) UID(0) GROUP(OMVSGRP) DFLTGRP(OMVSGRP) -OMVSPGM(/bin/sh)
```

## SMF parameters

You must provide the following SMF environment for the z/OS Agent.

- For dataset resource monitoring, ensure that the following SMF Types are being recorded:
  - Type 14 & 15 Records for non-VSAM datasets.
  - Type 17 records to detect dataset scratch (delete) operations. Type 17 recording is optional and only required if you plan to use the SCR (scratch) trigger condition. Many installations choose not to record Type 17 due to the high volume of records generated.
  - Type 64 records for VSAM datasets.
  - Type 61 and 65 records to detect catalog actions.
- For job tracking, ensure that SMF type 30 records (subtypes 1 and 4) are being recorded. The IEFU84 exit uses the job start and step end records.
- Exits IEFU83, IEFU84, IEFUSI, and IEFUJV must be active for the batch (default or JESx) and STC subsystems; and IEFU83 must be active for the TSO subsystem.

:::note
Batch jobs run in a JES subsystem. If the JES subsystem is separately defined in the SMF parameters, all of the batch exits must be active (IEFUJV, IEFUSI, IEFU83 and IEFU84).

```shell
SUBSYS(JES2,EXITS(IEFUJV,IEFUSI,IEFU83,IEFU84))
```

:::

SMF minimum customization requirements:

```text
ACTIVE                          /* ACTIVE SMF RECORDING            */
DSNAME (SYS1.MAN1,
        SYS1.MAN2,
        SYS1.MAN3) 
NOPROMPT                        /* DO NOT PROMPT OPERATOR          */
REC (PERM)                      /* TYPE 17 PERM RECORDS ONLY       */ 
MAXDORM (3000)                  /* WRITE IDLE BUFFER AFTER 30 MIN  */ 
STATUS (010000)                 /* WRITE SMF STATS AFTER 1 HOUR    */
JWT (0400)                      /* 522 AFTER 4 HOURS               */ 
SID (SYS1) 
LISTDSN                         /* LIST DATA SET STATUS AT IPL     */ 
SYS (NOTYPE (16,18:19,66:69) , EXITS (IEFU83, IEFU84, IEFUJV, IEFUSI),
    NOINTERVAL, NODETAIL)
```

The above example shows type 14, 15, 17, 30, 61, 64, and 65 records being recorded. The type 14 and 15 SMF records can become voluminous and many shops do not wish to record them on a daily basis due to the impact on SMF Data Set (MAN1, MAN2, and so forth) capacities. Thus, you may request that XPS390 not allow the writing of these records to the SMF data sets. Use the SMF15= and SMF64= options in XPSPRMnn to control whether or not these SMF records are actually written to the SMF data sets.

The IKJTSOxx Parmlib member must be updated to reflect that the XPSPAUTH program is an Authorized TSO Command.  Optionally, add the XPSCOMM program so it can be called as a TSO command.

## TSO parameters

:::tip Example

```text
AUTHCMD NAMES( +
… +
XPSPAUTH             /* OPCON                    */ + 
XPSCOMM              /* OPCON                    */ + 
…
```

A senior MVS Systems Programmer should have the authority to implement the IKJTSOxx Parmlib member changes using the TSO PARMLIB command.

The SMA Opcon ISPMLIB and ISPPLIB libraries are required in the TSO Logon Proc for each user of SMA Opcon that also has a TSO logon, or a CLIST or EXEC can be written using LIBDEF to provide access.

### Library authorization

Most all of the SMA Opcon LINKLIB library contents require APF authorization.

In the default configuration, the following members require LINKLST access:

- XPSASCRE
- XPSEVENT

If your installation standards do not allow the addition of libraries to APF list or LINKLST concatenations, you have to copy the contents of the SMA Opcon LINKLIB to defined libraries with the proper APF and LINKLST characteristics (e.g., SYS1.LINKLIB). However, your installation and maintenance procedures for XPS390 need to reflect the changes so subsequent maintenance releases applies properly. SMA supplies an IEBCOPY job in highlevel.midlevel.INSTLIB(LINKLST) to perform a link list copy.

With some customization, it is possible to run the z/OS agent without updating the link list.  This can also be used to support multiple versions of the agent for testing.

- Modify all JCL that references agent programs with the appropriate JOBLIB or STEPLIB.
 - On a SYSPLEX, set the XPSPLEX parm to use an XPSPLEX PROC with a STEPLIB matching the agent.
- Make a copy of the IEESYSAS system procedure, adding a STEPLIB for the agent library.
  - Modify the XPSDYNAM entry in XPSPRMxx to identify the copy.
- Load XPSASCRE into LPA.
  - SETPROG LPA,ADD,MODNAME=XPSASCRE,DSNAME=OPCON.V210004.LINKLIB

### JCL and REXX library

JCL for batch jobs and programs for dynamic REXX jobs must be located in libraries allocated to the agent. To add, remove, or change a library allocation: change the agent JCL, then stop and restart the agent using the RESET=C command or using a STOP and a START command. There are no restrictions on the DD names or library concatenations.

A job definition names a DD statement, not a dataset name. This is a deliberate design decision. The agent can read only those libraries that have been allocated to its started task, so a job definition — whether mistaken or malicious — cannot cause the agent to read a dataset that the installation has not already approved. The set of readable libraries is fixed by the started task JCL and is therefore controlled by whoever owns that JCL.

The trade-off is that adding a JCL library requires a change to the agent started task and a restart, which places the owner of the started task in the path of routine job onboarding. Sites that add libraries often should plan the concatenations accordingly, since there is no limit on the number of libraries in a concatenation.

A library with a DD name beginning with 'TEMP' is eligible for temporary member processing, and must be writable by the agent task.

## Sysplex configuration

### Configuration the z/OS LSAM and PSAM environment

When scheduling more than one machine in a z/OS environment two options are available. Each option has its own unique benefits and uses.

1. **Scheduling Sysplex LSAMs or JES MAS from a master system.** This option requires a Sysplex configuration. Only one machine that participates in scheduling is defined to SAM ("Machine ID") and the LSAM on that system manages the routing of all JCL, regardless of the Sysplex member on which it eventually runs. This is the recommended option for Clients utilizing a single Sysplex or JES2 Multi-Access Spool (MAS) configuration. In this configuration, one system is chosen as the master (Initiates an "LSAM" Gateway) and all others in the participating Sysplex are partition/Plex clients (Initiates a "PSAM" Monitor) whether or not they share spool or DASD volumes. The primary LSAM is defined in the SAM "Machine ID" option.
2. **Scheduling independent machines.** This option requires that every machine that participates in scheduling be defined to SAM and the agent on each system submits all JCL for that system. This is the recommended option for Clients utilizing separate JES2 environments. In this configuration, every system is considered a master (Initiates an "LSAM") and the system on which JCL submission and execution occurs is defined in the SAM "Machine ID" option.

Both the above options can be used in the same Data Center. This is especially helpful in outsourcing or consolidated service environments. Dependencies among and between LSAMs and PSAMs in the data center aresupported by SMA Opcon SAM engine. Whether or not the agent main task runs as an LSAM or a Sysplex PSAM is controlled by runtime parameters on z/OS (LSAM=Y/N and SYSPLEX=Y/N). The default is to run as an LSAM master with Sysplex support turned off (SYSPLEX=N).

The "Machine ID" value is up to 8 characters, system name defined in the IEASYMxx member or any other suitable reference. Refer to the SAM installation procedure for details on adding the z/OS machine name to the HOST definition parameters on the SMA Opcon Scheduler platform.

### Scheduling independent machines

When you are not running a Sysplex, the selection of a configuration for XPS390 is easy. It must be set up as individual machines with separate Machine IDs within SAM. Each agent has its own copy of JCL libraries, PROCLIBS, and so on. SAM handles all routing of work. You should not use NJE to send scheduled production jobs from one system to another in a local network -- use SMA Opcon to submit the job where it runs.

Configuration #1 - Independent LPAR Scheduling

![Configuration #1 - Independent LPAR Scheduling](../static/img/Configuration-1-Independent-LPAR-Scheduling.png "Configuration #1 - Independent LPAR Scheduling")

Each machine has all SMF Exits Installed, XPSPRMxx defined, etc. -- just as with a single machine installation. Each XPSPRMxx has the LSAM=Y and SYSPLEX=N options set. The SMA Opcon SAM HOST file, DNS, or SMA Opcon machine definitions contains the IP addresses for all three machines and their respective MACHINEIDs.

### Scheduling a SYSPLEX

When configuring a Sysplex, the selection of a configuration for XPS390 depends upon your installation "Operational Profile".

Configuration #2 - Sysplex Scheduling

![Configuration #2 - Sysplex Scheduling](../static/img/Configuration--2-Sysplex-Scheduling.png "Configuration #2 - Sysplex Scheduling")

When Scheduling a Multi-Access Spool (MAS) environment, the machine that submits the batch JCL, the machine that converts the JCL (loads the Procs defined in the job), and the machine that runs the resulting job may all be different. JES2 MAS and JES3 Local processor support is only available in a Sysplex environment (any CF level). In the above example, we define the Primary LSAM as a "Gateway" for both SYSA and SYSB in the SAM Server. The Machine ID is the target system for the jobs within the MAS/Sysplex and the Gateway is always the Primary LSAM machine.

For this configuration option to function properly, the environment must employ a Sysplex (at any CF level). Workload Manager does not interfere with schedule operation when a Master Gateway is used. Also, you may use JES2 /*ROUTE XEQ records in JCL to route jobs to machines within the MAS and XPS390 tracks each job with no problem. However, we suggest using the Machine-id feature in SMA Opcon to route work to dedicated machines.

Within JES, the Converter/Interpreter routine is charged with Proc access and the resolution of symbolic variables. Since the JES2 Proc is most often located in SYS1.PROCLIB -- AND -- since some shops have a different SYS1.PROCLIB for each machine, the concatenation of PROC00 may not support JCL submission and conversion on every machine in the JES2 MAS. For this reason, we recommend one LSAM as the "Master" in a MAS environment. On JES3 all CI processing is done on the Global processor so the primary LSAM may be on any machine.

Each machine in the production Sysplex must have all the SMA Opcon Exits Installed, XPSPRMxx defined, etc. -- just as with a single machine installation. The Master Gateway's XPSPRMxx has the LSAM=Y option set. All other LSAMs in the Sysplex have the LSAM=N option set, or all machines may share the XPSPRMxx file, with LSAM=system identifying the primary system. The SMA Opcon Server HOST file, DNS, or SMA Opcon machine definition contains the IP addresses for the Primary LSAM gateway name only. Access to other systems in the Sysplex is handled entirely by the Gateway LSAM via XCF.

As illustrated in the figure under [Scheduling a SYSPLEX](#scheduling-a-sysplex), you may "mix-and-match" Gateways and independent LSAMs in the SAM configuration, as well as JES2 and JES3 systems. However, if all the LSAMs are members of the same Sysplex, then XPS390 can use the Sysplex message facility to route job submission from a single gateway, even across two or more JES2 MAS environments. In that case, all LSAMs, except the master gateway(s) must be running a PSAM environment.

### OpCon requirements for Sysplex operation

Each LSAM in the SMA Opcon Sysplex must have unique OPCONxx Proc (where 'xx' is a unique suffix such as 01 -- 99) characteristics and matching XPSPRMxx member. There are several key elements to managing Sysplex scheduling via SMA Opcon.

1. The OPCONxx Proc must be unique or must have unique overrides for each system. It is distributed as separate Procs, assuming a common Proclib. The RECLOG DD is a generation data set that requires a unique name on each machine. This can be done most easily with system symbols. The XPSPRMxx member should be unique for each system, or contain system specific overrides.
2. Having only one Proc name (e.g., OPCONXPS) is a desirable feature for scalability. The RACF or SAF definitions only need to be done once (in a shared security DB).
3. The primary LSAM Machine ID and IP address must be defined to the SAM HOSTS file, DNS, or SMA Opcon Machine definition. All other Machine-Ids in the Sysplex are defined through the Gateway machine id.
4. The XPSPLEX started task must be running at all times on all machines that schedule production jobs. The XPSPLEX task cannot be shutdown while the OPCONxx task is running.

### Operating Sysplex sub-groups

If your shop has one large Sysplex housing multiple logical production images, you need a Gateway primary LSAM for each production image (or group). Each group may contain any number of PSAMs. The primary LSAM and all PSAMs in each group must share a common XPSID, and each group must have a different XPSID.
