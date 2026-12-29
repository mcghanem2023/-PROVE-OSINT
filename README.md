Replication guide

This guide is complete in itself: it explains what the prototype does, how to run it and what result to expect.
No other document is needed.

1. What is being replicated

An investigator captures a web resource that may soon be edited or deleted. PROVE-OSINT produces a proof bundle from which
a third party can later check, offline, four things: which TLS endpoint served the bytes, that the capture happened inside a
time window, the order of captures, and that no logged capture was removed.

One capture

1. Take the latest value beta of a public randomness beacon (drand quicknet, one value every 3 s) and the head h of the
   case log. Nobody could know beta before it was released.
2. Compute the tag 'SHA-256("PROVE-OSINT/tag/v1\0" || SHA-256(case id) || beta || h)'.
3. Fetch the resource over TLS together with a notary (TLSNotary) and send the tag in the header 'X-Capture-Tag'. The notary
   signs commitments to the transcript only after the session has ended and never sees the plaintext.
4. Append the signed entry to the hash-chained case log, whose entries are also leaves of an RFC 9162 Merkle tree.
5. Have the signed tree head time-stamped (RFC 3161) and, less often, committed to Bitcoin through OpenTimestamps.

What follows from it

- Window. The request was sent after 'nb = scheduled time of beta - eps_beta', and the response was complete before
  'na = time in the token + eps_a'. The two eps values bound the clock errors of the beacon operators and of the authority.
- Order. Capture i precedes capture j if the tag of j contains a log head that covers i (chain edge, no clock needed), or
  if 'na_i < nb_j' (interval edge). Any other pair is reported as concurrent.

Levels of assurance, each adding to the one before:

| Level | Adds |
|---|---|
| L0 | digest and investigator's signature |
| L1 | hash chain, Merkle tree, time stamp |
| L2 | attestation by one notary |
| L3 | beacon value and log head in the attested request |
| L4 | a second notary and the notaries' witness logs |

'VERIFIER.md' lists every check of the verifier with the level at which it starts.

2. Set-up

Tested on Ubuntu 24.04 with two cores and 16 GB of memory: Rust 1.100, Python 3.13, OpenSSL 3.0, gcc, ProVerif 2.05,
Node.js 22. The Rust build took four minutes and 0.7 GB of disk. It downloads TLSNotary v0.1.0-beta.1 from GitHub.

    python3 -m venv venv && . venv/bin/activate
    pip install -r requirements.txt                 requirements-lock.txt holds the exact versions tested
    (cd notary && cargo build --release --locked)
    gcc -shared -fPIC -O2 -o clock_shim.so experiments/clock_shim.c -ldl -lm
    export PVNOTARY=$PWD/notary/target/release/pvnotary LAB=/tmp/lab SHIM=$PWD/clock_shim.so

'LAB' is a scratch folder for keys, certificates and logs of the test bed. 'SHIM' gives one process a clock of its own and is
needed by the attack suite, the clock-fault runs and the emulated sites. ProVerif is optional and is installed separately. Run every command from this folder.

3. Route A: check the stored results (2 minutes, no network)

    python replicate.py /tmp/check --proverif /path/to/proverif      leave out --proverif if it is not installed

The script verifies all stored proof bundles again, recomputes the derived tables and compares them with
'results/summary/'. It must end with 'all comparisons agree'. Timings are not compared. It also prints the recorded
outcome of the attack suite.

4. Route B: short runs of the experiments (20 minutes, network)

These start a local test bed (origin server, notaries, time-stamping authority) and read the public drand beacon at
'api.drand.sh'. Results go to '/tmp', so the supplied ones stay as they are.

    python experiments/test_checks.py                            must end: all cases as stated
    python experiments/links.py /tmp/links.json 8 5              every line must read 40/40
    python experiments/attack_suite.py /tmp/attack.json 2 4      2 honest cases, 4 trials of each attack
    python experiments/fuzz.py /tmp/fuzz.json 50                 UNDETECTED must be 0 throughout
    python experiments/bench_capture.py /tmp/bench.csv 2 1
    python experiments/live.py /tmp/live 3                       three-minute live run
    python experiments/trusted_list.py /tmp/live                 pins the certificate of the public qualified authority
    python experiments/check_live.py /tmp/live /tmp/live_sum     analysis: "accepted" must be true for all five cases
    python experiments/dist_live.py /tmp/dist 3                  three minutes on five emulated sites, L4 with two notaries
    python experiments/trusted_list.py /tmp/dist
    python experiments/public_anchors.py /tmp/dist               pins the roots of the other public authorities
    python experiments/check_live.py /tmp/dist /tmp/dist_sum     "accepted_L3" true; "failed" may list agreement only
    python experiments/clock_faults.py /tmp/faults.json 3 beacon lab beacon 0 to 4 s ahead; "lower" must be 0 in the first line
    python experiments/level_cost.py /tmp/cost.json 2            cost of a capture at L0 to L4 on both test beds

The live run also uses public time-stamping and calendar services. Without 'trusted_list.py' the analysis rejects case T15,
as it should, because that case carries tokens of an authority that is not yet trusted.

5. Route C: the full experiments

Commands that write into 'results/' replace the supplied files; give another path to keep both.

| Experiment | Command | Time |
|---|---|---|
| Symbolic model | 'python formal/run.py proverif results/raw/proverif.json' | 1 s |
| Attack suite, 17 constructions, 100 trials each | 'python experiments/attack_suite.py results/raw/attack_suite.json 25 100' | 40 min |
| Mutation of proof bundles | 'python experiments/fuzz.py results/raw/fuzz.json 2000' | 5 min |
| Merkle proofs against RFC 9162 | 'python experiments/test_merkle.py results/raw/merkle.json 128' | 1 s |
| Live run | 'python experiments/live.py results/raw/live 30' | 32 min |
| Trust anchor of the qualified authority, before the analysis | 'python experiments/trusted_list.py results/raw/live' | 1 min |
| Analysis of the live run | 'python experiments/check_live.py results/raw/live results/summary' | 1 min |
| Other clock bounds | 'python experiments/sensitivity.py results/raw/live results/summary' | 1 min |
| Certification records | 'python experiments/certify_live.py results/raw/live results/summary' | 1 min |
| Linked captures | 'python experiments/links.py results/raw/links.json 8 5' | 1 min |
| Cost of a capture | 'python experiments/bench_capture.py results/raw/bench_capture.csv 25 10' | 20 min |
| the same, 64 and 256 kB | 'python experiments/bench_capture.py results/raw/bench_capture_large.csv 5 0 65536,262144' | 10 min |
| Growth of the log | 'python experiments/bench_log.py results/raw/bench_log.json' | 2 min |
| Gas on an Ethereum-type ledger | 'npm install ethers@6.18.0 solc@0.9.0 @foundry-rs/anvil@1.7.1', then 'ANVIL=$PWD/node_modules/@foundry-rs/anvil-linux-amd64/bin/anvil node experiments/ledger_cost.mjs results/raw/ledger_gas.json' | 1 min |
| Public time-stamping authorities | 'python experiments/bench_tsa.py results/raw/tsa_public.csv 15' | 5 min |
| Bitcoin header times | 'python experiments/block_times.py results/raw/bitcoin_blocks.csv 4320' | 10 min |
| OpenTimestamps calendars | 'python experiments/ots_calendars.py results/raw/ots_calendars.json', then 'python experiments/check_ots.py .' | 1 min |
| Test digests sent to the calendars | 'python experiments/ots_campaign.py ots.sqlite 300 21600 results/raw/ots_submissions.csv' | 6 h |
| Tree heads of the live run in Bitcoin | 'python experiments/ots_tree_heads.py submit results/raw/live'; some hours later the same with 'verify' | hours |
| Clocks of public authorities and of the beacon | 'python experiments/clock_bounds.py results/raw/clock 30' | 30 min |
| Clock faults: beacon ahead, authority behind, notary clock off | 'python experiments/clock_faults.py results/raw/clock_faults.json 30' | 40 min |
| Analysis of both | 'python experiments/clock_analysis.py results/raw/clock results/raw/clock_faults.json results/summary/clock.json' | 1 s |
| Live run on five emulated sites, L4 with two notaries | 'python experiments/dist_live.py results/raw/dist 30' | 32 min |
| its analysis | 'python experiments/trusted_list.py results/raw/dist', 'python experiments/public_anchors.py results/raw/dist', 'python experiments/check_live.py results/raw/dist results/summary/dist', 'python experiments/sensitivity.py results/raw/dist results/summary/dist' | 1 min |
| Attack suite on the emulated sites | 'SITES=wan python experiments/attack_suite.py results/raw/attack_suite_sites.json 6 20' | 45 min |
| Cost of each level, loopback and emulated sites | 'python experiments/level_cost.py results/raw/level_cost.json 15' | 10 min |
| Charts | 'python experiments/figures.py . figures' | 10 s |

The live run and the measurements of time-stamping authorities, Bitcoin and the calendars contact public services. They
send only digests of random or test data. Please keep to the request rates in the scripts.

6. What to expect

Must be the same in every replication

| Result | Value |
|---|---|
| Symbolic model, full protocol | origin, both window bounds, order and absence of replay all proved |
| The same without the beacon, the log head or the case id in the tag | lower bound, order or replay protection, respectively, no longer proved |
| Merkle proofs | all valid proofs accepted and all altered ones rejected, for every tree of up to 128 leaves |
| Mutated bundles | none accepted with altered evidence |
| Honest bundles | accepted at every level |
| Live run | every request inside its window; no pair of captures put in the wrong order; every edit and removal inside its reported bracket |
| Single-agent cases | every pair of captures ordered |
| Run on five emulated sites | the same three statements as for the live run; every bundle accepted at L3; at L4 the only failing check is 'agreement', and only in captures during which the origin served two versions of the post |
| Clock faults | a lower bound is false only where the beacon's lead exceeds the configured eps_beta; an upper bound only where the authority's lag exceeds eps_a less one second; chain order never wrong |
| Public beacon | no round delivered before its scheduled time |
| Public authorities that state an accuracy | every token within stated accuracy plus one unit of its time field |

Attacks defeated, of 17: none at L0, 2 at L1, 9 at L2, 13 at L3 and 16 at L4, as 'replicate.py' prints. The
seventeenth, collusion of both notaries, lies outside the trust assumptions and must succeed. One count can vary: at L2, two
swapped captures pass if both fall into the same second of the notary's clock (1 of 100 in the recorded run, 0 of 100 in a
repeat).

Depend on the machine, the network or the day

| Result | Recorded value |
|---|---|
| Captures in the 30-minute live run | 1,896, by six agents in five cases |
| Width of the window, median and 95th percentile | 4.0 s and 5.0 s, with eps_beta = 0 and eps_a = 2 s |
| Bracket of an edit or removal | time between the two captures plus 4.0 s (median); on the emulated sites plus 6.1 s |
| Two captures of different cases always ordered | beyond 5.9 s apart |
| Time for a 4 kB capture, same machine | 0.79 s (MPC mode), 0.75 s (proxy mode) |
| The same with the notary behind an emulated link | 3.2 to 10.9 s (MPC), 1.3 to 1.7 s (proxy) |
| Offline verification | 11 ms per capture at L3, 17 ms at L4 with two notaries |
| Captures in the 30-minute run on five emulated sites | 332 at L4, by four agents in three cases |
| Width of the window there, median and 95th percentile | 6.0 s and 8.0 s |
| Captures in which the two notaries disagree | 11; the sessions were 1.4 s apart at the median |
| Captures of different cases always ordered, on the sites | beyond 6.5 s apart (8.6 and 10.2 s with eps_beta of 1 and 2 s) |
| Smallest eps_a valid for all tokens of an authority that states about one second | between 0.89 and 1.73 s over 496 tokens of six authorities |
| drand rounds observed, earliest delivery | 601 rounds, 0.17 s after the scheduled time |
| Captures with a false lower bound, beacon 0.5, 1, 2 and 4 s ahead, eps_beta = 0 | 9, 19, 38 and 60 of 60 |
| One capture on the emulated sites, L1 to L4 | 0.25 s, 3.4 s, 3.4 s and 7.7 s |

6a. The parties on machines of their own

The runs above place notaries, origin and time-stamping service on emulated sites: processes of one machine, each
with a clock of its own ('experiments/clock_shim.c' adds an offset and a drift to the clock calls of a process) and
behind a link that delays and paces its connections ('pvnotary link'). Clocks and links are then independent; the
operator and the hardware are not. To repeat the live run with every party on a machine of its own:

    once, on any machine; then copy the folder dep/ to all five
    python -m provosint.deploy init dep origin=HOST_A:8443 N1=HOST_B:7101 N2=HOST_C:7111 tsa=HOST_D:7140
    python -m provosint.deploy origin dep            on HOST_A; also opens 8444, where the driver loads the schedule and reads the request log
    python -m provosint.deploy notary N1 dep         on HOST_B; also opens 7102, where the driver reads the witness log
    python -m provosint.deploy notary N2 dep         on HOST_C; also opens 7112
    python -m provosint.deploy tsa dep               on HOST_D
    python experiments/dist_live.py results/raw/hosts 30 dep        on the agent's machine
    python experiments/trusted_list.py results/raw/hosts
    python experiments/public_anchors.py results/raw/hosts
    python experiments/check_live.py results/raw/hosts results/summary/hosts

Every machine needs the Python packages and, for notaries and agent, the compiled 'pvnotary' (step 2). Keep the clocks
of the machines disciplined (NTP or better) and record their offsets against a common reference during the run: the
analysis takes the origin's request log as the truth, so an offset of the origin's clock shows up as a shift of every
window. The folder 'dep/' holds the private keys of all parties, which suits a functional test; for a test of
independence each operator creates its own key and passes on the public half. The kit was exercised with its four
parties started separately on one machine (18 captures, all bundles accepted at L4); it has not been run across
machines by the authors.

7. Limits to keep in mind

- All parties ran on one machine: on the one-host bed with one clock, on the emulated sites with clocks and links of their
  own but one operator. The window widths show resolution, not agreement with UTC. 'eps_beta = 0' agrees with half an hour
  of measurement of the public beacon and is no general value.
- The notaries were not independent of each other, so the L4 results test the checks and not that assumption.
- The origin is a test server with an interface like a social-media platform. No third-party platform was captured.
- One HTTP/1.1 exchange per capture, TLS 1.2, no revocation checking, no chunked or compressed bodies.
- TLSNotary v0.1.0-beta.1 is beta software. This is a research prototype and must not be used for casework.

8. Troubleshooting

| Symptom | Remedy |
|---|---|
| 'KeyError: 'PVNOTARY'' or ''LAB'' | set the variables of step 2 in the same shell |
| Address already in use | an earlier run is still alive: stop the remaining 'pvnotary' and 'origin.py' processes |
| Captures fail at the beacon | allow outgoing HTTPS to 'api.drand.sh' and set the machine's clock (NTP) |
| Cargo cannot fetch 'tlsn' | allow access to github.com and crates.io, or build once on a connected machine |
| Case T15 rejected with check 'anchor' | run 'trusted_list.py' on that live folder first (step 4) |
| 'trusted_list.py' finds no list | needed only for a new live run; route A uses the stored certificate |
