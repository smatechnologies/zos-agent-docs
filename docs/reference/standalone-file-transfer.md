---
sidebar_label: 'Standalone file transfer'
title: Standalone file transfer
description: "How to run the SMAFT agent as a standalone job step, including JCL examples and the keyword reference for the XPSIN parameters."
tags:
  - Reference
  - Automation Engineer
  - Agents
---

# Standalone file transfer

## What is it?

A way to run the SMAFT agent inside a regular job step (not as a started task) so a single job can perform a file transfer without a long-running SMAFT server. Use it when you need an ad hoc transfer or want the transfer to live and die with the job.

The SMAFT agent can be run in a job step, using the following JCL:

    //GETFILE EXEC PGM=IKJEFT1B,PARM='XPFTAGT'
    //SYSEXEC DD DISP=SHR,DSN=OPCON.V210004.INSTLIB
    //SYSTSIN DD DUMMY
    //SYSTSPRT DD SYSOUT=*
    //XPSIN DD *
    SERVER name:port
    file Source File Name
    SAVEAS Destination File Name

## Standalone file transfer JCL

| DD                  | Required? | Description                      |
|---|---|---|
| SYSEXEC             | Yes       | This must point to a library *containing* XPFTAGT and XPFTPARM. In V4.03.02 and higher, the z/OS Agent installs these programs in *hlq.mlq.***INSTLIB**. The agent also calls the XPRXCRC load module, which is installed in *hlq.mlq.***LINKLIB**. If that library is not in the link list, add a STEPLIB DD for it. |
| SYSTSIN             | Yes       | Must be DUMMY.                   |
| SYSTSPRT            | Yes       | This file will contain any messages from the agent.         |
| XPSIN               | Yes       | <ul><li>This file contains the instructions to the agent. Each line contains a keyword, followed by one or more space, and the value. Leading and trailing spaces will be removed.</li><li>Keywords are not case sensitive.</li><li>File and Auth values are case sensitive, others are not.</li><li>Refer to below for supported keywords.</li><li>A line whose first word is `*` is treated as a comment.</li></ul> |
| XPSOUT or *user defined name*  | No        | This file will be used if no SaveAs keyword is supplied. It can be allocated to any sequential file, including SYSOUT or generation data sets.  |

## Agent options

To change how the agent connects, add options after the program name in the PARM, preceded by an opening parenthesis:

    //GETFILE EXEC PGM=IKJEFT1B,PARM='XPFTAGT (INET4'

| Option | Description |
|---|---|
| INET4  | Connects to the Server, or to the Proxy, over IPv4 only. Without this option, the agent resolves the name to the address types configured on the system, including IPv6, and tries each address in turn. |

The agent does not pass any options when it starts XPFTAGT for a File Transfer job scheduled through OpCon.

## Keywords table for standalone file transfer

| Keyword     | Required? | Values      | Default     | Notes       |
|---|---|---|---|---|
| Server      | Yes       | The name or IP address of a SMAFT server, followed by a colon (:) and port number. Enclose an IPv6 address in brackets: `[ipv6-address]:port`.| None        | If the server name is used, it must be resolvable to an IP address. When a name resolves to more than one address, the agent tries each address in turn until a connection succeeds.    |
| Proxy       | No        | The address of a SOCKS5 proxy server, in the form `host` or `host:port`. Enclose an IPv6 address in brackets: `[ipv6-address]:port`. Enter `*` as the host to use the IP address of the OpCon server that is connected to the agent. | None (the agent connects directly to the Server) | The default port is 1080. The agent requests SOCKS version 5 with no authentication and passes the Server name and port to the proxy, which makes the connection. If the agent cannot connect through the proxy, the transfer ends with message `RXSAGT032E` and return code 32. |
| File        | Yes       | The name of the source file name. | None        |             |
| Auth        | No        | The security code under which to obtain access to the file in the server. | Null (the empty string)  | The format is server specific. Consult the necessary documentation. |
| SaveAs      | No        | The dataset name to be used for the output file, or **DD:ddname** to write the data to a user defined DDname. | DD:XPSOUT   | If a dataset name is used, it will be qualified with the prefix defined for the active user. If that is not desired, enclose the name in single quotes. If the **DD:** form is used, the following keywords are ignored:<ul><li>Collision</li><li>LRECL</li><li>RECFM</li></ul> |
| SourceDataType | No | The data type of the file on the source machine:<ul><li>Binary</li><li>EBCDIC</li><li>ASCII</li><li>Default Text</li></ul> | Default Text | If Binary is chosen for SourceDataType, DestDataType will be forced to binary. |
| DestDataType           | No        | The data type to be used locally. The values are the same as SourceDataType.| EBCDIC      |             |
| Collision   | No        | What to do if the SaveAs dataset name exists:<ul><li>Do Not Overwrite</li><li>Overwrite</li><li>Append</li><li>Backup then Overwrite</li><li>Backup then Append</li></ul>| Do Not Overwrite     | For the Backup options, the agent calls the XPFTBACK REXX program with the name of the existing dataset before it overwrites or appends. If XPFTBACK is not found or returns a non-zero value, the transfer ends.|
| LRECL       | No        | The logical record length of the output dataset. | The smallest value that will hold the longest input record        |             |
| RECFM       | No        | The record format of the output dataset: <ul><li>F B</li><li>V B</li><li>F</li><li>V</li></ul> | F B for a stream without record separators; otherwise V B | If the SaveAs dataset already exists, the agent uses its existing RECFM. |
| Compression | No        | N, P, or R. Only the first character is used. | N | Compression is not supported. A value of R ends the transfer with return code 16. A value of P sets return code 4 if FailIfPref is not N. |
| Encryption  | No        | N, P, or R. Only the first character is used. | N | Encryption is not supported. A value of R ends the transfer with return code 16. A value of P sets return code 4 if FailIfPref is not N. |
| FailIfPref  | No        | N or any other value. Only the first character is used. | N | If not N, a Preferred (P) Compression, Encryption, or DeleteSource option that cannot be honored is reported as an error. |
| Bandwidth   | No        | A bandwidth value passed to the server. | GT2048 | |
| DeleteSource | No       | <ul><li>No</li><li>Preferred</li><li>Required</li></ul> | No | Requests that the server delete the source file. Values are matched by their leading characters. If the server does not support delete, Required ends the transfer with return code 16, and so does Preferred if FailIfPref is not N. |

## Return codes

The agent ends with one of the following return codes. Messages that explain the result are written to the SYSTSPRT file.

| Return code | Meaning |
|---|---|
| 0  | The transfer completed. |
| 4  | Compression or Encryption is P and FailIfPref is not N. The transfer continues. Return code 4 is also set when the agent is interrupted (`RXSAGT004E`). |
| 8  | The SaveAs dataset name is not valid. |
| 12 | The SaveAs dataset exists and is not a sequential dataset, or it exists and Collision is Do Not Overwrite. |
| 16 | Compression or Encryption is R; SaveAs is not supplied and no XPSOUT DD is allocated; or the transfer did not complete, for example because the server reported an error, the connection closed, or a DeleteSource request cannot be honored. |
| 20 | The agent cannot allocate the SaveAs dataset. The agent writes the message `Allocation error:` followed by the allocation return code. |
| 32 | A TCP/IP error occurred while the agent created the socket or connected to the Server or Proxy (`RXSAGT032E`). |
| 36 | A TCP/IP error occurred while the agent set the socket mode or waited for data (`RXSAGT036E`). |
| 200 | The agent cannot initialize the TCP/IP socket interface (`RXSAGT200E`). |
| 201 | The agent cannot resolve the Server name or, when a Proxy is supplied, the Proxy name (`RXSAGT201E`). |
| Other | <ul><li>For the Backup Collision options, the nonzero return code from XPFTBACK, or 43 when XPFTBACK is not found</li><li>The return code from a failed allocation of, or write to, the agent's temporary file</li><li>A nonzero return code from writing the output dataset</li><li>A REXX error number when the agent ends with a REXX error</li></ul> |

### Error message format

When the agent ends with return code 32, 36, 200, or 201, is interrupted, or ends with a REXX error, it writes the error in the following format:

    ===> Error: RXSAGTnnnE text

Where `nnn` is the return code as three digits and `text` describes the error. For a REXX error, `text` shows the REXX error number plus 20000 and the line number.
