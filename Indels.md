
Indel code is checked in to the `csw-indel` branch of `git@github.com:santa-dev/santa-sim.git`

There is a sample configuration file in `examples/indel_test.xml`

Configuration and specification of the indel model is Inspired by [Inelible](http://mbe.oxfordjournals.org/content/26/8/1879.abstract).

--
<small>Fletcher, W. and Yang, Z. 2009. INDELible: a flexible simulator of biological sequence evolution. Mol. Biol. and Evol. 2009 26(8):1879-1888</small>

# Introduction #

Many virus species rely upon RNA polymerases or reverse-transcriptases for
reproduction.  These error-prone enzymes are a frequent source of 
mutations during replication thayt can have a significant impact on viral evolution.
Errors introduced by  polymerases include substitutions, random insertions or
deletions, or stuttering and repeated motifs.  These are not
only a source of evolutionary diversity, but also a lethal constraint
on viral lineages.

`SANTA-sim` was written to model viral evolution diversified by
substitutions and constrained by a broad palette of fitness functions.
Insertions and deletions (indels) in viral genomes were not originally supported 
by `SANTA-sim` as doing so can be very difficult to simulate
efficiently.

We have added a protoype indel mutation model to `SANTA-sim` in order
to assess the impact on performance and to more closely mimic the
evolutionary behavior of retroviruses like HIV-1.

## Configuration ##

Indels are specified as part of the `<nucleotideMutator>` element in  `santa` config files.

```
<mutator>
    <nucleotideMutator>
        <indelmodel model="NB">0.4 1</indelmodel>
        <insertprob>2.5E-2</insertprob>
        <deleteprob>2.5E-2</deleteprob>
    </nucleotideMutator>
</mutator>
```

Indels are just another type of mutation, which along with
substitutions, are the source of variability at each simulated
replication of a parent genome.  For each reproductive event, multiple
base substitutions may occur but only a single insertion or deletion
is allowed.

The `model` attribute in the `<indelmodel>` element specifies the
distribution of indel lengths. Currently only a
(Negative-Binomial)[https://en.wikipedia.org/wiki/Negative_binomial_distribution]
distribution of indel lengths is supported, but additional length
distributions are planned. The  length distribution is
parameterized through values in the `<indelmodel>` element.  In the
example above, the Negative-Binomial distributions is supplied with
two parameters, `q=0.4` and `r=1`.

Like substitutions, the probability of insertion and deletion events
are configured as a rate per nucleotide per generation.  At
each reproduction of a parent genome, a single insertion or deletion
event might occur after substitution mutations, according to the
specified frequency and genome length.

`<insertprob>` and `<deleteprob>` are the rates per nucleotide of an insertion or deletion events.

To ensure that only zero or one indel occurs at each generation, a
single value sampled from an appropriately scaled uniform distribution
is used to decide between an insertion, deletion or no indel event,
according to the specified rates.  If an indel event occurs, the
position of that event is randomly selected from a unfirom
distribution of positions across the the genome.

These may be separately configured with the `<insertprob>` and
`<deleteprob>` rates, or they may both be set to the same values with
`<indelprob>`.


They default to 0 if not set.

## Impact on Fitness Constraints ##

A critical assumption of the `SANTA-sim` implementation is that viral
genomes never change length.  This nearly pervasive assumption
facilitates specification of fitness functions through coordinates on
founder genomes.  Fitness factors like `<purifyingFitness>` and
`<populationSizeDependentFitness>` apply fitness criteria over ranges
of gene-relative coordinates (nucleotide or amino acid).  Genes are
defined over genomic coordinates specified in `<feature>` elements,
always in nucleotides. In the absence of indels, genomic coordinates
never change, and a mapping from gene-relative fitness ranges to
genomic coordinates is static for the life of the simulation.

Indel events invalidate many of the assumptions about the static
genome coordinates.  Whenever an indel event changes a viral genome,
some or all of the `<feature>` coordinates may need to change.  The
challenge in adding indel support to SANTA-sim was defining and
implementing exactly how feature and fitness factors shift as indels
chance the underlying nucleotide sequence.

`<feature>` coordinates define gene boundaries.  
