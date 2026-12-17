---
sidebar_label: 'REXX functions'
title: REXX functions for the z/OS Agent
description: "Reference for the XPRXEVT and XPRXFTCH REXX functions that the z/OS Agent ships in its LINKLIB, so your own REXX execs can look up Event table entries and locate a running agent."
tags:
  - Reference
  - Automation Engineer
  - System Administrator
  - Agents
---

# REXX functions for the z/OS Agent

## What is it?

The z/OS Agent ships two REXX external functions in its LINKLIB that you can call from your own REXX execs. This page describes the arguments and the returned value of each function.

| Function | Returns |
|---|---|
| [XPRXEVT](#xprxevt) | The MSGIN event string for a named entry in the agent's Event table |
| [XPRXFTCH](#xprxftch) | The address of the agent's control block and the name used to locate it |

Both functions are load modules. REXX finds them the same way as any other external function in a load library, so the agent LINKLIB must be available to the job or TSO session that runs the exec, for example through the LINKLIST or a STEPLIB. Call them as functions, for example `x = XPRXEVT('PRODEVT1')`, or with the REXX `CALL` instruction, which sets the special variable `RESULT`.

## Selecting the agent

Both functions accept an optional XPSID argument that identifies the agent instance to use. You can specify it in either of the following forms. Specify the XPSID in uppercase.

| Form | Example | Agent selected |
|---|---|---|
| The one-character XPSID | `'A'` | The agent with XPSID `A` |
| The `XPS$x` DD name form | `'XPS$A'` | The agent with XPSID `A` |

The functions differ when you omit the argument. See the description of each function. For more information about the XPSID, refer to [Multiple z/OS Agents on one system](./multiple-lsams.md).

## XPRXEVT

XPRXEVT looks up an event name in the active Event table of a running agent and returns the MSGIN event string that the entry defines. You maintain the Event table with the [ISPF Automation Table Administrator](../advanced-features/ispf.md#event-table-administration).

**Syntax**

```rexx
eventstring = XPRXEVT(eventname [, xpsid])
```

**Arguments**

| Argument | Required | Description |
|---|---|---|
| `eventname` | Yes | The event name (Token Name) of the Event table entry. Event names are up to 8 characters. Lowercase letters are accepted and are matched as uppercase. |
| `xpsid` | No | The agent to use, in one of the forms described in [Selecting the agent](#selecting-the-agent). If you omit it, XPRXEVT selects the agent from the job environment in the same way as the other agent utilities, for example from an `XPS$x` DD statement or TSO allocation. If no agent can be identified, the default XPSID `S` is used. |

**Returned value**

| Condition | Returned value |
|---|---|
| The event is found | The MSGIN event string built from the Event table entry |
| The event is not in the Event table | The `eventname` argument, unchanged |
| The agent cannot be located, for example because it is not active | The `eventname` argument, unchanged |
| No `eventname` argument is specified | An empty string |

The returned event string differs from the string that the agent sends to OpCon when the event is triggered:

- It does not include the user ID and password fields. Add them yourself if the MSGIN request requires them
- XPRXEVT has no substitution data argument. If the event's token value or message field is `&TEXT`, the returned string contains the literal text `&TEXT`. To send an event with substitution data, use `$EVENT=eventname,data` with [XPSCOMM](../advanced-features/xpscomm.md#named-events)

**Example**

For the `TESTEVT9` entry shown in [Event table administration](../advanced-features/ispf.md#event-table-administration), with Action Type `$JOB`, Action `ADD`, Element `IVPJOB09`, Schd Date `CURRENT`, Schd Name `SYSProd`, and Frequency `ONRequest`:

```rexx
evt = XPRXEVT('TESTEVT9', 'S')
if evt = 'TESTEVT9' then
  say 'Event TESTEVT9 was not found'
else
  say evt
```

When the event is found, `evt` contains `$JOB:ADD,CURRENT,SYSProd,IVPJOB09,ONRequest,`.

## XPRXFTCH

XPRXFTCH is a REXX interface to XPSFETCH, the routine that the agent utilities use to locate a running agent. Use it to find out from a REXX exec whether the agent control block for an XPSID can be located on the current system.

**Syntax**

```rexx
info = XPRXFTCH([xpsid])
```

**Arguments**

| Argument | Required | Description |
|---|---|---|
| `xpsid` | No | The agent to locate, in one of the forms described in [Selecting the agent](#selecting-the-agent). If you omit it, XPRXFTCH uses XPSID `S`. It does not check for an `XPS$x` DD statement or TSO allocation. |

**Returned value**

XPRXFTCH always returns a 25-character string with the following layout.

| Columns | Length | Content |
|---|---|---|
| 1–8 | 8 | The address of the agent control block, as eight hexadecimal digits. The value is `00000000` if the control block cannot be located, for example because the agent has not been started on this system. |
| 9 | 1 | A blank |
| 10–25 | 16 | The name of the system-level name/token that XPRXFTCH looked up for the XPSID, padded with blanks. The name begins with `XP` followed by the XPSID. |

**Example**

```rexx
info = XPRXFTCH('XPS$A')
if left(info, 8) = '00000000' then
  say 'The agent with XPSID A was not located'
else
  say 'Agent control block at' left(info, 8)
```

## Related topics

- [Using the XPSCOMM interface routine](../advanced-features/xpscomm.md)
- [Using the ISPF Automation Table Administrator](../advanced-features/ispf.md)
- [Capturing Operator Command Output with CMDLIST](../advanced-features/cmdlist.md)
- [Multiple z/OS Agents on one system](./multiple-lsams.md)
