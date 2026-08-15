# XOR-Combined LFSR — Writeup

## Challenge

The cipher uses two LFSRs whose outputs are XORed to produce a keystream:

- **LFSR-A:** 16-bit, taps `[15, 14, 12, 3]`
- **LFSR-B:** 17-bit, taps `[16, 13]`
- **Combiner:** XOR
- **Known plaintext:** `CSEM-EXPORT-V1:`

The seeds are secret.

## 1. Recover the Keystream

The encryption is simple XOR:

\[
C = P \oplus K
\]

Since the first part of the plaintext is known, the corresponding keystream can be recovered:

\[
K = C \oplus P
\]

The known header is:

```text
CSEM-EXPORT-V1:
```

It is 15 bytes, giving:

\[
15 \times 8 = 120
\]

known keystream bits.

## 2. Combine the Two LFSRs

Let the 16-bit seed be \(S_A\) and the 17-bit seed be \(S_B\).

The total unknown state is therefore:

\[
16 + 17 = 33\text{ bits}
\]

Each LFSR is linear over \(GF(2)\), where addition is XOR.

The combined keystream is:

\[
K = A \oplus B
\]

Because both \(A\) and \(B\) are linear functions of their seeds, the complete keystream is also a linear function of the combined 33-bit state.

Thus the problem becomes:

\[
MS = K
\]

where:

- \(M\) is the influence matrix,
- \(S\) is the unknown 33-bit seed,
- \(K\) is the known 120-bit keystream.

## 3. Build the Linear System

For each of the 33 seed bits:

1. Set that bit to `1`.
2. Set every other seed bit to `0`.
3. Generate the resulting keystream.
4. Record which output bits are affected.

These 33 influence streams form the columns of the matrix \(M\).

The 120 known keystream bits form the right-hand side.

## 4. Solve over GF(2)

Gaussian elimination is performed using XOR instead of normal addition/subtraction.

For example:

\[
x_0 \oplus x_2 = 1
\]

\[
x_0 \oplus x_1 = 0
\]

XORing the equations cancels \(x_0\):

\[
x_1 \oplus x_2 = 1
\]

Applying this to the complete system recovers the 33-bit combined state.

The recovered state is then split into:

```text
16-bit seed → LFSR-A
17-bit seed → LFSR-B
```

## 5. Verify and Decrypt

The recovered seeds are used to regenerate the first 120 keystream bits.

If they exactly match:

```text
ciphertext XOR "CSEM-EXPORT-V1:"
```

the seeds are verified.

The same seeds are then used to generate the keystream for the entire ciphertext:

\[
P = C \oplus K
\]

This reveals the plaintext and flag.

## Key Insight

The important weakness is that **XORing two LFSRs does not remove their linearity**.

Instead of brute-forcing:

\[
2^{16+17} = 2^{33}
\]

possible states, the known plaintext provides enough equations to solve the combined 33-bit state directly using linear algebra over \(GF(2)\).

**Known plaintext → known keystream → linear equations → recover seeds → regenerate keystream → decrypt flag.**
