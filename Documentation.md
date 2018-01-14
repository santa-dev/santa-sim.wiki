# Build instructions

In case you prefer to build the software from the source code rather than using the provided executable jar file (inside the 'dist' folder), follow these instructions please.

Quick version:
* [Install Java 8](#install-java-8)
* [Install Ant](#install-ant)
* [Download the SANTA source](#clone-the-source-repository-from-github)
* [Build the SANTA source](#building-santa)
* [Start running simulations!](#invocation)

## Install Java 8

You must have Java 8 installed in order to build or run
SANTA. On Linux, you can install the latest [JRE 8 from Oracle](https://www.java.com/en/download/help/linux_x64_install.xml) or the
latest [OpenJDK](http://openjdk.java.net/install/).  Under MacOS you can install the official [JRE 8 from Oracle](https://www.java.com/en/download/help/mac_install.xml), but I would recommend installing Java through
[Homebrew](http://brew.sh/).  We have not tested SANTA on Windows recently, but it
should work.  Start by installing the latest [JRE 8 for Windows from Oracle](https://www.java.com/en/download/help/windows_manual_download.xml).

## Install Ant

You will also need to install Apache Ant 1.8 or later to build SANTA.
If you do not have ant on your machine you should follow the
instructions at:

http://ant.apache.org/manual/install.html

## Clone the source repository from Github.

On the command line, enter:
```
git clone --depth 1 https://github.com/santa-dev/santa-sim.git
```

## Building SANTA

When building for the first time, you'll need to have an internet connection, because additional files need to be downloaded.

Change to the directory where you cloned SANTA, and type:

```
ant dist
```

A directory called dist will be created which contains the file `santa.jar`

# Invocation #

The `samples/` directory holds various santa configuration files that
can be used to test your build. A minimal configuration is in the file `examples/small.xml`

## Windows platforms ##

The simplest way to run a simulation configured in `config.xml` is to
invoke the following command from the DOS prompt, from within the
directory where your config.xml file is located:

```
java -jar c:\path\to\santa.jar config.xml
```

Replace `c:\path\to\santa.jar` with the path where you built the santa.jar file.

In some cases it may be necessary to configure the JVM to use more memory:

```
java -Xmx512M -jar c:\path\to\santa.jar config.xml
```

## UNIX, MacOS X, or Linux ##

Change directory to where your config.xml file is located, and invoke using:

```
$ java -jar /path/to/santa.jar config.xml
```

Replace `/path/to/santa.jar` with the path where you extracted the santa.jar file.

In some cases it may be necessary to configure the JVM to use more memory:

```
$ java -Xmx512M -jar /path/to/santa.jar config.xml
```

## Command-line options ##

You can bind values to parameters used in your config file. For
example to bind the value '10000' to parameter 'generations', and
'0.1' to parameter 'selection' use:

```
java -jar .../santa.jar -generations=10000 -selection=0.1 config.xml
```

# Configuration XML File #

All properties of a simulation, including definition of the initial
population, fitness functions, replication and mutation operators, and
sampling information, is defined a single XML file. Examples of such simulation configuration files could be found in the 'examples' folder of the project.

## Overall format ##

The overall format of a configuration file is like this:

```
<santa xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:noNamespaceSchemaLocation="santa.xsd">

    <!-- How many times should the simulation be run ?
         Optional (default = 1) -->
    <replicates>100</replicates>

    <simulation>
        <!-- Description of the genome: properties, example sequences, and features -->
        <genome>
            ...
        </genome>

        <!-- Definition of the initial population -->
        <population>
            ...
        </population>

        <!-- Description of the (default) fitness function -->
        <fitnessFunction>
            ...
        </fitnessFunction>

        <!-- Description of the (default) replicator -->
        <replicator>
            ...
        </replicator>

        <!-- Description of the (default) mutator -->
        <mutator>
            ...
        </mutator>

        <!-- Definition of a first epoch -->
        <epoch>
            <!-- A name for the epoch (used only to display simulator progress) -->
            <name>epoch 1</name>

            <!-- Duration of the epoch in number of generations -->
            <generations>1000</generations>

            <!-- Optionally, override the default fitness function, replicator, or mutator -->
            <fitnessFunction>
                 ...
            </fitnessFunction>

            <replicator>
                 ...
            </replicator>

            <mutator>
                 ...
            </mutator>
        </epoch>

        <!-- Optionally, additional epochs... -->
        <epoch>
            ...
        </epoch>

        <!-- Define when and how information must be sampled from the simulation -->
        <samplingSchedule>
            ...
        </samplingSchedule>
    </simulation>
</santa>
```

## Genome description: `<genome>`  ##

The genome description specifies the length and organization of the
genome in different features. A feature corresponds to an open reading
frame, and specifies either a nucleotide or translated amino acid
sequence.

The organization of the genome in features allows for later definition of modes of selection that act on different parts of the genome.

In addition, a single sequence or sequence alignment must be specified in the genome definition to seed the initial population (if configured so in the `<population>` definition), or to configure a purifying selection to reflect observed states (if configured so in a `<purifyingFitness>` definition).

An example of a genome definition:

```
<genome>
    <length>21</length>

    <!-- protein from a forward ORF that spans the entire genome -->
    <feature>
       <name>ABC protein</name>
       <type>aminoAcid</type>
       <coordinates>1-21</coordinates>
    </feature>

    <!-- protein from a backward ORF spanning sites 11 to 19 -->
    <feature>
       <name>DE protein</name>
       <type>aminoAcid</type>
       <coordinates>19-11</coordinates>
    </feature>

    <sequences>
>seq1
CCTCAGGTCACTCTTTGGCAAC
>seq2
CCTCGGGTCACTCCTTGGCGAC
    </sequences>
</genome>
```

### Genome length: `<length>` ###

The genome length, as a number of nucleotides.

### Genome feature: `<feature>` ###

A genome feature has three properties:
  * `<name>`
A unique feature name.

  * `<type>`
 Must be 'nucleotide' or 'aminoAcid'. This is used to define if a
fitness factor acts on nucleotides or amino acids. Note that for
aminoAcid, the length of the feature needs to be a multiple of 3.
'aminoAcid' features implicitly get a fitness criteria that assigns
`-infinity` to any stop codon (TAA, TAG, or TGA) generated by a
mutation, regardless of any other fitness criteria that is defined.

  * `<coordinates>`
Defines how the feature is created from nucleotides in the genome. The format is a comma-separated list of fragments. Each fragment is defined by a single nucleotide site, or a range (begin-end). A range where begin is larger than end is read in the opposite direction.

By default, a nucleotide feature _genome_ is created, which represents
the entire genome.

### Sequence or sequence alignment: `<sequences>` ###

One or multiple full-genome sequences may be given, either in FASTA or
_plain_ format. In the plain format, sequences are separated by a
new-line.

## Initial population: `<population>` ##

The initial population is described by a population size and a way to
create its genomes. Note that currently, the population size is kept
constant throughout the entire simulation.

An example of a population definition:
```
<population>
    <populationSize>10000</populationSize>
    <inoculum>all</inoculum>
</population>
```

### Population size: `<populationSize>` ###

The number of individuals in the population. Simulation speed is
roughly _N_ log _N_ for a population size of _N_. **TODO: check this!**

### Inoculum: `<inoculum>` ###

Defines how the genomes for all individuals in the initial population
are initialized. The

`<inoculum>`

 definition is optional and 'none' is
the default value.

Possible values are:

  * **none**: initialize the genome of all individuals to a default nucleotide sequence which is poly-adenine ('AAA...')

  * **all**: initialize the genome of each individual by sampling, with replacement, from all sequences provided in the `<sequences>` within the `<genome>` description.

  * **consensus**: initialize the genome of all individuals to the consensus sequence for the sequences provided in the `<sequences>` within the `<genome>` description.

  * **random**: initialize the genome of all individuals to the same sequence, randomly chosen from the sequences provided in the `<sequences>` within the `<genome>` description.

## Fitness function: `<fitnessFunction>` ##

This defines a fitness function. The fitness function is provided as
one or more factors, each acting on certain genomic nucleotide or
amino acid features, which are multiplied to compute the fitness for a
single individual.

An empty

`<fitnessFunction>`

 definition corresponds to a neutral fitness
function: the fitness of all individuals is the same, regardless of
their genome sequence.

<!-- CSW: these are contiguous sites, right? -->
Each factor applies to a selection of sites within a single genome feature.

An example of a fitness function block (with two factors):

```
<fitnessFunction>

    <!-- purifying fitness on all amino acids in ABC protein, except for the 4th -->
    <purifyingFitness>
        <feature>ABC protein</feature>
        <sites>1-3,5-7</sites>
        <rank>
       	    <order>observed</order>
            <breakTies>random</breakTies>
        </rank>
        <fitness>
	    <lowFitness>0.5</lowFitness>
            <minimumFitness>0.1</minimumFitness>
        </fitness>
    </purifyingFitness>

    <!-- age dependent fitness on alleles corresponding to the entire DE protein -->
    <ageDependentFitness>
	<feature>DE protein</feature>
	<declineRate>0.005</declineRate>
    </ageDependentFitness>

</fitnessFunction>
```

### Feature and sites ###

Each factor is applied to a selection of sites in a genome feature. By
default, this feature is the _genome_ feature (nucleotides of the
entire genome), and the sites are all sites in the feature.

This may be overridden by:

  * `<feature>`
: the name of one of the defined features in the `<genome>` description. If omitted, _genome_ is assumed.

  * `<sites>`
: A comma separated list of single sites or site ranges within the feature. Note that if the feature is an amino acid feature, this refers to amino acid sites, while if the feature is a nucleotide feature, this refers to nucleotide sites.

### Fitness factors ###

There are seven pre-defined fitness factors that may be combined to
form a fitness function:

| element                                                                                                          | description                                                                                     |
|:-----------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------|
| [`<neutralFitness>`]()                                                                                           | the fitness of all individuals is the same, regardless of their genome sequence.                |
| [`<purifyingFitness>`](#purifying-fitness-function-purifyingfitness)                                             | per-sites fitness is determined from list of ranked states, with some states considered lethal. |
| [`<frequencyDependentFitness>`](#frequency-dependent-fitness-function-frequencydependentfitness)                 | fitness is a function of allele abundance                                                       |
| [`<ageDependentFitness>`](#age-dependent-fitness-function-agedependentfitness)                                   | fitness is a function of allele age                                                             |
| [`<exposureDependentFitness>`](#exposure-dependent-fitness-function-exposuredependentfitness)                    | fitness is a function of the integral of the abundance over time                                          |
| [`<empiricalFitness>`](#empirical-fitness-function-empiricalfitness)                                             | per-site fitness determined by static values assigned to each state                             |
| [`<populationSizeDependentFitness>`](#population-size-dependent-fitness-function-populationsizedependentfitness) | fitness is a function of population size                                                 |

### Neutral fitness function: `<neutralFitness>` ###

This element is included for completeness, although it is not strictly
necessary to explicitly identify sites subject to neutral fitness. The
Neutral fitness is the default factor applied to any part of a feature
that is otherwise not captured by another fitness factor.  Under
Neutral fitness, all individuals have the same fitness, regardless of
their genome sequence.


### Empirical fitness function: `<empiricalFitness>` ###

This fitness function defines the fitness for each state, and acts on each site individually.

All that is needed to define an empirical fitness function is a list
of fitness values for each of the possible states (20 for an amino
acid feature, 4 for a nucleotide feature).   When working with an
amino acid feature, a stop codon (TAA, TAG, or TGA) always has
a fitness of -infinity.

An example of an empirical fitness function:

```
<empiricalFitness>
    <feature>ABC protein</feature>
    <sites>4</sites>

    <!-- assign fitness 1 to K, 0.85 to N, and 0.01 to all other amino acids -->
    <values>
      0.01 <!-- A -->
      0.01 <!-- C -->
      0.01 <!-- D -->
      0.01 <!-- E -->
      0.01 <!-- F-->
      0.01 <!-- G -->
      0.01 <!-- H -->
      0.01 <!-- I -->
      1    <!-- K -->
      0.01 <!-- L -->
      0.01 <!-- M -->
      0.85 <!-- N -->
      0.01 <!-- P -->
      0.01 <!-- Q -->
      0.01 <!-- R -->
      0.01 <!-- S -->
      0.01 <!-- T -->
      0.01 <!-- V -->
      0.01 <!-- W -->
      0.01 <!-- Y -->
    </values>
</empiricalFitness>
```

To define an empirical fitness function, you need to define:

  * `<values>`
: A list of fitness values (4 for a nucleotide feature or 20 for an amino acid feature), separated by white-space (space or new-lines), which corresponds to the states in alphabetical order.

### Purifying fitness function: `<purifyingFitness>` ###

A Purifying fitness function assigns fitness values to ordered states according to a piecewise linear model.
For each site, the possible states (4 nucleotides or 20
amino acids) are ordered according to a `<rank>` definition and each state
is assigned a fitness value according to a `<fitness>` definition.
Fitness values range between 0
and 1, where '1' corresponds to the most fit state, and '0' to a
lethal state. 

```
<purifyingFitness>
    <feature>ABC protein</feature>
    <sites>1-3,5-7</sites>
    <rank>
        <order>chemical</order>
        <breakTies>ordered</breakTies>
		<probableSet>12</probableSet>
    </rank>
    <fitness>
	    <lowFitness>0.5</lowFitness>
        <minimumFitness>0.1</minimumFitness>
    </fitness>
</purifyingFitness>
```


Optionally,  a `<fluctuate>` block may define a process which, at
random time points, makes another state the most fit. In this way, the
purifying fitness function may be used to cause a non-stationary
positive selection.


#### Ranking states from most fit to most deleterious: `<rank>` ####

The `<rank>` block specifies how the possible states at each site
are ordered, from most fit to most deleterious, and defines a set of
_probable_ states.

  * `<order>`
: how the states should be ordered. Possible values are:
    * **observed**: states are ordered by their frequency in the `<sequences>` alignment defined in the `<genome>` description, by decreasing frequency.
    * **chemical**: amino acids are ordered so that the amino acids in the set with chemical properties similar to the most frequent amino acid in the `<sequences>` alignment defined in the `<genome>` description, are ranked before the other states. The sets (in no particular order, and separated by |) are: AVIL|F|CM|G|ST|W|Y|P|DE|NQ|HKR.
    * **hydropathy**: idem but using a partition based on hydropathy: IVLFCMAW|GTSYPH|DEKNQR.
    * **volume**: idem but using a partition based on volume: GAS|CDPNT|EVQH|MILKR|FYW
    * A custom partition of the states, which is defined by listing them separated by '|' (like the partitions defined above).
    * A custom order of _probable_ states, which is defined by listing the _probable_ states from most fit to least fit. (e.g. `QDNTP`)

  * `<breakTies>`
: configure whether ties should be broken randomly ('random') or should the state order be used ('ordered') when two states would be given the same rank.

  * `<probableSet>`
  : integer index into the ordered list of possible states or state classes at which the piece-wise linear model defined by `<lowFitness>` and `<minimumFitness>` changes value.
  States prior to the cutoff are assigned linearly decreasing fitness values from `1` to `<lowFitness>`;  beyond the cutoff states are assigned a fitness value of `<minimumFitness>`.

  Unless the number of probable states are overridden here, it is defined, for each site, based on the order used:
  when order is _observed_, only the states with non-zero frequency are _probable_;
  when order is based on a partition, only those states in the set with the most frequent state are _probable_.

#### Assigning fitness values to states: `<fitness>` ####

Fitness values are assigned to the ranked states, either by specifying
a list of fitness values (with `<values>`) or based on a piecewise
linear model (with `<lowFitness>` and `<minimumFitness>`):

  * `<values>`
: A decreasing list of relative fitness values (4 for a nucleotide feature or 20 for an amino acid feature), all between 0 and 1, separated by white-space (space or new-lines). The most fit should be assigned a value of 1.

  * `<lowFitness>` _and_ `<minimumFitness>`
: Defines a piece wise linear model as in the figure above.

The piecewise linear model has three partitions:  the highest ranked state is always assigned a fitness value of `1`.
Subsequent states are assigned fitness values that decay linearly from `1` to `<lowFitness>`.
The number of states in the linear decay region is determined by  `<probableSet>`, which may be set explicitly or will be a assigned a default value.
States ranked below `<probableSet>` will be assigned a minimum fitness value usually reflecting that those states are completely lethal.

The figure below illustrates assignment of fitness values to the 20 amino acids according to the configuration in the sample block above.
In this example, `<probableSet>` is used to demarcate low-ranked states which get a minimum fitness value, reflecting low-probability but not lethality.

![](figures/purifying_fitness.png)
![](figures/purifying_fitness_graph.png)

#### Creating a non-stationary positive selection: `<fluctuate>` ####

A purifying fitness function can be transformed into a non-stationary
positive selection, by making, at random times, another state the most
fit state (i.e. the state with fitness '1'). This process is
controlled by two parameters:

  * `<rate>`
: The rate of a Bernouilli process, which is the probability to fluctuate, per site, per generation.

  * `<fitnessLimit>`
: Only consider states with at least this fitness to become the new fittest state (default value is 0, allowing any state to become the new fittest state).

### Frequency dependent fitness function: `<frequencyDependentFitness>` ###

This fitness function (as well as the age and exposure dependent
fitness functions), considers unique _alleles_ formed by the selected
feature sites. Individuals have a same allele if they have exactly the
same nucleotide or amino acid sequence at the selected sites.

The frequency dependent fitness function assigns a fitness to an
individual based on the frequency of the allele in the population, and
assigns a lower fitness to alleles that occur more frequently, using
the formula: _fitness_ = 1 - _p_ _<sup>shape</sup>_, where _p_ is the frequency
(between 0 and 1) of the allele in the population, and _shape_ a
parameter that controls how severe more frequent alleles are punished
in terms of fitness.

An example of a frequency dependent fitness function:

```
<frequencyDependentFitness>
    <feature>DE protein</feature>
    <shape>0.5</shape>
</frequencyDependentFitness>
```

The fitness function is controlled by a single parameter:

  * `<shape>`
: a positive number affecting the shape of the fitness curve; higher
shape values result in curves that penalize frequent alleles more severely: e.g. 0.5 for square root function, 1 for linear, 2 for quadratic, ...

![](figures/frequency_dependent_fitness.png)

### Age dependent fitness function: `<ageDependentFitness>` ###

This fitness function (as well as the frequency and exposure dependent
fitness functions), considers unique _alleles_ formed by the selected
feature sites. Individuals have a same allele if they have exactly the
same nucleotide or amino acid sequence at the selected sites.

The age dependent fitness function assigns a fitness to an
individual based on the age of the allele in the population (since it
last appeared), and assigns a lower fitness to alleles that have been
continuously present in the population for a longer time, using the
formula: f = _e_ _<sup>-declineRate a</sup>_, where _a_ is the age (in number
of generations) of the allele in the population, and _declineRate_ a
parameter that controls how severe older alleles are punished in terms
of fitness.

An example of an age dependent fitness function:

```
<ageDependentFitness>
    <feature>DE protein</feature>
    <declineRate>0.005</declineRate>
</ageDependentFitness>
```

The fitness function is controlled by a single parameter:

  * `<declineRate>`
: a positive number indicating how severe older alleles are punished in terms of fitness.

![](figures/age_dependent_fitness_2.png)

### Exposure dependent fitness function: `<exposureDependentFitness>` ###

This fitness function (as well as the frequency and age dependent
fitness functions), considers unique _alleles_ formed by the selected
feature sites. Individuals have a same allele if they have exactly the
same nucleotide or amino acid sequence at the selected sites.

The exposure dependent fitness function assigns a fitness to an
individual based on how much the allele has been exposed in the
population (since it last appeared), and assigns a lower fitness to
alleles that have been present for a longer time in a higher
prevalence in the population for a longer time, using the formula: f =
_e_ _<sup>-penalty E</sup>_, where _E_ is the integrated prevalence of the
allele over time since its last appearance, and _penalty_ a parameter
that controls how severe past exposure is punished in terms of
fitness.

In this way, the exposure dependent fitness function is like the age
dependent fitness function, but takes into account the prevalence
rather then the mere presence of the allele.

An example of an exposure dependent fitness function:

```
<exposureDependentFitness>
    <feature>DE protein</feature>
    <penalty>0.01</penalty>
</exposureDependentFitness>
```

The fitness function is controlled by a single parameter:

  * `<penalty>`
: a positive number indicating how severe more exposed alleles are punished in terms of fitness.

**TODO: show figure relating exposure to fitness for different values of the penalty parameter.**

### Population size dependent fitness function: `<populationSizeDependentFitness>` ###

Fitness of a region is dependent on population
size as a function of a [generalized logistic
function](http://en.wikipedia.org/wiki/Generalised_logistic_function)
parameterized by the average fitness in the previous generation, the
decline rate, and the maximum population size.

![](http://upload.wikimedia.org/wikipedia/commons/thumb/5/54/Generalized_logistic_function_A0_K1_B1.5_Q0.5_%CE%BD0.5_M0.5.png/220px-Generalized_logistic_function_A0_K1_B1.5_Q0.5_%CE%BD0.5_M0.5.png)
![](figures/pop_size_fitness_eqn.png)

  * `<declineRate>`
: a positive number indicating how previous fitness value is
discounted.

  * `<maxPopulationSize>`
: a positive integer indicating where the sigmoid function flattens at
the top end.

An example of a population size dependent fitness factor.
```
<populationSizeDependentFitness>
	<feature>PR</feature>
	<sites>1-30</sites>
	<declineRate>0.005</declineRate>
	<maxPopulationSize>50000</maxPopulationSize>
</populationSizeDependentFitness>
```

## The replication operator: `<replicator>` ##

The replicator defines how a child genome is created given one or more
parent genomes.

Two different replication operators are available. A clonal replicator
copies the genome from a single parent. A recombinant replicator
considers that occasionally a child genome is derived from two
parents, where the child genome sequence is created by copying the
genome of one or the other parent, switching between these two genomes
at random sites. In both cases, occasional mistakes during the copying
are modelled by the mutation operator

`<mutator>`

.

### Clonal replication: `<clonalReplicator>` ###

The clonal replicator simply copies the genome of a single parent. It
has no parameters that need to be defined.

An example of a clonal replicator:

```
<replicator>
    <clonalReplicator />
</replicator>
```

### Recombinant replication: `<recombinantReplicator>` ###

The recombinant replicator considers that occasionally a child genome
is derived from two parents, where the child genome sequence is
created by copying the genome of one or the other parent, switching
between these two genomes at random sites.

The operator is configured using two parameters. The first parameter
(`<dualInfectionProbability>`) defines the probability that
recombination takes place, and its name is based on the replication
model of HIV where recombination can only occur when a single cell was
infected simultaneously by two different virions, in this way
packaging two different genomes in a single virion. The second
parameter (`<recombinationProbability>`) defines the probability (per
nucleotide site) that recombination occurs, switching between these
two template genomes.

An example of a recombinant replicator:

```
<replicator>
    <recombinantReplicator>
        <dualInfectionProbability>0.05</dualInfectionProbability>
	<recombinationProbability>0.001</recombinationProbability>
    </recombinantReplicator>
</replicator>
```

The parameters are:

  * `<dualInfectionProbability>`
: the probability that a child genome should be derived from two parent genomes, using the recombination process, instead of being derived from a single parent genome using clonal replication.

  * `<recombinationProbability>`
: the probability per site that a recombination event happens while copying the genome.

## The mutation operator: `<mutator>` ##

The mutation operator describes the probability that mistakes are made
while creating a new genome.

### The nucleotide mutation operator: `<nucleotideMutator>` ###

The nucleotide mutation operator describes the mutation process as a
Poisson process that acts on individual sites. A mutation bias may be
specified either by specifying a bias for transitions versus
transversions, or by specifying the relative rate for all 12 possible
mutations.

An example of a nucleotide mutation operator:

```
<mutator>
    <nucleotideMutator>
        <mutationRate>1.0E-4</mutationRate>
        <transitionBias>2.0</transitionBias>
    </nucleotideMutator>
</mutator>
```

The parameters are:

  * `<mutationRate>`
: the probability for a mutation to occur (per site and per generation)

  * `<transitionBias>`
: a relative preference for transitions versus transversions

  * `<rates>`
: instead of specifying a transition bias, you can provide a white-space separated list of all 12 relative rates: A->C A->G A->T C->A C->G C->T G->A G->C G->T T->A T->C T->G

## A simulation epoch: `<epoch>` ##

A simulation consists of one or more epochs, which are simulated
sequentially, and which allow the population to experience
consecutively different selection environments, or have different
replication properties.

An epoch has a fixed duration (in number of generations), and
inherits, unless overriden, the default fitness function and
replication and mutation operators.

Example of an epoch:

```
<epoch>
    <name>Epoch with age dependent fitness function</name>
    <generations>1000</generations>

    <!-- override the default fitness function -->
    <fitnessFunction>
        <ageDependentFitness>
            <feature>DE protein</feature>
            <declineRate>0.005</declineRate>
        </ageDependentFitness>
    </fitnessFunction>
</epoch>
```

Specific properties of an epoch are:

  * `<name>`
: an epoch name (useful for tracking simulation progress)

  * `<generations>`
: the duration of the epoch in number of generations

## Getting simulation results: `<samplingSchedule>` ##

The sampling schedule lists one or more _samplers_, which each extract
a particular type of information from the simulation, and dumps it to
a file.

An example of a sampling schedule which defines three samplers:
```
<samplingSchedule>

    <!-- Sample 100 sequences from the population, every 1000 generations,
         in NEXUS format. -->
    <sampler>
        <atFrequency>1000</atFrequency>
        <fileName>alignment_%r.nex</fileName>
        <alignment>
            <sampleSize>100</sampleSize>
            <format>NEXUS</format>
            <label>seq_%g_%s</label>
        </alignment>
    </sampler>

    <!-- Sample the frequency of all 20 states at two amino acid sites,
         every 1000 generations. -->
    <sampler>
        <atFrequency>1000</atFrequency>
        <fileName>aa_frequencies.csv</fileName>
        <alleleFrequency>
	     <feature>protein AB</feature>
             <sites>1,2</sites>
        </alleleFrequency>
    </sampler>

    <!-- Sample population statistics, every generation -->
    <sampler>
        <atFrequency>1</atFrequency>
        <fileName>stats.csv</fileName>
        <statistics />
    </sampler>
</samplingSchedule>
```

The following properties are common for every sampler:

  * `<atFrequency>`
: define the sampler to run at a certain frequency, every so many generations

  * `<atGeneration>`
: define the sampler to run once at a specific generation

  * `<fileName>`
: dumps its result in a given filename. The special string '%r' will be replaced with the current replicate, to avoid that each replicate writes in the same value, each time erasing the results of the previous run.

### Sampling alignments: `<alignment>` ###

The alignment sampler samples whole genome alignments from the
population at a given generation. It has the following properties:

  * `<sampleSize>`
: the amount of genomes to be sampled

  * `<format>`
: the format in which the alignments need to be stored:
    * **NEXUS**: NEXUS format
    * **FASTA**: FASTA format
    * **XML**: a custom XML format

  * `<label>`
: the label for each sequence. The special strings '%r', '%g', and '%s' are substituted with respectively the replicate index, the generation number, and the index of the sequence within the sample.

  * `<consensus>`
(**true** or **false**): whether a consensus sequence should be synthesized and stored, rather than the full alignment (false by default).

### Sampling statistics: `<statistics>` ###

<!-- CSW: wouldn't this be better as `mean_diversity` rather than **mean`_`diversity**?  -->

The statistics sampler dumps some common population genetic statistics:
  * **mean`_`diversity**: mean nucleotide sequence diversity (estimated from a sample of 10 random sequences)
  * **max`_`diversity**: maximum nucleotide sequence diversity (estimated from a sample of 10 random sequences)
  * **min`_`fitness**: fitness of individual with lowest fitness
  * **mean`_`fitness**: mean fitness of population
  * **max`_`fitness**: fitness of individual with highest fitness
  * **max`_`frequency**: frequency of most common genome in the population
  * **mean`_`distance**: mean sequence distance of population from initial population (ignoring mutation saturation, thus an overestimate)

The statistics sampler does not require any configuration.

### Sampling allele frequencies: `<alleleFrequency>` ###

This sampler will output the frequency of each possible state at each
given site in a nucleotide or amino acid feature.

By default, the feature is the _genome_ feature (nucleotides of the
entire genome), and the sites are all sites in the feature.

This may be overridden by:

  * `<feature>`
: the name of one of the defined features in the** `<genome>` description. If omitted, _genome_ is assumed.

  * `<sites>`
: A comma separated list of single sites or site ranges within the feature. Note that if the feature is an amino acid feature, this refers to amino acid sites, while if the feature is a nucleotide feature, this refers to nucleotide sites.

### Sampling genealogies: `<tree>` ###

In addition to sampling sequences, the genealogies that gave rise to
those samples may also be sampled.  For example, the configuration below
produces a NEXUS format ancestral tree for 10 random viruses selected
from the population every 100 generations.

As with the `<alignment>` sampler, a random subset of viruses is
selected from the population
each time the sampler is run.  It is possible to get a complete
picture of the branching process if the tree sample size matches the
population size.  The resulting trees may be viewed with
[figtree](http://tree.bio.ed.ac.uk/software/figtree/) or
other tree visualization software.

```
    <sampler>
        <atFrequency>100</atFrequency>
        <fileName>santa_out.trees</fileName>
        <tree>
   	    <sampleSize>10</sampleSize>
   	    <format>NEXUS</format>
   	    <label>sequence_%s</label>
        </tree>
    </sampler>
```

  * `<sampleSize>`
: number of leaves in the sampled trees.

  * `<format>`
: format of the genealogy trees to be produced:
    * **NEXUS**: NEXUS format
    * **NEWICK**: NEWICK format

  * `<format>`
: labels associated with the leaves of each tree.
> As with `<label>` elements in alignment samplers,  the strings '%r', '%g', and '%s' are substituted with respectively the replicate index, the generation number, and the index of the sequence within the sample. The format provided here must provide unique names across all sampled taxa, but should provide consistent names across samples.  For example, a value of `name` would not work because all taxa would have the same name.  `sequence_%s_%g` also would not work because the taxon names would change across samples.   A value of `sequence_%s` satisfies all requirements and works well.   An incorrect value here results in a Java exception thrown from deep in the `jebl.jar` library.



**TODO**

## Advanced configuration file features ##

### Reusing previously defined objects ###

Especially when using multiple epochs, in some cases it is necessary
to keep a particular factor in the fitness function, while changing
other factors.

While this could be achieved, in principle, by copying the definition
of the factor, this is not only error-prone but also resets any state
present in the object. For example, an age dependent or exposure
dependent frequency function keeps track of allele frequency changes
through time, and ideally this shouldn't be disturbed when entering a
new epoch. Likewise, a purifying fitness function may be initialized
using a random tie breaker, and you may want to keep this same
initialization throughout all your epochs.

Therefore, there is a way to attach an _id_ to some of the objects
with state or random initialization, and later refer to these.

For example:

```

<simulation>

...

    <fitnessFunction>
        <!-- fitness function which sets, for each site, all amino acids observed at least once
             in the alignment neutral, and unobserved deleterious -->
        <purifyingFitness id="observed-neutral">
            <feature>protein ABC</feature>
            <rank id="alignment">
                <order>observed</order>
                <breakTies>random</breakTies>
            </rank>
            <fitness>
                <minimumFitness>0.0</minimumFitness>
                <lowFitness>1.0</lowFitness>
            </fitness>
        </purifyingFitness>
    </fitnessFunction>

    <epoch>
        <name>neutral</name>
        <generationCount>1000</generationCount>

        <fitnessFunction>
            <purifyingFitness ref="observed-neutral" />
        </fitnessFunction>
    </epoch>

    <epoch>
       	<name>neutral + selection</name>
        <generationCount>1000</generationCount>

        <fitnessFunction>
       	    <purifyingFitness ref="observed-neutral" />

            <!-- Add a fitness function which results in positive selection
                 at one site -->
            <empiricalFitness>
                ...
            </empiricalFitness>
	</fitnessFunction>
    </epoch>

    ...

</simulation>
```

The attributes _id_ and _ref_ may be used for the following objects:
  * `<rank>`
  * any `<fitnessFunction>` factor

### Using run-time parameters ###

The configuration file supports the use of parameters, for which
values may be defined at run time. This may be done for all numeric
configuration parameters. Parameters must start with a '$' sign.

For example, the following population block allows you to specify the
actual population size as a run-time parameter, and would be useful
to study the effect of population size on the simulation, by running
the simulator with different values for the parameter
_populationSize_.

```
<population>
    <populationSize>$populationSize</populationSize>
    <inoculum>all</inoculum>
</population>
```
