# Welcome to the SHA256-90R wiki!
A fully pipelined 90-round variant of SHA-256 optimized for FPGA throughput and constant-time operation.

## SHA256-90R Compression Function

The SHA256-90R variant extends the standard SHA-256 from 64 to 90 rounds, 
while implementing a fully pipelined hardware design for one-hash-per-cycle throughput.

### Message Schedule

\[
W_t =
\begin{cases}
M_t & 0 \leq t < 16 \\
\sigma_1(W_{t-2}) + W_{t-7} + \sigma_0(W_{t-15}) + W_{t-16} & 16 \leq t < 90
\end{cases}
\]

with

\[
\sigma_0(x) = (x \rotateRight 7) \oplus (x \rotateRight 18) \oplus (x \gg 3)
\]

\[
\sigma_1(x) = (x \rotateRight 17) \oplus (x \rotateRight 19) \oplus (x \gg 10)
\]

---

### Round Function

For each round \( t = 0,1,\dots,89 \):

\[
\begin{aligned}
T_1 &= h + \Sigma_1(e) + \text{Ch}(e,f,g) + K_t + W_t \\
T_2 &= \Sigma_0(a) + \text{Maj}(a,b,c) \\
\end{aligned}
\]

State update:

\[
\begin{aligned}
h &\gets g \\
g &\gets f \\
f &\gets e \\
e &\gets d + T_1 \\
d &\gets c \\
c &\gets b \\
b &\gets a \\
a &\gets T_1 + T_2
\end{aligned}
\]

---

### Logical Functions

\[
\Sigma_0(x) = (x \rotateRight 2) \oplus (x \rotateRight 13) \oplus (x \rotateRight 22)
\]

\[
\Sigma_1(x) = (x \rotateRight 6) \oplus (x \rotateRight 11) \oplus (x \rotateRight 25)
\]

\[
\text{Ch}(x,y,z) = (x \land y) \oplus (\lnot x \land z)
\]

\[
\text{Maj}(x,y,z) = (x \land y) \oplus (x \land z) \oplus (y \land z)
\]

---

### Differences from Standard SHA-256

- Number of rounds extended to **90** instead of 64:
  \[
  t = 0, 1, \dots, 89
  \]

- Message schedule \( W_t \) expanded up to \( W_{89} \).

- Round constants \( K_t \) extended with **26 additional values** beyond the original 64.

- Fully **pipelined** design: each round maps to a dedicated stage, achieving
  **one hash per clock cycle** throughput after pipeline fill.
