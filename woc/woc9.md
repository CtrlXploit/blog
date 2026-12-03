# Winter of Code 9.0
## Cyber Labs Information Security Division

Winter of Code 9.0 is a month-long recruitment hackathon of Cyber Labs, IIT (ISM) Dhanbad.

Few resources are provided to get started, but explore freely. Avoid cloning projects; build your own solutions following the statements.

The Most Important Resource: `Your Search Engine + LLMs`

You're free to use any LLMs or tools available to you, in fact, we encourage it!
But use them as teachers, not as builders. Let them help you think, debug, explore ideas, and learn… **not generate your entire project.**
It is critical that each line written is original (ie written by you) with a clear understanding of its importance/functionality.

Your creativity, understanding, and originality are what truly matter.

Dive into the problem statements below and make the most of this month.

Good luck!

---
The problem statements for WOC 9.0 (Infosec Division) are:
---

# AUTOMATED RSA CRYPTANALYSIS TOOLKIT

*Winter of Code 9.0 | Cryptography | CyberLabs - Information Security Division*

**DESCRIPTION:** Build a command-line toolkit that analyses an RSA public key and ciphertext, detects weaknesses in the key, and recovers the plaintext without the private key. It comes in two parts. First, implement RSA from scratch, key generation with primality testing, modular exponentiation, the extended Euclidean algorithm, the private exponent, encryption, decryption and signatures WITHOUT using crypto libraries for the maths. Then build an engine that, given only parameters, works out which weakness is present and launches the right attack on its own.

**KEY FEATURES:**
- RSA core from scratch: arbitrary key sizes, able to generate both vulnerableand safe keys. Big-integer handling (Python int, GMP) is fine; the number theory is yours.
- Auto-diagnosis: given only a parameter file (n, e, c and any extras), the tool decides which attack applies and runs it, with no manual flags.
- A meaningful spread of attacks across the tiers below; which ones, and how many, is for you to research.
- A diagnosis report per crack: which test tripped and what gave the weakness away (e.g. "|p-q| small: Fermat converged in 3 iterations").
- An installable CLI (AUR, pip/pipx, Makefile or static binary) that runs as `rsa-slicer challenge.txt` from anywhere. Target environment: Linux.
- A short writeup per attack: its precondition, why it works, and its limits.
- A written report or presentation, in your own words, covering the whole project: setup, working, architecture, maths, logic and bibliography.

**ATTACK TIERS:** Research which attacks live in each tier and implement a spread across them. Start low - the first tiers need only number theory; Tier 4 needs lattices.

- Tier 1 - Factorization
- Tier 2 - Exponent and Modulus Abuse
- Tier 3 - Message Structure
- Tier 4 - Lattice Attacks and Coppersmith's Method

**STRETCH GOALS:**
- The full Tier 4 lattice suite: Coppersmith's method (via LLL) and Boneh-Durfee, the stereotyped-message attacks, partial-p, short-pad and ROCA on top of it. SageMath or a lattice library (fpylll) is allowed.
- An automated triage front-end that scores attacks by cheap tests first (is e small? is n near a square? does e/n have a short continued fraction?) and runs the most promising one, reporting its reasoning.

**Resources:**
1. https://pwn.college/intro-to-cybersecurity/cryptography/ [assymetric encryption only]
2. https://cryptohack.org/challenges/rsa/ [for practice/building intuition]
3. https://www.reubenbinns.com/blog/self-sufficient-programming-rsa-cryptosystem-with-plain-python/
4. https://emrehangorgec.medium.com/implementing-rsa-for-digital-signature-from-scratch-f6f416d9878f
5. https://crypto.stanford.edu/~dabo/papers/RSA-survey.pdf
6. https://hacktricks.wiki/en/crypto/public-key/rsa/index.html
7. https://bnaskrecki.faculty.wmi.amu.edu.pl/crypto/book/part9_rsa/ch26_attacks_on_rsa.html
8. https://www.sagemath.org/
9. https://github.com/fplll/fpylll
10. https://wiki.archlinux.org/title/AUR_submission_guidelines
11. https://a2nb.medium.com/submitting-a-package-to-the-aur-e9117d07494d

---
# Multi-Format Steganography and Digital Forensics Toolkit

*Winter of Code 9.0 | Forensics | CyberLabs - Information Security Division*

**Description:** Build a steganography and digital forensics toolkit that identifies, analyses and processes digital media without the user knowing the file format in advance. Use a plugin architecture: each plugin exposes a standard interface (its supported formats and its operations — analysis, embedding, extraction), and the core discovers and invokes plugins dynamically, with no changes needed to add a new one. Expose it through a CLI or GUI with two use-cases.

**Key Features:**

1. Analysis: identify the format, inspect metadata (e.g. exiftool), run header analysis, and detect appended data (e.g. binwalk). Then, per format:

   - Images: pixel- and colour-channel statistics, bit-plane inspection, LSB analysis (zsteg, Stegsolve, StegOnline).
   - Audio: spectral, frequency-domain and amplitude analysis; LSB and sample-rate checks; phase/echo/noise-based hidden content.
   - Documents: hidden text, comments and metadata; embedded objects and attachments; whitespace, font and structural anomalies; zero-width and homoglyph characters; format-specific features for PDF, Office and plain text.

2. Embedding & Extraction — take a carrier, a payload and an optional password (carrier + password for extraction), pick the plugin by carrier format, and process with format-appropriate methods:

   - Images (PNG, BMP): LSB across RGB channels with password-derived pseudorandom placement; store a marker, payload filename, length and CRC32; check capacity first.
   - Text: encode payload and filename in zero-width Unicode characters.
   - WAV (16-bit PCM): embed in sample LSBs; reject unsupported formats or insufficient capacity.
   - Return the carrier for download after embedding, and the payload under its original filename after extraction.

Password mechanism:- derive keys with a password-based KDF, choose embedding positions with a CSPRNG, use authenticated encryption (AES-GCM) when encryption is enabled, and store the salt, nonce and format/version metadata.

**Stretch Goals:**
- Video: frame-LSB embedding with pseudorandom placement and capacity estimation; frame, audio-stream and container analysis; lossless output, and check payload survival under lossy re-encoding.
- Archives / containers: nested or extra files, unallocated sections, filename/timestamp and CRC/header/central-directory inconsistencies, plus a custom embed/extract pipeline.
- Any other file formats, and write the analysis logic yourself where you can (Pillow, OpenCV, mutagen, pypdf and python-magic are reasonable helpers).

**Deliverables:** A working CLI or GUI; a modular plugin architecture with independent analysis, embedding and extraction modules; documentation of the algorithms implemented; unit tests for embedding and extraction; sample carriers and payloads; and a demonstration of embedding, extraction and integrity verification.

**Resources:**
1. https://book.hacktricks.xyz/crypto-and-stego/stego-tricks
2. https://book.hacktricks.xyz/generic-methodologies-and-resources/basic-forensic-methodology/specific-software-file-type-tricks/video-and-audio-file-analysis
3. https://tryhackme.com/resources/blog/ctf-category-deep-dive-forensics
4. Standard CLI tools to know: ExifTool (metadata), binwalk (appended/embedded data), zsteg (PNG/BMP LSB).
5. Pillow (images), NumPy / SciPy (FFT, spectral and statistical analysis), wave (WAV), mutagen (audio metadata), pypdf(PDF), python-magic(file-type detection), OpenCV (video frames).

---
# Developing Malware for Real-Time Network Monitoring and Keystroke Capture to Secure User Credentials

*Winter of Code 9.0 | Offensive security | Cyberlabs - Information Security Division*

**Description:** Design a malware system that captures and monitors user activity on specific websites to secure credentials while remaining undetected by security tools.

**Key Features:**
- Continuously monitor network traffic and send data to a remote server.
- Activate a keylogger to capture input on specific websites (e.g., Instagram, Facebook) and maintain real-time records in a database.
- Design a user-friendly interface for administrators to monitor activities.

**Optional Features:** Clearing saved passwords to prompt re-entry, anti-detection mechanisms, and additional innovative features.

**Resources:**
- https://computer.howstuffworks.com/question525.htm
- https://en.wikipedia.org/wiki/Network_packet

Scapy :
- https://scapy.net/
- https://thepacketgeek.com/scapy/

Python socket library:
- https://www.tutorialspoint.com/python/python_networking.htm
- https://docs.python.org/3/library/socket.html

Flask:
- https://flask.palletsprojects.com/en/3.0.x/quickstart/

Network programming:
- https://beej.us/guide/bgnet/

Pynput
- https://pynput.readthedocs.io/en/latest/

Requests – Data Exfiltration to Remote Server
- https://docs.python-requests.org/en/
- https://realpython.com/python-requests/

pygetwindow – Detect Active Window / Target Website
- https://pypi.org/project/pygetwindow/
- https://github.com/asweigart/pygetwindow

---
# Building a minimal Container runtime

*Winter of Code 9.0 | Systems | Cyberlabs - Information Security Division*

**Description:** Build a minimal container runtime similar to Docker that uses core Linux primitives to isolate and run processes. The goal is to demonstrate how containers work internally by creating a lightweight system that launches applications inside independent namespaces and a custom root filesystem.

**Key Features:**
- Use Linux namespaces (PID, UTS, MNT; optional USER/NET) to isolate processes.
- Provide a separate root filesystem.
- Run arbitrary commands inside the isolated environment through a simple CLI: mdocker run /bin/bash
- Set basic resource limits using cgroups (CPU, memory, pids).
- Re-exec the program to enter child mode and create an isolated process tree.
- Forward the container's stdin, stdout, and stderr to the host terminal.

**Optional Features:** Implement basic virtual networking using veth pairs or isolated network namespaces.

**Resources:**
- https://codingchallenges.fyi/challenges/challenge-docker/
- namespaces: https://man7.org/linux/man-pages/man7/namespaces.7.html
- cgroups: https://docs.kernel.org/admin-guide/cgroup-v2.html
- network namespaces: https://www.redhat.com/en/blog/net-namespaces
- golang tutorial for reference: https://www.infoq.com/articles/build-a-container-golang/
- docker-type runtime written in python for reference: https://github.com/tonybaloney/mocker
- python tutorial for reference: https://muhammadraza.me/2024/building-container-runtime-python/
- docker implementation in C for reference: https://github.com/ananthvk/docker-clone
