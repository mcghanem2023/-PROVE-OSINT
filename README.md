PROVE-OSINT is a research prototype for preserving web content that may be edited or deleted before it can be used as evidence. It produces a proof bundle that a third party can check offline, after the source has gone. The bundle shows which TLS endpoint served the bytes, the time window in which each capture took place, the order of captures, and whether a logged capture was later removed.

How it works. Each capture carries a tag in its HTTP request that binds the latest value of a public randomness beacon (drand) and the current head of a hash-chained case log. A notary (TLSNotary) attests the exchange without seeing the plaintext. The log entry is then time-stamped (RFC 3161) and committed to Bitcoin through OpenTimestamps. The beacon value gives the earliest time of the capture, the time stamp gives the latest, and the log head fixes the order without relying on a clock.

This record contains:

the notary and capture tool (Rust) and the capture agent, case log and offline verifier (Python);
a symbolic model of the protocol for ProVerif, with four variants that show what each part contributes;
seventeen simulated attacks, a mutation test and the scripts of all measurements;
two test beds: all parties on one host, and five emulated sites on which two notaries and a time-stamping service keep clocks of their own behind wide-area links, with the public drand beacon and public time-stamping authorities;
a kit that starts each party on a machine of its own (provosint/deploy.py);
the raw results, including the complete proof bundles of 1,896 captures from a 30-minute live run on one host and of 332 two-notary captures from a 30-minute run on the emulated sites, clock measurements of eleven public time-stamping authorities and of the drand beacon, clock-fault runs, and the tables derived from them;
REPLICATION.md, a self-contained guide, and VERIFIER.md, the verification procedure check by check.

How to replicate. Unpack the archive and follow REPLICATION.md. No other document is needed. There are three routes:

    A. Check the stored results (2 minutes, no network): python replicate.py /tmp/check verifies every proof bundle again, recomputes the tables and compares them with the stored ones.
    B. Short runs (20 minutes): a local test bed repeats the attacks, the mutation test, the timing measurements and a three-minute live run on each test bed.
    C. Full experiments (about five hours, plus several hours of waiting for Bitcoin).

Requirements: Linux, Rust, Python 3.11 or later, OpenSSL 3 and gcc; ProVerif 2.05 and Node.js only for two of the experiments. Tested on Ubuntu 24.04 with two processor cores and 16 GB of memory; the Rust build takes about four minutes.

Results in brief. Of the seventeen attacks, anchoring alone defeated 2, adding a notary 9, adding the beacon and the log head 13, and adding a second notary with witness logs 16. The seventeenth, collusion of both notaries, lies outside the trust assumptions. In the live runs every capture fell inside its time window (median width 4.0 s on one host, 6.0 s with two notaries on the emulated sites) and no two captures were put in the wrong order. In 11 of the 332 two-notary captures the notaries disagreed, each time because the post was edited or deleted between their sessions; the verifier reports this. Over 30 minutes the public beacon delivered no round before its scheduled time, and every token of the public authorities that state an accuracy stayed within that accuracy plus one unit of its time field. When a clock was made to break its bound, time windows became false from exactly that point, while the order fixed by the log head was unaffected.

Limits. The emulated sites have independent clocks and links but run on one machine under one operator, so the independence of the notaries was not tested; the clocks of the public beacon and of the public authorities were measured for half an hour only. TLSNotary v0.1.0-beta.1 is beta software. This is a research prototype and must not be used for casework.

Data and ethics. All captures were made from a test server that belongs to the test bed and serves invented posts. No third-party platform was captured and no personal data were collected. Public time-stamping services received only digests of random or test data.
