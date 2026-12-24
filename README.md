# Verified 2×2 element in the 8×8 fabric of a bit-serial Batcher–banyan switch — designed for TinyTapeout TTSKY26c; its slot went to the neural-dataflow fabric on 2026-08-20, so this design was not fabricated

A self-routing 8×8 packet switch fabric of twelve 2×2 elements, whose **element's gate netlist is
proved equivalent to its specification inside the Lean kernel**. It follows the
banyan half of **US Patent 4,910,730** (filed 1988, issued 1990), a Batcher–banyan
packet network built from two chip designs, a Batcher sorter and a banyan router.
The proofs divide in the same place: that packets arrive in sorted order is the
*hypothesis*, that they are then routed is the *theorem*. **This design is the
banyan half**, with a circuit of our own for the element.

The design was submitted to the shuttle on 2026-08-07. On 2026-08-20 the
[neural-dataflow fabric](https://github.com/jyh/tt-neural-dataflow-fabric) was
submitted in its place, and the shuttle's repository took the change on 2026-08-21
([`a1bb59cc`](https://github.com/TinyTapeout/tinytapeout-sky-26c/commit/a1bb59ccdc)).

Read the datasheet first: [`docs/info.md`](docs/info.md).

## What is actually proved, and what is not

**The element.** The synthesized gate netlist of the switch element — real sky130
standard cells, flip-flops included — computes the same outputs and next state as
the Lean specification **for every state and every input**, checked by kernel
reduction. No SAT solver is trusted and no `native_decide` is used. The netlist is
the one that our own Yosys run makes from `src/bitserial_switch.v`. It is not the
placed-and-routed netlist that TinyTapeout's flow made for the whole design: that
one was tested by simulation, not proved.

Besides Lean's kernel, the proof trusts the script that brings the netlist into Lean.
The script replaces each logic cell by and, or and not gates, from a table of its own.
Its check simulates the result beside the source netlist, with the formulas of the
PDK's Liberty file, on 32 random inputs. The cells are also modelled in Lean, in
[`Sky130.lean`](https://github.com/jyh/saltworks/blob/master/SaltWorks/Silicon/Cells/Sky130.lean),
and each model is proved equal to its Liberty formula. For each row of the script's
table, the gates that it writes for a lone cell are proved equal to that cell's model
([`ExpandRows.lean`](https://github.com/jyh/saltworks/blob/master/SaltWorks/Silicon/Cells/ExpandRows.lean)).
Not proved: that it writes the same gates for a cell inside a netlist, that it joins the
cells rightly, and that the wires we name to it as the element's ports and as the
flip-flops' inputs and outputs are the right ones (the flip-flops are not in the table).

**The fabric.** A Lean model of the fabric, twelve copies of a function that is
proved equal to the element's specification, is proved to deliver every packet in
255 cases: every way to send packets with increasing destinations from lines 0 to
n−1 (`fabric_routes`, in
[`FabricRoutes.lean`](https://github.com/jyh/saltworks/blob/master/SaltWorks/Silicon/Equiv/FabricRoutes.lean);
one frame from the reset state, with one fixed payload for each line). That the model
is wired as `src/banyan_fabric.v` was checked by reading. No proof reads the fabric's
netlist.

The element's proof: [github.com/jyh/saltworks](https://github.com/jyh/saltworks/blob/52fe75df16c50729eabf4aaba3346e98165e8a79/SaltWorks/Silicon/Equiv/SwitchRefinement.lean),
`SaltWorks/Silicon/Equiv/SwitchRefinement.lean` `switch_step_eq` at `52fe75d` (all 512
state-input combinations, by the kernel certificate `switch_step_sliced`; the cycle lift is
the generic `iterate_congr` in the same file, which no theorem there applies to this netlist
by name); its axiom audit is the `#audit_axioms` line at that file's foot.

**A banyan can block: two packets can need the same internal link.** It does not
block when the active packets enter on lines 0 to n−1 with strictly increasing
destinations. That is the hypothesis of the routing theorem
([`banyan_selfrouting`](https://github.com/jyh/saltworks/blob/master/SaltWorks/Banyan/SelfRouting.lean),
for a banyan of any size, in terms of line numbers), and on eight lines it is the 255
cases above, which the bench runs too. The condition is sufficient, not necessary: of
all 40,320 full-load permutations, exactly **4,096 (10.16 %)** route without internal
collision, and only one of those is sorted.

**This design does not sort or pack its inputs.** That order must come from
off-chip, as in the patent, where a Batcher network comes first. The sorter is not in
this design. It exists in Lean, as separate work in saltworks: Batcher's 8-wire network
is proved to sort ([`batcher8_sorts`](https://github.com/jyh/saltworks/blob/master/SaltWorks/Stack/ZeroOne.lean)),
and a bit-serial sorter circuit, reset once and driven with eight active frames of
equal length and distinct destinations, is proved to put them in an order that the
banyan routes without conflict
([`composed_switch_of_bnC_driven`](https://github.com/jyh/saltworks/blob/master/SaltWorks/HDL/SeamJoinB.lean)).
Neither theorem is about this design's netlist.

## Layout of this directory

| path | what |
|---|---|
| `info.yaml` | the manifest — schema authority is `tt-support-tools/project_info.py` |
| `src/project.v` | the TT wrapper (`tt_um_saltworks_banyan`) |
| `src/config.json` | the hardening configuration: TinyTapeout's template file, unchanged; why its clock period and density suit this design is in [`docs/hardening-choices.md`](docs/hardening-choices.md) |
| `docs/info.md` | the datasheet body, written for the shuttle datasheet and corrected since |
| `docs/submission-checklist.md` | a record of 2026-08-06, before the submission: prepared / owed / the human's clicks |
| `src/banyan_fabric.v` | the 8×8 fabric: twelve switch elements in three stages |
| `src/bitserial_switch.v` | the 2×2 element — the thing the Lean proof is about |
| `test/` | the cocotb bench — [`test/README.md`](test/README.md) |

`banyan_fabric.v` and `bitserial_switch.v` are **generated into this repo**, not
authored here: their source is in saltworks
([`SaltWorks/Silicon/RTL/`](https://github.com/jyh/saltworks/tree/master/SaltWorks/Silicon/RTL)),
and a script made the copies in `src/`. `bitserial_switch.v` is byte-equal to the
file there, from which the proof's netlist is synthesized. `banyan_fabric.v` is that
file as of 2026-08-06. Since then the one in saltworks has a frame-counter output of
four bits, not three, because three bits cannot tell all fourteen cycles of a frame
apart (cycles 8 to 13 read as 0 to 5).

Five branches are records of August 2026, and their pages are not corrected:
`arm-b-no-keep`, `layout-hierarchy`, `layout-obstructions`, `probe-c3-structural` and
`revision-bb1-composed`. The last one puts a sorter in front of the fabric. It was not
submitted to the shuttle.

## Checking it

```sh
cd test && make            # the 255-scenario bench at RTL
GATES=yes make             # the same bench against the post-layout netlist
./gl_local.sh <netlist.v>  # ...or against a locally synthesized sky130 netlist
```

These need Icarus Verilog and cocotb 2, and the gate-level runs need the sky130 PDK
and a netlist: see [`test/README.md`](test/README.md). No script here makes the local
netlist.

The GitHub Actions in this repo run the same bench, plus the hardening flow, the
TinyTapeout precheck, and a gate-level test against the **powered** post-layout
netlist.

`.github/workflows/`, `.devcontainer/`, `.vscode/`, `.gitignore`, `LICENSE`,
`src/config.json` and `test/tb.gtkw` are **TinyTapeout's template repo verbatim**, as
of its commit
[`60c39394`](https://github.com/TinyTapeout/ttsky-verilog-template/tree/60c39394)
— this repository was created *from* that template, and those files are deliberately
unmodified.

## Licence

Apache-2.0, for the design and its documentation; TinyTapeout's terms ask for a
licence compatible with it. Copyright 2026 Jason Hickey.
