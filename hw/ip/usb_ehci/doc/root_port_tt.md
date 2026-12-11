# Root-Port Transaction Translator

This document describes the integrated root-port transaction translator, the build option `RootPortTt`.
In this version the option builds a stub: the register interface is complete and the translator answers every split transaction with an error.
The document describes both the stub and the translator that will replace it.

## Why

An EHCI controller handles only high-speed traffic on its root ports.
EHCI's own answer for a full- or low-speed device plugged straight into a root port is a companion controller (UHCI or OHCI) that takes the port over; `usb_ehci` supports that with `Companion` and Pavona's `usb_ohci`.

A transaction translator (TT) is the part of a high-speed hub that converts between high speed and full or low speed (USB 2.0 chapter 11, sections 11.14 to 11.22).
The host sends it a start-split at high speed; the TT runs the full- or low-speed transaction on its downstream port and holds the result; the host collects the result with a complete-split.
Every EHCI controller already does this for devices behind a high-speed hub.

A root-port TT puts one TT inside the controller, on its root ports.
A full- or low-speed device on a root port is then reached by split transactions to the root hub, as if the root hub were a high-speed hub with a single TT.
There is no companion controller, no port hand-over and no switching of the PHY between controllers.

| | Companion (`Companion`) | Root-port TT (`RootPortTt`) |
|---|---|---|
| Controllers | `usb_ehci` and `usb_ohci` | `usb_ehci` only |
| DMA masters | 2 | 1 |
| Standard | EHCI 1.0 and OHCI 1.0a | EHCI 1.0 with the root-hub TT extension (not in the EHCI specification) |
| Linux | `generic-ehci` with `companion`, and `generic-ohci` | `generic-ehci` with `has-transaction-translator`, and `CONFIG_USB_EHCI_ROOT_HUB_TT` |
| Split scheduling | Linux, for devices behind hubs | Linux, for devices behind hubs and on root ports |
| PHY use | High-speed data mode, and full-speed serial mode while the companion owns the port | Data mode at every speed |
| Full- and low-speed on a root port | Working today (`usb_ohci`) | New RTL |

The root-port TT is not in the EHCI specification.
It was introduced by ARC's controller and continued in the ChipIdea controller family (later TDI, then Synopsys), and is in many embedded SoCs (NXP i.MX and i.MX RT, Xilinx Zynq-7000 and others).
`usb_ehci` follows the register interface that Linux expects of those controllers, and nothing else of their design.

## The register interface

The option changes three things that software sees, all at the positions the ARC-derived controllers use:

- **`HCSPARAMS.N_CC` and `N_PCC` are 0:** there is no companion.
- **`PORTSC.PSPD` (bits 27:26):** the speed of the device on the port, 0 full, 1 low, 2 high.
  Linux reads it in `ehci_port_speed()` when the controller has a TT.
  `PORTSC.PO` reads 0 and ignores writes.
- **`USBMODE` at operational base + 0x68 (block offset 0x1088):** the controller mode field `CM`.
  Linux writes `CM` = 3 (host) in `tdi_reset()` after each controller reset, and `ehci_halt()` checks it reads back 3 (`tdi_in_host_mode()`).
  The controller is always a host, so the field is stored and read back and has no other effect.
  Because `USBMODE` takes the place of the ninth `PORTSC`, the controller has at most eight ports.

`BUILD_CONFIG.ROOT_PORT_TT` tells software the option is built, and `BUILD_CONFIG.ROOT_PORT_TT_STUB` that it is the stub.

## How Linux uses it

From the Linux sources (`drivers/usb/host/ehci-*.c`, `drivers/usb/core/hcd.c`):

- The device tree property `has-transaction-translator` sets `hcd->has_tt` in `ehci-platform.c`.
  The kernel must be built with `CONFIG_USB_EHCI_ROOT_HUB_TT`; without it, `ehci_is_TDI()` is always 0 and the property has no effect.
- The root hub reports itself as a single-TT hub, so the USB core gives a full- or low-speed device on a root port the root hub's TT, with the root port as its TT port, exactly as for a device behind an external hub.
- Linux still does all the split scheduling: `ehci-q.c` and `ehci-sched.c` fill in the split fields of QHs and siTDs (hub address, port, start and complete masks), with hub address 0 for the root hub, and the TT bandwidth budget is the same code as for external hubs.
  The controller does not need a scheduler of its own for splits.
- `ehci-hub.c` does not hand a low-speed device to a companion ("with integrated TT, there's nobody to hand it to"); it resets it like any other.
- Linux does not send Clear-TT-Buffer to a root-hub TT after an error (a comment in `ehci-q.c` notes that ARC-derived controllers do not clear their TT buffer that way).
  The translator must therefore drop the buffered state of an endpoint by itself when a transaction to it ends in an error.

TinyUSB's EHCI driver is mostly used on NXP i.MX RT parts, which have this TT; whether it handles a root-port full- or low-speed device through it is to be checked.

## The stub

With `RootPortTt` in this version:

- The register interface above is complete: `HCSPARAMS`, `PORTSC.PSPD` and `USBMODE` behave as described.
- Port control detects the speed of a device on a root port (a high-speed device by its chirp during reset, full and low speed by the line state before reset) and reports it in `PORTSC.PSPD`.
  A full- or low-speed device's port ends its reset enabled, as on a controller with a root-port TT.
- Every split transaction addressed to the root hub (hub address 0) ends at once with a transaction error, without anything on the wire.
  The queue's error counter then halts it as for any repeated error, and the driver reports the device as not working.
- Nothing is sent on the wire at full or low speed: no SOF, no keep-alive.

The stub lets the register interface, the device tree binding and Linux's handling of the root port be tested, and a build with no companion be measured for area, before the translator exists.

## The translator

### What it does

When the schedule engine meets a split transaction for the root hub, the transaction does not go on the wire as `SSPLIT` and `CSPLIT` tokens.
It goes to the translator of that port:

- **Start-split:** the translator takes the transaction (and for OUT and SETUP, its data), and answers as a hub's TT would: ACK if it has room, NAK if not (USB 2.0 sections 11.17 and 11.20).
  For periodic transactions there is no handshake, as with a hub.
- **On the port:** the translator runs the full- or low-speed transaction on the root port at that speed, with the device's handshake or data.
- **Complete-split:** the translator answers from its buffered result: the data and the handshake when the transaction has finished, NYET while it is still running, and ERR if it failed (USB 2.0 sections 11.17 to 11.21).

Because the transaction never leaves the controller as a split, the translator can answer the schedule engine directly rather than through the transaction engine and the link, which makes it simpler than a hub's TT seen from the wire.

### Why it is smaller than a hub's TT

- **One port and one device:** a root port has exactly one device and no hub between them, so there is no downstream hub port selection, no PRE packet for low speed behind a full-speed hub, and only one device's endpoints to track.
- **Buffers:** for non-periodic transactions, at least two buffers, as USB 2.0 section 11.17.1 requires of a hub's TT, each up to 64 bytes (the full-speed bulk and control maximum).
  For periodic transactions, the buffering USB 2.0 section 11.18 describes for one microframe pipeline, up to 1023 bytes for a full-speed isochronous packet.
- **Scheduling:** Linux already budgets the TT's frames (`tt_available()` and the rest of the TT budget code), so the translator needs no scheduler beyond the order USB 2.0 section 11.18 gives for periodic transactions.

### Full and low speed on the wire

The translator drives the port through the same UTMI+ interface in its full- and low-speed parallel modes (`XcvrSelect` and `TermSelect` for full or low speed, `OpMode` normal), not the serial mode the companion uses.
On a ULPI PHY, the adapter sets the PHY's Function Control register to match.
On that port it sends a full-speed SOF every 1 ms, or the low-speed keep-alive (an EOP every 1 ms), in place of high-speed microframe SOFs.
The transaction engine's packet layer (PIDs, CRC, handshakes) does not depend on speed; its turnaround timeout and inter-packet delays do, and are set by the port's speed.

### State and errors

- The translator keeps the state of each buffered transaction (endpoint, direction, type, data toggle as the device last acknowledged it, result).
- An error (timeout, CRC error, babble, STALL) is reported on the complete-split as ERR or STALL, and the buffered state of that endpoint is dropped, since Linux will not send Clear-TT-Buffer.
- A disconnect on the port drops all buffered state and is reported in `PORTSC` as for any port.

## Plan

1. **Now:** the stub, as above, so that a `RootPortTt` build can be integrated and measured.
2. **After phase d of the [build plan](architecture.md#build-plan) (split transactions):** the schedule engine then handles split QHs and siTDs fully, which is most of what the translator needs from it.
   Replace the stub with the translator for non-periodic (control and bulk) transactions, then interrupt, then isochronous.
3. **Then:** run the companion and root-port TT builds on the same board, measure the area saved (about 2,100 LUTs for `usb_ohci`, plus the port routing), and decide whether to keep the companion option.

## Open questions

These wait until the translator is designed, once the rest of the controller is working.


- Whether the translator should use the transaction engine and link (with a speed setting) or a small full- and low-speed engine of its own on the port.
- How many periodic transactions per microframe the translator must buffer, given how Linux budgets a single-TT hub.
- Whether TinyUSB's EHCI driver supports a root-port TT in the configuration Pavona's tests would use.
