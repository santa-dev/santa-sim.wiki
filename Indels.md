
Indel code is checked in to the `csw-indel` branch of `git@github.com:santa-dev/santa-sim.git`

There is a sample configuration file in `examples/indel_test.xml`

Configuration and specification of the indel model is Inspired by [Indelible](http://mbe.oxfordjournals.org/content/26/8/1879.abstract).

--
<small>Fletcher, W. and Yang, Z. 2009. INDELible: a flexible simulator of biological sequence evolution. Mol. Biol. and Evol. 2009 26(8):1879-1888</small>

# Introduction #

Many virus species rely upon RNA polymerases or reverse-transcriptases for
reproduction.  These error-prone enzymes are a frequent source of
mutations during replication that can have a significant impact on viral evolution.
Errors introduced by polymerases include substitutions, random insertions or
deletions, or stuttering and repeated motifs.  These are not
only a source of evolutionary diversity, but also can produce non-functional
virions.

`SANTA-sim` was written to model viral evolution diversified by
substitutions and constrained by a broad palette of fitness functions.
Insertions and deletions (indels) in viral genomes were not originally supported
by `SANTA-sim` as doing so can be very difficult to simulate
efficiently.

We have added a prototype indel mutation model to `SANTA-sim` in order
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

`<insertprob>` and `<deleteprob>` elements configure the probability
of an insertion or deletion event occurring per replication.  These may
be set to the same values with `<indelprob>`.  To ensure that only
zero or one indel occurs at each replication, a single value sampled
from an appropriately scaled uniform distribution is used to decide
between an insertion, deletion or no indel event, according to the
specified probabilities.  If an indel occurs, the position of that
event is uniformly sampled from positions across the the genome.  If
unspecified, these probabilities default to zero.

The `model` attribute in the `<indelmodel>` element specifies the
distribution of indel lengths. Currently only a
(Negative-Binomial)[https://en.wikipedia.org/wiki/Negative_binomial_distribution]
distribution of indel lengths is supported, but additional length
distributions are planned. The length distribution is parameterized
through values in the `<indelmodel>` element.  In the example above,
the Negative-Binomial distributions is supplied with two parameters,
`q=0.4` and `r=1`.


## Fitness Constraints ##

In the nomenclature of SANTA config files, `<feature>` elements are
define regions of a genome roughly corresponding to a gene.  Features,
along with factors, anchor fitness functions to specific ragions of
the genome.  When the only mutations are substitutions, features never
move and once defined on founder genomes, are also valid on all
descendants.

Fitness factors define sub-regions of features over which specific scoring
functions are applied to assess the viability of each new genome.
Examples of fitness factors are `<purifyingFitness>`,
 `<empiricalFitness>`,  and
`<populationSizeDependentFitness>`.  Factors are defined with
feature-relative coordinates in units of nucleotides or amino acids.
(The alphabet is actually specified are part of the feature `<type>` definition.)

Shown below is an example of some feature definitions and factor
definitions.

```
    <genome>
        <feature>
            <name>PR</name>
            <type>aminoAcid</type>
            <coordinates>27-116</coordinates>
        </feature>
        <feature>
            <name>CDS</name>
            <type>aminoAcid</type>
            <coordinates>1-609</coordinates>
        </feature>
    </genome>

    <fitnessFunction>
        <purifyingFitness>
            <feature>CDS</feature>
            <sites>1-203</sites>
            <fitness>
                <lowFitness>0.9</lowFitness>
                <minimumFitness>0.1</minimumFitness>
            </fitness>
        </purifyingFitness>
        <populationSizeDependentFitness>
            <feature>PR</feature>
            <sites>1-30</sites>
            <declineRate>0.005</declineRate>
            <maxPopulationSize>50000</maxPopulationSize>
        </populationSizeDependentFitness>
    </fitnessFunction>

```

## Impact on Features ##

Indel mutations invalidate the assumption of a static genome length,
necessitating active maintenance of feature coordinates.  Clearly if
nucleotides are being inserted or deleted in the genome, the features
defined on that genome will have to shift or change size in response.
The challenge in adding indel support to SANTA-sim was defining
exactly how feature and fitness factors change as indels change the
underlying nucleotide sequence.

Of critical importance is determining where an indel begins with
respect to a feature.  If we picture the genome laid out
left-to-right, insertions to the left of a feature will shift that
feature to the right without affecting its size.  Similarly deletions
that occur entirely to the left of feature will
shift the feature to the left. For example, with our example feature
"CDS",

![figures/insert-left.png](figures/insert-left.png)

Insertions that land in the middle of a feature will expand a feature
length without affecting its start position.  Deletions entirely within
a feature will shrink the feature without affecting its position.

![figures/insert-middle.png](figures/insert-middle.png)

Insertions immediately to the left or right of a feature do not extend
the feature.

<!-- CSW: Overlapping deletions? I thought we only had one per generation. -->

Overlapping deletions are more complicated as they can simultaneously affect a feature's size and
position, as in this example.

![figures/delete-left.png](figures/delete-left.png)

Some features consist of multiple fragments, e.g.
```
<feature>
   <name>Example</name>
   <coordinates>10-35,100-150</coordinates>
</feature>
```

The rules for adjusting features apply equally to each
individual fragment as well.

## Impact on Factors ##

As described above, factors are feature-specific
regions over which fitness functions are applied.  For example, site-specific factors like `<purifyingFitness>`
or `<empiricalFitness>` will lethally penalize genomes that have STOP
codons within their defined regions.  Factors defined on amino-acid
features are presumed to start "in-frame".

```
    <genome>
        <length>63</length>
        <sequences>
		GAGTAGTAG**AATCTATGAATAAAGAATTAA**AGAAAATTATAGGACAGGTAAGAGATCAGGCTG
        </sequences>
        <feature>
            <name>PR</name>
            <type>aminoAcid</type>
            <coordinates>10-30</coordinates>
        </feature>
    </genome>
    <fitnessFunction>
        <purifyingFitness>
            <feature>CDS</feature>
            <sites>1-2</sites>
            <rank>
                <order>chemical</order>
                <breakTies>random</breakTies>
            </rank>
            <fitness>
                <lowFitness>0.9</lowFitness>
                <minimumFitness>0.1</minimumFitness>
            </fitness>
        </purifyingFitness>
    </fitnessFunction>

```

Unlike features, the position of a fitness factor is not affected by
insertions or deletions, since the coordinates are relative to the
start of the the feature.  For example, a factor defined over the
first two amino acids of a feature will still constrain the first two
amino acids, even if the feature is shrunk or shifted.

If a feature shrinks so much that factors extend beyond the feature, those
sites will have a neutral impact on fitness.

- provide simple example of a factor definition.
- show that indels do not affect factors with a diagram.
- what happens to factors defined over portions of features that
  no longer exist?

- what about corner cases?  When happens if an indel removes the last
  elements of a feature?
