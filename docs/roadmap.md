# OpenSPP Roadmap

The development follows the plan of the [architecture](architecture.md) (section 11). This page tracks the state of
every module; a module is done when its verification report is written and its regression is green.

## Technology readiness

The Octet String Service is at **TRL 4** (tested on hardware in the laboratory) in the configuration that ran on
hardware, described below. The Packet Service, the packetizer and every other configuration are at TRL 3 (fully
verified by simulation). The core has no flight heritage. The [TRL page](https://openspacehdl.org/trl/) explains what
the levels mean for an IP core.

### Evidence

Hardware test of the Open Space HDL reference system spfi_compress on the AMD VCK190 evaluation kit (Versal AI Core
XCVC1902), 2026-11-25, with OpenSPP 0.2.1: 23 of 23 test cases passed against a commercial SpaceFibre interface,
which sent and received every Space Packet of the run; the device image met every timing constraint (worst negative
slack 0.529 ns at the system clock of 150 MHz, which clocks the core). In the system, `spp_core` uses 18346 LUTs,
6163 flip-flops, 12 RAMB36 and 2 RAMB18 tiles. The system's hardware test plan and report are the evidence; they
state which requirements of the core each test case exercised. Version 1.0.0 has the HDL of 0.2.1 unchanged (sources,
testbenches and Open Logic pin), so the evidence applies to it.

### Scope of TRL 4

The configuration of the system: `spp_core` with 4 send and 4 receive ports, the Octet String Service on every port,
one destination, the path defaults, CPTP on a SpaceFibre virtual channel, `Irq` and `Err` open. The functions on
hardware are those of the Octet String Service on every port with one destination: CPTP encapsulation, Space Packet
send and receive with the APID tables, sequence counts and continuity checks, discards of malformed packets, reset of
the data path, ECC of its memories.

The test exercised 46 of the 132 requirements of the core on hardware (receiving end 10 of 14, sending end 9 of 18,
encapsulation 6 of 9, core 10 of 28, management 10 of 14, APID tables 1 of 8). Every requirement is verified in
simulation by the regression ([compliance matrix](compliance.md)).

### Not covered by TRL 4

These are verified by simulation only:

- the Packet Service and the packetizer `spp_packetizer` (22 requirements);
- the paths and checks that the system does not configure: several destinations, the Target Logical Address check,
  a Packet Secondary Header on input, the rejection of a data unit longer than `MAX_LENGTH`;
- packets that end with an EEP, and a data path reset while a packet is open;
- double errors in the send data buffers, the send descriptors and tables and the receive data buffer and table
  (single errors were corrected in all of them, a double error was detected in the receive descriptor);
- the N-Char adapter `spp_nchar`, which carried the RMAP packets of the system, but whose requirements the test does
  not claim;
- the requirements of the package.

### Next level

| Next level | What is needed | State |
| --- | --- | --- |
| TRL 4 for the Packet Service | Hardware test of a reference system that uses the Packet Service and the packetizer, against independent CCSDS packet equipment | Open |
| TRL 5 | Radiation-tolerant target FPGA; single-event effects test (heavy-ion or proton beam) with the core in operation that confirms the single-event mitigation (ECC and scrubbing of the buffers and tables, TMR, safe state machines) and quantifies the error rates (ECSS-E-HB-11A, Annex B, Table B-1); operation over the temperature range | Open |

## Modules

| Module | Blocks (architecture section 7) | Status |
| --- | --- | --- |
| `spp_pkg` | Common types, constants and header fields, register package | Done |
| `tb` (shared) | SPP and CPTP model, stream source and sink models, AXI4-Lite VVC wrapper | Done |
| `spp_header` | CM-1, CM-2 (header insertion and removal) | Done |
| `spp_apid_table` | TB-1, TB-2 (APID tables) | Done |
| `spp_send` | SE-1 to SE-3 (sending end) | Done |
| `spp_receive` | RE-1 to RE-3 (receiving end) | Done |
| `spp_encapsulation` | EN-1, EN-2 (CPTP layer) | Done |
| `spp_mib` | MG-1, MG-2 (register file, EDAC monitor) | Done |
| `spp_core` | Core top level, LK-1 (link output stage) | Done |
| `spp_nchar` | AD-1 (N-Char adapter) | Done |
| `spp_packetizer` | PT-1 (packetizer: segmentation for the Packet Service) | Done |

## Open items

| Item | State |
| --- | --- |
| Synthesis on a target device: resources and timing | Configuration of the reference system spfi_compress: 18346 LUTs, 6163 flip-flops, 12 RAMB36 and 2 RAMB18 tiles, timing met at 150 MHz on the XCVC1902. The other configurations are open; `lint/synth_check.py` checks the synthesizability of the core (also at the bounds of its generics), of the N-Char adapter and of the packetizer with GHDL |
| Hardware test as part of a reference system of the family | Octet String Service over SpaceFibre: done in the reference system spfi_compress ([Technology readiness](#technology-readiness)). Open: the Packet Service and the packetizer, and a SpaceWire port as the transport |
| Code coverage with QuestaSim | Done: [coverage.md](coverage.md) |
| Data path reset `DpRst`: the link output ends an open packet with an EEP while the core restarts (CO-RS-01 to CO-RS-12) | Done (release 0.2.0) |
| Several qualities of service (optional QoS Requirement parameter, SPP 3.3.2.4) | Not planned; one quality of service |
