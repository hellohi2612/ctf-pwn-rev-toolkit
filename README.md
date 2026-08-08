# CTF Pwn & Rev Toolkit 🛠️

A comprehensive collection of exploit templates, Proof-of-Concepts (PoCs), and reverse engineering utilities designed for Capture The Flag (CTF) competitions and vulnerability research.

##  Project Goals
This repository aims to provide clean, well-documented scripts to help cybersecurity students understand complex memory corruption vulnerabilities and practice safe exploit development.

##  Structure
- **/heap_exploits/**: Templates for advanced heap attacks.
  - Use-After-Free (UAF)
  - Out-of-Bounds (OOB) Read/Write (negative offset)
  - Tcache/Fastbin poisoning
- **/rev_engineering/**: Assembly reading exercises and binary analysis utilities.

##  Highlighted Concepts
- Setting up chunks for Heap Leaks.
- Poisoning `fd` pointers to hijack control flow.
- Array hijacking and writing flag pointers to arbitrary memory locations.

## 🛠️ Prerequisites
- Python 3.x
- [pwntools](https://github.com/Gallopsled/pwntools)

---
*Maintained for educational purposes and responsible vulnerability research.*
