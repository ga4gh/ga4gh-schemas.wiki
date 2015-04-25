The HGVM Pilot project aims to create a draft reference structure that represents all “common” genetic variation, providing a means to stably name and canonically identify each variant. It aims to demonstrate such a structure can be used to improve upon current standard methods in genomics and create new ones. It is being run by members of the reference-variation GA4GH task team, and is discussed on their regular biweekly calls. To join please contact @benedictpaten or @skeenan.  

## Pilot Test Data

The project is starting with 6 pilot regions, which will be used to test approaches at a scale more tractable than the complete human genome. The test regions are:

1. Major Histocompatibility Complex (8 alt haps)
2. Killer Cell Immunoglobulin-Like Receptor (KIR) Gene Cluster (35 alt haps)
3. Spinal Muscular Atrophy (SMA) locus (2 alt haps)
4. BRCA1 locus (reference, CHM1 mole, and LRG sequences)
5. BRCA2 locus (reference, CHM1 mole, and LRG sequences)
6. X chromosome centromere (CENX) reference repeat unit and reads

We are using the GRCh38 Human assembly, and are including available alternative haplotype sequences.

Full reference and alt haplotype sequences are [available from Adam Novak here](http://hgwdev.sdsc.edu/~anovak/hgvm/) all regions. For the first 5 regions, each region corresponds to a directory, and within that directory there is one `ref.fa` with the clipped-out GRCh38.p2 primary path sequence for the region (assigned FASTA ID "ref"), and a number of FASTAs with filenames and record IDs bearing the GI numbers of alternate sequences. MHC, SMA, and KIR sequences were extracted using [this script](https://github.com/adamnovak/sequence-graphs/blob/cb56af63a17da284d53cffd2069a582e1ece0b4a/altRegions/fetchRegion.py). BRCA1 and BRCA2 sequences (including the LRG sequences) were obtained using Nancy Ouyang's script below, and formatted using [this script](https://github.com/adamnovak/sequence-graphs/blob/cb56af63a17da284d53cffd2069a582e1ece0b4a/altRegions/explodeGiFasta.py).

The CENX data has been provided by Karen Miga, and is in a slightly different format: `ref.fa` contains a the reference repeat unit, "DXZ1", with its FASTA ID set to `ref`, while `reads.fa` contains several independent read sequences from repeats in the region in question. The format is different because there are a few thousand reads, and each could not be realistically presented in its own file.

Per-gene sequences for the first 5 regions are available from [Nancy Ouyang at Curoverse here](https://workbench.qr1hi.arvadosapi.com/collections/download/qr1hi-4zz18-7zk4muy5grnaqpv/4qji0cfumh25dttlwteo6rj2b83z2b8vz1l0rja3uzo82bf3s/), collected using [the scripts and methodology described here](
https://github.com/nouyang-curoverse/GA4GH_regions). FASTA files are named by gene name and ncbi gene id, e.g. BRCA1-672.fa. She did not mirror the IMGT HLA contents ([which can be gotten here ](ftp://ftp.ebi.ac.uk/pub/databases/ipd/imgt/hla/fasta/)), even though that was requested on the minutes from the DWG meeting, due to [their policy](https://www.ebi.ac.uk/ipd/imgt/hla/licence.html).

## Structure of the pilot (evolving)

A [pull request](https://github.com/ga4gh/schemas/pull/238) describes the changes to the API that integrate a graph model of reference variation. The pull requests adds provisions to describe structural variations to the API for the first time, as well providing for a more general, and potentially cleaner model of (mono)-allelic variation. We anticipate this pull request being accepted very soon (proposed deadline is Friday 20th of January). 

Currently the plan for the pilot has three parts. Signup for contributions is below. 

1. An implementation of the GA4GH API including the graph pull request. This will develop on the [reference server implementation](https://github.com/ga4gh/server). This will be lead by the reference server team.

2. The construction of a set of graph implementations, each represented by the GA4GH API. These will be provided by community members. Either the implementor can create their own implementation of the GA4GH API serving their graph, or they can use the reference server implementation developed by (1). A backend format to import the data into the reference server is forthcoming. 

3. The construction of a set of analyses using the GA4GH APIs. This will be provided by members of the group. These may lead to further extension of the APIs.

At the end of the pilot people who have made a contribution to any of these three areas will be included as authors on a marker paper describing the graphs, the implementations and assessments. We are seeking provisional (this is not a binding contract!) commitments to provide contributions to these three aspects (please add your name/group below with a brief description). A timeline is forthcoming. 

##Graph Contributors

* Team-UCSC (Adam Novak, Maciek Smuga-Otto, Benedict Paten, David Haussler). Will provide implementations for all pilot regions. Plans to provide 2 different implementations. One based upon the [Cactus multiple sequence aligner](https://github.com/glennhickey/progressiveCactus), and one based upon the [context-based mapping scheme](http://arxiv.org/pdf/1501.04128v1.pdf).
* Team-Hinx - (Erik Garrison @Sanger) Will provide implementations for all pilot regions using the variation graph assembler/aligner [vg](https://github.com/ekg/vg).
* Team-BDG - (Frank Nothaft @ Berkeley) will provide implementations for parts 2,3 for all pilot regions using the [avocado](https://github.com/bigdatagenomics/avocado) assembler.
* Team-Oxford - (Phelim Bradley, Alexander Dilthey, Zamin Iqbal, Jerome Kelleher, Sorina Maciuca, Gil McVean). Will provide implementations for some pilot regions, plus some non-human examples, e.g. the MSP3.4 gene in P. falciparum.


##API Implementation Contributions

* Reference-server team (Jerome Kelleher, Danny Colligan, Maciek Smuga-Otto, et al.)

##Analysis Contributors 

* Team-UCSC - a comparison of the underlying alignments of the sequences composed within the reference graph. 

##Relevant Publications

Members of the group have been developing some theory and prototypes relevant to the pilot. These can be listed here (feel free to add).

[Paten, Novak, Haussler paper describing approaches to constructing a reference structure](http://arxiv.org/pdf/1404.5010v1.pdf)

[Novak, Rosen, Haussler, Paten paper describing mapping to a reference structure (only deals with string to string case, but concept generalises)]
(http://arxiv.org/pdf/1501.04128v1.pdf)

[Dilthey, Cox, Iqbal, Nelson, McVean paper describing applications of a graph-based reference structure to inference in the MHC]
(http://biorxiv.org/content/early/2014/07/08/006973)