# Rigorous Cryptographic Assessment – "The Vault"

## Project Overview

This project focuses on the security assessment of a binary application called **"The Vault"**, developed for **ABC Corp**. The application is advertised as being highly secure, and the objective of this assessment was to evaluate its implementation through static and dynamic analysis techniques before deployment.

The assessment involved inspecting the executable, identifying hardcoded strings, analyzing program logic, understanding the password verification routine, and documenting potential security observations from a reverse engineering perspective. 

---

## Tools Used

* Ghidra
* GDB
* Binwalk
* `strings`
* Linux Terminal

---

## Objectives

* Perform static analysis of the executable.
* Extract useful strings and embedded information.
* Understand the application's execution flow.
* Analyze the password verification logic.
* Identify potential implementation weaknesses.
* Document the reverse engineering methodology.

---

## Analysis Workflow

### 1. Initial Binary Inspection

The assessment began by extracting printable strings from the executable.

Example:

```bash
strings vault
```

The extracted strings revealed several interesting artifacts, including:

* Password-related messages
* User prompts
* Internal function references
* Program output strings

These findings provided an initial understanding of how the application interacts with users. 

---

### 2. Static Analysis with Ghidra

The executable was then imported into **Ghidra** for detailed reverse engineering.

The analysis included:

* Auto-analysis
* Function identification
* String references
* Cross-reference analysis
* Control flow inspection
* Decompiler review

This phase helped identify important functions involved in user interaction and password validation. 

---

### 3. Dynamic Analysis Using GDB

To understand the application's runtime behavior, the executable was analyzed with **GDB**.

The investigation focused on:

* Program execution flow
* Main function analysis
* Function calls
* Register state
* Password comparison logic

Disassembling the main function provided insight into how user input is processed during execution. 

---

### 4. Password Validation Analysis

The password verification routine was identified and examined to understand:

* Input handling
* Comparison logic
* Program branching
* Success and failure paths

The objective was to understand the application's authentication workflow rather than simply execute it. 

---

## Key Findings

During the assessment, several observations were made:

* User-facing strings were embedded within the binary.
* Password-related functionality could be identified through static analysis.
* Dynamic debugging provided visibility into the authentication workflow.
* Reverse engineering tools made it possible to map the execution flow and understand the application's logic.

These observations demonstrate how implementation details can often be recovered from compiled binaries, highlighting the importance of secure software design. 

---

## Skills Practiced

* Reverse Engineering
* Binary Analysis
* Static Analysis
* Dynamic Analysis
* GDB Debugging
* Ghidra
* Binary Inspection
* Assembly Analysis
* Function Tracing
* Software Security Assessment

---

## Lessons Learned

This project reinforced several important concepts:

* Static analysis provides valuable insight before runtime debugging.
* Embedded strings can reveal application behavior and developer intent.
* Combining Ghidra and GDB provides a deeper understanding of binary execution.
* Reverse engineering is an effective approach for assessing the security of closed-source applications.

---

## Future Improvements

* Perform deeper control flow analysis.
* Analyze imported libraries and system calls.
* Explore anti-debugging and anti-tampering techniques.
* Automate binary inspection with custom scripts.
* Expand the assessment to include patch analysis and binary hardening recommendations.

---

## Repository Topics

```text
reverse-engineering
binary-analysis
ghidra
gdb
software-security
application-security
cryptography
linux
cybersecurity
static-analysis
dynamic-analysis
```

