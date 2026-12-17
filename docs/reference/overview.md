---
sidebar_label: 'Overview'
title: Reference overview
description: "Overview of the z/OS Agent reference material, including SAF resources, multiple agents on one system, standalone file transfer, the Dynamic JCL Facility, translation tables, TLS, FAQs, and known issues."
tags:
  - Reference
  - System Administrator
  - Operations Staff
  - Agents
---

# Reference overview

## What is it?

The Reference section consolidates technical reference material you turn to when you need a specific lookup — security resource lists, file-transfer JCL, the DJF language, TLS setup notes, FAQs, and known issues.

## In this section

- [SAF resources](./saf-resources.md) — consolidated reference for the SAF resource checks the agent performs (SURROGAT, FACILITY, DATASET, STARTED, EXTRACT).
- [Multiple agents](./multiple-lsams.md) — guidance for running more than one z/OS Agent instance on the same z/OS system.
- [Standalone file transfer](./standalone-file-transfer.md) — run the SMAFT agent as a standalone job step, including JCL and keyword reference.
- [Dynamic JCL Facility](./djf.md) — DJF variable substitution, conditional statements, and statement syntax.
- [REXX functions](./rexx-functions.md) — the XPRXEVT and XPRXFTCH functions you can call from your own REXX execs to look up Event table entries and locate a running agent.
- [Translation tables](./translation-tables.md) — how the SMAFT server and agent locate translation datasets on z/OS.
- [UNIX System Services and zFS](./uss-and-zfs.md) — what the agent does and does not do with UNIX System Services and zFS, including the OMVS requirement and running shell work through BPXBATCH and OSHELL.
- [TLS](./tls.md) — enable TLS communications for the z/OS Agent and JORS through IBM AT-TLS policies.
- [FAQs](./faq.md) — frequently asked questions, focused on JCL Error troubleshooting and z/OS exit diagnostics.
- [Known issues](./known-issues.md) — known limitations and unsupported configurations in the current release.
