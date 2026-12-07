# Class 11: AlphaFold Analysis
Leslie Lozada TSN: 200321990

## Background

We ran 3 AlphaFold2 predictions,

- HIV-PR_monomer
- HIV-PR_dimer
- My find-a-gene protein sequence

Here we analyze the resulting models and make some diagnostic plots that
inform on model realibility

## HIV-PR_monomer

### Read the AF models

``` r
list.files(path="HIVMonomer_94b4b",
           full.names=F, 
           pattern=".pdb")
```

    character(0)

``` r
pdb_files <- list.files(path="HIVMonomer_94b5b", 
                        full.names=T,
                        pattern=".pdb")
```

``` r
library(bio3d)

pdbs <- pdbaln(pdb_files, fit=TRUE, exefile="msa")
```

    Reading PDB files:
    HIVMonomer_94b5b/HIVMonomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb
    HIVMonomer_94b5b/HIVMonomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb
    HIVMonomer_94b5b/HIVMonomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb
    HIVMonomer_94b5b/HIVMonomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb
    HIVMonomer_94b5b/HIVMonomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: HIVMonomer_94b5b/HIVMonomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 2   name: HIVMonomer_94b5b/HIVMonomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb 
    pdb/seq: 3   name: HIVMonomer_94b5b/HIVMonomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 4   name: HIVMonomer_94b5b/HIVMonomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb 
    pdb/seq: 5   name: HIVMonomer_94b5b/HIVMonomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb 

### RMSD

Calculate the RMSD of all models to each other (i.e pairwise RMSD)

``` r
rd <- rmsd(pdbs, fit=T)
```

    Warning in rmsd(pdbs, fit = T): No indices provided, using the 99 non NA positions

Draw a heatmap of these RMSD matrix values

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)
pheatmap(rd)
```

![](Class11_files/figure-commonmark/unnamed-chunk-5-1.png)

### RMSF

Calculate RMSF- how far apart each amino acid is across all 5 Alphafold
models

``` r
rf <- rmsf(pdbs$xyz)

plotb3(rf, sse=pdbs)
```

    Warning in plotb3(rf, sse = pdbs): Length of input 'sse' does not equal the
    length of input 'x'; Ignoring 'sse'

``` r
abline(v=100, col="gray", ylab="RMSF")
```

![](Class11_files/figure-commonmark/unnamed-chunk-6-1.png)

### Residue Conservation

Read the AF MSA

``` r
aln_file <- list.files(path="HIVMonomer_94b5b",
                       pattern=".a3m$",
                        full.names = TRUE)
#aln_file

aln <- read.fasta(aln_file[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"

We can score residue conservation in the alignment with the `conserv()`
function.

``` r
sim <- conserv(aln)
```

Plot this result

``` r
plotb3(sim, type="h")
```

![](Class11_files/figure-commonmark/unnamed-chunk-9-1.png)

``` r
con <- consensus(aln, cutoff = 0.88)
con$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "P" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "D" "T" "G" "A" "D" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-"

For a final visualization of these functionally important sites we can
map this conservation score to the Occupancy column of a PDB file for
viewing in molecular viewer programs such as Mol\*, PyMol, VMD, chimera
etc.

``` r
m1.pdb <- read.pdb(pdb_files[1])
occ <- vec2resno(sim[1:99], m1.pdb$atom$resno)
write.pdb(m1.pdb, o=occ, file="m1_conserv.pdb")
```

### AF scores (pLDDT & PAE score plots)

The pLDDT scores are stored in the PDB models “B-factor” col and in a
seperate JSON format file in the results directory. We can use either:

``` r
plotb3(pdbs$b[1,], typ="l", lwd=2)
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="orange")
abline(v=100, col="gray")
```

![](Class11_files/figure-commonmark/unnamed-chunk-12-1.png)

``` r
#plot(m1.pdb$atom$b[m1.pdb$calalpha], type="h")
```

## HIV-PR Dimer

### Read the AF models

``` r
list.files(path="HIVDimer_23119_0",
           full.names=F, 
           pattern=".pdb")
```

    [1] "HIVDimer_23119_0_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb"
    [2] "HIVDimer_23119_0_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb"
    [3] "HIVDimer_23119_0_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb"
    [4] "HIVDimer_23119_0_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb"
    [5] "HIVDimer_23119_0_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb"

``` r
pdb_files <- list.files(path="HIVDimer_23119_0", 
                        full.names=T,
                        pattern=".pdb")
```

``` r
library(bio3d)

pdbs <- pdbaln(pdb_files, fit=TRUE, exefile="msa")
```

    Reading PDB files:
    HIVDimer_23119_0/HIVDimer_23119_0_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb
    HIVDimer_23119_0/HIVDimer_23119_0_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb
    HIVDimer_23119_0/HIVDimer_23119_0_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb
    HIVDimer_23119_0/HIVDimer_23119_0_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb
    HIVDimer_23119_0/HIVDimer_23119_0_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: HIVDimer_23119_0/HIVDimer_23119_0_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb 
    pdb/seq: 2   name: HIVDimer_23119_0/HIVDimer_23119_0_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb 
    pdb/seq: 3   name: HIVDimer_23119_0/HIVDimer_23119_0_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb 
    pdb/seq: 4   name: HIVDimer_23119_0/HIVDimer_23119_0_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb 
    pdb/seq: 5   name: HIVDimer_23119_0/HIVDimer_23119_0_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb 

### RMSD

Calculate the RMSD of all models to each other (i.e pairwise RMSD)

``` r
rd <- rmsd(pdbs, fit=T)
```

    Warning in rmsd(pdbs, fit = T): No indices provided, using the 198 non NA positions

Add a heatmap of these RMSD matrix values

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)
pheatmap(rd)
```

![](Class11_files/figure-commonmark/unnamed-chunk-17-1.png)

\`\`\`

### RMSF

Calculate RMSF- how far apart each amino acid is across all 5 Alphafold
models

``` r
rf <- rmsf(pdbs$xyz)

plotb3(rf, sse=pdbs)
```

    Warning in plotb3(rf, sse = pdbs): Length of input 'sse' does not equal the
    length of input 'x'; Ignoring 'sse'

``` r
abline(v=100, col="gray", ylab="RMSF")
```

![](Class11_files/figure-commonmark/unnamed-chunk-18-1.png)

### Residue Conservation

``` r
con <- consensus(aln, cutoff = 0.88)
con$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "P" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "D" "T" "G" "A" "D" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-"

For a final visualization of these functionally important sites we can
map this conservation score to the Occupancy column of a PDB file for
viewing in molecular viewer programs such as Mol\*, PyMol, VMD, chimera
etc.

``` r
# Read the HIV protease dimer
pdb_files <- list.files("HIVDimer_23119_0",
                        pattern = "\\.pdb$",
                        recursive = TRUE,
                        full.names = TRUE)

m1.pdb <- read.pdb(pdb_files[1])

# Load the HIV alignment
aln_file <- list.files("HIVMonomer_94b5b",
                       pattern = "\\.a3m$",
                       full.names = TRUE)

aln_hiv <- read.fasta(aln_file[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"

``` r
hiv_sim <- conserv(aln_hiv)

# Remove gaps and get 99 conservation scores
keep <- !aln_hiv$ali[1, ] %in% c("-", ".")
hiv_sim_99 <- hiv_sim[keep]

# Assign scores to both chains
occ <- hiv_sim_99[m1.pdb$atom$resno]

# Save the PDB
write.pdb(m1.pdb, o = occ, file = "m1_conserv.pdb")
```

### AF Scores (pLDDT & PAE score plots)

The pLDDT scores are stored in the PDB models “B-factor” col and in a
separate JSON format file in the results directory. We can use either:

``` r
plotb3(pdbs$b[1,], typ="l", lwd=2)
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="orange")
```

![](Class11_files/figure-commonmark/unnamed-chunk-21-1.png)

## Find a gene project

### Read the AF models

``` r
list.files(path="find_a_gene_f85f6",
           full.names=F, 
           pattern=".pdb")
```

    [1] "find_a_gene_f85f6_unrelaxed_rank_001_alphafold2_ptm_model_3_seed_000.pdb"
    [2] "find_a_gene_f85f6_unrelaxed_rank_002_alphafold2_ptm_model_4_seed_000.pdb"
    [3] "find_a_gene_f85f6_unrelaxed_rank_003_alphafold2_ptm_model_1_seed_000.pdb"
    [4] "find_a_gene_f85f6_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000.pdb"
    [5] "find_a_gene_f85f6_unrelaxed_rank_005_alphafold2_ptm_model_5_seed_000.pdb"

``` r
pdb_files <- list.files(path="find_a_gene_f85f6", 
                        full.names=T,
                        pattern=".pdb")
```

``` r
library(bio3d)

pdbs <- pdbaln(pdb_files, fit=TRUE, exefile="msa")
```

    Reading PDB files:
    find_a_gene_f85f6/find_a_gene_f85f6_unrelaxed_rank_001_alphafold2_ptm_model_3_seed_000.pdb
    find_a_gene_f85f6/find_a_gene_f85f6_unrelaxed_rank_002_alphafold2_ptm_model_4_seed_000.pdb
    find_a_gene_f85f6/find_a_gene_f85f6_unrelaxed_rank_003_alphafold2_ptm_model_1_seed_000.pdb
    find_a_gene_f85f6/find_a_gene_f85f6_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000.pdb
    find_a_gene_f85f6/find_a_gene_f85f6_unrelaxed_rank_005_alphafold2_ptm_model_5_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: find_a_gene_f85f6/find_a_gene_f85f6_unrelaxed_rank_001_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 2   name: find_a_gene_f85f6/find_a_gene_f85f6_unrelaxed_rank_002_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 3   name: find_a_gene_f85f6/find_a_gene_f85f6_unrelaxed_rank_003_alphafold2_ptm_model_1_seed_000.pdb 
    pdb/seq: 4   name: find_a_gene_f85f6/find_a_gene_f85f6_unrelaxed_rank_004_alphafold2_ptm_model_2_seed_000.pdb 
    pdb/seq: 5   name: find_a_gene_f85f6/find_a_gene_f85f6_unrelaxed_rank_005_alphafold2_ptm_model_5_seed_000.pdb 

### RMSD

Calculate the RMSD of all models to each other (i.e pairwise RMSD)

``` r
rd <- rmsd(pdbs, fit=T)
```

    Warning in rmsd(pdbs, fit = T): No indices provided, using the 102 non NA positions

Add a heatmap of these RMSD matrix values:

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)
pheatmap(rd)
```

![](Class11_files/figure-commonmark/unnamed-chunk-26-1.png)

### RMSF

Calculate RMSF- how far apart each amino acid is across all 5 Alphafold
models

``` r
rf <- rmsf(pdbs$xyz)

plotb3(rf, sse=pdbs)
```

    Warning in plotb3(rf, sse = pdbs): Length of input 'sse' does not equal the
    length of input 'x'; Ignoring 'sse'

``` r
abline(v=100, col="gray", ylab="RMSF")
```

![](Class11_files/figure-commonmark/unnamed-chunk-27-1.png)

### Residue Conservation

``` r
con <- consensus(aln, cutoff = 0.88)
con$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "P" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "D" "T" "G" "A" "D" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-"

For a final visualization of these functionally important sites we can
map this conservation score to the Occupancy column of a PDB file for
viewing in molecular viewer programs such as Mol\*, PyMol, VMD, chimera
etc.

``` r
# Read the Find a Gene protein
pdb_files <- list.files("find_a_gene_f85f6",
                        pattern = "\\.pdb$",
                        recursive = TRUE,
                        full.names = TRUE)

m1.pdb <- read.pdb(pdb_files[1])

# Calculate conservation scores
aln <- read.fasta("aln.fa")
sim <- conserv(aln)

aln_file <- list.files("HIVMonomer_94b5b",
                       pattern = "\\.a3m$",
                       full.names = TRUE)

aln_hiv <- read.fasta(aln_file[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"

``` r
hiv_sim <- conserv(aln_hiv)

# Remove alignment gaps
keep <- !aln$ali[1, ] %in% c("-", ".")
sim_gene <- sim[keep]

# Assign scores to the protein
occ <- sim_gene[m1.pdb$atom$resno]

# Check for missing scores
stopifnot(!anyNA(occ))

# Save the PDB
write.pdb(m1.pdb, o = occ, file = "gene_conserv.pdb")
```

### pLDDT & PAE score plots

The pLDDT scores are stored in the PDB models “B-factor” col and in a
seperate JSON format file in the results directory. We can use either:

``` r
plotb3(pdbs$b[1,], typ="l", lwd=2)
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="orange")
```

![](Class11_files/figure-commonmark/unnamed-chunk-30-1.png)
