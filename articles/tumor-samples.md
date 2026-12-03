# Interpreting imprinting results in tumor samples

Written for imprintomeR 1.6.1.

## Summary

- In tumors, an imprinting call reflects copy number and tumor purity as
  well as epigenetic change. In TCGA (The Cancer Genome Atlas), two
  thirds of the chr11p15 “Imprinting Alteration” calls (Imprinting
  Deviation Score, IDS, of 0.2 or above) sit in 11p15 loss of
  heterozygosity (LOH).
- **A call means something at any purity; a missing call does not.**
  Among tumors with 11p15 LOH, the call rate was 3% below purity 0.4 and
  94% at 0.8 or above. Purity here is the fraction of cancer cells in
  the sample (0 to 1).
- Per-ICR calls (ICR: imprinting control region) also rise with purity
  (from 19% of ICR-tumor pairs below purity 0.4 to 40% at 0.8 or above),
  and a few ICRs are called altered in about half of all tumors at any
  purity. Calls against the fixed 0.5 reference are only interpretable
  where normal tissue is close to 0.5; use tissue-matched controls
  (`reference_group` or `reference_beta`) whenever you can.
- imprintomeR does not estimate purity or copy number. Bring both from
  other data.

This page describes one analysis of public data (adult tumors, 450K
arrays). It has not been tested in pediatric tumors or on EPIC arrays;
see [What was not tested](#what-was-not-tested).

## What the scores measure in a tumor

IDS is the distance of the paternal and maternal ICR medians from 0.5
(or from your controls). In a tumor sample three things move it:

1.  **Epigenetic change in the tumor cells**, the signal most users
    want.
2.  **Allele-specific copy-number change.** LOH removes one parental
    allele, so the remaining allele’s methylation (about 0 or 1 at an
    ICR) replaces the 0.5 average. This includes copy-neutral LOH
    (uniparental disomy), which copy-number profiles from array
    intensities cannot see.
3.  **Normal cells in the sample.** They carry the normal 0.5 state and
    dilute either change towards it, so the same change gives a smaller
    IDS in a less pure sample.

The `Mechanism` labels (`Pat-Gain+Mat-Loss` and the others) are
directional summaries of the paternal and maternal axes, not
parent-of-origin calls (see the
[FAQ](https://hongjianjin.github.io/imprintomeR/articles/faq.html#what-do-ids-angle-and-mechanism-mean)).

Copy number rather than epigenetic change has been reported as the main
source of altered imprinted methylation in tumors and cell lines \[1\].
Sequencing-based work that estimates purity and allele-specific copy
number reports parallel copy-number and methylation changes at imprinted
loci \[2\], and a 2026 review notes that tumor impurity impedes accurate
quantification of imprinting and that SNPs are needed to show that a
methylation shift is allele-specific \[3\]. Array data alone cannot show
this. The analysis below measures how copy number and purity affect
imprintomeR calls.

## Evidence from TCGA

**Data.** 4,132 TCGA patients, one 450K array each (primary tumor
preferred). Imprinting: the `chr11p15` panel, IDS cutoff 0.2, fixed 0.5
reference; a tumor with IDS 0.2 or above has `Status` “Imprinting
Alteration” (sample-level). Per-ICR calls (below) are “altered” when an
ICR’s deviation is 0.175 or more. Purity: ABSOLUTE \[4,5\]. Copy state
at IC1 (hg19 chr11:2,022,000): ABSOLUTE segments from SNP6 arrays; LOH
means the minor allele has zero copies (copy-neutral LOH, LOH with loss,
or LOH with gain); gain means more than two copies without LOH. Clinical
annotation: TCGA Clinical Data Resource \[6\].

![Figure 1. chr11p15 panel (IC1 and IC2 combined), sample-level call
(IDS 0.2 or above): share of tumors called “Imprinting Alteration” by
ABSOLUTE purity and 11p15 copy state, with 95% confidence intervals.
4,132 tumors, one per patient.](tumor_purity_copy_state.png)

**Figure 1.** chr11p15 panel (IC1 and IC2 combined), sample-level call
(IDS 0.2 or above): share of tumors called “Imprinting Alteration” by
ABSOLUTE purity and 11p15 copy state, with 95% confidence intervals.
4,132 tumors, one per patient.

### Call rate by purity and copy state

Tumors called “Imprinting Alteration”, n called / n tumors. The 44
tumors with a heterozygous loss without LOH (40) or a homozygous
deletion (4) are not shown; two of them were called altered.

| Purity       | 11p15 LOH       | Copy-neutral   | 11p15 gain     |
|--------------|-----------------|----------------|----------------|
| below 0.4    | 3.3% (5/153)    | 0.6% (2/353)   | 0.5% (1/203)   |
| 0.4 to 0.6   | 27.9% (61/219)  | 0.2% (1/570)   | 3.9% (10/256)  |
| 0.6 to 0.8   | 73.3% (192/262) | 4.1% (31/752)  | 19.4% (51/263) |
| 0.8 or above | 93.7% (177/189) | 12.6% (93/740) | 26.6% (34/128) |

- Of the 659 tumors called altered, 435 (66%) had 11p15 LOH, 127 (19%)
  were copy-neutral, 95 (14%) had a gain and 2 had a loss or deletion.
- In LOH tumors IDS rises with purity: IDS is about 0.40 times purity
  (purity 0.3 or above, n = 752).
- Tumors called normal still include LOH: 388 of 3,472 (11%), and 82 of
  1,767 (4.6%) among tumors with purity 0.6 or above.
- 355 of the 823 LOH tumors (43%) were copy-neutral.
- Purity is often low: 29% of these tumors have purity below 0.5 and 43%
  below 0.6. The share below 0.6 ranges from 76% in lung adenocarcinoma
  and 72% in pancreatic adenocarcinoma to 3% in adrenocortical carcinoma
  and 0% in chromophobe kidney and uveal melanoma.

### Mechanism labels and LOH

For tumors called altered, the share with each `Mechanism` label that
have 11p15 LOH:

| Mechanism         | Tumors | With 11p15 LOH |
|-------------------|--------|----------------|
| Pat-Gain+Mat-Loss | 251    | 97%            |
| Mat-Gain+Pat-Loss | 85     | 85%            |
| Mat-Gain          | 25     | 88%            |
| Global-Hypo       | 116    | 55%            |
| Mat-Loss          | 23     | 52%            |
| Pat-Gain          | 53     | 26%            |
| Global-Hyper      | 13     | 15%            |
| Pat-Loss          | 94     | 5%             |

The paired-parent patterns (IC1 and IC2 moving in opposite directions)
and `Mat-Gain` are mostly LOH, but `Pat-Loss` is not: only 5% of those
tumors have LOH. Any single label should be confirmed with copy-number
or genotype data before you call it epigenetic.

## Per-ICR calls

![Figure 2. selected panel, per-ICR calls (\|deviation\| of 0.175 or
more from the fixed 0.5 reference): share of tumors called altered at
each of the 42 scored ICRs, by ABSOLUTE purity. All tumors, regardless
of copy state (the same 4,132 tumors as Figure 1). Rows are sorted by
the share at purity 0.8 or above. “Rise” in the title means an increase
of more than 10 percentage points from the lowest to the highest purity
bin.](tumor_per_ICR_by_purity.png)

**Figure 2.** `selected` panel, per-ICR calls (\|deviation\| of 0.175 or
more from the fixed 0.5 reference): share of tumors called altered at
each of the 42 scored ICRs, by ABSOLUTE purity. All tumors, regardless
of copy state (the same 4,132 tumors as Figure 1). Rows are sorted by
the share at purity 0.8 or above. “Rise” in the title means an increase
of more than 10 percentage points from the lowest to the highest purity
bin.

Per-ICR calls (`runImprintome(..., icr = TRUE)`) were run on the
`selected` panel with the fixed 0.5 reference, so only the deviation
criterion applies. Figure 2 shows, for each ICR, the share of tumors
called altered in four purity bins, without regard to copy state.

- **Most ICRs are called more often in purer tumors.** The share rises
  by more than 10 percentage points from the lowest to the highest
  purity bin at 34 of 42 ICRs, and falls by that much at none. Pooled
  over all ICRs, 19%, 29%, 38% and 40% of ICR-tumor pairs are called
  altered across the four bins.
- **Seven ICRs are called altered in 45% or more of tumors at every
  purity level** (GPR1-AS, RB1:Int2, DIRAS3:Ex2, INPP5F:Int2, MKRN3,
  ZDBF2/GPR1 and PPIEL:Ex1). A call at these ICRs says little against a
  0.5 reference: normal tissue is often not near 0.5 there, or tumors
  commonly change them.
- **Figure 1 and Figure 2 use different denominators.** Figure 2 is over
  all tumors; Figure 1 splits tumors by copy state. IC1 (H19/IGF2) is
  called in 0%, 4%, 14% and 26% of all tumors across the four purity
  bins and IC2 (KCNQ1OT1) in 1%, 5%, 16% and 21%; the combined chr11p15
  call is made in 1%, 7%, 21% and 29% of all tumors. Among tumors with
  11p15 LOH at purity 0.6 or above, a single ICR is called in 62% (IC1)
  or 71% (IC2), against 82% for the combined call (369 of 451).
- **Part of the purity dependence is LOH.** Among copy-neutral tumors at
  purity 0.6 or above, 10 of the 42 ICRs are called altered in 10% or
  fewer tumors, but in 62% to 84% of tumors with LOH at that ICR (IC2:
  5% against 71%; IC1: 7% against 62%). Pooled over the ICRs, the call
  rate in LOH tumors rises from 25% below purity 0.4 to 87% at 0.8 or
  above.

## What to do

1.  **Record purity** (pathology estimate or sequencing-based) and
    report it next to the calls.

2.  **Treat a normal call as “not called” when purity is below about
    0.6, and as weak evidence up to 0.8.** For the chr11p15 call, about
    70% of 11p15 LOH was missed at purity 0.4 to 0.6, 97% below 0.4 and
    27% at 0.6 to 0.8 (Figure 1). Per-ICR calls follow the same trend at
    lower rates (Figure 2), and the exact thresholds were measured for
    chr11p15 only.

3.  **Do not read a positive call as epigenetic until copy number is
    checked,** especially paired-parent patterns.

4.  **Use controls from the same tissue and processing** (see the FAQ on
    [cutoffs](https://hongjianjin.github.io/imprintomeR/articles/faq.html#is-ids-0-2-the-right-cutoff)).
    With controls, per-ICR calls also use a z-score:

    ``` r

    x <- ImprintomeSet(beta = beta, meta = meta, probeset = panels[["chr11p15"]],
                       genome = "hg38", assay = "450K")
    # "normal_tissue" is a Sample_Group value in meta
    x <- runImprintome(x, probeset = "chr11p15", icr = TRUE, reference_group = "normal_tissue")
    res <- results(x)[["AnalyzeImprintStatus.chr11p15.ref-controls"]]
    ```

5.  **If you have copy-number or LOH labels for some samples,** choose
    the cutoff with them:

    ``` r

    # loh_samples: names of samples with known LOH
    cal <- CalibrateIDS(res, controls = "normal_tissue", method = "youden", cases = loh_samples)
    ```

6.  **Add copy-number evidence from genotype data.** SNP arrays or
    sequencing see copy-neutral LOH; array-intensity copy number does
    not.

## What was not tested

- Adult tumors on 450K arrays only. No pediatric tumors and no EPIC
  arrays. EPIC (version 1) lacks some panel probes (40 of the 782
  `selected` and 14 of the 82 `chr11p15` probes), so ICR scores differ
  somewhat between platforms.
- The sample-level calls come from an earlier imprintomeR run on the
  TCGA IDATs. The per-ICR calls use TCGA beta matrices normalised with
  noob followed by SWAN (minfi), whereas imprintomeR’s default is noob
  only (`runMethQC(normalization = "noob_swan")` adds SWAN). For
  chr11p15 the IDS from those matrices correlated 0.985 with the first
  run and 2% of tumors changed status around the 0.2 cutoff. Expect
  small shifts near the cutoff.
- The `Pat`/`Mat` direction was not validated against parent-of-origin
  or phased data.
- Copy state is the ABSOLUTE call at one position and ignores subclonal
  LOH. Purity comes from a different aliquot than the methylation array.
- Purity and tumor type are partly confounded; the main effects were
  also checked within tumor type, but the tables above pool tumors.
- Per-ICR numbers use the fixed 0.5 reference. With tissue-matched
  controls the picture differs.

## Data

TCGA 450K betas (Genomic Data Commons), purity and segments from the
TCGA ABSOLUTE calls \[4,5\], clinical annotation from the TCGA Clinical
Data Resource \[6\]. Imprinting scores: imprintomeR \[7\] 1.6.1
(per-ICR) and the same sample-level scores as 1.5.3 (unchanged in
1.6.x).

## References

1.  Martin-Trujillo A, Vidal E, Monteagudo-Sánchez A, et al. Copy number
    rather than epigenetic alterations are the major dictator of
    imprinted methylation in tumors. *Nat Commun* 2017;8:467.
    <doi:10.1038/s41467-017-00639-9>
2.  Cadieux EL, Mensah NE, Castignani C, et al. Copy number-aware
    deconvolution of tumor-normal DNA methylation profiles (CAMDAC).
    *bioRxiv* 2020. <doi:10.1101/2020.11.03.366252>
3.  Amin MT, Coussement L, De Meyer T. Challenges and emerging
    strategies for genome-wide evaluation of loss of imprinting in
    cancer. *Br J Biomed Sci* 2026;83:16709.
    <doi:10.3389/bjbs.2026.16709>
4.  Carter SL, Cibulskis K, Helman E, et al. Absolute quantification of
    somatic DNA alterations in human cancer. *Nat Biotechnol*
    2012;30:413-421. <doi:10.1038/nbt.2203>
5.  Taylor AM, Shih J, Ha G, et al. Genomic and functional approaches to
    understanding cancer aneuploidy. *Cancer Cell* 2018;33:676-689.
    <doi:10.1016/j.ccell.2018.03.007>
6.  Liu J, Lichtenberg T, Hoadley KA, et al. An integrated TCGA
    pan-cancer clinical data resource to drive high-quality survival
    outcome analytics. *Cell* 2018;173:400-416.
    <doi:10.1016/j.cell.2018.02.052>
7.  Jin H, Wu G. imprintomeR: an R package for methylation array-based
    imprinting disturbance analysis. *Bioinformatics* 2026;btag904.
    <doi:10.1093/bioinformatics/btag904>
