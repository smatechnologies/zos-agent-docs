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
9. Review the job card and allocation parameters in STAGE1. Run the STAGE1 job to create and load the installation datasets and to define and initialize the LSAMLOG GDG. If you changed the DSN prefix in the BUILDJOB panel, STAGE1 copies the current INSTLIB to *prefix*.INSTLIB and creates the STAGE2 job in that copy, so open that library for the next step.
10. After STAGE1 runs successfully, run STAGE2 to link edit the agent programs and copy the OpCon procedures (OPCON01, XPSPLEX, XPSAUDIT, IVPPROC1, XPFTSRVR, and XPFTAGT) to the user proclib named in the BUILDJOB panel.
11. Add production JCL and REXX libraries to the agent JCL.

To begin using the agent, refer to [Customization process](../customization.md).
