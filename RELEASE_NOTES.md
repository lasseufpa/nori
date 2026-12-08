# NORI release notes

## NORI v3.00 (ns-3.48, nr v5.1)

Changes since NORI v2.00 (June 2025). They reached `main` between August 2025 and
December 2026; the last ones came from pull requests #5 and #6 (branch
`fix/e2sm-rc-spec-slice-quota`). Changes that can break scenarios or xApps written for
v2.00 are listed in `CHANGES.md`.

### Availability

- Docker image `nori:dev` (Ubuntu 24.04, GCC 13, Nokia `asn1c`, patched O-RAN SC
  `e2sim`; built by `docker compose build`; published as `ghcr.io/lasseufpa/nori:3.00-dev`
  with the release tag `nori-v3.00`). NORI v2.00 was installed by hand on Ubuntu 20.04
  with GCC 11 and the `lasseufpa/e2sim` fork.
- Before the port to ns-3.48, `main` used ns-3.42 with nr `78b7179e`; that environment is
  kept as `nori-nori-dev:ns3.42-nr78b7179e`. Results of the two versions are not directly
  comparable (nr v4.0 to v5.1 changed RLC, HARQ, TB size, MIMO SINR and the scheduler
  base classes).

### New features

E2 interface:

- E2AP v03.01 through the O-RAN SC `e2sim` library. NORI builds the E2 Setup Request
  itself (`model/e2sim-mod.h`), with the RAN functions and their standard OIDs.
- E2SM-KPM v03.00 (RAN function ID 200): RAN function definition, report styles,
  Indication Message Format 1 (node level) and Format 3 (UE level), report period taken
  from the subscription. New measurements are announced for UL, PRB availability,
  connected UEs and slices (`DRB.UEThpUl`, `RRU.PrbAvailDl`, `RRC.ConnMean`,
  `DRB.NetworkSlicing.SST`, among others); the KPM chapter of the manual lists the ones
  that are reported.
- E2SM-RC v03.01 (RAN function ID 300): slice PRB quota control with Control Style 2,
  Action 6 and RAN parameters 1 to 13 of E2SM-RC v03.00, answered with RIC Control
  Acknowledge or Failure.
- E2SM-CCC (RAN function ID 4, JSON encoding of E2SM-CCC v07.00): `O-RRMPolicyRatio`
  control of the slice PRB quotas, with RIC Control Acknowledge, and CCC indications.
- Several gNBs in one simulation, each with its own E2 association; `StartStagger`
  attribute to spread their E2 Setups.
- The gNB reconnects to the RIC after a failure or a reset of the E2 association
  (`ReconnectInterval`, `SetupTimeout`).
- The SCTP association uses the local address that reaches the RIC (detected
  automatically).

Slicing and scheduler:

- `NoriSlicingHelper`: maps each UE RNTI to its slice and SST after the random access,
  and is the single RNTI to SST lookup for KPM, RC and the scheduler.
- The SST of each slice is configurable.

Examples:

- `nori-rc-slicing-demo` and `nori-ccc-slicing-demo`: slice PRB quotas controlled by an
  RC or CCC xApp.
- `nori-testbed-scenario`: copy of the LASSE OCUDU testbed (1 gNB n78 100 MHz, 3 UEs,
  3 slices), with `--trafficScale` and `--rateEmbb`, `--rateUrllc`, `--rateMiot` to set
  the DL rate of one slice.
- `nori-benchmark-scenario`: 3GPP UMi topology with presets of gNBs and UEs, and
  measurement of the wall-clock time and speedup.
- `nori-handover-scenario`: 3 gNBs with X2 handover.
- `nori-print-attributes`: prints the attribute tables of the manual.

Documentation, CI and licensing:

- User manual (Sphinx), API reference (Doxygen) and the `docs` GitHub Actions workflow.
- `ci` workflow (build of `libnori` and the examples, smoke test of the examples that
  run without a RIC) and `image` workflow (images `nori:ci` and `nori:dev` on GHCR).
- `LICENSE` (GPL-2.0-only), `NOTICE.md` and SPDX headers; comments and messages in
  English.

### Bugs fixed

- Two or more gNBs crashed the simulation at start (SIGSEGV in `NrGnbPhy`) because they
  shared the local SCTP port; each gNB now uses its own port.
- SCTP socket and double free errors, and a use-after-free in `E2TermHelper`.
- The RIC Subscription Response did not carry the RAN function ID of the subscription.
- The PLMN ID of the UE reports differed from the one in the E2 Setup Request.
- Encoding of ASN.1 CHOICE extensions.
- A UE-level KPM report was built when no UE was attached to the gNB.
- RB allocation error of the slicing scheduler (`SetSliceUeMapping`).
- Ctrl+C could hang `nori-testbed-scenario` in real time: the signal handler called
  `Simulator::Stop()` and `std::cout`. The handler now sets a flag that the simulation
  thread checks every 100 ms; a second Ctrl+C at least 2 s later exits at once.
- KPM throughput and volumes were 0 when the traffic did not use LCID 4.
- `RRU.PrbUsedDl` was the same for all UEs and assumed a fixed 139-PRB band.
- The first KPM report, RC quotas and CCC subscriptions could be delayed (or never
  applied) when the simulation ran slower than real time.
- Data race between the SCTP thread and the simulation in the CCC control path.
- With 80% + 20% dedicated quotas, a slice with 0% received one RBG (rounding).
- The ns-3 process exited (`exit(1)` in e2sim) or was killed by SIGPIPE when the RIC
  reset or closed the E2 association, for example after the simulation was restarted.
  The gNB now reconnects (`E2TermHelper::ReconnectInterval`).
- The E2SM-CCC RAN function was announced in the E2 Setup with the E2SM-KPM OID
  (`1.3.6.1.4.1.53148.1.3.2.2`); it now uses `1.3.6.1.4.1.53148.1.6.2.4`.

### Known issues

- Only DL quotas are enforced.
- The PLMN identity is fixed (`268413`).
- `DRB.BufferSize.Qos` is always 0; several measurements announced in the RAN function
  definition are not reported (see the KPM chapter of the manual).
- The RNTI to SST map is global and keyed by RNTI, which is not unique across cells.
- ACKs of different xApps collide in the RIC unless each xApp routes 12041 by its own
  `ricInstanceID`.
- `nori-simple-rl-sched` and `oran-interface-example` (from v2.00) and
  `nori-embb-urllc-scenario` are in `examples/` but are not built (commented out in
  `examples/CMakeLists.txt`).
