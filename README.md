# NVDIA_6G_Developer_Program-Minasso-Labs
AI-native 6G networks and digital twin project under the NVIDIA 6G Developer Program.

Post-Quantum TLS over 5G/6G Wireless Links

How much does quantum-safe encryption slow down connections on real wireless networks?

This project measures the cost of hybrid post-quantum key exchange (X25519 + ML-KEM-768) on simulated 5G/6G channels, compared with today's classical key exchange (X25519 alone).

Status: early research, work in progress. 

Why this repository uses SHA-256. Git names every commit and file with a hash. The traditional choice, SHA-1, has known weaknesses even against today's computers. SHA-256 is considered secure today and is expected to remain secure after large quantum computers arrive. A project about preparing for the quantum era should follow its own advice, so this repository was created with SHA-256 object IDs (GitHub public preview, Git 2.30+ required; cloning an empty repo needs Git 2.41+).

Why this matters

Quantum computers are expected to break the public-key cryptography that protects most internet traffic today. Attackers can already record encrypted traffic now and decrypt it later ("harvest now, decrypt later"). That is why browsers, cloud providers and governments are moving to post-quantum cryptography (PQC), standardized by NIST in 2024 (FIPS 203: ML-KEM).

The catch: post-quantum keys are much larger.

Key exchange	Key share sent by the client
X25519 (classical)	32 bytes
X25519 + ML-KEM-768 (hybrid)	about 1,216 bytes

On fast wired networks this difference is barely noticeable. On wireless links (moving vehicles, factories, crowded areas, weak signal) packets are lost more often, and a bigger handshake that spans more packets may take noticeably longer to complete.

Research question: Under realistic 5G/6G channel conditions, how much does hybrid post-quantum key exchange increase TLS handshake time and failure rate?

Method (planned)
Channel simulation. Use NVIDIA Sionna and Aerial Omniverse Digital Twin to simulate wireless scenarios and extract packet loss, latency and jitter profiles.
Network emulation. Apply those profiles to a local test network with Linux tc netem.
Handshake measurement. Run thousands of TLS 1.3 handshakes over the emulated links, with and without hybrid PQC, and record completion time, retransmissions and failures.
Comparison. Report the difference per scenario, with all scripts and raw data published here.
Scenarios (planned)
[ ] Baseline: ideal wired link
[ ] Urban outdoor, pedestrian speed
[ ] Vehicle at highway speed
[ ] Indoor factory with heavy obstruction
[ ] Cell edge, weak signal
Repository layout (planned)
channel/      Sionna / AODT scenario scripts and exported link profiles
emulation/    netem configuration built from the link profiles
handshake/    TLS client/server and measurement scripts
results/      raw data and charts
Results

Coming soon.

Related work

Large providers have measured hybrid PQC on the public internet and found small overhead on typical connections. This project focuses on the less studied case: constrained and high-mobility wireless links.

Related project: quantum readiness scanner

At Minasso we are also building a free tool that checks whether a website or a GitHub repository is ready for post-quantum cryptography. Paste a link and get a readiness score, a color grade and a plain-language explanation of what to fix next.

Status: in development. Follow minasso.tech for the launch.

Findings from this research will feed into the scanner: for example, how to rate a site that supports hybrid key exchange on networks where handshake size matters.

About

Built at Minasso.tech, as part of ongoing work on tools that help organizations prepare for post-quantum cryptography.

This project uses NVIDIA tools made available through the NVIDIA 6G Developer Program. It is an independent project and is not affiliated with or endorsed by NVIDIA.

License

All rights reserved. Please contact Minasso (minasso.tech) for any use of this code. NVIDIA software is not included in this repository and remains under its own license terms.
