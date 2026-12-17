---
sidebar_label: 'Process'
title: z/OS Agent installation process
description: "Step-by-step installation procedure for the z/OS Agent, from extracting the XMIT file through running STAGE1 and STAGE2."
tags:
  - Procedural
  - System Administrator
  - Agents
---

# Installation process

## What is it?

The procedure for installing the z/OS Agent. You extract the installation file, build the staging JCL, run STAGE1 and STAGE2, and add production JCL and REXX libraries to the agent.

The z/OS Agent environment is straightforward. The installation libraries are created and a logging data set is defined. Library creation is carried out by a set of JCL created by an ISPF dialogue.

Once the z/OS libraries are functional, we need to provide security, SMF, and z/OS customization before testing XPS390:

1. Extract the XMIT file from the zip archive.
2. Upload the XMIT file in binary format to a dataset with 80 byte fixed length records (FB-80).
3. Enter TSO command RECEIVE INDATASET(your.dataset.name).
4. When prompted, enter DATASET('OPCON.V230101.INSTLIB') to restore the initial INSTLIB.
5. You can substitute another name, but the low level qualifier must be INSTLIB.
6. If you press **Enter** without entering a name, the dataset is created with the current TSO user's ID. Rename it to your desired installation name.
7. From an ISPF session, enter the TSO command EXEC 'OPCON.V230101.INSTLIB(BUILDJOB)'.
8. Fill in the panel options and press **Enter** to create the STAGE1 job and customize the installation members.

   The panel shows the following fields. Every field except **Volume** is required.

   |Field|Default|Description|
   |--- |--- |--- |
   |**DSN prefix**|The name of the library you run BUILDJOB from, without the `.INSTLIB` qualifier (for example, `OPCON.V230101`)|The high-level and middle-level qualifiers for the agent libraries and the `LSAMLOG` GDG.|
   |**Machine name**|The system name (SYSNAME) of the system you run BUILDJOB on|The agent machine name. It must match the machine name defined in OpCon. The value sets MACHINEID in the XPSPRM00 member and forms part of the `LSAMLOG` GDG name. Enter up to 8 letters, digits, or the characters `#`, `$`, and `@`.|
   |**Installer ID**|Your TSO user ID|Forms the job names of the installation jobs (for example, *installerid*1 for STAGE1 and *installerid*2 for STAGE2) and is the NOTIFY= user on the installation and IVP jobs.|
   |**Job ACCT**|*Blank*|The accounting information on the job cards of the installation and IVP jobs.|
   |**Job CLASS**|A|The job class for STAGE2, the IVP jobs, and the other jobs that BUILDJOB creates in INSTLIB. The STAGE1 job card is coded with CLASS=A.|
   |**Job MSGCLASS**|X|The message class for STAGE2, the IVP jobs, and the other jobs that BUILDJOB creates in INSTLIB. The STAGE1 job card is coded with MSGCLASS=X.|
   |**DASD UNIT**|*Blank*|The unit name for the libraries that STAGE1 allocates. The IVP jobs also use it for their test datasets.|
   |**Volume**|*Blank*|The volume serial for the libraries that STAGE1 allocates and for the log generation that the INITLOG job creates. The field can be blank.|
   |**Model load library**|SYS1.LINKLIB|An existing load library. STAGE1 allocates the agent LINKLIB with the DCB attributes of this library.|
   |**User Proclib**|*Blank*|The procedure library to which STAGE2 copies the OpCon procedures.|

9. Review the job card and allocation parameters in STAGE1. Run the STAGE1 job to create and load the installation datasets and to define and initialize the LSAMLOG GDG. If you changed the DSN prefix in the BUILDJOB panel, STAGE1 copies the current INSTLIB to *prefix*.INSTLIB and creates the STAGE2 job in that copy, so open that library for the next step.

   STAGE1 creates the following datasets. *prefix* is the value of the **DSN prefix** field, and *machinename* is the value of the **Machine name** field.

   |Dataset|Contents|
   |--- |--- |
   |*prefix*.INSTLIB|Installation library. STAGE1 creates it only when *prefix* differs from the name of the library you ran BUILDJOB from, and copies the current INSTLIB into it.|
   |*prefix*.MACLIB|Macros. Used for installation and maintenance only.|
   |*prefix*.OBJLIB|Object modules that STAGE2 link edits. Used for installation and maintenance only.|
   |*prefix*.OBJLIB.MAINT|Empty at installation. Used for maintenance only.|
   |*prefix*.TEMPJCL|Empty at installation. Allocated to the TEMPJCL DD in the agent procedure.|
   |*prefix*.ISPMLIB|ISPF messages.|
   |*prefix*.ISPPLIB|ISPF panels.|
   |*prefix*.LINKLIB|Empty at installation. STAGE2 link edits the agent programs into it.|
   |*prefix*.*machinename*.`LSAMLOG`|Generation data group (GDG) for the agent log, defined with LIMIT(7) and SCRATCH. STAGE1 also creates the first generation, G0001V00, with RECFM=VB, LRECL=4110, BLKSIZE=0, DSORG=PS, and SPACE=(TRK,1). The RECLOG DD in the agent procedure refers to this GDG.|

   STAGE1 allocates the partitioned libraries with the attributes of INSTLIB, except LINKLIB, which takes the DCB attributes of the library in the **Model load library** field. STAGE1 then loads the MACLIB, OBJLIB, INSTLIB, ISPPLIB, and ISPMLIB libraries from members of INSTLIB.

10. After STAGE1 runs successfully, run STAGE2 to link edit the agent programs and copy the OpCon procedures (OPCON01, XPSPLEX, XPSAUDIT, IVPPROC1, XPFTSRVR, and XPFTAGT) to the user proclib named in the BUILDJOB panel.
11. Add production JCL and REXX libraries to the agent JCL.

## Re-creating the `LSAMLOG` GDG

BUILDJOB also creates the INITLOG job in INSTLIB. INITLOG defines an `LSAMLOG` GDG with LIMIT(7) and SCRATCH and creates its first generation, G0001V00, with the same attributes that STAGE1 uses. Run INITLOG when you need to define the log again, for example on another system.

INITLOG names the GDG *prefix*.*sysname*.`LSAMLOG`, where *sysname* is the system name (SYSNAME) of the system the job runs on, not the value of the **Machine name** field. The GDG that INITLOG defines matches the RECLOG DD in the agent procedure only when the machine name is the same as the system name. To use another name, update the dataset name in both steps of INITLOG.

To begin using the agent, refer to [Customization process](../customization.md).
