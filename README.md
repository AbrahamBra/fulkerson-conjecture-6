# Minimal abelian POS groups of order prime to 5 and 7

**A computer-assisted proof of a conjecture of Fulkerson**  
Abraham Brakha · Preprint · December 2026

[Read the paper](conjecture6_fulkerson.pdf) · [Download the certificates, verification programs and LaTeX source](fulkerson-c6-supplement.zip)

This preprint addresses Conjecture 6 of M. C. Fulkerson (2016, p. 617). It proposes a proof that the only nontrivial minimal abelian POS groups of order divisible by neither 5 nor 7 are ℤ/2ℤ and (ℤ/2ℤ)² × ℤ/3ℤ.

The arithmetic result restricts the possible integers to 1, 2, 6 and 12. For the case where 9 divides the integer, the certificate contains 5,670 rational entries indexed by residue classes modulo 26,565.

## Reproducing the calculations

Extract the supplement in a clean Linux environment with Bash, GCC, G++ (C++17), Python 3, NumPy and mpmath. From the extracted directory, run the following commands in order.

    sha256sum -c SHA256SUMS
    bash rejeu/rejouer.sh
    bash relecture-neuve/rejouer.sh

The second script uses fixed temporary filenames in /tmp. Run it in an isolated environment. Some original program comments and messages are in French.

Both implementations have been rerun successfully. They check the numerical claims using the same witness. The mathematical arguments still require independent review. This preprint has not been peer reviewed or formalized in Lean.
