<!-- EIDO repository presentation. Detailed technical documentation is preserved below. -->
<p align="center"><img src="docs/assets/eido-project-banner.svg" alt="FIFO / LIFO — EIDO Automation" width="100%"></p>

# FIFO / LIFO

**Reusable bounded buffers for Siemens PLCs**

<p align="justify">A reusable SCL library offering FIFO queues and LIFO stacks for structured PLC payloads.</p>

[![License: MIT](https://img.shields.io/badge/License-MIT-5bbc85.svg)](LICENSE)

**Maintained by [EIDO Automation](https://github.com/EidoAut).** Available under the [MIT license](LICENSE). Consult the usage requirements, supported targets and limitations documented below.

## Project documentation

Reusable **FIFO (First-In First-Out)** and **LIFO (Last-In First-Out)** buffer implementation for **Siemens S7-1500 PLCs** using **TIA Portal** and **SCL**.

This software was developed by **Eido Automation** and is distributed under the **MIT License**.

<p align="justify">The library provides generic and reusable buffer structures designed for modular industrial automation software. It enables PLC applications to temporarily store structured data such as events, traceability records, messages, or process data.</p>

The buffers support **generic payloads**, meaning that any application data structure — typically represented as a **UDT** — can be stored inside the queue or stack.

---

# Features

* FIFO queue implementation
* LIFO stack implementation
* Generic payload handling through `VARIANT`
* Serialization to `ARRAY OF BYTE`
* Optional `TypeId` validation
* Structured command and status interface
* Modular architecture (public facade + core logic)
* Designed for reusable PLC libraries
* Suitable for traceability and data buffering applications

---

# Project Structure

## Function Blocks

* `FB_Eido_Fifo`
* `FB_Eido_Fifo_Core`
* `FB_Eido_Lifo`
* `FB_Eido_Lifo_Core`

## Functions

* `FC_Eido_SerializeToPayload`
* `FC_Eido_DeserializeFromPayload`

## UDTs

### Common storage structure

* `UDT_Eido_AnyItem`

### FIFO

* `UDT_Eido_Fifo_Cfg`
* `UDT_Eido_Fifo_Cmd`
* `UDT_Eido_Fifo_Ctrl`
* `UDT_Eido_Fifo_Status`
* `UDT_Eido_Fifo_Store`

### LIFO

* `UDT_Eido_LifoCfg`
* `UDT_Eido_LifoCmd`
* `UDT_Eido_Lifo_Ctrl`
* `UDT_Eido_LifoStatus`
* `UDT_Eido_Lifo_Store`

---

# Architecture

The library uses a **two-layer architecture**.

## Public interface blocks

<p align="justify">These blocks expose a clean external API:</p>

* `FB_Eido_Fifo`
* `FB_Eido_Lifo`

They receive **level commands** such as:

FIFO

* `Enq`
* `Deq`
* `Clear`

LIFO

* `Push`
* `Pop`
* `Clear`

Internally these commands are converted to **single-cycle pulses** and passed to the core blocks.

---

## Core blocks

The internal logic is implemented in:

* `FB_Eido_Fifo_Core`
* `FB_Eido_Lifo_Core`

Responsibilities include:

* data serialization
* payload storage
* queue/stack indexing
* overflow protection
* error detection
* optional type validation

---

# Generic Payload Concept

One of the main strengths of this library is the **generic payload model**.

Input data is passed as a `VARIANT` and then serialized into a byte payload before being stored in the buffer.

This allows the buffer to store **any application-defined data structure**, typically represented as a **UDT**.

Example payloads:

* part traceability data
* process measurements
* machine event records
* alarm history entries
* communication messages
* production tracking information

<p align="justify">Because the payload is generic, the library can be reused across many projects without modification.</p>

---

# Traceability Applications

A common industrial use case is **production traceability**.

<p align="justify">For example, a user-defined UDT might contain:</p>

* Part ID
* Timestamp
* Station ID
* Recipe number
* Test results
* Status flags

<p align="justify">That structure can be serialized and pushed into the FIFO buffer as a single item.</p>

Typical scenarios:

* buffering traceability records before sending to a database
* temporary storage during network interruptions
* asynchronous processing between PLC tasks
* production data aggregation

---

# Data Model

<p align="justify">Each stored element uses the structure:</p>

```
UDT_Eido_AnyItem
```

Fields:

* `Len` → payload length
* `TypeId` → application-defined identifier
* `Payload` → serialized byte data

<p align="justify">This approach allows the buffer to transport structured data in a generic format.</p>

---

# Interface Pattern

<p align="justify">The library follows a structured PLC interface model:</p>

```
Cfg      → configuration parameters
Cmd      → commands
Status   → runtime information
Store    → internal storage
```

<p align="justify">This pattern improves modularity and maintainability in PLC software projects.</p>

---

# FIFO Overview

`FB_Eido_Fifo` implements a queue with:

* enqueue operation
* dequeue operation
* clear buffer
* empty detection
* full detection
* circular buffer indexing
* element count tracking

### FIFO Commands

* `Cmd.Enq`
* `Cmd.Deq`
* `Cmd.Clear`
* `Cmd.InTypeId`
* `Cmd.ExpectedTypeId`

### FIFO Status

* `DoneEnq`
* `DoneDeq`
* `Error`
* `ErrorId`
* `Empty`
* `Full`
* `Count`
* `Head`
* `Tail`
* `OutLen`
* `OutTypeId`

---

# LIFO Overview

`FB_Eido_Lifo` implements a stack with:

* push operation
* pop operation
* clear stack
* empty detection
* full detection
* top index management
* element count tracking

### LIFO Commands

* `Cmd.Push`
* `Cmd.Pop`
* `Cmd.Clear`
* `Cmd.InTypeId`
* `Cmd.ExpectedTypeId`

### LIFO Status

* `DonePush`
* `DonePop`
* `Error`
* `ErrorId`
* `Empty`
* `Full`
* `Count`
* `Top`
* `OutLen`
* `OutTypeId`

---

# Type Validation

<p align="justify">The library optionally supports payload type validation.</p>

If enabled in configuration:

```
EnforceTypeId = TRUE
```

Then dequeue/pop operations will verify that the stored `TypeId` matches the expected value.

<p align="justify">This can help detect application logic errors when different payload types are used.</p>

---

# Error Codes

Typical error codes include:

| Code | Meaning                  |
| ---- | ------------------------ |
| 0    | OK                       |
| 1    | Buffer full              |
| 2    | Buffer empty             |
| 3    | Input payload too large  |
| 4    | Output buffer too small  |
| 5    | Type mismatch            |
| 6    | Length mismatch          |
| 7    | Invalid capacity         |
| 99   | Copy/serialization error |

---

# Typical Use Cases

This library can be used for:

* event queues
* alarm history buffers
* message transport between machine modules
* asynchronous PLC task communication
* traceability data buffering
* temporary storage during communication failures
* generic stack/queue data structures

---

# Requirements

* Siemens **TIA Portal**
* Target platform: **S7-1500**
* SCL programming language
* support for `VARIANT`, `Serialize`, and `Deserialize`

---

# Design Goals

<p align="justify">The main design goals of this library are:</p>

* reusable PLC data structures
* generic payload transport
* modular automation software
* clean PLC architecture
* flexibility for customer-specific data models

---

# License

This software was developed by **Eido Automation** and is released under the **MIT License**.

<p align="justify">The MIT License is a permissive open-source license that allows use, modification, distribution, and commercial use of the software provided that the original copyright and license text are included.</p>

See the `LICENSE` file for the complete license text.

---

# Author

Developed by **Eido Automation**

Maintained by **Samuel Seijo**
Industrial Programmer — PLC & Embedded Systems
