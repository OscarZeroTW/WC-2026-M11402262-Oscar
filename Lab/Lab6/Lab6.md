# Lab 6: NTN Initial Access and RRC Connection Setup

## Experiment Setup and Evidence Files

All three files come from one run of gNB + T-tracer recorder + NR UE (OAI RFsimulator, transparent LEO channel model, band 254, 25 PRB, numerology 0).

| File | Used for |
|---|---|
| [`Lab6-NTN-ue.log`](./Lab6-NTN-ue.log) | LEO channel, delay/Doppler, initial sync, SIB19, PRACH, RRC state |
| [`Lab6-NTN-gnb.log`](./Lab6-NTN-gnb.log) | gNB-side cross-check of NG Setup, the LEO channel and the Random Access procedure |
| [`Lab6-NTN-macnr.pcap`](./Lab6-NTN-macnr.pcap) | MIB, SIB1, SIB19, RAR and RRC messages in Wireshark (MAC-NR) |
| [`Lab6-NTN.raw`](./Lab6-NTN.raw) | T-tracer raw recording that `macpdu2wireshark` converted into the PCAP |

The UE log contains the Ki/OPc of the UE's SIM. These are OAI's public default test keys, not real credentials.

| Item | Value |
|---|---|
| OAI version | upstream `develop`, commit `1144b7b` (2026-11-29) |
| gNB config | `ci-scripts/conf_files/gnb.sa.band254.u0.25prb.rfsim.ntn-leo.conf` |
| UE config | `targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf` (includes the `SAT_LEO_TRANS` channel model) |
| 5GC | OAI CN5G (docker compose), PLMN 208/95, TAC 0xa000, on its own Docker network `192.168.72.128/26` |
| Commands | as in the lab guide, except the Core addresses: `amf_ip_address = 192.168.72.132`, `GNB_IPV4_ADDRESS_FOR_NG_AMF / NGU = 192.168.72.129` |

The Core addresses differ from the guide because the 5GC for this lab runs next to another 5GC on the same host, so it uses its own subnet. The gNB connected normally (gNB log line 65, `Received NGSetupResponse from AMF`).

All frame numbers below are the frame numbers shown in Wireshark for `Lab6-NTN-macnr.pcap`. All line numbers are line numbers of `Lab6-NTN-ue.log` unless marked "gNB log".

---

## Task 1: LEO Channel and Initial Synchronization

```bash
grep -nE 'SAT_LEO_TRANS|propagation delay|Downlink delay|Initial sync successful' \
  lab6-artifacts/Lab6-NTN-ue.log | head -n 10
```

![Task 1 UE log](img/1_1.png)

| Item | Value | Evidence |
|---|---|---|
| Satellite orbit height | **600 km** | line 44 `SAT_LEO_TRANS: satellite orbit height 600.000000 km` |
| Configured propagation delay | **20 ms** | line 51 `propagation delay 20.000000 ms, 153600 samples` |
| Observed downlink delay | **18.851851 ms** | line 87 (first `Downlink delay`) |
| Observed DL Doppler shift | **57.341441 kHz** | line 87 `Doppler shift SAT->UE 57.341441 kHz` |
| PCI | **0** | line 98 `Initial sync successful, PCI: 0` |

`SAT_LEO_TRANS` appears twice (lines 44 and 49) because the UE loads two channel models: `rfsimu_channel_enB0` for the downlink and `rfsimu_channel_ue0` for the uplink.

**1. What do `propagation delay` and the first `Downlink delay` represent, and why do they differ?**
`propagation delay 20 ms` (line 51) is the static delay given to RFsimulator on the command line (`prop_delay 20`). It is converted once into a fixed buffer offset of 153600 samples (20 ms × 7.68 Msps). `Downlink delay 18.851851 ms` (line 87) is computed by the `SAT_LEO_TRANS` channel model from the actual geometry at that moment: the satellite's position on its 600 km orbit relative to the UE. The two values are not the same because one is a fixed configured value and the other is the geometric delay at a specific point of the pass. The geometric delay also keeps changing as the satellite moves: it is 18.851851 → 18.805771 → 18.759687 → 18.713604 ms in lines 87, 149, 151 and 153, so it falls by about 46 µs at each update. The positive Doppler shift says the same thing: the satellite is approaching the UE.

**2. Which line proves that the UE found and synchronized with the cell?**
Line 98, `Initial sync successful, PCI: 0`. Just before it, the UE decoded the PBCH (line 93 `pbch decoded sucessfully, ssb index 0`) and measured a carrier frequency offset of 57340 Hz (line 97). That offset is almost exactly the 57.34 kHz Doppler shift reported by the channel model, so the UE synchronized in time and frequency despite the Doppler.

---

## Task 2: NR and NTN System Information

### Step 1: MIB and SIB1

Wireshark filter: `nr-rrc.mib_element || nr-rrc.systemInformationBlockType1_element`

![MIB](img/2_1_1.png)

*Frame 1: `MAC-NR BCCH PDU (3 bytes, on BCH transport)` → `BCCH-BCH-Message` → `mib`: `subCarrierSpacingCommon: scs15or60`, `ssb-SubcarrierOffset: 0`, `dmrs-TypeA-Position: pos2`, `pdcch-ConfigSIB1` (`controlResourceSetZero: 2`, `searchSpaceZero: 2`), `cellBarred: notBarred`.*

![SIB1](img/2_1_2.png)

*Frame 2: `MAC-NR BCCH PDU (107 bytes, on DL-SCH transport)` → `BCCH-DL-SCH-Message` → `systemInformationBlockType1` → `cellAccessRelatedInfo` → `PLMN-IdentityInfo`, showing `trackingAreaCode: 00a000` (decimal 40960) and `cellIdentity`. In the collapsed parts, `mcc`/`mnc` hold the PLMN 208/95, `servingCellConfigCommon` holds `freqBandIndicatorNR: 254`, `si-SchedulingInfo` announces the other SIBs, and the NTN-specific `cellBarredNTN-r17: notBarred` allows NTN-capable UEs to access this cell.*

| Item | Value |
|---|---|
| MIB frame number | **1** |
| MIB transport channel | **BCH** |
| SIB1 frame number | **2** |
| SIB1 transport channel | **DL-SCH** |
| SIB1 trackingAreaCode | **0x00a000 (40960)** |

**1. Why do MIB and SIB1 appear repeatedly?**
They are broadcast, not sent to one UE. The gNB does not know when a UE will power on, move into the cell or need to re-read them, so it transmits them periodically: the MIB with every SSB on the PBCH, and SIB1 on its own fixed period. The filter matches 3644 MIB frames and 3643 SIB1 frames in this capture (frames 1/2, 3/4, 5/6, …). Any UE can start the procedure at any time.

**2. Why must an NTN UE still obtain MIB and SIB1 first?**
NTN does not replace the NR access procedure; it adds to it. The MIB still gives the SFN and the CORESET0/search space needed to find SIB1. SIB1 still gives the PLMN, the cell access information (including `cellBarredNTN-r17`), the common DL/UL configuration and the RACH parameters. It also contains `si-SchedulingInfo`, which tells the UE when the other SI messages, including SIB19, are broadcast. Without SIB1 the UE could not find SIB19 or know where and how to send PRACH. In the UE log, `SIB1 decoded` (line 105) comes before `Found SIB19` (line 113) and before the CBRA initialisation (line 120).

### Step 2: SIB19

Wireshark: filter `nr-rrc`, then Find → Packet details → String `sib19`.

![SIB19 in Wireshark](img/2_2_1.png)

*Frame 162: `MAC-NR BCCH PDU (34 bytes, on DL-SCH transport)` → `BCCH-DL-SCH-Message` → `systemInformation` → `sib-TypeAndInfo` → `sib19-v1700` → `ntn-Config-r17`. SIB19 is broadcast periodically (frames 18, 36, 54, …; 455 frames in total). Its values change from one broadcast to the next because the satellite keeps moving: `ta-Common-r17` falls from 4637325 in frame 18 to 4622838 in frame 162. Frame 162 is the copy the UE actually decoded. Its `epochTime-r17` (`sfn-r17: 161`) equals the `Epoch SFN: 161` in UE log line 116.*

| Item | Value |
|---|---|
| SIB19 frame number | **162** |
| Transport channel | **DL-SCH** |
| ntn-UlSyncValidityDuration-r17 | **s5** (5 s) |
| cellSpecificKoffset-r17 | **40** |
| ta-Common-r17 | **4622838** (× 4.072 ns = 18.8242 ms) |
| ta-CommonDrift-r17 | **-230431** (× 0.2·10⁻³ µs/s = -46.0862 µs/s) |
| ephemerisInfo-r17 type | **positionVelocity-r17** (position X/Y/Z = 0 / -2170518 / 4909189, velocity VX/VY/VZ = 0 / 115208 / 50937) |

```bash
grep -n -m1 'Found SIB19' lab6-artifacts/Lab6-NTN-ue.log
grep -n -m1 'timing_advance_ntn:' lab6-artifacts/Lab6-NTN-ue.log | fold -w 110
```

![SIB19 in UE log](img/2_2_2.png)

*Line 113 `Found SIB19`. Line 119: `k_offset: 40ms, N_Common_Ta: 18.824196ms, drift: -46.086200µs/s, variant: 0.000160µs/s², timing_advance_ntn: 289108 samples, DL Doppler shift: 57.341297kHz, UL Doppler shift: 37.211994kHz`.*

**1. What does SIB19 add compared with MIB and SIB1?**
MIB and SIB1 describe the cell: frame timing, where SIB1 is, PLMN/TAC, and the common radio and RACH configuration. SIB19 describes the satellite link that the cell is carried over. It gives the satellite ephemeris (position and velocity at an epoch time), the common timing advance with its drift and drift variation, the scheduling offset `cellSpecificKoffset`, and the uplink synchronisation validity time (`ntn-UlSyncValidityDuration` → T430). None of this exists in a terrestrial cell.

**2. Why does an NTN UE need timing/drift and satellite position/velocity?**
With a LEO satellite the round-trip delay is tens of milliseconds and the Doppler shift is tens of kHz, and both change continuously as the satellite moves. The uplink must arrive at the gNB aligned to its slot grid and at the right frequency, but a normal RAR timing advance cannot correct a multi-millisecond error, and the gNB cannot pre-correct a different Doppler for every UE. So the UE corrects its own uplink before PRACH. It uses the ephemeris and its own position to compute the UE-specific delay and Doppler of the service link, and `ta-Common` plus its drift to cover the common (feeder-link) part. The result is `timing_advance_ntn: 289108 samples` (≈ 37.6 ms at 7.68 Msps, i.e. about the round trip) and a UL Doppler of 37.21 kHz (line 119). The drift terms and the validity duration let the UE keep this correction valid while the geometry changes (line 115 `val430:5 s, T430:5000 ms`).

**3. Does `cellSpecificKoffset-r17` correspond to `k_offset` in the UE log?**
Yes. Wireshark shows `cellSpecificKoffset-r17: 40`, and the UE log (lines 116 and 119) shows `k_offset: 40ms`: 40 slots at numerology 0 (1 ms per slot) = 40 ms. Every other field of frame 162 also matches the UE log once the units are applied:

| SIB19 field (frame 162) | Converted | UE log |
|---|---|---|
| `ta-Common-r17: 4622838` | × 4.072 ns = 18.8242 ms | `N_Common_Ta: 18.824196ms` (L116) |
| `ta-CommonDrift-r17: -230431` | × 0.2·10⁻³ µs/s = -46.0862 µs/s | `drift: -46.086200µs/s` (L116) |
| `ta-CommonDriftVariant-r17: 8` | × 0.2·10⁻⁴ µs/s² = 0.00016 µs/s² | `variant: 0.000160µs/s²` (L116) |
| `positionY/Z-r17: -2170518 / 4909189` | × 1.3 m = -2821673.4 / 6381945.7 m | `pos_sat_0 = {0, -2821673.4, 6381945.7}` (L117) |
| `velocityVY/VZ-r17: 115208 / 50937` | × 0.06 m/s = 6912.48 / 3056.22 m/s | `vel_sat_0 = {0, 6912.48, 3056.22}` (L118) |
| `ntn-UlSyncValidityDuration-r17: s5` | 5 s | `val430:5 s, T430:5000 ms` (L115) |
| `epochTime-r17 sfn-r17: 161` | | `Epoch SFN: 161` (L116) |

This proves that the UE decoded this exact broadcast SIB19 and uses its values to compensate timing and scheduling. It is not only seen in the PCAP; it actually drives the UE's behaviour.

---

## Task 3: Random Access

### Step 1: Msg1 PRACH

```bash
grep -nE 'PRACH' lab6-artifacts/Lab6-NTN-ue.log
```

![PRACH in UE log](img/3_1_1.png)

| UE log line | frame.slot | preambleIndex | Result |
|---|---|---|---|
| 123 | 161.4 | 41 | no RAR, line 124 `Response window timer expired, RAR reception failed` |
| 127 | 175.4 | 52 | RAR found, line 131 `Found RAR with the intended RAPID 52` |

| Item | Value |
|---|---|
| Number of PRACH transmissions in UE log | **2** |
| Successful-chain PRACH frame.slot | **175.4** |
| Successful-chain preambleIndex | **52** |

Wireshark: Find → Packet details → String `RACH Preamble chosen`.

![PRACH tracer event](img/3_1_2.png)

*Frame 179: `RACH Preamble chosen for UE 0 (RAPID=52, attempt=0)`. This is a gNB tracer event that is encoded in the old MAC-LTE format, so its context shows `Radio Type: FDD`, `System Frame Number: 175`, `Subframe: 4` instead of an NR frame.slot. That SFN/subframe is exactly the slot 175.4 of the second PRACH.*

| Item | Value |
|---|---|
| PRACH tracer frame number | **179** |
| RAPID | **52** |
| RACH Attempt Number | **0** |

**1. Which `preambleIndex` matches the tracer `RAPID`?**
`preambleIndex = 52` of the second transmission (line 127, 175.4) matches `RAPID=52` in frame 179. The gNB log says the same: `175.4 Initiating RA procedure with preamble 52` (gNB log line 169). This shows that the gNB detected the second preamble in the slot where the UE sent it, so frame 179, the RAR and the rest of the procedure belong to the second attempt. Preamble 41 from the first attempt does not appear on the gNB side at all.

**2. Can we conclude that the other PRACH transmissions were never sent?**
No. The tracer records only the preambles that the gNB detected. The UE log line 123 shows that the UE did transmit preamble 41 at 161.4, in the same frame in which it had just read SIB19 (epoch SFN 161). Then line 124 shows its RAR window expired, so the UE picked a new preamble and tried again (line 127). The missing RAPID means the first preamble was not detected or not answered, for example because its energy or timing at the receiver was outside what the detector accepted. It does not mean the preamble was never sent. The `RACH Attempt Number: 0` also comes from the gNB's point of view: for the gNB, preamble 52 was the first attempt it saw, even though it was the UE's second transmission.

### Step 2: Msg2 RAR

![RAR](img/3_2.png)

*Frame 180: `MAC-NR RAR (RA-RNTI=59) (BI=0) (RAPID=52 TA=0 Temp C-RNTI=26489)`, sent at SFN 176 slot 1 (in the collapsed `[Context]`). It contains a Backoff Indicator subPDU, then the RAPID subPDU with the timing advance, the Msg3 UL grant and the Temporary C-RNTI 0x6779.*

| Item | Value |
|---|---|
| RAR frame number | **180** |
| RA-RNTI | **59 (0x003b)** |
| RAPID | **52** |
| Timing Advance | **0** |
| Temporary C-RNTI | **26489 (0x6779)** |

**1. Does the RAR `RAPID` match the successful-chain `preambleIndex`?**
Yes, RAPID 52 = preambleIndex 52 (line 127). The UE uses the RAPID to check that this RAR answers its own preamble; the UE log confirms it with line 131 `[176.1] Found RAR with the intended RAPID 52`. So Msg1 (175.4) and Msg2 (176.1) are one chain. The RAR's TA is 0 (gNB log line 173 `timing_offset = 0 (estimated distance 0.0 [m])`), although the satellite is about 18.85 ms away. The UE had already pre-compensated the whole satellite delay from SIB19 (`timing_advance_ntn`), so the preamble arrived at the gNB already aligned and there was no residual error to correct.

**2. What is the Temporary C-RNTI for, and where should it appear again?**
The Temporary C-RNTI (0x6779) is the identity the gNB gives the UE for the rest of the procedure. The gNB uses it to schedule and recognise Msg3 and to address Msg4. After contention resolution succeeds, it becomes the UE's C-RNTI. It should appear again as the context RNTI of Msg3 `RRCSetupRequest` (frame 187), then in Msg4 `RRCSetup` (frame 188) and in `RRCSetupComplete` (frame 202). The UE log uses it as the RRC RNTI (`RNTI 0x6779`, lines 134, 136, 140).

---

## Task 4: RRC Connection Setup

### Step 1: Msg3 RRCSetupRequest

Wireshark filter: `nr-rrc.rrcSetupRequest_element`

![RRCSetupRequest](img/4_1.png)

*Frame 187: `MAC-NR UL-SCH (LCID:52 6 bytes)`, context RNTI 0x6779 (SFN 180 slot 9 in the collapsed `[Context]`) → `UL-CCCH-Message` → `rrcSetupRequest` with `ue-Identity: randomValue` and `establishmentCause: mo-Signalling`.*

| Item | Value |
|---|---|
| RRCSetupRequest frame number | **187** |
| Context RNTI | **26489 (0x6779)** |
| ue-Identity type | **randomValue** (772c65e258) |
| establishmentCause | **mo-Signalling** |

**1. Does the Context RNTI match the RAR Temporary C-RNTI?**
Yes, 0x6779 in both. Msg3 is sent on the UL grant from the RAR (frame 180), in the slot the gNB scheduled: gNB log line 172 `Msg3 scheduled at 180.9 (176.1 TDA 0)`, line 174 `180. 9 PUSCH with TC_RNTI 0x6779 received correctly`, and UE log line 132 `[180.9] RA-Msg3 transmitted`. So Msg2 and Msg3 belong to the same Random Access attempt.

**2. Is the RRC connection complete after only `RRCSetupRequest`?**
No. Msg3 is only the UE's request. The UE has not yet won contention resolution, has no SRB1, and is not in RRC_CONNECTED. The gNB still has to answer with Msg4 (`RRCSetup` + Contention Resolution), and the UE still has to apply it and confirm with `RRCSetupComplete`.

### Step 2: Msg4 RRCSetup

Wireshark filter: `nr-rrc.rrcSetup_element`

![RRCSetup](img/4_2.png)

*Frame 188: `MAC-NR DL-SCH (Contention Resolution) (LCID:0 161 bytes)`, context RNTI 0x6779 (SFN 181 slot 8 in the collapsed `[Context]`). It has a `UE Contention Resolution Identity: 1772c65e2586` MAC CE, then `DL-CCCH-Message` → `rrcSetup` with `rrc-TransactionIdentifier: 1`, `radioBearerConfig` → `srb-ToAddModList` → `srb-Identity: 1`, and `masterCellGroup`.*

| Item | Value |
|---|---|
| RRCSetup frame number | **188** |
| Context RNTI | **26489 (0x6779)** |
| rrc-TransactionIdentifier | **1** |
| Contention Resolution present | **Yes** |
| SRB identity | **1** |

**1. Direction and role?**
gNB → UE (downlink, DL-SCH, DL-CCCH on SRB0). It is Msg4 of the 4-step Random Access procedure. It resolves the contention, and at the same time it is the gNB's answer to the UE's `RRCSetupRequest`. The UE log shows both results: line 133 `[181.8] 4-Step RA procedure succeeded. CBRA: Contention Resolution is successful.` and line 134 `Received NR_RRCSetup`. The gNB log confirms it from its side (gNB log line 186 `Received Ack of Msg4. CBRA procedure succeeded (UE Connected)`).

**2. What is the gNB completing and configuring here?**
- **Completing contention resolution.** The Contention Resolution Identity `1772c65e2586` is the 48-bit CCCH SDU of the UE's Msg3 (the `rrcSetupRequest` carrying randomValue `772c65e258`) echoed back. Only the UE whose Msg3 this was will match it, so that UE wins and keeps 0x6779 as its C-RNTI. Any other UE that used the same preamble backs off.
- **Configuring the connection.** `radioBearerConfig` adds SRB1 (RLC AM, logical channel 1). `masterCellGroup` provides the cell group configuration (RLC bearer, MAC and physical-layer parameters), so the UE can exchange dedicated signalling with the gNB over DCCH.

### Step 3: RRCSetupComplete

Wireshark filter: `nr-rrc.rrcSetupComplete_element`

![RRCSetupComplete](img/4_3.png)

*Frame 202: `MAC-NR UL-SCH (LCID:1 40 bytes)`, context RNTI 0x6779 (SFN 191 slot 7 in the collapsed `[Context]`) → `RLC-NR [UL] [AM] SRB:1` → `PDCP-NR` (SRB-1, direction Uplink, plane Signalling) → `UL-DCCH-Message` → `rrcSetupComplete`, with `rrc-TransactionIdentifier: 1`, `selectedPLMN-Identity: 1`, and a `dedicatedNAS-Message` that holds a 5GMM `Registration request`.*

| Item | Value |
|---|---|
| RRCSetupComplete frame number | **202** |
| Context RNTI | **26489 (0x6779)** |
| rrc-TransactionIdentifier | **1** |
| selectedPLMN-Identity | **1** |

**1. Do the RNTI and transaction ID match the earlier RAR and RRCSetup?**
Yes. The RNTI 0x6779 is the same as the Temporary C-RNTI in the RAR (frame 180) and the RNTI of Msg3 and Msg4. The transaction ID 1 is the same as in `RRCSetup` (frame 188). This proves that frames 179 → 180 → 187 → 188 → 202 are one continuous procedure for one UE. `RRCSetupComplete` is the answer to that specific `RRCSetup`, and the UE kept the Temporary C-RNTI as its C-RNTI after contention resolution.

**2. Which procedure does it complete? Is 5GC Registration complete?**
It completes the RRC Connection Setup procedure: the UE confirms that it applied the configuration from `RRCSetup`, and SRB1 is now in use (this message is the first one sent on SRB1/UL-DCCH). The `dedicatedNAS-Message` is only the first NAS message, a `Registration request`, carried inside RRC. Registration is not complete at this point; it would still need authentication, security mode and a `Registration accept` from the AMF. This run shows the difference directly. The AMF answered with `Registration reject (PLMN not allowed)` (frame 207, a `DL Information Transfer`; UE log line 142), because the UE's test IMSI belongs to PLMN 208/99. The gNB then released the UE (gNB log line 462 `Send RRC Release`), and the UE went back to IDLE (line 145). So a successful `RRCSetupComplete` and a failed Registration can happen in the same run.

### Step 4: RRC State

```bash
grep -nE '4-Step RA procedure succeeded|Received NR_RRCSetup|State = NR_RRC_CONNECTED|Generating RRCSetupComplete' \
  lab6-artifacts/Lab6-NTN-ue.log
```

![RRC state](img/4_4.png)

| Log line | Line |
|---|---|
| 4-Step RA procedure succeeded | **133** |
| Received NR_RRCSetup | **134** |
| State = NR_RRC_CONNECTED | **136** |
| Generating RRCSetupComplete | **140** |

**1. Why is `4-Step RA procedure succeeded` alone not enough?**
It is a MAC-layer result: Msg4's contention resolution matched, so the UE won the random access and has a C-RNTI. It says nothing about the RRC layer. The UE still has to decode and apply `RRCSetup` (line 134), establish SRB1, enter RRC_CONNECTED (line 136) and send `RRCSetupComplete` (line 140). Only that whole sequence is RRC Connection Setup.

**2. What does `State = NR_RRC_CONNECTED` prove?**
It proves that the UE applied the `RRCSetup` configuration and now has an RRC connection to this gNB with SRB1, so dedicated signalling is possible. It does not prove that 5GC Registration or PDU Session establishment is complete. Those are NAS procedures with the AMF/SMF that only start with the `Registration request` in `RRCSetupComplete`. In this run the Registration was in fact rejected (line 142 `Registration Reject cause: PLMN_not_allowed`), and the UE returned to IDLE right afterwards (line 145), so no PDU session was ever created.

---

## Task 5: The Complete NTN Procedure, Compared With Terrestrial NR

### Step 1: NTN Initial Access MSC

```mermaid
sequenceDiagram
    participant UE
    participant gNB
    Note over UE,gNB: LEO channel SAT_LEO_TRANS, 600 km (L44/L49)<br/>prop_delay 20 ms (L51), DL delay 18.85 ms, Doppler 57.34 kHz (L87)
    Note over UE: Cell Search / Initial Sync, PCI 0 (L93, L98)
    gNB-->>UE: MIB (frame 1, BCH)
    gNB-->>UE: SIB1 (frame 2, DL-SCH; L105)
    gNB-->>UE: SIB19 ntn-Config-r17, epoch SFN 161 (frame 162; L113, L116, L119)
    UE->>gNB: Msg1 PRACH preamble 41 @161.4 (L123), not detected
    Note over UE: RAR window expired (L124)
    UE->>gNB: Msg1 PRACH preamble 52 @175.4 (L127, frame 179)
    gNB-->>UE: Msg2 RAR RAPID 52, TA 0, Temp C-RNTI 0x6779 @176.1 (frame 180; L131)
    Note over UE,gNB: Msg2→Msg3 gap includes cellSpecificKoffset 40 slots
    UE->>gNB: Msg3 RRCSetupRequest @180.9 (frame 187; L132)
    gNB-->>UE: Msg4 RRCSetup + Contention Resolution @181.8 (frame 188; L133, L134)
    Note over UE: State = NR_RRC_CONNECTED (L136)
    UE->>gNB: RRCSetupComplete + NAS Registration request (frame 202; L140)
```

The same chart as plain text:

```text
        UE                                                        gNB
         |   LEO channel SAT_LEO_TRANS 600 km (L44, L49)           |
         |   prop_delay 20 ms (L51); DL 18.85 ms, 57.34 kHz (L87)  |
         |                                                         |
         | Cell search / initial sync, PCI 0 (L93, L98)            |
         |<-------------- MIB  (frame 1, BCH) ---------------------|
         |<-------------- SIB1 (frame 2, DL-SCH; L105) ------------|
         |<-------------- SIB19 ntn-Config (frame 162; L113-L119) -|
         |                                                         |
         |--- Msg1 PRACH preamble 41 @161.4 (L123) --------------x |  not detected
         |  RAR window expired (L124)                              |
         |--- Msg1 PRACH preamble 52 @175.4 (L127, frame 179) ---->|
         |<-- Msg2 RAR RAPID 52, TA 0, TC-RNTI 0x6779 (frame 180) -|  @176.1
         |         ... 48 slots, incl. Koffset 40 ...              |
         |--- Msg3 RRCSetupRequest @180.9 (frame 187; L132) ------>|
         |<-- Msg4 RRCSetup + ContRes (frame 188; L133, L134) -----|  @181.8
         | State = NR_RRC_CONNECTED (L136)                         |
         |--- RRCSetupComplete + NAS Reg. request (frame 202) ---->|  L140
```

| Event | Direction | Evidence |
|---|---|---|
| LEO channel, delay, Doppler | channel model (both sides) | UE log L44, L49, L51, L87 |
| Cell search / initial sync | UE | L93, L98 |
| MIB | gNB → UE | frame 1 |
| SIB1 | gNB → UE | frame 2, L105 |
| SIB19 | gNB → UE | frame 162, L113, L116, L119 |
| Msg1 PRACH (1st, not answered) | UE → gNB | L123, L124 |
| Msg1 PRACH (2nd) | UE → gNB | L127, frame 179 |
| Msg2 RAR | gNB → UE | frame 180, L131 |
| Msg3 RRCSetupRequest | UE → gNB | frame 187, L132 |
| Msg4 RRCSetup / Contention Resolution | gNB → UE | frame 188, L133, L134 |
| NR_RRC_CONNECTED | UE | L136 |
| RRCSetupComplete | UE → gNB | frame 202, L140 |

### Step 2: Comparison With the Terrestrial Procedure

```mermaid
sequenceDiagram
    participant UE
    participant gNB
    Note over UE: Cell Search / Initial Synchronization
    gNB-->>UE: MIB / SIB1 broadcast
    UE->>gNB: Msg1 PRACH
    gNB-->>UE: Msg2 RAR (Temporary C-RNTI, Timing Advance)
    UE->>gNB: Msg3 RRCSetupRequest
    gNB-->>UE: Msg4 RRCSetup + Contention Resolution
    UE->>gNB: RRCSetupComplete
    Note over UE: State = RRC_CONNECTED
```

*Reference: the terrestrial procedure from Lab 5 (band 78, rfsim). Lab 5 numbers below come from my Lab 5 report.*

| Item | Lab 5 (terrestrial) | Lab 6 (NTN LEO) | Same or different | Your Lab 6 evidence |
|---|---|---|---|---|
| Message sequence and message names | MIB, SIB1 → Msg1 PRACH → Msg2 RAR → Msg3 RRCSetupRequest → Msg4 RRCSetup + Contention Resolution → RRCSetupComplete | The same RA/RRC messages with the same names and directions; the only extra broadcast message is SIB19 | **Same** (for the RA/RRC messages) | frames 179, 180, 187, 188, 202 |
| System information the UE must read | MIB + SIB1 | MIB + SIB1 + **SIB19** (`ntn-Config-r17`: ephemeris, ta-Common, drift, Koffset, UL sync validity) before PRACH | **Different** | frames 1, 2, 162; L105, L113, L116–L119 (SIB19 read before CBRA init at L120) |
| Timing relationship between Msg2 and Msg3 | RAR at 554.10 → Msg3 at 554.19: 9 slots at 30 kHz SCS ≈ 4.5 ms | RAR at 176.1 → Msg3 at 180.9: 48 slots at 15 kHz SCS = 48 ms, of which 40 slots come from `cellSpecificKoffset-r17 = 40` | **Different** | frames 180 (SFN 176 slot 1) and 187 (SFN 180 slot 9); gNB log L172 `Msg3 scheduled at 180.9 (176.1 TDA 0)`; UE L119 `k_offset: 40ms` |
| Number of Msg1 transmissions | 1 (preamble 16, answered at once) | 2 (preamble 41 at 161.4 not answered; preamble 52 at 175.4 succeeded) | **Different** (in this run) | UE L123, L124, L127; tracer frame 179 shows only RAPID 52 |
| Source of the timing advance | Closed loop only: the gNB measures the preamble and sends TA in the RAR (TA = 0, since UE and gNB are effectively co-located in rfsim) | UE-side open-loop pre-compensation from SIB19 + ephemeris + UE position (`timing_advance_ntn: 289108 samples` ≈ 37.6 ms). The RAR TA only corrects the residual, which here is TA = 0 ("estimated distance 0.0 m") | **Different** (same RAR value 0, but for a different reason) | UE L119; frame 180 `TA=0`; gNB log L173 |
| Final RRC state | `NR_RRC_CONNECTED` | `NR_RRC_CONNECTED` | **Same** | UE L136, followed by RRCSetupComplete at L140 / frame 202 |

### Step 3: Protocol Differences vs. Parameter Differences

**1. Which differences are in the procedure itself, and which are only parameters, timing or channel?**
- **Message sequence and names: no difference.** The 4-step RA and the RRC Setup messages are exactly the same ASN.1 messages in the same order and direction in both labs.
- **System information: procedure difference.** An NTN UE must additionally acquire SIB19 (a Rel-17 SIB) before it may start Random Access; this is an extra step in the procedure, not just another value.
- **Source of the timing advance: procedure difference.** The NTN UE runs an extra UE-side step: it computes and applies a timing advance and Doppler pre-compensation from SIB19 before sending PRACH, while the terrestrial UE has no such step. The RAR still carries a TA in the same format, and here it happens to have the same value (0) as in Lab 5.
- **Msg2→Msg3 timing: parameter/timing difference.** The scheduling rule is the same (Msg3 slot = RAR slot + K2 + Δ), with the cell-specific Koffset added to it. Here that is 40 slots, which comes from SIB19 and makes the gap 48 ms instead of 4.5 ms.
- **Number of Msg1 transmissions: channel/run difference.** Retrying PRACH after the RAR window expires is the normal RA procedure in both labs. Whether a retry happens depends on the channel and timing in that particular run, not on a different protocol.
- **Final RRC state: no difference.** Both end in the same `NR_RRC_CONNECTED` state.

**2. Does `RRC_CONNECTED` mean the same thing in both labs?**
Yes, the state means the same: the UE won contention resolution, applied `RRCSetup`, has SRB1 and a C-RNTI, and can exchange dedicated RRC signalling with the gNB. In both labs it does **not** prove NAS Registration or a PDU session; `RRCSetupComplete` only carries the first `Registration request`. Lab 6 shows this directly: right after `RRC_CONNECTED` the AMF rejected the Registration (`PLMN_not_allowed`, L142) and the UE returned to IDLE (L145). The difference is what keeps the state usable. In Lab 5 the uplink timing is held by the normal TA loop only. In Lab 6 the uplink stays valid only while the SIB19-based pre-compensation is valid: the UE has to keep its TA/Doppler correction updated from fresh SIB19 within `ntn-UlSyncValidityDuration` (T430 = 5 s, L115). So in NTN, `RRC_CONNECTED` also depends on valid satellite assistance information, which a terrestrial cell does not need.
