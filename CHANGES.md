# NORI API and behavior changes

This file lists the changes that can break user scenarios or xApps, in the format of
the nr (5G-LENA) `CHANGES.md`. User-visible features and fixed bugs are in
`RELEASE_NOTES.md`.

## NORI v3.00 (ns-3.48, nr v5.1)

Changes relative to NORI v2.00. Where the text says "previously" without a version, it
refers to `main` just before the port to ns-3.48 (November 2026).

### New API

- `NoriSlicingHelper`: schedules the RNTI to slice mapping of the scheduler after the
  random access, with the SST of each slice; RNTI to SST lookup.
- `NoriIndicationMessageHelper`: builds the E2SM-KPM v03.00 indications of an NR gNB.
- E2SM-CCC classes (`model/ccc-*.h`) and RAN function ID 4.
- `model/e2sim-mod.h` (`E2SimMod`): E2 Setup Request, subscription and control handling on
  top of the O-RAN SC `e2sim` library.
- Examples `nori-rc-slicing-demo`, `nori-ccc-slicing-demo`, `nori-testbed-scenario` and
  `nori-benchmark-scenario`.
- `E2TermHelper` attribute `StartStagger` (Time, default 0): cell *N* starts its E2
  Setup at `(N - 1) x StartStagger`.
- `E2Interface` attribute `RcControlDrainPeriod` (Time, default 1 ms): period of the
  event that handles the subscriptions and controls queued by the SCTP thread.
- `E2Interface::StartSctpQueueDrain()`: starts that event. `E2TermHelper` calls it;
  scenarios that install the E2 objects by hand must schedule it from the simulation
  thread.
- `E2Interface::SendRcControlOutcome()`: RIC Control Acknowledge or Failure for E2SM-RC.
- `E2Interface::GetUePdcpTxBytes()`, `GetUePdcpDlRxBytes()`, `GetUePdcpUlRxBytes()`:
  cumulative PDCP counters of a UE summed over all its DRBs.
- `NoriE2Report::GetMacRbSymbolsUeSpecific()` and `GetLastResetTime()`.
- Example `nori-handover-scenario` (3 gNBs, X2 handover) and option `--trafficScale` of
  `nori-testbed-scenario`.
- Example `nori-print-attributes`: prints the attribute tables of the manual.
- `FunctionDescription::m_oid` and `E2SimMod::register_e2sm(id, definition, oid)`:
  service model OID of a RAN function, used in the E2 Setup Request.
- `E2TermHelper` attributes `ReconnectInterval` (Time, default 15 s) and `SetupTimeout`
  (Time, default 10 s); `E2Termination::SetReconnectPolicy()`, `IsE2SetupDone()` and
  `GetAssociationEpoch()`; field `associationEpoch` of
  `E2Termination::RicSubscriptionRequest_rval_s`.
- Options `--rateEmbb`, `--rateUrllc` and `--rateMiot` (Mb/s, default 0) of
  `nori-testbed-scenario`: a value > 0 sets the DL rate of that slice and overrides
  `--trafficScale` for it. The URLLC rate applies during the 0.5 s ON period.

### Changes to existing API

- ns-3.48 and nr v5.1 are required (v2.00: ns-3.42 with nr not pinned; previously
  ns-3.42 and nr `78b7179e`).
- The E2 library is the O-RAN SC `e2sim` (commit `da6f82f`, E2AP v03.01) with the
  ASN.1 files of `asn/v03`, instead of the `lasseufpa/e2sim` fork used by v2.00.
- Removed with the move to E2SM-KPM v03.00: `MmWaveIndicationMessageHelper` (use
  `NoriIndicationMessageHelper`) and the PM container classes inherited from
  ns-O-RAN (`PmContainerValues`, `ODuContainerValues`, `OCuCpContainerValues`,
  `OCuUpContainerValues`, `EpcDuPmContainer`, `FiveGcDuPmContainer`,
  `CellResourceReport`, `ServedPlmnPerCell`, `MeasurementItemList`).
  `KpmIndicationHeader` and `KpmIndicationMessage` were rewritten for Formats 1 and 3.
- Examples `nori-simple-rl-sched` and `oran-interface-example` are no longer built.
- `IndicationMessageHelper` derives from `SimpleRefCount` instead of `Object`; create
  it with `Create<>()`.
- Scenarios: nr v4.2+ QoS names (`NrQosFlow`, `NrQosRule`, `ActivateDedicatedQosFlow`),
  `RbOverhead` set through `NrHelper` before installing the gNB, `CsiFeedbackFlags`
  instead of `EnableMimoFeedback`.

### Changed behavior

- **E2SM-KPM:** the service model is E2SM-KPM v03.00 (v2.00 used the KPM definitions
  of ns-O-RAN). xApps written for v2.00 must be updated. UE-level measurements are sent
  in Indication Message Format 3 and lost the `.UEID` suffix (`DRB.UEThpDl.UEID` is now
  `DRB.UEThpDl` in Format 3). `DRB.UEThpDlPdcpBased`, `DRB.PdcpSduBitRateDl`,
  `DRB.PdcpSduDelayDl` and `DRB.RelActNbr.5QI` are no longer announced; the PDCP SDU
  volumes are `DRB.PdcpSduVolumeDL` and `DRB.PdcpSduVolumeUL`.
- **PLMN:** the PLMN identity is `268413` (MCC 268, MNC 413); v2.00 used `111`. The
  O-RAN SC RIC includes the PLMN in the E2 node name.
- **E2SM-RC:** the slice PRB quota is Control Style 2, Action 6, with RAN parameter IDs
  1 to 13 of E2SM-RC v03.00, 8.4.3.6. v2.00 read the quotas from a non-standard
  `rrmPolicyList` in Control Header Format 1; `main` then used Style 1 with IDs 1 to 6,
  which is now rejected with RIC Control Failure (`action-not-supported`). xApps written
  for either format must be updated.
- **E2SM-RC:** every control is answered with RIC Control Acknowledge or Failure
  (previously no answer). xApps sharing the RIC must route message type 12041 by
  `ricInstanceID`.
- **E2SM-KPM:** `reportingPeriod` (Event Trigger Format 1) of the subscription sets the
  report period; `E2Periodicity` is only the fallback. `granulPeriod` is decoded from
  Action Definition Formats 1 to 5 and the Format 3 messages carry it.
- **E2SM-KPM:** `DRB.UEThpDl` is the PDCP volume received by the UE divided by the
  elapsed time (it was the volume offered to the gNB of LCID 4 only, often 0).
  PDCP volumes sum all DRBs.
- **E2SM-KPM:** `RRU.PrbUsedDl` is computed from the RBs x symbols of each TB and the
  BWP geometry (it assumed 139 PRBs and a 720 kHz RB).
- **Threading:** KPM and CCC subscriptions and RC and CCC controls are applied on the
  simulation thread at the current simulation time (previously scheduled from the
  SCTP thread with a wall-clock timestamp).
- **Scheduler:** `NrRLMacSchedulerOfdma::AssignDLRBG` works on RBG indices (nr v4.0+).
  Without slices it uses the round-robin allocation (previously it allocated nothing).
- **Cell IDs:** with several gNBs the IDs are 1, 2, 3, ... (they were 1, 3, 5, ...),
  which changes the E2 node names.
- **E2 Setup:** the `ranFunctionOID` of each RAN function item comes from its
  function description (`FunctionDescription::m_oid`) instead of a table indexed by
  RAN function ID. E2SM-CCC (ID 4) is announced with `1.3.6.1.4.1.53148.1.6.2.4`; it
  was announced with the E2SM-KPM OID. KPM and RC OIDs are unchanged.
- **E2 connection:** the gNB retries the SCTP connection and the E2 Setup every
  `ReconnectInterval` after a failure, an E2 Setup Failure, an E2 Setup timeout or the
  loss of the association (it made a single attempt before). Set `ReconnectInterval` to
  zero for the previous behavior. KPM reports and CCC indications are skipped while the
  association is down, and the periodic reports of a subscription stop when a new
  association is set up.
