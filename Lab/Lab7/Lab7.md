# Lab 7: O-RAN Near-RT RIC and xApp

## Experiment Setup and Evidence Files

All logs come from one session: Near-RT RIC → gNB with E2 Agent → NR UE → Hello World xApp → KPM xApp with iperf3 traffic. They are copied unchanged into [`lab7-artifacts/`](./lab7-artifacts/).

| File | Used for |
|---|---|
| [`ric.log`](./lab7-artifacts/ric.log) | Near-RT RIC: E2 Setup reception, accepted RAN Functions, E42 Setup, subscription forwarding |
| [`gnb.log`](./lab7-artifacts/gnb.log) | gNB: NG Setup, E2 Agent initialization, E2 Setup tx/rx, subscription reception, per-report KPM processing |
| [`ue.log`](./lab7-artifacts/ue.log) | NR UE: registration and PDU session (`oaitun_ue1`, 10.0.0.2) |
| [`xapp-hw.log`](./lab7-artifacts/xapp-hw.log) | Hello World xApp: E42 Setup and E2 node discovery |
| [`xapp-kpm.log`](./lab7-artifacts/xapp-kpm.log) | KPM xApp: subscriptions and 200 KPM indications (100 s run) |
| [`iperf-dl.log`](./lab7-artifacts/iperf-dl.log) / [`iperf-ul.log`](./lab7-artifacts/iperf-ul.log) | iperf3 output for the DL (`-R`) and UL runs |

The UE log contains the Ki/OPc of the UE's SIM. These are OAI's public default test keys, not real credentials.

| Item | Value |
|---|---|
| OAI version | upstream `develop`, commit `1144b7b`, built with `--build-e2` (`E2_AGENT:STRING=ON`) |
| FlexRIC | OAI submodule `openair2/E2AP/flexric`, commit `fbd9859e`, built with gcc 13.3 and installed to `/usr/local/lib/flexric/` |
| Host | Ubuntu 24.04.5, CMake 3.28.3 |
| gNB config | `ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf` with the `e2_agent` block from Section 3.3 appended |
| 5GC | OAI CN5G (docker compose), PLMN 208/95, TAC 40960 (0xa000), on its own Docker network `192.168.72.128/26` |
| UE | `ue.conf` with `--uicc0.imsi 208950000000001`, a subscriber provisioned in this 5GC's database |

Differences from the guide, all forced by the host and none affecting the E2/KPM procedure:

- The OAI tree is in `~/openairinterface5g-develop` instead of `~/openairinterface5g`. Every path below is relative to that root, so `lab7-artifacts/` is the same directory the guide uses.
- The host already runs another 5GC on `192.168.70.128/26`, so this lab's 5GC runs on its own subnet. The gNB overrides are `amf_ip_address = 192.168.72.132` and `GNB_IPV4_ADDRESS_FOR_NG_AMF / NGU = 192.168.72.129`, written in the indexed form `--gNBs.[0].plmn_list.[0].mcc 208` and so on. The gNB connected normally (`gnb.log` line 75, `Received NGSetupResponse from AMF`).
- The external DN container is `lab7-oai-ext-dn` (192.168.72.135) instead of `oai-ext-dn`, which belongs to the other 5GC.

---

## Task 1: E2 Setup and gNB Identity

### Step 1: Read the configured identity

```bash
cd ~/openairinterface5g-develop
grep -nE 'gNB_ID|mcc =|mnc =|near_ric_ip_addr|sm_dir' ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
printf '%d\n' 0xe00
```

![Configured identity and conversion](img/1_1.png)

```text
gNB_ID (hexadecimal) = 0xe00
MCC = 208    MNC = 99 in the file (overridden to 95 on the command line)
Near-RT RIC IP = 127.0.0.1
SM library path = /usr/local/lib/flexric/
```

```text
$ printf '%d\n' 0xe00
3584
gNB_ID in decimal = 3584
```

**How do a hexadecimal gNB ID and a decimal RIC Node ID identify the same gNB?**
They are the same integer written in two bases: 0xe00 = 14 × 16² = 3584. The configuration file uses hexadecimal, while the E2 Agent, the RIC and the xApp print the decoded integer in decimal. The E2 Setup Request carries the gNB ID as a bit string inside the Global E2 Node ID, together with the PLMN. The gNB is identified by the pair (PLMN, gNB ID), not by how the number is printed. The gNB log already shows the decimal form before E2 Setup is sent: line 102 `[E2 NODE]: mcc = 208 mnc = 95 mnc_digit = 2 nb_id = 3584`.

### Step 2: gNB-side evidence

```bash
cd ~/openairinterface5g-develop
grep -naEi 'E2 NODE|E2 AGENT|E2.?SETUP' lab7-artifacts/gnb.log | grep -v 'Opening plugin' | head -n 12
```

The `grep -v` and `head` only hide the nine plugin-loading lines and the 100 per-report `[E2SM-KPM] Condition` lines that appear later. They do not change any line number.

![gNB E2 Setup tx and rx](img/1_2.png)

```text
E2 Agent initialization: RIC address and port = 127.0.0.1:36421 (line 104)
Line showing E2 SETUP-REQUEST tx = line 155
Line showing E2 SETUP RESPONSE rx = line 156
```

Line 104 is `[E2 AGENT]: nearRT-RIC IP Address = 127.0.0.1, PORT = 36421, RAN type = ngran_gNB, nb_id = 3584`. Line 157, `Transaction ID E2 SETUP-REQUEST 0 E2 SETUP-RESPONSE 0`, matches the response to the request.

**From the gNB's point of view, what do `tx` and `rx` mean here?**
`tx` means the gNB's E2 Agent transmitted the message and `rx` means it received one. Line 155 says the gNB sent the E2 Setup Request to the RIC. Line 156 says the RIC's E2 Setup Response came back to the gNB. The two directions are opposite, and only the `rx` line shows that the RIC actually replied.

### Step 3: RIC-side evidence and why both sides are needed

```bash
cd ~/openairinterface5g-develop
grep -naEi 'E2[ _-]SETUP[ _-]REQUEST|Accepting RAN function' lab7-artifacts/ric.log
```

![RIC E2 Setup and accepted RAN Functions](img/1_3.png)

```text
RIC E2 SETUP-REQUEST rx = line 17
PLMN reported by the RIC = 20895 (MCC 208, MNC 95)
Node ID reported by the RIC = 3584
RAN type reported by the RIC = ngran_gNB
One accepted RAN Function = ID 2, ORAN-E2SM-KPM (line 18)
```

The RIC accepted nine RAN Functions (lines 18–26): 2 KPM, 3 RC, 4 CCC, 142 MAC, 143 RLC, 144 PDCP, 145 SLICE, 146 TC and 148 GTP.

| E2 Setup event | Which log proves it | What it establishes |
|---|---|---|
| gNB transmits E2 Setup Request | `gnb.log` line 155 `E2 SETUP-REQUEST tx` | The E2 Agent reached the RIC's SCTP port 36421 and sent its identity and RAN Function list |
| RIC receives E2 Setup Request | `ric.log` line 17 `E2 SETUP-REQUEST rx from PLMN 20895 Node ID 3584 RAN type ngran_gNB` | The request arrived intact. The RIC decoded the same PLMN and gNB ID that the gNB was configured with |
| RIC accepts advertised RAN Function(s) | `ric.log` lines 18–26 `Accepting RAN function ID …` | The RIC has a matching Service Model for each advertised function, so it can serve xApp subscriptions to them |
| gNB receives E2 Setup Response | `gnb.log` line 156 `E2 SETUP RESPONSE rx` | The RIC answered, and the E2 connection is established on both sides |

**1. Does the Node ID in the RIC log match the decimal value from Step 1? What does the match prove?**
Yes. The RIC reports `Node ID 3584`, which is `printf '%d\n' 0xe00`. It also reports PLMN 20895, which is the 208/95 given on the command line rather than the 208/99 in the file. So the RIC registered this gNB with its runtime identity, and the E2 node the RIC knows is the gNB we started, not some other node.

**2. Why is the gNB-side `tx` line alone not sufficient to prove that E2 Setup completed?**
`tx` only proves that the gNB tried to send. It doesn't show that the message reached the RIC, that the RIC could decode it, or that the RIC accepted the node. E2 Setup is a request/response procedure. It completes only when the RIC accepts (`ric.log` lines 17–26) and the gNB receives the response (`gnb.log` line 156). A RIC that wasn't running, or one that rejected the node, would still leave the same `tx` line in the gNB log.

---

## Task 2: E42 Setup and E2 Node Discovery

```bash
cd ~/openairinterface5g-develop/openair2/E2AP/flexric
./build/examples/xApp/c/helloworld/xapp_hw 2>&1 | tee ../../../lab7-artifacts/xapp-hw.log
```

![Hello World xApp](img/2_1.png)

| Required item | `xapp-hw.log` line |
|---|---|
| E42 Setup Request tx / E42 Setup Response rx | 25 `E42 SETUP-REQUEST tx`, 26 `E42 SETUP-RESPONSE rx` |
| Number of connected E2 nodes | 28 `Connected E2 nodes = 1` |
| `E2 node 0 info` | 29 `E2 node 0 info: nb_id 3584, mcc 208, mnc 95, mnc_digit_len 2, ran_type ngran_gNB` |
| Supported RAN Function IDs | 30 `E2 node 0 supported RAN function's IDs:, 2, 3, 4, 142, 143, 144, 145, 146, 148` |

```text
Connected E2 nodes = 1
nb_id reported by the xApp = 3584
Supported RAN Function IDs = 2, 3, 4, 142, 143, 144, 145, 146, 148
```

The RIC logged the same exchange from its side: `ric.log` line 27 `E42 SETUP-REQUEST rx`, line 28 `E42 SETUP-RESPONSE tx`, line 29 `Registered E2 nodes = 1.`

**1. Does the xApp `nb_id` match the RIC Node ID from Task 1? Which three places does this one configured value now appear in?**
Yes. All three report 3584, the decimal form of `gNB_ID = 0xe00`:

- the gNB's own E2 Agent (`gnb.log` lines 102 and 104, `nb_id = 3584`)
- the Near-RT RIC (`ric.log` line 17, `Node ID 3584`)
- the xApp (`xapp-hw.log` line 29, `nb_id 3584`)

The xApp's list of RAN Function IDs is also exactly the list the RIC accepted in `ric.log` lines 18–26. The xApp learned it from the RIC, not from the gNB.

**2. The xApp connects to the RIC, not to the gNB. Why? Name the interface at each end.**
The gNB side is **E2**: gNB E2 Agent ↔ Near-RT RIC, SCTP port 36421 (`gnb.log` line 104). The xApp side is **E42**: xApp ↔ Near-RT RIC, port 36422 (`xapp-hw.log` line 4, `ric.log` line 15 `[iApp]`).

The RIC is the single E2 termination for the RAN. It keeps the registry of E2 nodes and their RAN Functions, so an xApp learns the whole RAN from one E42 Setup instead of having to know every gNB's address. The RIC also lets several xApps share one gNB. It routes each subscription to the right node and maps the xApp's request IDs to its own: the KPM xApp's `RIC_REQ_ID 1` and `2` arrive at the gNB as `RIC_REQ_ID 1021` and `1022` (`gnb.log` lines 1235 and 1237). The gNB only ever talks to the RIC, so it never needs to know which xApps exist.

---

## KPM Measurement Session (Section 8)

The run followed the guide's timeline exactly. Both iperf3 commands ran in the same terminal that set `EXT_DN_IP=192.168.72.135` and `UE_IP=10.0.0.2`.

```text
External DN IP = 192.168.72.135
UE IP = 10.0.0.2
```

| Wall clock | Time after xApp start | Action |
|---|---|---|
| 08:34:06 | 0 s | `XAPP_DURATION=100 ./build/examples/xApp/c/monitor/xapp_kpm_moni` |
| 08:34:21 | 15 s | `iperf3 -B $UE_IP -c $EXT_DN_IP -R -t 30` (DL) |
| 08:35:01 | 55 s | `iperf3 -B $UE_IP -c $EXT_DN_IP -t 30` (UL) |
| — | about 100 s | xApp deletes its subscriptions and exits (`xapp-kpm.log` lines 11557–11680, `Test xApp run SUCCESSFULLY`) |

iperf3 summaries:

```text
DL (-R):  [  5]   0.00-30.00  sec   461 MBytes   129 Mbits/sec   receiver
UL:       [  5]   0.00-30.00  sec   374 MBytes   105 Mbits/sec   156 Retr   sender
          [  5]   0.00-30.28  sec   374 MBytes   104 Mbits/sec              receiver
```

The xApp printed 200 indications in total. Odd report numbers are UE-level reports and even report numbers are the cell-level `CARR.PDSCHMCSDist[...]` reports, one of each per second. The UE-level reports group cleanly into the three conditions:

| UE-level reports | Condition | `DRB.UEThpDl` (kbps) | `DRB.UEThpUl` (kbps) | `RRU.PrbTotUl` |
|---|---|---|---|---|
| #3 – #23 | Idle | 0.00 | 0.00 | 4 % |
| #25 – #85 | DL run | about 121 000 – 191 000 | about 1 400 – 2 200 | 38 – 44 % |
| #87 – #103 | Idle between runs | 0.00 | 0.00 | 4 % |
| #105 – #165 | UL run | about 1 500 – 2 000 | about 106 000 – 111 000 | 98 – 99 % |
| #167 – #199 | Idle after the runs | 0.00 (#167: 4.27) | 0.00 (#167: 2.97) | 4 % |

Each run covers 31 UE-level reports, which matches a 30 s iperf3 run at one report per second. The ranges leave out the two edge reports, which cover only part of a second of traffic: #85 (48 Mbit/s DL) and #105 (11 Mbit/s UL).

---

## Task 3: KPM Subscription and Indication

### Step 1: Subscription evidence

```bash
cd ~/openairinterface5g-develop
grep -n 'SUBSCRIPTION' lab7-artifacts/xapp-kpm.log
```

![KPM subscriptions](img/3_1.png)

```text
[xApp]: E42 RIC SUBSCRIPTION REQUEST tx RAN_FUNC_ID 2 RIC_REQ_ID 1    (line 29)
[xApp]: SUBSCRIPTION RESPONSE rx                                      (line 30)
[xApp]: E42 RIC SUBSCRIPTION REQUEST tx RAN_FUNC_ID 2 RIC_REQ_ID 2    (line 32)
[xApp]: SUBSCRIPTION RESPONSE rx                                      (line 33)
```

```text
RAN_FUNC_ID used = 2
Which Service Model is that ID? = ORAN-E2SM-KPM (ric.log line 18, "Accepting RAN function ID 2 with def = ORAN-E2SM-KPM")
```

There are two request/response pairs because the example xApp subscribes to two report styles: the UE-level report and the cell-level MCS-distribution report. The same two subscriptions are visible at the RIC (`ric.log` lines 33–34, forwarded with `RIC_REQ_ID 1021/1022`) and at the gNB (`gnb.log` lines 1235–1238, `RIC_SUBSCRIPTION_REQUEST rx RAN_FUNC_ID 2`). At the end of the run the xApp deleted both (`xapp-kpm.log` lines 11557–11678).

**What does the subscription add that E2 Setup did not already prove?**
E2 Setup only proves capability. The gNB advertised that it *can* run KPM, and the RIC accepted it. Nothing is measured or sent at that point. A subscription is a concrete request from a specific xApp. It carries an event trigger, which is the reporting period, and an action definition, which says which measurements to report and for which UEs or cell. The gNB must accept it. The Subscription Response proves that the whole xApp → RIC → gNB path works for this request and that the gNB has agreed to start reporting these measurements to this xApp. E2 Setup could not prove any of that.

### Step 2: KPM Indication evidence

```bash
cd ~/openairinterface5g-develop
cat -n lab7-artifacts/xapp-kpm.log | sed -n 1356,1365p
```

![KPM indication](img/3_2.png)

```text
     41 KPM ind_msg latency = 216352 [μs]          (line 1356)
UE ID type = gNB, amf_ue_ngap_id = 1
ran_ue_id = 1
DRB.PdcpSduVolumeDL = 146 [Mb]
DRB.PdcpSduVolumeUL = 1 [Mb]
DRB.RlcSduDelayDl = 1152.40 [μs]
DRB.UEThpDl = 147274.58 [kbps]                     (line 1362)
DRB.UEThpUl = 1668.55 [kbps]                       (line 1363)
RRU.PrbTotDl = 36 [%]                              (line 1364)
RRU.PrbTotUl = 39 [%]                              (line 1365)
```

Report #41 was taken during the DL run. `UE ID type = gNB, amf_ue_ngap_id = 1` identifies the UE, and `ran_ue_id = 1` is the same UE the gNB created (`gnb.log` line 213, `Initial Context Setup UE RAN ID 1 UE AMF ID 1`).

**1. What does the arrival of a KPM Indication prove that a Subscription Response alone does not?**
A Subscription Response is a one-time acceptance: the gNB says it *will* report. An Indication proves that it actually does. The gNB's KPM function is collecting real measurements from its MAC/RLC/PDCP layers, encoding them, and sending them over E2. The RIC routes them to the subscribed xApp, and they arrive periodically: 200 indications in 100 s, one per second per subscription. The gNB log shows this happening on its side. Each UE-level report triggers one `[E2 AGENT][E2SM-KPM] Condition NSSAI (1, ffffff).` line, 100 of them from line 1263 to line 3060, which matches the 100 UE-level reports. The values also follow the traffic (Task 4), so they are live data, not placeholders.

**2. Which two KPI values did you pick, and what does each measure?**

- `DRB.UEThpDl = 147274.58 kbps`: the UE's downlink throughput on its data radio bearer, averaged over the 1 s reporting period. It measures how fast user data is actually delivered to this UE.
- `RRU.PrbTotDl = 36 %`: the share of downlink Physical Resource Blocks used in the period. It measures how much of the cell's DL radio resource the traffic occupies. That is a load metric, not a speed metric.

---

## Task 4: Idle, DL and UL Comparison

### Step 1: The three-condition table

All three rows come from the same xApp run, so the subscription and the reporting period are identical.

| Condition | `DRB.UEThpDl` | `DRB.UEThpUl` | `RRU.PrbTotDl` | `RRU.PrbTotUl` | Report number |
|---|---:|---:|---:|---:|---:|
| Idle | 0.00 kbps | 0.00 kbps | 0 % | 4 % | #11 (line 156) |
| DL (`-R`) | 131765.76 kbps | 1599.73 kbps | 31 % | 40 % | #55 (line 2259) |
| UL (no `-R`) | 1739.67 kbps | 109471.46 kbps | 1 % | 99 % | #135 (line 7419) |

Each row is a typical report from the middle of its window (see the range table above), not the highest value.

### Step 2: Downlink evidence

```bash
cd ~/openairinterface5g-develop
cat -n lab7-artifacts/xapp-kpm.log | sed -n 2259,2268p
tail -n 4 lab7-artifacts/iperf-dl.log
```

![DL KPM report and iperf3 summary](img/4_2.png)

The direction is downlink because `DRB.UEThpDl` jumps from 0 to 131765.76 kbps (≈ 132 Mbit/s) and `DRB.PdcpSduVolumeDL` is 131 Mb in one second. On the UL side, `DRB.UEThpUl` is only 1.6 Mbit/s, about 1/80 of the DL rate. `RRU.PrbTotDl` also rose from 0 % to 31 %. The iperf3 summary agrees: reverse mode (`-R`), the external DN sent to the UE, and the UE received 129 Mbits/sec. KPM shows the same order of magnitude in the same direction.

### Step 3: Uplink evidence

```bash
cd ~/openairinterface5g-develop
cat -n lab7-artifacts/xapp-kpm.log | sed -n 7419,7428p
tail -n 4 lab7-artifacts/iperf-ul.log
```

![UL KPM report and iperf3 summary](img/4_3.png)

The direction is uplink because `DRB.UEThpUl` jumps from 0 to 109471.46 kbps (≈ 109 Mbit/s) and `DRB.PdcpSduVolumeUL` is 108 Mb in one second. `DRB.UEThpDl` falls to 1.7 Mbit/s. `RRU.PrbTotUl` goes to 99 %, so the UE uses almost every uplink PRB, while `RRU.PrbTotDl` is only 1 %. The iperf3 summary agrees: no `-R`, the UE sent to the external DN at 105 Mbits/sec (sender) and 104 Mbits/sec (receiver).

### Step 4: Comparison

- **DL:** `DRB.UEThpDl` changed most clearly, from 0 to about 132 Mbit/s. `RRU.PrbTotDl` also rose, from 0 % to 31 %.
- **UL:** `RRU.PrbTotUl` changed most clearly, from 4 % to 99 %, together with `DRB.UEThpUl`, which went from 0 to about 109 Mbit/s.

Two observations follow from the table:

- **The opposite direction is never zero during a run.** The DL run carries 1.6 Mbit/s of uplink: the TCP ACKs for 130 Mbit/s of data, plus HARQ feedback and buffer status reports. That traffic arrives as many small, frequent packets, each needing its own UL grant, so it occupies 40 % of the UL PRBs at only 1.6 Mbit/s. The UL run likewise carries 1.7 Mbit/s of downlink ACKs. When truly idle, the UL baseline is a constant 4 % PRB usage with zero throughput. That is the UE's periodic uplink activity, not data.
- **UL is more expensive than DL.** UL needs 99 % of the UL PRBs for 109 Mbit/s, while DL delivers 132 Mbit/s with 31 % of the DL PRBs. The TDD pattern in the gNB config explains this. `dl_UL_TransmissionPeriodicity = 6` (5 ms, 10 slots at 30 kHz) has 7 DL slots, 1 mixed slot with 6 DL and 4 UL symbols, and only 2 UL slots. The DL is limited by the end-to-end TCP path, not by radio resources. The UL saturates the few UL slots it has, which is also why iperf3 UL (105 Mbit/s) is lower than DL (129 Mbit/s).

The KPM and iperf3 values are close (132 vs 129 Mbit/s DL, 109 vs 104 Mbit/s UL) but not equal. KPM measures PDCP SDUs, including IP/TCP headers, over 1 s periods at the gNB. iperf3 measures TCP payload end-to-end over 30 s.

---

## Task 5: Assemble the Procedure and Find Its Boundary

### Step 1: Full MSC

```mermaid
sequenceDiagram
    participant X as KPM xApp
    participant R as Near-RT RIC
    participant G as gNB (E2 Agent)

    G->>R: 1. E2 Setup Request<br/>gnb.log L155 tx / ric.log L17 rx
    Note over R: accepts RAN Functions 2, 3, 4, 142–148<br/>ric.log L18–L26
    R->>G: 2. E2 Setup Response<br/>gnb.log L156 rx
    X->>R: 3. E42 Setup Request<br/>xapp-kpm.log L25 tx / ric.log L30 rx
    R->>X: 4. E42 Setup Response<br/>ric.log L31 tx / xapp-kpm.log L26 rx
    X->>R: 5. RIC Subscription Request (RAN_FUNC_ID 2, RIC_REQ_ID 1 and 2)<br/>xapp-kpm.log L29, L32 tx
    R->>G: 5'. forwarded as RIC_REQ_ID 1021 and 1022<br/>ric.log L33–L34 tx / gnb.log L1235, L1237 rx
    R->>X: 6. RIC Subscription Response<br/>xapp-kpm.log L30, L33 rx
    loop every 1 s per subscription (200 indications in 100 s)
        G->>R: 7. RIC Indication (KPM)<br/>gnb.log L1263 … L3060 (one KPM condition line per UE report)
        R->>X: 7. RIC Indication (KPM)<br/>xapp-kpm.log L36 (#1) … L11547 (#199)
    end
    X--xG: RIC Control Request (via RIC) — NEVER SENT in this run<br/>no "CONTROL" line in any of the four logs
```

Notes on the diagram:

- Messages 1–2 happened once, at gNB start-up. Messages 3–7 belong to the KPM xApp run, started at 08:34:06. The Hello World xApp did its own E42 Setup before that (`ric.log` lines 27–28).
- Message 5 is split into two arrows because the RIC relays the subscription to the gNB. The logs show both hops and the RIC re-numbering the request ID.
- The gNB → RIC Subscription Response and Indication messages are not printed by the RIC. They are proved at the ends: the gNB processes each report (`gnb.log` KPM condition lines) and the xApp receives it.

### Step 2: Separate capability, data and control

| Claim | True in this lab? | Your evidence |
|---|---|---|
| The gNB supports the KPM Service Model | **Yes** (capability) | `ric.log` line 18 `Accepting RAN function ID 2 with def = ORAN-E2SM-KPM`; `xapp-hw.log` line 30 lists ID 2 |
| The RIC knows this gNB exists | **Yes** | `ric.log` line 17 `E2 SETUP-REQUEST rx from PLMN 20895 Node ID 3584 RAN type ngran_gNB` and line 29 `Registered E2 nodes = 1.` |
| An xApp receives KPM measurements from this gNB | **Yes** (data) | `xapp-kpm.log` line 36 `1 KPM ind_msg …` with `DRB.UEThpDl` at line 42, through report #199 at line 11547 |
| An xApp changed the gNB scheduler | **No** (no control) | No RIC Control Request anywhere: `grep -ci control` returns 0 for `gnb.log`, `ric.log`, `xapp-hw.log` and `xapp-kpm.log` |

The RC Service Model (RAN function ID 3, `ric.log` line 19) shows that the gNB *could* accept control. Being advertised is not the same as being used. No xApp in this run subscribed to RC or sent anything through it.

### Step 3: The message that never appeared

The RIC Control Request is drawn in the MSC as the dashed `X--xG` arrow after the indication loop. It would go from the xApp through the RIC to the gNB, and the `x` arrow head marks that it never occurred.

**Which log line proves that KPM data reached the xApp?**
`xapp-kpm.log` line 36, `1 KPM ind_msg latency = 215882 [μs]`, followed by `UE ID type = gNB, amf_ue_ngap_id = 1` and the KPI values. During the DL run, line 2265 `DRB.UEThpDl = 131765.76 [kbps]` shows the data is live.

**Which absent event proves that no RAN control took place?**
The absence of any RIC Control Request, or the RIC Control Acknowledge that would answer it, in all four logs: no `CONTROL` line in `xapp-kpm.log`, `ric.log` or `gnb.log`.

**Why is the absence legitimate evidence here?**

- **The logs would have shown it.** Every E2AP/E42 procedure in this run left a tx/rx line in these logs: E2 Setup, E42 Setup, subscription, subscription delete. A control request goes through the same xApp → RIC → gNB path, so it would leave the same kind of line.
- **Nothing was missed.** The four logs are complete and cover the whole session, from the RIC's start until after the xApp's `Successfully stopped`.
- **The running code cannot send control.** `xapp_kpm_moni` only subscribes to KPM (RAN_FUNC_ID 2), receives indications and deletes its subscriptions. It never subscribed to the RC Service Model.
- **The measurements agree.** The KPM values changed only when the iperf3 traffic changed, and returned to the idle values (0 kbps, 4 % UL PRB) when it stopped. That is what monitoring looks like, not what a scheduler change would look like.

So in this lab, a missing control message is a proven negative, not just something we failed to look for.
