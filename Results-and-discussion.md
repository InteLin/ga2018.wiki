# Results and discussion

### Assembly
For checking the quality of the assembly Quast (MetaQuast) was used. When first looking at the results it doesn't look promising since only a fraction of the contigs align to the references. The thing about metagenomics and this case in particular is that it's often hard to know what references to use and even so, they might not be available in databases. In this case MetaQuast looked for references automatically and I noticed that several of the genomes it tried to get couldn't be located. Since this paper also works with such a rarely studied environment it's also possible that the references for the present bacteria isn't available  in the searched database.  

Looking instead at some of the more basic stats acquired from MetaQuast shows that the assembly has 195 836 contigs, the largest one being 232 515 bases. It also shows that there are 135 542 477 contigs longer than 1000 bases. This does give some indication that the assembly isn't totally garbage. 

Further insight into the quality of the assembly comes in when looking at the quality of the bins. Since the bins are created from the assembly this can also give some indication on whether the assembly has been good or not. 

### DNA mapping
DNA mapping was done with bwa in order to get information about the coverage of the reads to the assembly. It turn out that the coverage was only about 54%. This is a rather low figure but it may be the result of only using two samples and therefore not having enough data to get proper coverage of the entire assembly. 

### Binning
The dividing of the genome into different bins is done in order to split the assembly of the entire metageome into the different organisms present in the samples. This was done using Metabat and utilized the coverage information from the DNA mapping to improve the quality of the bins. The binning resulted in 44 bins and their quality was checked using CheckM.  CheckM gives a rough idea about what the organism each bin might be, the completeness and contamination of the bins and more. The top 5 complete bins can be seen in the table below.

|  Bin Id      |      Marker lineage     |       # genomes |  # markers |  # marker sets  |  0   |  1  |  2  |  3  | 4 |  5+  | Completeness |  Contamination |  Strain heterogeneity  |
|--------------|-------------------------|------------------|------------|----------------|--------|----|------|---|----|-----|--------------|----------------|------------------------|
|  bin.6   | c__Gammaproteobacteria (UID4274)  |    112      |   577    |       287       |  24  | 550  | 3  |  0 |  0 |  0 |      98.77 |           0.59   |            0.00 |         
|  bin.15   |     k__Bacteria (UID2565)      |      2921    |    142     |       87    |     4  |  136 |  2  |  0 |  0  | 0    |   96.48   |         1.44    |          100.00 |        
|  bin.9   |      k__Bacteria (UID1453)      |      901    |     171      |     117    |     9  |  158  | 4  |  0  | 0  | 0   |    93.59     |       2.99    |          25.00  |        
|  bin.8    |     k__Bacteria (UID2495)      |      2993   |     147      |      91    |     8  |  139 |  0  |  0 |  0  | 0  |     92.31   |         0.00    |           0.00   |       
|  bin.21    |    k__Bacteria (UID1453)     |       901    |     171     |      117    |     14  | 155 |  2  |  0 |  0  | 0    |   88.89      |      1.28    |           0.00    |      

With several bins having completeness over 90% it gives some hint towards the assembly being ok. The lower completeness of the other bins could be the result of faulty assembling or binning but here the case of not having enough data from only the two samples that were used has to be taken into account. There may be organisms whose genome wasn't completely covered by the sequencing of the sample and therefore doesn't get a high number on the completeness.

### Functional annotation
For the functional annotation the bins were split into archaeal (8) and bacterial (36) based on the result from CheckM. A quick search for unique archaeal genes [showed](http://www.pnas.org/content/105/48/18942) that there are some genes involved in cell division that are unique for archaea. Looking at the archaea and serching the functional annotations of the bins for 'cdv' resulted in two hits; bin.10: cdvB2, product=Cell division protein B2 and bin.32: cdvC, product=Cell division protein C. A similar search in the bacterial bins resulted in no hits. This gives some indication that the functional annotations has worked. 

Had a hard time finding examples of genes that would be specialized for bacteria/archaea living in areas with low dissolved oxygen. Something that they do mention in the article is that they find expression of genes connected to nitrate reduction. A search for 'nitrate reduction' in the bacterial functional annotation resulted in two hits (fnr_1 & fnr_2). Both of these were in the same bin though (bin.6).

### Phylogenetics

The result of the phylogenetics were assigned species to the different bins. These were split into high, medium and low confidence. The high confidence assignments can be seen in the table below.

| Bin ID   | Result   |
|----------|--------------------------------------------------------------------------------|
| bin.42.fa   |    d__Archaea.p__Crenarchaeota.c__Thaumarchaeota.o__?.f__?.g__?.s__?.t__? |
| bin.33.fa   | d__Bacteria.p__Planctomycetes.c__Planctomycetacia.o__Pirellulales.f__Pirellulaceae.g__?.s__?.t__?| 
| bin.14.fa   |    d__Bacteria.p__Proteobacteria.c__Gammaproteobacteria.o__?.f__?.g__?.s__?.t__? |
| bin.15.fa   |    d__Bacteria.p__Planctomycetes.c__Planctomycetacia.o__Pirellulales.f__Pirellulaceae.g__?.s__?.t__? |
| bin.5.fa    |   d__Bacteria.p__Planctomycetes.c__Planctomycetacia.o__Planctomycetales.f__Planctomycetaceae.g__Planctomyces.s__?.t__? |
| bin.10.fa    |   d__Archaea.p__Crenarchaeota.c__Thaumarchaeota.o__Nitrosopumilales.f__Nitrosopumilaceae.g__?.s__?.t__? |
| bin.32.fa    |   d__Archaea.p__Crenarchaeota.c__Thaumarchaeota.o__Nitrosopumilales.f__Nitrosopumilaceae.g__?.s__?.t__? |
| bin.20.fa    |   d__Bacteria.p__Planctomycetes.c__Planctomycetacia.o__Pirellulales.f__Pirellulaceae.g__?.s__?.t__? |
| bin.37.fa    |   d__Bacteria.p__Planctomycetes.c__Planctomycetacia.o__Pirellulales.f__Pirellulaceae.g__?.s__?.t__? |
| bin.26.fa    |   d__Bacteria.p__Cyanobacteria.c__Synechococcophycidae.o__Synechococcales.f__Synechococcaceae.g__?.s__?.t__? |
| bin.6.fa     |   d__Bacteria.p__Proteobacteria.c__Gammaproteobacteria.o__?.f__?.g__?.s__?.t__? |
| bin.4.fa     |   d__Archaea.p__Crenarchaeota.c__Thaumarchaeota.o__Nitrosopumilales.f__Nitrosopumilaceae.g__?.s__?.t__? |

There is some difference between how specific the assignment is, some are only as specific as the order while others to genus. None of them seem to go all the way down to species though.