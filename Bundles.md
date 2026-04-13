# Beehive Bit Bunker Bundles

This document defines the complete catalog of **Beehive Bit Bunker Bundles**.
Each bundle is a reproducible package of emulator, system images, configuration,
and task-oriented instructions.

* All SIMH-based systems use [**Open SIMH**](https://opensimh.org/).
* IBM System/360 and System/370 systems use [**Hercules**](https://www.hercules-390.eu/).
* Other systems use the specified emulator.

---

## Bundle -- IBM 1401

**Introduced:** 1959  
**Emulator:** Open SIMH  

**Experiments:**
- Card deck workflows
- Decimal arithmetic programming

**Model:** Card-oriented batch processing

**Issue:** [#16](https://github.com/LegalizeAdulthood/bbbb/issues/16)

---

## Bundle -- IBM 1620

**Introduced:** 1959  
**Emulator:** Open SIMH  

**Experiments:**
- Variable word-length arithmetic
- FORTRAN workflows

**Model:** Small scientific system

**Issue:** [#17](https://github.com/LegalizeAdulthood/bbbb/issues/17)

---

## Bundle -- IBM 7090 (IBSYS)

**Introduced:** 1959 (machine), 1963 (IBSYS)  
**Emulator:** Open SIMH  

**Experiments:**
- Control-card job submission
- Tape-based batch processing

**Model:** Large-scale scientific batch system

**Issue:** [#11](https://github.com/LegalizeAdulthood/bbbb/issues/11)

---

## Bundle -- PDP-1 Interactive Computing

**Introduced:** 1960  
**Emulator:** Open SIMH  
**Environment:** Paper tape software, Type 30 display  

**Experiments:**
- Load programs from paper tape
- Run Spacewar!
- Modify and reload assembly programs

**Model:** Early interactive, display-first computing

**Issue:** [PiDP-1 #14](https://github.com/LegalizeAdulthood/bbbb/issues/14)

---

## Bundle -- Burroughs B5500 (MCP)

**Introduced:** 1964 (machine), 1964 (MCP)  
**Emulator:** Open SIMH  

**Experiments:**
- Stack-based execution
- ALGOL-oriented workflow

**Model:** Stack machine, language-driven architecture

**Issue:** [#5](https://github.com/LegalizeAdulthood/bbbb/issues/5)

---

## Bundle -- IBM System/360 (DOS/360)

**Introduced:** 1964 (machine), 1966 (DOS/360)  
**Emulator:** Hercules  

**Experiments:**
- Batch job execution
- Early disk OS structure

**Model:** Transitional mainframe OS

---

## Bundle -- PDP-8 Front Panel

**Introduced:** 1965  
**Emulator:** Open SIMH  
**Environment:** RIM/BIN loaders, FOCAL  

**Experiments:**
- Toggle in bootstrap
- Load from paper tape

**Model:** Bare-metal, front-panel interaction

**Issue:** [PiDP-8 #13](https://github.com/LegalizeAdulthood/bbbb/issues/13)

---

## Bundle -- IBM 1130

**Introduced:** 1965  
**Emulator:** Open SIMH  

**Experiments:**
- Compile and run FORTRAN programs
- Disk-based job workflow

**Model:** Small-scale scientific computing

---

## Bundle -- PDP-10 Time-Sharing (TOPS-10 / ITS)

**Introduced:** 1966 (machine), 1967 (TOPS-10), 1967 (ITS)  
**Emulator:** Open SIMH  

**Experiments:**
- Job control and scheduling
- Explore 36-bit architecture

**Model:** Large-scale time-sharing system

---

## Bundle -- HP 2100 / HP 1000 (RTE)

**Introduced:** 1966 (HP 2100), 1974 (HP 1000), 1968 (RTE)  
**Emulator:** Open SIMH  

**Experiments:**
- Real-time scheduling concepts
- Device-driven I/O

**Model:** Real-time control system

---

## Bundle -- Pick / MultiValue (OpenQM)

**Introduced:** 1968 (Pick)  
**Platform:** Modern system  
**Software:** OpenQM  

**Experiments:**
- Create MultiValue files and dictionaries
- Write QMBasic programs

**Model:** Business-oriented database system

---

## Bundle -- Data General Nova (RDOS)

**Introduced:** 1969 (machine), 1969 (RDOS)  
**Emulator:** Open SIMH  

**Experiments:**
- Accumulator-based programming
- RDOS command structure

**Model:** Non-DEC minicomputer architecture

---

## Bundle -- PDP-11 RT-11

**Introduced:** 1970 (machine), 1970 (RT-11)  
**Emulator:** Open SIMH  

**Experiments:**
- MACRO-11 programming
- Device-oriented I/O

**Model:** Single-user monitor OS

**Issue:** [#7](https://github.com/LegalizeAdulthood/bbbb/issues/7)

---

## Bundle -- PDP-11 MUMPS

**Introduced:** 1970 (machine), 1971 (DSM-11)  
**Emulator:** Open SIMH  
**Environment:** MUMPS (DSM-11 or equivalent)

**Experiments:**
- Use globals for persistent storage
- Write interactive database programs

**Model:** Database-centric computing

**Issue:** [#1](https://github.com/LegalizeAdulthood/bbbb/issues/1)

---

## Bundle -- PDP-8 OS/8

**Introduced:** 1965 (machine), 1971 (OS/8)  
**Emulator:** Open SIMH  
**OS:** OS/8  

**Experiments:**
- Disk-based workflow (RK05)
- PAL assembly programming

**Model:** Early disk-based minicomputer OS

**Issue:** [PiDP-8 #13](https://github.com/LegalizeAdulthood/bbbb/issues/13)

---

## Bundle -- PDP-11 RSTS/E

**Introduced:** 1970 (machine), 1972 (RSTS/E)  
**Emulator:** Open SIMH  

**Experiments:**
- Multi-user BASIC environment
- Account and job control

**Model:** Time-sharing minicomputer OS

**Issue:** [#8](https://github.com/LegalizeAdulthood/bbbb/issues/8)

---

## Bundle -- IBM VM/370 (CMS)

**Introduced:** 1970 (machine), 1972 (VM/370)  
**Emulator:** Hercules  

**Experiments:**
- Virtual machine usage
- CMS interactive environment

**Model:** Virtualized mainframe system

---

## Bundle -- Interdata 7/32

**Introduced:** 1973  
**Emulator:** Open SIMH  

**Experiments:**
- Instruction set exploration
- Vendor monitor usage

**Model:** Independent minicomputer architecture

---

## Bundle -- Data General Eclipse (AOS)

**Introduced:** 1974 (machine), 1976 (AOS)  
**Emulator:** Open SIMH  

**Experiments:**
- Multi-user system behavior
- Compare with RDOS

**Model:** Evolved DG multi-user system

---

## Bundle -- IBM System/370 (MVS Turnkey)

**Introduced:** 1970 (machine), 1974 (MVS)  
**Emulator:** Hercules  

**Experiments:**
- JCL batch jobs
- TSO interaction

**Model:** Enterprise mainframe computing

---

## Bundle -- CP/M (8080/Z80)

**Introduced:** 1974 (8080), 1976 (Z80), 1974 (CP/M)  
**Emulator:** Open SIMH (Altair) or MAME  

**Experiments:**
- BIOS/BDOS interaction
- Assembly programming

**Model:** Disk-based microcomputer OS

---

## Bundle -- Tektronix 4051 / 4052

**Introduced:** 1975 (4051), 1978 (4052)  
**Emulator:** Browser-based Tek405x emulator  

**Experiments:**
- Write BASIC graphics programs
- Explore vector storage display

**Model:** Graphics-first ROM BASIC system

**Issue:** [#9](https://github.com/LegalizeAdulthood/bbbb/issues/9)

---

## Bundle -- VAX/VMS

**Introduced:** 1977 (machine), 1977 (VMS)  
**Emulator:** Open SIMH  

**Experiments:**
- DCL command environment
- Virtual memory behavior

**Model:** Advanced multi-user virtual memory OS

---

## Bundle -- MP/M (Multi-user CP/M)

**Introduced:** 1979 (MP/M)  
**Emulator:** MAME or Open SIMH  

**Experiments:**
- Multi-user terminal sessions
- Memory banking behavior

**Model:** Multi-user microcomputer OS

---

## Bundle -- PERQ Workstation (POS / Accent)

**Introduced:** 1979 (machine), 1979 (POS)  
**Emulator:** PERQemu  

**Experiments:**
- Explore bitmap display and applications
- Compare GUI-style interaction

**Model:** Early graphical workstation

---

## Bundle -- Lilith Workstation (Medos-2 / Oberon)

**Introduced:** 1980 (machine), 1980 (Medos-2), 1988 (Oberon)  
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
