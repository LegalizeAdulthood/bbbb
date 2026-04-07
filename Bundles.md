# Beehive Bit Bunker Bundles

This document defines the complete catalog of **Beehive Bit Bunker Bundles**.
Each bundle is a reproducible package of emulator, system images, configuration,
and task-oriented instructions.

* All SIMH-based systems use [**Open SIMH**](https://opensimh.org/).
* IBM System/360 and System/370 systems use [**Hercules**](https://www.hercules-390.eu/).
* Other systems use the specified emulator.

---

## Bundle -- PDP-1 Interactive Computing

**Emulator:** Open SIMH  
**Environment:** Paper tape software, Type 30 display  

**Experiments:**
- Load programs from paper tape
- Run Spacewar!
- Modify and reload assembly programs

**Model:** Early interactive, display-first computing

---

## Bundle -- PDP-8 Front Panel

**Emulator:** Open SIMH  
**Environment:** RIM/BIN loaders, FOCAL  

**Experiments:**
- Toggle in bootstrap
- Load from paper tape

**Model:** Bare-metal, front-panel interaction

---

## Bundle -- PDP-8 OS/8

**Emulator:** Open SIMH  
**OS:** OS/8  

**Experiments:**
- Disk-based workflow (RK05)
- PAL assembly programming

**Model:** Early disk-based minicomputer OS

---

## Bundle -- PDP-11 MUMPS

**Emulator:** Open SIMH  
**Environment:** MUMPS (DSM-11 or equivalent)

**Experiments:**
- Use globals for persistent storage
- Write interactive database programs

**Model:** Database-centric computing

---

## Bundle -- PDP-11 RT-11

**Emulator:** Open SIMH  

**Experiments:**
- MACRO-11 programming
- Device-oriented I/O

**Model:** Single-user monitor OS

---

## Bundle -- PDP-11 RSTS/E

**Emulator:** Open SIMH  

**Experiments:**
- Multi-user BASIC environment
- Account and job control

**Model:** Time-sharing minicomputer OS

---

## Bundle -- PDP-10 Time-Sharing (TOPS-10 / ITS)

**Emulator:** Open SIMH  

**Experiments:**
- Job control and scheduling
- Explore 36-bit architecture

**Model:** Large-scale time-sharing system

---

## Bundle -- VAX/VMS

**Emulator:** Open SIMH  

**Experiments:**
- DCL command environment
- Virtual memory behavior

**Model:** Advanced multi-user virtual memory OS

---

## Bundle -- Data General Nova (RDOS)

**Emulator:** Open SIMH  

**Experiments:**
- Accumulator-based programming
- RDOS command structure

**Model:** Non-DEC minicomputer architecture

---

## Bundle -- Data General Eclipse (AOS)

**Emulator:** Open SIMH  

**Experiments:**
- Multi-user system behavior
- Compare with RDOS

**Model:** Evolved DG multi-user system

---

## Bundle -- HP 2100 / HP 1000 (RTE)

**Emulator:** Open SIMH  

**Experiments:**
- Real-time scheduling concepts
- Device-driven I/O

**Model:** Real-time control system

---

## Bundle -- Interdata 7/32

**Emulator:** Open SIMH  

**Experiments:**
- Instruction set exploration
- Vendor monitor usage

**Model:** Independent minicomputer architecture

---

## Bundle -- IBM 1401

**Emulator:** Open SIMH  

**Experiments:**
- Card deck workflows
- Decimal arithmetic programming

**Model:** Card-oriented batch processing

---

## Bundle -- IBM 1620

**Emulator:** Open SIMH  

**Experiments:**
- Variable word-length arithmetic
- FORTRAN workflows

**Model:** Small scientific system

---

## Bundle -- IBM 1130

**Emulator:** Open SIMH  

**Experiments:**
- Compile and run FORTRAN programs
- Disk-based job workflow

**Model:** Small-scale scientific computing

---

## Bundle -- IBM 7090 (IBSYS)

**Emulator:** Open SIMH  

**Experiments:**
- Control-card job submission
- Tape-based batch processing

**Model:** Large-scale scientific batch system

---

## Bundle -- IBM System/360 (DOS/360)

**Emulator:** Hercules  

**Experiments:**
- Batch job execution
- Early disk OS structure

**Model:** Transitional mainframe OS

---

## Bundle -- IBM System/370 (MVS Turnkey)

**Emulator:** Hercules  

**Experiments:**
- JCL batch jobs
- TSO interaction

**Model:** Enterprise mainframe computing

---

## Bundle -- IBM VM/370 (CMS)

**Emulator:** Hercules  

**Experiments:**
- Virtual machine usage
- CMS interactive environment

**Model:** Virtualized mainframe system

---

## Bundle -- CP/M (8080/Z80)

**Emulator:** Open SIMH (Altair) or MAME  

**Experiments:**
- BIOS/BDOS interaction
- Assembly programming

**Model:** Disk-based microcomputer OS

---

## Bundle -- MP/M (Multi-user CP/M)

**Emulator:** MAME or Open SIMH  

**Experiments:**
- Multi-user terminal sessions
- Memory banking behavior

**Model:** Multi-user microcomputer OS

---

## Bundle -- Burroughs B5500 (MCP)

**Emulator:** Open SIMH  

**Experiments:**
- Stack-based execution
- ALGOL-oriented workflow

**Model:** Stack machine, language-driven architecture

---

## Bundle -- Pick / MultiValue (OpenQM)

**Platform:** Modern system  
**Software:** OpenQM  

**Experiments:**
- Create MultiValue files and dictionaries
- Write QMBasic programs

**Model:** Business-oriented database system

---

## Bundle -- Tektronix 4051 / 4052

**Emulator:** Browser-based Tek405x emulator  

**Experiments:**
- Write BASIC graphics programs
- Explore vector storage display

**Model:** Graphics-first ROM BASIC system

---

## Bundle -- PERQ Workstation (POS / Accent)

**Emulator:** PERQemu  

**Experiments:**
- Explore bitmap display and applications
- Compare GUI-style interaction

**Model:** Early graphical workstation

---

## Bundle -- Lilith Workstation (Medos-2 / Oberon)

**Emulator:** Lilith emulator  

**Experiments:**
- Edit, compile, and run programs
- Explore language-integrated system

**Model:** Language-centric workstation design

---

# Summary

The Beehive Bit Bunker Bundles cover:

- Minicomputers (DEC, DG, HP, Interdata)
- Mainframes (IBM 1401, 7090, 360/370)
- Micro systems (CP/M, MP/M)
- Database systems (MUMPS, Pick)
- Workstations (PERQ, Lilith)
- Specialized systems (Tektronix 4051, B5500)

Each bundle represents a distinct computing model rather than a minor variation.