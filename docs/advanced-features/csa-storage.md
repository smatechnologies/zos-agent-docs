---
sidebar_label: 'CSA storage'
title: CSA storage allocation
description: "Reference for the z/OS Agent's CSA, ECSA, and ESQA storage allocations, including the formulas used to size each tracking queue."
tags:
  - Reference
  - System Administrator
  - Agents
---

# CSA storage allocation

## What is it?

A reference for the storage the z/OS Agent reserves in CSA, ECSA, and ESQA. Use these values when sizing the system or when interpreting storage messages reported by the agent.

The agent allocates enough storage in fixed ESQA to hold the SMF exits. Less than 100 KB is used for all resident modules.

ECSA usage:

- XPS PCB - 256 bytes
- XPS parameters - 272 bytes
- UCB list - 256 bytes
- Tracking queues - depends on parameter values

The tracking queues are allocated according to the PROCESS value in XPSPRMxx, unless they are overridden by the SETQUES parameter (`SETQUES=(JOB=jjj;MSG=mmm;DSN=ddd;WTO=www;EVT=eee)`). Enclose the operands in parentheses and separate them with semicolons (`;`). The values for each queue are the largest of the SETQUES, the default, and the value calculated from the PROCESS parameter. The MSGQ value is also never less than four times the JOBQ value.

- JOBQ - 16+1024*(jjj+1)
- JOBQ index - jjj
- MSGQ - 16+126*mmm+32000
- DSNQ - 16+126*(ddd+1)
- WTOQ - 16+146*(www+1)
- EVTQ - 16+76*(eee+1)

|Queue|Calculated size|Default size|Default storage|
|--- |--- |--- |--- |
|JOBQ|ppp*4|120|~121K|
|MSGQ|ppp*64|3840|~504K|
|DSNQ|ppp*16|480|~59K|
|WTOQ|ppp*16|480|~69K|
|EVTQ|n/a|240|~18K|
