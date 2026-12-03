# Class 6: R Functions
Leslie Lozada TSN: 200321990

## Background

All functions in R have at least 3 things:

- a *name* (we pick that and use it to call the function)
- input *arguments* (one or more comma seperated inputs that go inside
  the brackets when we call the function)
- the *body* (the lines of R code that do the work of the function)

## A first funciton

Here we will create a function `add()` to add numbers together.

> **Q1a.** Your first version of the function should add two input
> numbers together. For example, add(4,7) should return 11.

``` r
add <- function(x, y=0) {x + y} 
```

Let’s test our new function

``` r
add(4, 7)
```

    [1] 11

How about:

``` r
add(10)
```

    [1] 10

``` r
add <- function(x, y=0, z=0) {x + y + z}
```

``` r
add(10, 10, 100)
```

    [1] 120

> **Q1b.** For you second version, adapt your first function so it can
> take a single input vector or two inputs as before. For example,
> add(4, 7) and add( c(4,7,10) ).

``` r
add <- function(x, y=0) {sum(x,y)} 
```

``` r
add(c(4,7,10))
```

    [1] 21

``` r
add(4, 7)
```

    [1] 11

> **Q1c.** Finally, on your own (outside of class) create a third
> version of your function that can add any number of inputs that the
> user provides. For example, add(1, 2, 3, -4) should return 2. Hint:
> explore the … (dots) argument or the base R function sum(). \[2 pts\]

``` r
# Q1c: Function that adds any number of inputs
add <- function(...) {
  # ... allows the user to enter any number of values
  # sum() adds all the values together
  sum(...)
}

# Test the function
add(4, 7)          # Should return 11
```

    [1] 11

``` r
add(c(4, 7, 10))   # Should return 21
```

    [1] 21

``` r
add(1, 2, 3, -4)   # Should return 2
```

    [1] 2

## A generate DNA function

> **Q2a.** Your first version should return a multi-element vector of
> single character nucleotides. For example `generate_dna(6)` might
> return “A”, “T”, “T”, “G”, “A”, “C”. \[1 pt\]

Useful base R functions that you may (or may not) find useful for this
lab include: `sample()`, `paste()`, `paste0()`, `if()`, `for()`,
`sapply()`, `nchar()`, and `cat()`.

The `sample()` function looks useful. There are two **required
arguments** (i.e inputs I must give that don’t have a default value)

``` r
sample(x=1:10, size=4)
```

    [1]  4 10  2  6

We can use this with “A” “C” “G” and “T” as input x to make random
nucleotide sequences:

``` r
sample(x = c("A", "G", "C", "T"), size = 5, replace = TRUE )
```

    [1] "A" "T" "A" "G" "C"

Cool! We have a working snipet of code that does something useful! This
can serve as the “body” of our first `generate_dna()` function.

``` r
generate_dna <- function(len) { sample(x = c("A", "G", "C", "T"), size = len, replace = TRUE) }
```

``` r
generate_dna(6)
```

    [1] "G" "G" "T" "C" "T" "C"

> **Q2b.** Your second version should optionally be able to return
> either a multi-element vector of single character nucleotides (as
> before) or a single character string (not a vector of single letters
> but a singe vector of multiple letters). For example “AAGGCTG”. \[1
> pt\]

The functions ’paste()`,`paste0()`, and`if()\` might be useful here…

``` r
paste(c("A", "C", "A"), collapse = "")
```

    [1] "ACA"

``` r
flag <- FALSE 
if(flag) { 
  cat("Look at me! We are in here") 
} else {
    cat("Nooo!")
  }
```

    Nooo!

Let’s combine these two things into our new improved function:

``` r
generate_dna <-function(len, collapse=FALSE) { 
  #Multi-element nucleotide vector
  s <- sample(x = c("A", "G", "C", "T"), size = len, replace = TRUE)
  
  if(collapse) {
  # Make a single element vector 
s <- paste(s, collapse = "") 
   #cat("You picked true!")
  }
  return(s)
}
```

``` r
generate_dna(6, collapse=F)
```

    [1] "C" "C" "T" "T" "G" "C"

``` r
generate_dna(6, collapse=T)
```

    [1] "CGAATA"

``` r
generate_dna(6)
```

    [1] "A" "A" "G" "A" "G" "A"

> **Q2c.** Finally, create a final version of your function that prints
> out a FASTA format sequence with an id line indicating the sequence
> length.

``` r
len <- 90
paste(">length", len, sep="")
```

    [1] ">length90"

``` r
generate_dna <-function(len, fasta=FALSE) { 
  #Multi-element nucleotide vector
  s <- sample(x = c("A", "G", "C", "T"), size = len, replace = TRUE)
  
  if(fasta) {
  # Make a single element vector 
  s <- paste(s, collapse = "")
  
  ## Add a FASTA >id line
  id <- paste(">length", len, sep="")
  s <- paste(id, s, sep="\n")
   cat(s)
  }
  return(s)
} 
```

``` r
x <- generate_dna(10, fasta=T)
```

    >length10
    TGAACTGGTT

``` r
cat(x)
```

    >length10
    TGAACTGGTT

## A new genereate protein function

> **Q3.** Write a function `generate_protein()` that returns a random
> peptide/protein sequence of a length specified by the user. For
> example `generate_protein(6)` might return “WQRTAG”.

``` r
## From page 1 of lab-sheet
aa <- c("A", "R", "N", "D", "C", "E", "Q", "G", "H", "I", "L", "K", "M", "F", "P", "S",
"T", "W", "Y", "V")
```

``` r
generate_protein <- function(len, fasta=FALSE) {
  
  aa <- c("A", "R", "N", "D", "C", "E", "Q", "G", "H", "I", "L", "K", "M", "F", "P", "S",
"T", "W", "Y", "V")
  
#Multi-element amino-acid vector
  s <- sample(x = aa, size = len, replace = TRUE)
  
  if(fasta) {
  # Make a single element vector 
  s <- paste(s, collapse = "")
  
  ## Add a FASTA >id line
  id <- paste(">length", len, sep="")
  s <- paste(id, s, "\n", sep="\n")
   cat(s)
  }
  return(s)
} 
```

``` r
x <- generate_protein(6, fasta=TRUE)
```

    >length6
    QTCFIC

> **Q4.** Adapt and use your generate_protein() function to generate a
> series of random protein sequences ranging from 6 to 13 amino acids in
> length (one sequence per length). Take advantage of the base R
> function for() or sapply() so that you do not have to call
> generate_protein() eight times by hand.

``` r
x <- generate_protein(6, fasta=T)
```

    >length6
    RDWTKV

``` r
x <- generate_protein(7, fasta=T)
```

    >length7
    AVDYYCI

``` r
x <- generate_protein(8, fasta=T)
```

    >length8
    ALMQATQT

``` r
x <- generate_protein(9, fasta=T)
```

    >length9
    GRRLGADTC

``` r
x <- generate_protein(10, fasta=T)
```

    >length10
    LPTGVSNLLK

``` r
x <- generate_protein(11, fasta=T)
```

    >length11
    KRCIWPLNADQ

``` r
x <- generate_protein(12, fasta=T)
```

    >length12
    TGISMQGRLTCG

``` r
x <- generate_protein(13, fasta=T)
```

    >length13
    DCPITSHIVAVWV

We can do this with a `for()` loop: A loop iterates over each element of
a sequence and ececited a block of code for each open one:

``` r
for(i in 1:10) {
  cat(i, "\n")
}
```

    1 
    2 
    3 
    4 
    5 
    6 
    7 
    8 
    9 
    10 

``` r
for(len in 6:13) {
  #cat("length = ", len, "\n")
  x <- generate_protein(len, fasta=T)
}
```

    >length6
    TRNWQH

    >length7
    CTKGFVV

    >length8
    THNIFTIA

    >length9
    QVHCPAKMR

    >length10
    RQMGRNHNDM

    >length11
    WNCTWASQEEP

    >length12
    QHYVCIYVDKAH

    >length13
    NWSMNYLAADMMV

``` r
sapply(3:13, generate_protein, fasta=T)
```

    >length3
    TTD

    >length4
    FKHM

    >length5
    VAGLW

    >length6
    IHANSD

    >length7
    KAAMRRI

    >length8
    SQYAPFRI

    >length9
    LCHIMFNKA

    >length10
    NLRGEPCRHD

    >length11
    WNHSACNWSRA

    >length12
    SGKKDGPAHFMF

    >length13
    TEMNHMRCADGKD

     [1] ">length3\nTTD\n\n"            ">length4\nFKHM\n\n"          
     [3] ">length5\nVAGLW\n\n"          ">length6\nIHANSD\n\n"        
     [5] ">length7\nKAAMRRI\n\n"        ">length8\nSQYAPFRI\n\n"      
     [7] ">length9\nLCHIMFNKA\n\n"      ">length10\nNLRGEPCRHD\n\n"   
     [9] ">length11\nWNHSACNWSRA\n\n"   ">length12\nSGKKDGPAHFMF\n\n" 
    [11] ">length13\nTEMNHMRCADGKD\n\n"

## BLASTp search against nr - are our peptides “unique in nature?”

> **Q5.** Take your FASTA-formatted peptides from Q4 and run them as a
> single BLASTp search against the Non-redundant protein sequences (nr)
> database at https://blast.ncbi.nlm.nih.gov/. For this question do not
> restrict the organism (leave the Organism field blank so that the full
> nr database is searched).
>
> | Length | Best % Coverage | Best % Identity | Unique? (Y/N) |
> |--------|-----------------|-----------------|---------------|
> | 6      | 100             | 100             | N             |
> | 7      | 100             | 100             | N             |
> | 8      | 88              | 100             | Y             |
> | 9      | 78              | 100             | Y             |
> | 10     | 90              | 100             | Y             |
> | 11     | 73              | 100             | Y             |
> | 12     | 92              | 100             | Y             |
> | 13     | 85              | 100             | Y             |

> **Q5a.** At which sequence length do your randomly generated peptides
> start to look “unique in nature”(i.e. no 100% coverage + 100% identity
> hit)? \[1 pt\]

The randomly generated peptides start to look unique in nature at a
length of 8 amino acids, since they no longer have both 100% coverage
and 100% identity.

> **Q5b.** Speculate why very short random peptides are almost always
> found in nr, while longer ones typically are not. Your answer should
> refer both to the size of the sequence space (20𝐿 for a peptide of
> length 𝐿) and to the size of the known protein universe. \[1 pt\]

Short peptides have fewer possible amino acid combinations, making them
more likely to match sequences in the large database of know peptides.
As peptide length increases, the number of possible sequences increases
exponentially. Because there are many possible longer sequences compared
to the number of known proteins, longer random peptides are less likely
to match existing proteins.

> **Q6.** In 3–6 sentences total and using your Q5 data and the
> reasoning from Q5b, what do you think this minimum length is and why
> might it be a bad design choice for the immune system to present very
> short peptides? \[3 pt\]

Based on my Q5 results, I think the minimum peptide length is 8-9 amino
acids. My results show that peptides with 6-7 amino acids match existing
proteins, while longer peptides begin to appear unique. Presenting short
peptides would be a bad choice because they are more likely to match
many different proteins, including the body’s own proteins. Longer
peptides can help the immune system tell the difference between the
body’s own proteins and unkown proteins.
