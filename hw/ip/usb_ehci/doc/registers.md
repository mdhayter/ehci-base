# Registers

<!-- BEGIN CMDGEN util/regtool.py -d ./hw/ip/usb_ehci/data/usb_ehci.hjson -->
## Summary

| Name                                             | Offset   |   Length | Description                                                                                                                          |
|:-------------------------------------------------|:---------|---------:|:-------------------------------------------------------------------------------------------------------------------------------------|
| usb_ehci.[`INTR_STATE`](#intr_state)             | 0x0      |        4 | Interrupt State Register                                                                                                             |
| usb_ehci.[`INTR_ENABLE`](#intr_enable)           | 0x4      |        4 | Interrupt Enable Register                                                                                                            |
| usb_ehci.[`INTR_TEST`](#intr_test)               | 0x8      |        4 | Interrupt Test Register                                                                                                              |
| usb_ehci.[`ALERT_TEST`](#alert_test)             | 0xc      |        4 | Alert Test Register                                                                                                                  |
| usb_ehci.[`STATUS`](#status)                     | 0x10     |        4 | Bring-up status, synchronised to clk_i: the PHY side, and each port's power, overcurrent and owner.                                  |
| usb_ehci.[`BUILD_CONFIG`](#build_config)         | 0x14     |        4 | The block's build configuration, for software: the parameters, which the top or the chip level sets per instance.                    |
| usb_ehci.[`DMA_ERR_ADDR`](#dma_err_addr)         | 0x18     |        4 | The address of the first DMA access that received an error response since USBSTS.HSE was last cleared.                               |
| usb_ehci.[`HCCAPBASE`](#hccapbase)               | 0x1000   |        4 | EHCI capability registers CAPLENGTH (offset 0x00) and HCIVERSION (offset 0x02), read as one word (EHCI 1.0 section 2.2.1 and 2.2.2). |
| usb_ehci.[`HCSPARAMS`](#hcsparams)               | 0x1004   |        4 | Structural parameters (EHCI 1.0 section 2.2.3).                                                                                      |
| usb_ehci.[`HCCPARAMS`](#hccparams)               | 0x1008   |        4 | Capability parameters (EHCI 1.0 section 2.2.4).                                                                                      |
| usb_ehci.[`USBCMD`](#usbcmd)                     | 0x1020   |        4 | USB command (EHCI 1.0 section 2.3.1).                                                                                                |
| usb_ehci.[`USBSTS`](#usbsts)                     | 0x1024   |        4 | USB status (EHCI 1.0 section 2.3.2). Write 1 to clear the interrupt bits.                                                            |
| usb_ehci.[`USBINTR`](#usbintr)                   | 0x1028   |        4 | USB interrupt enable (EHCI 1.0 section 2.3.3): one enable for each interrupt bit in USBSTS.                                          |
| usb_ehci.[`FRINDEX`](#frindex)                   | 0x102c   |        4 | Frame index (EHCI 1.0 section 2.3.4): the current microframe.                                                                        |
| usb_ehci.[`CTRLDSSEGMENT`](#ctrldssegment)       | 0x1030   |        4 | Control data structure segment (EHCI 1.0 section 2.3.5). Reads 0: HCCPARAMS.ADDR64 is 0.                                             |
| usb_ehci.[`PERIODICLISTBASE`](#periodiclistbase) | 0x1034   |        4 | Periodic frame list base address (EHCI 1.0 section 2.3.6), 4 KiB aligned.                                                            |
| usb_ehci.[`ASYNCLISTADDR`](#asynclistaddr)       | 0x1038   |        4 | Current asynchronous list address (EHCI 1.0 section 2.3.7): the next queue head the controller will run.                             |
| usb_ehci.[`CONFIGFLAG`](#configflag)             | 0x1060   |        4 | Configure flag (EHCI 1.0 section 2.3.8).                                                                                             |
| usb_ehci.[`PORTSC_0`](#portsc)                   | 0x1064   |        4 | Port status and control, one per port, numbered from 1 (EHCI 1.0 section 2.3.9).                                                     |
| usb_ehci.[`PORTSC_1`](#portsc)                   | 0x1068   |        4 | Port status and control, one per port, numbered from 1 (EHCI 1.0 section 2.3.9).                                                     |
| usb_ehci.[`PORTSC_2`](#portsc)                   | 0x106c   |        4 | Port status and control, one per port, numbered from 1 (EHCI 1.0 section 2.3.9).                                                     |
| usb_ehci.[`PORTSC_3`](#portsc)                   | 0x1070   |        4 | Port status and control, one per port, numbered from 1 (EHCI 1.0 section 2.3.9).                                                     |
| usb_ehci.[`PORTSC_4`](#portsc)                   | 0x1074   |        4 | Port status and control, one per port, numbered from 1 (EHCI 1.0 section 2.3.9).                                                     |
| usb_ehci.[`PORTSC_5`](#portsc)                   | 0x1078   |        4 | Port status and control, one per port, numbered from 1 (EHCI 1.0 section 2.3.9).                                                     |
| usb_ehci.[`PORTSC_6`](#portsc)                   | 0x107c   |        4 | Port status and control, one per port, numbered from 1 (EHCI 1.0 section 2.3.9).                                                     |
| usb_ehci.[`PORTSC_7`](#portsc)                   | 0x1080   |        4 | Port status and control, one per port, numbered from 1 (EHCI 1.0 section 2.3.9).                                                     |
| usb_ehci.[`USBMODE`](#usbmode)                   | 0x1088   |        4 | Controller mode, with the root-port transaction translator only (RootPortTt).                                                        |

## INTR_STATE
Interrupt State Register
- Offset: `0x0`
- Reset default: `0x0`
- Reset mask: `0x1`

### Fields

```wavejson
{"reg": [{"name": "ehci", "bits": 1, "attr": ["ro"], "rotate": -90}, {"bits": 31}], "config": {"lanes": 1, "fontsize": 10, "vspace": 80}}
```

|  Bits  |  Type  |  Reset  | Name   | Description                                                                                                                                         |
|:------:|:------:|:-------:|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------|
|  31:1  |        |         |        | Reserved                                                                                                                                            |
|   0    |   ro   |   0x0   | ehci   | The controller's interrupt: any USBSTS interrupt bit (USBINT, USBERRINT, PCD, FLR, HSE, IAA) that is set and enabled in USBINTR. Cleared in USBSTS. |

## INTR_ENABLE
Interrupt Enable Register
- Offset: `0x4`
- Reset default: `0x0`
- Reset mask: `0x1`

### Fields

```wavejson
{"reg": [{"name": "ehci", "bits": 1, "attr": ["rw"], "rotate": -90}, {"bits": 31}], "config": {"lanes": 1, "fontsize": 10, "vspace": 80}}
```

|  Bits  |  Type  |  Reset  | Name   | Description                                                    |
|:------:|:------:|:-------:|:-------|:---------------------------------------------------------------|
|  31:1  |        |         |        | Reserved                                                       |
|   0    |   rw   |   0x0   | ehci   | Enable interrupt when [`INTR_STATE.ehci`](#intr_state) is set. |

## INTR_TEST
Interrupt Test Register
- Offset: `0x8`
- Reset default: `0x0`
- Reset mask: `0x1`

### Fields

```wavejson
{"reg": [{"name": "ehci", "bits": 1, "attr": ["wo"], "rotate": -90}, {"bits": 31}], "config": {"lanes": 1, "fontsize": 10, "vspace": 80}}
```

|  Bits  |  Type  |  Reset  | Name   | Description                                             |
|:------:|:------:|:-------:|:-------|:--------------------------------------------------------|
|  31:1  |        |         |        | Reserved                                                |
|   0    |   wo   |   0x0   | ehci   | Write 1 to force [`INTR_STATE.ehci`](#intr_state) to 1. |

## ALERT_TEST
Alert Test Register
- Offset: `0xc`
- Reset default: `0x0`
- Reset mask: `0x1`

### Fields

```wavejson
{"reg": [{"name": "fatal_fault", "bits": 1, "attr": ["wo"], "rotate": -90}, {"bits": 31}], "config": {"lanes": 1, "fontsize": 10, "vspace": 130}}
```

|  Bits  |  Type  |  Reset  | Name        | Description                                      |
|:------:|:------:|:-------:|:------------|:-------------------------------------------------|
|  31:1  |        |         |             | Reserved                                         |
|   0    |   wo   |   0x0   | fatal_fault | Write 1 to trigger one alert event of this kind. |

## STATUS
Bring-up status, synchronised to clk_i: the PHY side, and each port's power, overcurrent and owner.
Bits for ports above NumPorts read 0.
- Offset: `0x10`
- Reset default: `0x0`
- Reset mask: `0x1ffffff`

### Fields

```wavejson
{"reg": [{"name": "usb_active", "bits": 1, "attr": ["ro"], "rotate": -90}, {"name": "power", "bits": 8, "attr": ["ro"], "rotate": 0}, {"name": "overcurrent", "bits": 8, "attr": ["ro"], "rotate": 0}, {"name": "companion", "bits": 8, "attr": ["ro"], "rotate": 0}, {"bits": 7}], "config": {"lanes": 1, "fontsize": 10, "vspace": 120}}
```

|  Bits  |  Type  |  Reset  | Name        | Description                                                                                 |
|:------:|:------:|:-------:|:------------|:--------------------------------------------------------------------------------------------|
| 31:25  |        |         |             | Reserved                                                                                    |
| 24:17  |   ro   |    x    | companion   | The companion controller owns the port (PORTSC.PO): bit 16 + n for port n, numbered from 1. |
|  16:9  |   ro   |    x    | overcurrent | Overcurrent input: bit 8 + n for port n, numbered from 1.                                   |
|  8:1   |   ro   |    x    | power       | Port power switch on: bit n for port n, numbered from 1.                                    |
|   0    |   ro   |    x    | usb_active  | The PHY side is out of reset (rst_usb_ni released) and clk_usb_i is running.                |

## BUILD_CONFIG
The block's build configuration, for software: the parameters, which the top or the chip level sets per instance.
- Offset: `0x14`
- Reset default: `0x0`
- Reset mask: `0xf7f`

### Fields

```wavejson
{"reg": [{"name": "num_ports", "bits": 4, "attr": ["ro"], "rotate": -90}, {"name": "companion", "bits": 1, "attr": ["ro"], "rotate": -90}, {"name": "root_port_tt", "bits": 1, "attr": ["ro"], "rotate": -90}, {"name": "root_port_tt_stub", "bits": 1, "attr": ["ro"], "rotate": -90}, {"bits": 1}, {"name": "num_slots", "bits": 4, "attr": ["ro"], "rotate": -90}, {"bits": 20}], "config": {"lanes": 1, "fontsize": 10, "vspace": 190}}
```

|  Bits  |  Type  |  Reset  | Name              | Description                                                                                                    |
|:------:|:------:|:-------:|:------------------|:---------------------------------------------------------------------------------------------------------------|
| 31:12  |        |         |                   | Reserved                                                                                                       |
|  11:8  |   ro   |    x    | num_slots         | NumSlots: the 1024-byte packet buffer slots.                                                                   |
|   7    |        |         |                   | Reserved                                                                                                       |
|   6    |   ro   |    x    | root_port_tt_stub | The root-port transaction translator is the stub: every split transaction to it ends with a transaction error. |
|   5    |   ro   |    x    | root_port_tt      | RootPortTt: the integrated root-port transaction translator is built.                                          |
|   4    |   ro   |    x    | companion         | Companion: the companion port interface is built.                                                              |
|  3:0   |   ro   |    x    | num_ports         | NumPorts: the root-hub ports (as HCSPARAMS.N_PORTS).                                                           |

## DMA_ERR_ADDR
The address of the first DMA access that received an error response since USBSTS.HSE was last cleared.
The access that set USBSTS.HSE (Host System Error) and halted the controller.
- Offset: `0x18`
- Reset default: `0x0`
- Reset mask: `0xffffffff`

### Fields

```wavejson
{"reg": [{"name": "addr", "bits": 32, "attr": ["ro"], "rotate": 0}], "config": {"lanes": 1, "fontsize": 10, "vspace": 80}}
```

|  Bits  |  Type  |  Reset  | Name   | Description                 |
|:------:|:------:|:-------:|:-------|:----------------------------|
|  31:0  |   ro   |   0x0   | addr   | Byte address of the access. |

## HCCAPBASE
EHCI capability registers CAPLENGTH (offset 0x00) and HCIVERSION (offset 0x02), read as one word (EHCI 1.0 section 2.2.1 and 2.2.2).
- Offset: `0x1000`
- Reset default: `0x1000020`
- Reset mask: `0xffff00ff`

### Fields

```wavejson
{"reg": [{"name": "caplength", "bits": 8, "attr": ["ro"], "rotate": 0}, {"bits": 8}, {"name": "hciversion", "bits": 16, "attr": ["ro"], "rotate": 0}], "config": {"lanes": 1, "fontsize": 10, "vspace": 80}}
```

|  Bits  |  Type  |  Reset  | Name       | Description                                                                |
|:------:|:------:|:-------:|:-----------|:---------------------------------------------------------------------------|
| 31:16  |   ro   |  0x100  | hciversion | HCIVERSION: the EHCI revision, 1.00.                                       |
|  15:8  |        |         |            | Reserved                                                                   |
|  7:0   |   ro   |  0x20   | caplength  | CAPLENGTH: offset of the operational registers from the controller's base. |

## HCSPARAMS
Structural parameters (EHCI 1.0 section 2.2.3).
- Offset: `0x1004`
- Reset default: `0x10`
- Reset mask: `0xf1ff9f`

### Fields

```wavejson
{"reg": [{"name": "n_ports", "bits": 4, "attr": ["ro"], "rotate": -90}, {"name": "ppc", "bits": 1, "attr": ["ro"], "rotate": -90}, {"bits": 2}, {"name": "prr", "bits": 1, "attr": ["ro"], "rotate": -90}, {"name": "n_pcc", "bits": 4, "attr": ["ro"], "rotate": 0}, {"name": "n_cc", "bits": 4, "attr": ["ro"], "rotate": 0}, {"name": "p_indicator", "bits": 1, "attr": ["ro"], "rotate": -90}, {"bits": 3}, {"name": "debug_port_number", "bits": 4, "attr": ["ro"], "rotate": -90}, {"bits": 8}], "config": {"lanes": 1, "fontsize": 10, "vspace": 190}}
```

|  Bits  |  Type  |  Reset  | Name              | Description                                                                                                                                 |
|:------:|:------:|:-------:|:------------------|:--------------------------------------------------------------------------------------------------------------------------------------------|
| 31:24  |        |         |                   | Reserved                                                                                                                                    |
| 23:20  |   ro   |   0x0   | debug_port_number | Debug port number. 0: no debug port.                                                                                                        |
| 19:17  |        |         |                   | Reserved                                                                                                                                    |
|   16   |   ro   |   0x0   | p_indicator       | Port indicators. 0: none.                                                                                                                   |
| 15:12  |   ro   |    x    | n_cc              | N_CC: companion controllers. 1 with Companion, else 0: the controller is then high-speed only, or has the root-port transaction translator. |
|  11:8  |   ro   |    x    | n_pcc             | N_PCC: ports per companion controller. NumPorts with Companion, else 0.                                                                     |
|   7    |   ro   |   0x0   | prr               | Port routing rules. 0: ports are routed to the companion in order, so HCSP-PORTROUTE is not implemented.                                    |
|  6:5   |        |         |                   | Reserved                                                                                                                                    |
|   4    |   ro   |   0x1   | ppc               | PPC: port power control. 1: each port has a power switch, controlled by PORTSC.PP.                                                          |
|  3:0   |   ro   |    x    | n_ports           | N_PORTS: the number of root-hub ports, NumPorts.                                                                                            |

## HCCPARAMS
Capability parameters (EHCI 1.0 section 2.2.4).
- Offset: `0x1008`
- Reset default: `0x10`
- Reset mask: `0xfff7`

### Fields

```wavejson
{"reg": [{"name": "addr64", "bits": 1, "attr": ["ro"], "rotate": -90}, {"name": "prog_frame_list", "bits": 1, "attr": ["ro"], "rotate": -90}, {"name": "async_park", "bits": 1, "attr": ["ro"], "rotate": -90}, {"bits": 1}, {"name": "ist", "bits": 4, "attr": ["ro"], "rotate": 0}, {"name": "eecp", "bits": 8, "attr": ["ro"], "rotate": 0}, {"bits": 16}], "config": {"lanes": 1, "fontsize": 10, "vspace": 170}}
```

|  Bits  |  Type  |  Reset  | Name                                           |
|:------:|:------:|:-------:|:-----------------------------------------------|
| 31:16  |        |         | Reserved                                       |
|  15:8  |   ro   |   0x0   | [eecp](#hccparams--eecp)                       |
|  7:4   |   ro   |   0x1   | [ist](#hccparams--ist)                         |
|   3    |        |         | Reserved                                       |
|   2    |   ro   |   0x0   | [async_park](#hccparams--async_park)           |
|   1    |   ro   |   0x0   | [prog_frame_list](#hccparams--prog_frame_list) |
|   0    |   ro   |   0x0   | [addr64](#hccparams--addr64)                   |

### HCCPARAMS . eecp
EHCI extended capabilities pointer. 0: none (no legacy BIOS hand-off capability).

### HCCPARAMS . ist
Isochronous scheduling threshold.
0x1: the controller may hold isochronous schedule state for one microframe ahead, so software may change an iTD or siTD for a microframe more than one microframe ahead of FRINDEX.
To be confirmed by the design (see the architecture document).

### HCCPARAMS . async_park
Asynchronous schedule park capability. 0: not supported.

### HCCPARAMS . prog_frame_list
Programmable frame list flag. 0: the frame list is always 1024 entries.

### HCCPARAMS . addr64
64-bit addressing capability. 0: data structures and buffers are in the low 4 GiB.

## USBCMD
USB command (EHCI 1.0 section 2.3.1).
- Offset: `0x1020`
- Reset default: `0x80000`
- Reset mask: `0xff007f`

### Fields

```wavejson
{"reg": [{"name": "rs", "bits": 1, "attr": ["rw"], "rotate": -90}, {"name": "hcreset", "bits": 1, "attr": ["rw"], "rotate": -90}, {"name": "frame_list_size", "bits": 2, "attr": ["ro"], "rotate": -90}, {"name": "pse", "bits": 1, "attr": ["rw"], "rotate": -90}, {"name": "ase", "bits": 1, "attr": ["rw"], "rotate": -90}, {"name": "iaad", "bits": 1, "attr": ["rw"], "rotate": -90}, {"bits": 9}, {"name": "itc", "bits": 8, "attr": ["rw"], "rotate": 0}, {"bits": 8}], "config": {"lanes": 1, "fontsize": 10, "vspace": 170}}
```

|  Bits  |  Type  |  Reset  | Name            | Description                                                                                                                                          |
|:------:|:------:|:-------:|:----------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------|
| 31:24  |        |         |                 | Reserved                                                                                                                                             |
| 23:16  |   rw   |   0x8   | itc             | Interrupt threshold control: the most microframes between interrupts. Valid values 0x01, 0x02, 0x04, 0x08 (the default, 1 ms), 0x10, 0x20, 0x40.     |
|  15:7  |        |         |                 | Reserved                                                                                                                                             |
|   6    |   rw   |   0x0   | iaad            | Interrupt on async advance doorbell. The controller clears it and sets USBSTS.IAA when the asynchronous schedule has advanced.                       |
|   5    |   rw   |   0x0   | ase             | Asynchronous schedule enable.                                                                                                                        |
|   4    |   rw   |   0x0   | pse             | Periodic schedule enable.                                                                                                                            |
|  3:2   |   ro   |   0x0   | frame_list_size | Frame list size. 0: 1024 entries (the only size, since HCCPARAMS.PROG_FRAME_LIST is 0).                                                              |
|   1    |   rw   |   0x0   | hcreset         | Host controller reset. Writing 1 resets the controller's state and registers (not the PHY or the companion); it reads 1 until the reset is complete. |
|   0    |   rw   |   0x0   | rs              | Run/Stop. 1: run the schedules. 0: stop at the end of the current transaction; USBSTS.HCHALTED then reads 1.                                         |

## USBSTS
USB status (EHCI 1.0 section 2.3.2). Write 1 to clear the interrupt bits.
- Offset: `0x1024`
- Reset default: `0x1000`
- Reset mask: `0xf03f`

### Fields

```wavejson
{"reg": [{"name": "usbint", "bits": 1, "attr": ["rw1c"], "rotate": -90}, {"name": "usberrint", "bits": 1, "attr": ["rw1c"], "rotate": -90}, {"name": "pcd", "bits": 1, "attr": ["rw1c"], "rotate": -90}, {"name": "flr", "bits": 1, "attr": ["rw1c"], "rotate": -90}, {"name": "hse", "bits": 1, "attr": ["rw1c"], "rotate": -90}, {"name": "iaa", "bits": 1, "attr": ["rw1c"], "rotate": -90}, {"bits": 6}, {"name": "hchalted", "bits": 1, "attr": ["ro"], "rotate": -90}, {"name": "reclamation", "bits": 1, "attr": ["ro"], "rotate": -90}, {"name": "pss", "bits": 1, "attr": ["ro"], "rotate": -90}, {"name": "ass", "bits": 1, "attr": ["ro"], "rotate": -90}, {"bits": 16}], "config": {"lanes": 1, "fontsize": 10, "vspace": 130}}
```

|  Bits  |  Type  |  Reset  | Name        | Description                                                                                                                |
|:------:|:------:|:-------:|:------------|:---------------------------------------------------------------------------------------------------------------------------|
| 31:16  |        |         |             | Reserved                                                                                                                   |
|   15   |   ro   |   0x0   | ass         | Asynchronous schedule status: the asynchronous schedule is running.                                                        |
|   14   |   ro   |   0x0   | pss         | Periodic schedule status: the periodic schedule is running.                                                                |
|   13   |   ro   |   0x0   | reclamation | Reclamation: used by software to detect an empty asynchronous schedule.                                                    |
|   12   |   ro   |   0x1   | hchalted    | HC halted: the controller has stopped (USBCMD.RS is 0, or an internal error).                                              |
|  11:6  |        |         |             | Reserved                                                                                                                   |
|   5    |  rw1c  |   0x0   | iaa         | Interrupt on async advance: set when USBCMD.IAAD was set and the asynchronous schedule has advanced.                       |
|   4    |  rw1c  |   0x0   | hse         | Host system error: a DMA access received an error response. The controller halts; DMA_ERR_ADDR holds the address.          |
|   3    |  rw1c  |   0x0   | flr         | Frame list rollover: FRINDEX passed the end of the frame list.                                                             |
|   2    |  rw1c  |   0x0   | pcd         | Port change detect: a port's connect, enable or overcurrent status changed, or a resume was detected.                      |
|   1    |  rw1c  |   0x0   | usberrint   | USB error interrupt: a transaction ended in an error.                                                                      |
|   0    |  rw1c  |   0x0   | usbint      | USB interrupt: a transfer descriptor with its interrupt-on-complete bit set has completed, or a short packet was received. |

## USBINTR
USB interrupt enable (EHCI 1.0 section 2.3.3): one enable for each interrupt bit in USBSTS.
- Offset: `0x1028`
- Reset default: `0x0`
- Reset mask: `0x3f`

### Fields

```wavejson
{"reg": [{"name": "usbint_en", "bits": 1, "attr": ["rw"], "rotate": -90}, {"name": "usberrint_en", "bits": 1, "attr": ["rw"], "rotate": -90}, {"name": "pcd_en", "bits": 1, "attr": ["rw"], "rotate": -90}, {"name": "flr_en", "bits": 1, "attr": ["rw"], "rotate": -90}, {"name": "hse_en", "bits": 1, "attr": ["rw"], "rotate": -90}, {"name": "iaa_en", "bits": 1, "attr": ["rw"], "rotate": -90}, {"bits": 26}], "config": {"lanes": 1, "fontsize": 10, "vspace": 140}}
```

|  Bits  |  Type  |  Reset  | Name         | Description              |
|:------:|:------:|:-------:|:-------------|:-------------------------|
|  31:6  |        |         |              | Reserved                 |
|   5    |   rw   |   0x0   | iaa_en       | Enable USBSTS.IAA.       |
|   4    |   rw   |   0x0   | hse_en       | Enable USBSTS.HSE.       |
|   3    |   rw   |   0x0   | flr_en       | Enable USBSTS.FLR.       |
|   2    |   rw   |   0x0   | pcd_en       | Enable USBSTS.PCD.       |
|   1    |   rw   |   0x0   | usberrint_en | Enable USBSTS.USBERRINT. |
|   0    |   rw   |   0x0   | usbint_en    | Enable USBSTS.USBINT.    |

## FRINDEX
Frame index (EHCI 1.0 section 2.3.4): the current microframe.
Bits 12:3 index the frame list; bits 2:0 count microframes.
Software may write it only while USBSTS.HCHALTED is 1.
- Offset: `0x102c`
- Reset default: `0x0`
- Reset mask: `0x3fff`

### Fields

```wavejson
{"reg": [{"name": "frindex", "bits": 14, "attr": ["rw"], "rotate": 0}, {"bits": 18}], "config": {"lanes": 1, "fontsize": 10, "vspace": 80}}
```

|  Bits  |  Type  |  Reset  | Name    | Description                                                        |
|:------:|:------:|:-------:|:--------|:-------------------------------------------------------------------|
| 31:14  |        |         |         | Reserved                                                           |
|  13:0  |   rw   |   0x0   | frindex | Microframe index, advanced every 125 us while the controller runs. |

## CTRLDSSEGMENT
Control data structure segment (EHCI 1.0 section 2.3.5). Reads 0: HCCPARAMS.ADDR64 is 0.
- Offset: `0x1030`
- Reset default: `0x0`
- Reset mask: `0xffffffff`

### Fields

```wavejson
{"reg": [{"name": "segment", "bits": 32, "attr": ["ro"], "rotate": 0}], "config": {"lanes": 1, "fontsize": 10, "vspace": 80}}
```

|  Bits  |  Type  |  Reset  | Name    | Description                                             |
|:------:|:------:|:-------:|:--------|:--------------------------------------------------------|
|  31:0  |   ro   |   0x0   | segment | Upper 32 address bits of the data structures. Always 0. |

## PERIODICLISTBASE
Periodic frame list base address (EHCI 1.0 section 2.3.6), 4 KiB aligned.
- Offset: `0x1034`
- Reset default: `0x0`
- Reset mask: `0xfffff000`

### Fields

```wavejson
{"reg": [{"bits": 12}, {"name": "base", "bits": 20, "attr": ["rw"], "rotate": 0}], "config": {"lanes": 1, "fontsize": 10, "vspace": 80}}
```

|  Bits  |  Type  |  Reset  | Name   | Description                             |
|:------:|:------:|:-------:|:-------|:----------------------------------------|
| 31:12  |   rw   |   0x0   | base   | Bits 31:12 of the frame list's address. |
|  11:0  |        |         |        | Reserved                                |

## ASYNCLISTADDR
Current asynchronous list address (EHCI 1.0 section 2.3.7): the next queue head the controller will run.
Software writes it while the asynchronous schedule is disabled; the controller updates it as it walks the list.
- Offset: `0x1038`
- Reset default: `0x0`
- Reset mask: `0xffffffe0`

### Fields

```wavejson
{"reg": [{"bits": 5}, {"name": "lpl", "bits": 27, "attr": ["rw"], "rotate": 0}], "config": {"lanes": 1, "fontsize": 10, "vspace": 80}}
```

|  Bits  |  Type  |  Reset  | Name   | Description                                                              |
|:------:|:------:|:-------:|:-------|:-------------------------------------------------------------------------|
|  31:5  |   rw   |   0x0   | lpl    | Bits 31:5 of the queue head's address (queue heads are 32-byte aligned). |
|  4:0   |        |         |        | Reserved                                                                 |

## CONFIGFLAG
Configure flag (EHCI 1.0 section 2.3.8).
While 0, every port is routed to the companion controller.
Software sets it after configuring the controller; ports are then routed to this controller until a port's PORTSC.PO hands the port over.
- Offset: `0x1060`
- Reset default: `0x0`
- Reset mask: `0x1`

### Fields

```wavejson
{"reg": [{"name": "cf", "bits": 1, "attr": ["rw"], "rotate": -90}, {"bits": 31}], "config": {"lanes": 1, "fontsize": 10, "vspace": 80}}
```

|  Bits  |  Type  |  Reset  | Name   | Description                                          |
|:------:|:------:|:-------:|:-------|:-----------------------------------------------------|
|  31:1  |        |         |        | Reserved                                             |
|   0    |   rw   |   0x0   | cf     | Configure flag. 1: ports default to this controller. |

## PORTSC
Port status and control, one per port, numbered from 1 (EHCI 1.0 section 2.3.9).
Registers for ports above NumPorts read 0 and ignore writes.
- Reset default: `0x2000`
- Reset mask: `0xc7ffdff`

### Instances

| Name     | Offset   |
|:---------|:---------|
| PORTSC_0 | 0x1064   |
| PORTSC_1 | 0x1068   |
| PORTSC_2 | 0x106c   |
| PORTSC_3 | 0x1070   |
| PORTSC_4 | 0x1074   |
| PORTSC_5 | 0x1078   |
| PORTSC_6 | 0x107c   |
| PORTSC_7 | 0x1080   |


### Fields

```wavejson
{"reg": [{"name": "ccs", "bits": 1, "attr": ["ro"], "rotate": -90}, {"name": "csc", "bits": 1, "attr": ["rw1c"], "rotate": -90}, {"name": "ped", "bits": 1, "attr": ["rw"], "rotate": -90}, {"name": "pedc", "bits": 1, "attr": ["rw1c"], "rotate": -90}, {"name": "oca", "bits": 1, "attr": ["ro"], "rotate": -90}, {"name": "occ", "bits": 1, "attr": ["rw1c"], "rotate": -90}, {"name": "fpr", "bits": 1, "attr": ["rw"], "rotate": -90}, {"name": "suspend", "bits": 1, "attr": ["rw"], "rotate": -90}, {"name": "pr", "bits": 1, "attr": ["rw"], "rotate": -90}, {"bits": 1}, {"name": "ls", "bits": 2, "attr": ["ro"], "rotate": 0}, {"name": "pp", "bits": 1, "attr": ["rw"], "rotate": -90}, {"name": "po", "bits": 1, "attr": ["rw"], "rotate": -90}, {"name": "pic", "bits": 2, "attr": ["ro"], "rotate": -90}, {"name": "ptc", "bits": 4, "attr": ["rw"], "rotate": 0}, {"name": "wkcnnt_e", "bits": 1, "attr": ["rw"], "rotate": -90}, {"name": "wkdscnnt_e", "bits": 1, "attr": ["rw"], "rotate": -90}, {"name": "wkoc_e", "bits": 1, "attr": ["rw"], "rotate": -90}, {"bits": 3}, {"name": "pspd", "bits": 2, "attr": ["ro"], "rotate": -90}, {"bits": 4}], "config": {"lanes": 1, "fontsize": 10, "vspace": 120}}
```

|  Bits  |  Type  |  Reset  | Name                              |
|:------:|:------:|:-------:|:----------------------------------|
| 31:28  |        |         | Reserved                          |
| 27:26  |   ro   |   0x0   | [pspd](#portsc--pspd)             |
| 25:23  |        |         | Reserved                          |
|   22   |   rw   |   0x0   | [wkoc_e](#portsc--wkoc_e)         |
|   21   |   rw   |   0x0   | [wkdscnnt_e](#portsc--wkdscnnt_e) |
|   20   |   rw   |   0x0   | [wkcnnt_e](#portsc--wkcnnt_e)     |
| 19:16  |   rw   |   0x0   | [ptc](#portsc--ptc)               |
| 15:14  |   ro   |   0x0   | [pic](#portsc--pic)               |
|   13   |   rw   |   0x1   | [po](#portsc--po)                 |
|   12   |   rw   |   0x0   | [pp](#portsc--pp)                 |
| 11:10  |   ro   |   0x0   | [ls](#portsc--ls)                 |
|   9    |        |         | Reserved                          |
|   8    |   rw   |   0x0   | [pr](#portsc--pr)                 |
|   7    |   rw   |   0x0   | [suspend](#portsc--suspend)       |
|   6    |   rw   |   0x0   | [fpr](#portsc--fpr)               |
|   5    |  rw1c  |   0x0   | [occ](#portsc--occ)               |
|   4    |   ro   |   0x0   | [oca](#portsc--oca)               |
|   3    |  rw1c  |   0x0   | [pedc](#portsc--pedc)             |
|   2    |   rw   |   0x0   | [ped](#portsc--ped)               |
|   1    |  rw1c  |   0x0   | [csc](#portsc--csc)               |
|   0    |   ro   |   0x0   | [ccs](#portsc--ccs)               |

### PORTSC . pspd
Port speed, with the root-port transaction translator only (RootPortTt): 0 full speed, 1 low speed, 2 high speed.
Not an EHCI 1.0 field: it is at the position the root-hub TT controllers use and Linux reads (ehci_port_speed()).
Reads 0 without RootPortTt.

### PORTSC . wkoc_e
Wake on overcurrent enable.

### PORTSC . wkdscnnt_e
Wake on disconnect enable.

### PORTSC . wkcnnt_e
Wake on connect enable.

### PORTSC . ptc
Port test control: 0 normal; 1 J_STATE, 2 K_STATE, 3 SE0_NAK, 4 Packet, 5 FORCE_ENABLE.

### PORTSC . pic
Port indicator control. Not implemented (HCSPARAMS.P_INDICATOR is 0): reads 0.

### PORTSC . po
Port owner. 1: the companion controller owns the port.
Software sets it on a full- or low-speed device (a disconnect returns ownership to this controller), and it reads 1 while CONFIGFLAG is 0.
Without a companion (Companion is 0) it reads 0 and ignores writes.

### PORTSC . pp
Port power: the port's power switch (HCSPARAMS.PPC is 1).

### PORTSC . ls
Line status: D+ (bit 11) and D- (bit 10) while the port is not enabled, so software can see a low-speed device (K) before reset.

### PORTSC . pr
Port reset: 1 drives a bus reset, with the high-speed detection handshake; software writes 0 to end it after at least 10 ms.

### PORTSC . suspend
Suspend: the port is suspended.

### PORTSC . fpr
Force port resume: drive resume (K) on a suspended port.

### PORTSC . occ
Overcurrent change. Write 1 to clear.

### PORTSC . oca
Overcurrent active.

### PORTSC . pedc
Port enable change: the port was disabled by an error. Write 1 to clear.

### PORTSC . ped
Port enabled. Set by the controller when a port reset ends with a high-speed device attached.
Software can clear it but not set it.

### PORTSC . csc
Connect status change. Write 1 to clear.

### PORTSC . ccs
Current connect status: a device is attached.

## USBMODE
Controller mode, with the root-port transaction translator only (RootPortTt).
Not an EHCI 1.0 register: it is at the offset (operational base + 0x68) and with the field the root-hub TT controllers use, which Linux's EHCI driver writes when the device tree has "has-transaction-translator" (tdi_reset()).
Without RootPortTt it reads 0 and ignores writes.
- Offset: `0x1088`
- Reset default: `0x0`
- Reset mask: `0x3`

### Fields

```wavejson
{"reg": [{"name": "cm", "bits": 2, "attr": ["rw"], "rotate": 0}, {"bits": 30}], "config": {"lanes": 1, "fontsize": 10, "vspace": 80}}
```

|  Bits  |  Type  |  Reset  | Name   | Description                                                                                                                      |
|:------:|:------:|:-------:|:-------|:---------------------------------------------------------------------------------------------------------------------------------|
|  31:2  |        |         |        | Reserved                                                                                                                         |
|  1:0   |   rw   |   0x0   | cm     | Controller mode. 3: host. This controller is always a host; software writes 3, and other values are accepted and have no effect. |

<!-- END CMDGEN -->
