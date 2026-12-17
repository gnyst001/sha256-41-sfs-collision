# A Semi-Free-Start Collision for 41-Round SHA-256

We have found a semi-free-start collision for **SHA-256 reduced to 41 rounds**. Starting from a common 256-bit chaining value `CV`, two distinct 64-byte message blocks produce the same full 256-bit output. Their digests also remain equal after standard SHA-256 length padding.

Each compression in this reduced-round variant executes rounds **0–40**, including the padding block. The standard message expansion, round constants, and eight-word feed-forward are retained.

The two single-block messages `M` and `M'` share the chaining value `CV`:

```text
C41(CV, M) = C41(CV, M'), with M != M'
```

The table below gives the chaining value `CV`, the two message blocks `M` and `M'`, and the common output. Red hexadecimal digits identify differences between `M` and `M'`. The `hash` row is the feed-forward output before padding; the common padded digest is shown below the table.

![A semi-free-start colliding message pair for 41-round SHA-256](collision_table.png)
