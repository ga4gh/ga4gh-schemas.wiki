The HGVM Pilot project aims to create a draft reference structure that represents all “common” genetic variation, providing a means to stably name and canonically identify each variant. It aims to demonstrate such a structure can be used to improve upon current standard methods in genomics and create new ones. It is being run by members of the reference-variation GA4GH task team, and is discussed on their regular biweekly calls. To join please contact @benedictpaten or @skeenan.  

## Pilot Test Data

The project is starting with 5 pilot regions, which will be used to test approaches at a scale more tractable than the complete human genome. The test regions are:

1. Major Histocompatibility Complex (7 alt haps)
2. Killer Cell Immunoglobulin-Like Receptor (KIR) Gene Cluster (30 alt haps)
3. Spinal Muscular Atrophy (SMA) locus (2 alt haps)
4. BRCA1 locus (plus LRG sequence)
5. BRCA2 locus (plus LRG sequence)

We are using the GRCh38 Human assembly, and are including available alternative haplotype sequences. [Nancy Ouyang at Curoverse has curated the sequences here](https://workbench.qr1hi.arvadosapi.com/collections/download/qr1hi-4zz18-7zk4muy5grnaqpv/4qji0cfumh25dttlwteo6rj2b83z2b8vz1l0rja3uzo82bf3s/)

[The sequences were gathered as described (with scripts) here](
https://github.com/nouyang-curoverse/GA4GH_regions), the FASTA files are named by gene name and ncbi gene id, e.g. BRCA1-672.fa)

She did not mirror the IMGT HLA contents ([which can be gotten here ](ftp://ftp.ebi.ac.uk/pub/databases/ipd/imgt/hla/fasta/)), even though that was requested on the minutes from the DWG meeting, due to [their policy](https://www.ebi.ac.uk/ipd/imgt/hla/licence.html).

## Graph API Branch

The project is developing the GA4GH API on the "graph" branch to represent the HGVM model of reference variation. See: https://github.com/ga4gh/schemas/tree/graph 

##Relevant Publications

Members of the group have been developing some theory and prototypes relevant to the pilot. These can be listed here (feel free to add).

[Paten, Novak, Haussler paper describing approaches to constructing a reference structure](http://arxiv.org/pdf/1404.5010v1.pdf)

[Novak, Rosen, Haussler, Paten paper describing mapping to a reference structure (only deals with string to string case, but concept generalises)]
(http://arxiv.org/pdf/1501.04128v1.pdf)

