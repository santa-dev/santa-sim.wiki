
Indel code is checked in to the `csw-indel` branch of `git@github.com:santa-dev/santa-sim.git`

There is a sample configuration file in `examples/indel_test.xml`

Configuration and specification of the indel model is Inspired by [Inelible](http://mbe.oxfordjournals.org/content/26/8/1879.abstract).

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

`<insertprob>` and `<deleteprob>` elements configure the probability
of an insertion or deletion event occurring per replication.  These may
be set to the same values with `<indelprob>`.  To ensure that only
zero or one indel occurs at each replication, a single value sampled
from an appropriately scaled uniform distribution is used to decide
between an insertion, deletion or no indel event, according to the
specified probabilities.  If an indel occurs, the position of that
event is unifomly sampled from positions across the the genome.  If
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

## Impact of Indels on Features ##

Indel mutations invalidate the assumption of a static genome length.  Clearly if nucleotides are being inserted or deleted in the genome, the features defined on that genome will have to shift or change size in response. The challenge in adding indel support to SANTA-sim was defining exactly how feature and fitness factors change as indels change the underlying nucleotide sequence.

Of critical importance is determining where an indel begins with respect to a feature.  If we picture the genome laid out left-to-right, insertions to the left of a feature will shift that feature to the right without affecting its size.  Similarly deletions that occur entirely to the left of feature will shift the feature to the left. For example, the example feature ``CDS`` is shifted to the right by this insertion,

![figures/insert-left.png](https://raw.githubusercontent.com/wiki/santa-dev/santa-sim/figures/insert-left.png)

Insertions that land in the middle of a feature will expand a feature
length without affecting its start position.  Deletions entirely within
a feature will shrink the feature without affecting its position.  It is possible for a feature to shrink to nothing, in which case it cannot be resurrected regardless of insertion events that may occur in the future.

![figures/insert-middle.png](https://raw.githubusercontent.com/wiki/santa-dev/santa-sim/figures/insert-middle.png)


Insertions immediately to the left or right of a feature do not extend the feature and can only shift the feature on one direction or another.

<!-- CSW: Overlapping deletions? I thought we only had one per generation. -->

Deletions overlapping the start or end of a feature are more complicated as they can simultaneously affect a feature's size and position, as in this example.

![figures/delete-left.png](https://raw.githubusercontent.com/wiki/santa-dev/santa-sim/figures/delete-left.png)

Some features consist of multiple fragments, e.g.
```
        <feature>
            <name>Example</name>
            <coordinates>10-35,100-150</coordinates>
        </feature>
```

The rules for adjusting features apply to each individual fragment as well.

## Impact on Factors ##

As described above, factors are regions defined on features over which fitness scoring functions are applied.   

For example, the following configuration defines a factor that applies a purifying selection fitness function over a region of the `CDS` feature from the first nucleotide to the ninth.   The `<sites>` coordinates are inclusive 1-based nucleotide positions relative to the start of the feature.

```
<fitnessFunction>
    <purifyingFitness>
        <feature>CDS</feature>
        <sites>1-9</sites>
        <rank>
            <order>observed</order>
            <probableSet>2</probableSet>
            <breakTies>random</breakTies>
        </rank>
        <fitness>
            <lowFitness>0.1</lowFitness>
            <minimumFitness>0.1</minimumFitness>
        </fitness>
    </purifyingFitness>
</fitnessFunction>
```

Factor coordinates are not affected by indels.  They are defined by feature-relative coordinates and do not need to change as long as the underlying feature coordinates are adjusted.  For example, the highlighted region in the figure below shows how factor coordinates respond as the underlying feature is affected by indels.  At all times the factor is defined as beginning at the third position in the feature and ending at the sixth.  Although the underlying features shifts and changes size, the factor does not.

![Factors are unaffected by indels](https://raw.githubusercontent.com/wiki/santa-dev/santa-sim/figures/factor-indel.png)

Indels may cause a feature to shrink such that factors fall outside the boundaries of that feature.  Fitness functions are not defined on sites outside the boundaries of their underlying feature, and such sites will be silently ignored.  If the feature grows again to encompass the factor, those sites will again be well-defined.

## Changes in Fitness values ##

For each insertion, deletion or substitution on a  genome, there is a corresponding change in fitness.   `SANTA-sim` tracks fitness changes on a per-site basis.  That is, a substitution at a site will cause a record to be created that notes the position, the previous base at the site, an the new base at the site.  In this way the fitness score for that genome can be quickly updated without reevaluating fitness across the entire genome.  Substitutions are relatively straight-forward to implement in this scheme, but indels again present challenges for this fitness model.

A primary challenge is that indels can have fitness repercussions across multiple sites at once, even beyond the boundaries of the indel itself.    In the figure below, two factors are represented by the yellow and red highlighted regions.  After a deletion, the feature shrinks and the content in the region bounded by the red factor changes.  Thus a region seemingly disconnected from the indel event requires a change in fitness score.

![Fitness changes beyond indel](https://raw.githubusercontent.com/wiki/santa-dev/santa-sim/figures/factor-fitness.png)

Perhaps the simplest way to handle updates to the fitness scores after an indel event is to re-evaluate the fitness score across the entire genome.<!--se_discussion_list:{"69ZrLcpPcIjkn1vzW0NDF5Bc":{"selectionStart":6461,"selectionEnd":6539,"commentList":[{"author":"csw","content":"Sorry, I means deletions overlapping a feature, an opposed to being entirely contained within the feature."}],"discussionIndex":"69ZrLcpPcIjkn1vzW0NDF5Bc"}}-->