# Exact crossing numbers of complete tripartite graphs with a part of size five, six or seven

**Author:** Thomas Schulze · **Version:** `1.1.0` (`2026-12-25`) · **Zenodo DOI:** [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25621296.svg)](https://doi.org/10.5281/zenodo.25621296)  
[Read the paper (PDF, 58 pp.)](paper/paper_k567mn.pdf) · [LaTeX source](paper/paper_k567mn.tex) · [Research program hub](https://github.com/schulzee/harborth-research)

> [!IMPORTANT]
> **Review status.** This is an AI-assisted mathematical preprint. Blind automated referees from two AI model families read the complete proofs of version 1.0.0 and accepted them. Two automated referees from different model families also read the new, detailed Section 8 of version 1.1.0 line by line and accepted it; their small findings are repaired. **No human mathematician has refereed the paper yet, and there is no formal verification.** Independent human review is very welcome.

## Version 1.1.0

Section 8, "Binary arrays on one and two lists", now has a complete detailed proof (about 25 pages instead of 5). No theorem changes. Outside Section 8, only five references and the version line are different from version 1.0.0.

## Main result

Put $z(t)=\lfloor t/2\rfloor\lfloor (t-1)/2\rfloor$ and

$$H(l,m,n)=z(l)z(m)+z(m)z(n)+z(n)z(l)+z(l)\left\lfloor\frac{mn}{2}\right\rfloor+z(m)\left\lfloor\frac{nl}{2}\right\rfloor+z(n)\left\lfloor\frac{lm}{2}\right\rfloor.$$

Harborth's conjecture (1971) says that $\mathrm{cr}(K_{l,m,n})=H(l,m,n)$.

**Theorem 1.1.** Up to permutations of the parts, $\mathrm{cr}(K_{l,m,n})=\overline{\mathrm{cr}}(K_{l,m,n})=H(l,m,n)$ in these ranges:

| $l$ | $m$ | $n$ |
| :-- | :-- | :-- |
| 5, 6, 7 | any | any |
| 8 | 8, 9, 10, 11, 12 | any |
| 9 | 9, 10, 11 | any odd |
| 10 | 10 | any odd |
| 10 | 10 | 10 |

In particular $\mathrm{cr}(K_{9,9,10})=3136$, $\mathrm{cr}(K_{9,10,10})=3640$ and $\mathrm{cr}(K_{10,10,10})=4200$.

## What the proof uses

- The reduction and the small cases of the preprint [*Harborth's Conjecture for $K_{3,m,n}$, $K_{4,m,n}$, ...*](https://github.com/schulzee/harborth-k3mn-k4mn), version 1.0.4, [doi:10.5281/zenodo.25142836](https://doi.org/10.5281/zenodo.25142836). That preprint also covers every graph with a part of size at most four. It has the same review status.
- The straight-line upper bound of Harborth and of Gethner, Hogben, Lidický, Pfender, Ruiz and Young.
- The argument is algebraic. It uses no computation as a premise.
- The Zarankiewicz formula for $K_{m,n}$, proved by OpenAI in 2026, is not an input.

## Scope

- The results are for the ordinary crossing number and the rectilinear crossing number, for good drawings. They say nothing about the independent odd crossing number.
- In order of the number of vertices, the first graph that this paper does not cover is $K_{9,9,12}$.
- **Update (2026-12-29):** Harborth's formula is now proved for all $K_{l,m,n}$, with a Lean 4 proof, in [harborth-klmn](https://github.com/schulzee/harborth-klmn) ([doi:10.5281/zenodo.25761030](https://doi.org/10.5281/zenodo.25761030)). The PDF in this repository was written before that result.

## Files

- `paper/paper_k567mn.pdf`, `paper/paper_k567mn.tex`: the paper and its source.
- `SHA256SUMS`: checksums. Check with `shasum -a 256 -c SHA256SUMS`.

Build: `tectonic paper/paper_k567mn.tex`.

## License

CC BY 4.0 for the files in `paper/`, MIT for the repository metadata. See [LICENSE](LICENSE).
