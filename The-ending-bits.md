# Discussion
Despite that SPAdes could not distinguish the Spoks apart found in the contig sequences, I can conclude that this pipeline works in locating robust parts of my query sequence which are the flanking regions that does not experience a lot of contradicting SNPs, and the positive control Spok (FOXG_14281) that we expect to find on this genome. The reference Spok is found but the view in IGV shows a possibility of another Spok in the genome, therefore BWA cannot distinguish which variant belongs to which. I think this would be a matter of tweaking the aligning step with BWA mem. In hindsight, I would be a bit stricter when using the aligner; e.g. increasing the number for mismatch penalties. It could possibly call the correct Spok as the aligner becomes less lenient. If the same strain was sequenced using long sequencing technologies became available, I would use that and later correct it with Illumina reads. 

If I did not err on that multiple Spoks could be found on the same genome and accounting that from the very beginning, I would have more interesting results to look at. Due to a limited time window, I cannot redo the experiment over. However, it would be interesting to see what the distribution of Spoks found would look like in a population of Fox and later the entire genus’s population. 

I suspect that if I had insightful results and was able to see a distribution of Spoks and specifically amongst pathogenic Fox isolates, then I could potentially draw the conclusion that it might have something to do with pathogenicity. If it was found along lineage-specific regions, then there would be a lot of motivation to study the origins of these regions and whether they have selective outcrossing. Finally, if they sat adjacent to plant-effector genes (Armitage et al. 2018) then that is an indication of linkage disequilibrium and being inherited together definitely paints Spoks as a potential culprit. It is known that several proteins are secreted (plant-effector) when F. oxysporum f. sp. lycopersici comes in contact with the tomato plant and two of those pathogens are found on chromosome 14. The entire chromosome 14 is lineage-specific and a location where Spoks are found (Ma et al. 2010). 

All in all, a good understanding of Spok distribution would contribution to the existing research regarding these genes and would promote further studies that will potentially tie its association to pathogenicity.
# Reflection
My research training practice at EBC with Aaron Vogan was an enjoyable experience. I learned a lot about fungal genomes, what a common workday looks like, and how willingly people are to help one another. All of the weekly meetings were very useful in helping me understand individual projects and their ability to problem solve with dynamic solutions to overcome bottlenecks in their research. They made it really fun to learn about! Communication is imperative in this group and as a newcomer, it worked really well for me. I will definitely take this experience and apply it to my next research training course.
# Acknowledgments
I wish to thank Hannah Johannesson for directing me in the right direction for a supervisor, Aaron Vogan for accepting me as the first temporary member of his starting research group and being super awesome, Sandra Lorena Ament for offering her tech-savvy assistance, and other members of Hannah’s group that I have not specifically named.
# Literature Cited
* Armitage AD, Taylor A, Sobczyk MK, Baxter L, Greenfield BPJ, Bates HJ, Wilson F, Jackson AC, Ott S, Harrison RJ, Clarkson JP. 2018. Characterisation of pathogen-specific regions and novel effector candidates in Fusarium oxysporum f. sp. cepae. Scientific Reports 8: 1–15.

* Cock PJA, Antao T, Chang JT, Chapman BA, Cox CJ, Dalke A, Friedberg I, Hamelryck T, Kauff F, Wilczynski B, de Hoon MJL. 2009. Biopython: freely available Python tools for computational molecular biology and bioinformatics. Bioinformatics 25: 1422–1423.

* Grognet P, Lalucque H, Malagnac F, Silar P. 2014. Genes That Bias Mendelian Segregation. PLOS Genetics 10: e1004387.

* Kans J. 2020. Entrez Direct: E-utilities on the UNIX Command Line. National Center for Biotechnology Information (US)

* Leinonen R, Sugawara H, Shumway M. 2011. The Sequence Read Archive. Nucleic Acids Research 39: D19–D21.

* Li H. 2013. Aligning sequence reads, clone sequences and assembly contigs with BWA-MEM. arXiv:1303.3997 [q-bio] 

* Li H, Handsaker B, Wysoker A, Fennell T, Ruan J, Homer N, Marth G, Abecasis G, Durbin R, 1000 Genome Project Data Processing Subgroup. 2009. The Sequence Alignment/Map format and SAMtools. Bioinformatics (Oxford, England) 25: 2078–2079.

* Ma L-J, van der Does HC, Borkovich KA, Coleman JJ, Daboussi M-J, Di Pietro A, Dufresne M, Freitag M, Grabherr M, Henrissat B, Houterman PM, Kang S, Shim W-B, Woloshuk C, Xie X, Xu J-R, Antoniw J, Baker SE, Bluhm BH, Breakspear A, Brown DW, Butchko RAE, Chapman S, Coulson R, Coutinho PM, Danchin EGJ, Diener A, Gale LR, Gardiner DM, Goff S, Hammond-Kosack KE, Hilburn K, Hua-Van A, Jonkers W, Kazan K, Kodira CD, Koehrsen M, Kumar L, Lee Y-H, Li L, Manners JM, Miranda-Saavedra D, Mukherjee M, Park G, Park J, Park S-Y, Proctor RH, Regev A, Ruiz-Roldan MC, Sain D, Sakthikumar S, Sykes S, Schwartz DC, Turgeon BG, Wapinski I, Yoder O, Young S, Zeng Q, Zhou S, Galagan J, Cuomo CA, Kistler HC, Rep M. 2010. Comparative genomics reveals mobile pathogenicity chromosomes in Fusarium. Nature 464: 367–373.

* Nurk S, Bankevich A, Antipov D, Gurevich A, Korobeynikov A, Lapidus A, Prjibelsky A, Pyshkin A, Sirotkin A, Sirotkin Y, Stepanauskas R, McLean J, Lasken R, Clingenpeel SR, Woyke T, Tesler G, Alekseyev MA, Pevzner PA. 2013. Assembling Genomes and Mini-metagenomes from Highly Chimeric Reads. In: Deng M, Jiang R, Sun F, Zhang X (ed.). Research in Computational Molecular Biology, pp. 158–170. Springer Berlin Heidelberg, Berlin, Heidelberg.

* Robinson JT, Thorvaldsdóttir H, Winckler W, Guttman M, Lander ES, Getz G, Mesirov JP. 2011. Integrative Genomics Viewer. Nature biotechnology 29: 24–26.

* Sayers EW, Barrett T, Benson DA, Bryant SH, Canese K, Chetvernin V, Church DM, DiCuccio M, Edgar R, Federhen S, Feolo M, Geer LY, Helmberg W, Kapustin Y, Landsman D, Lipman DJ, Madden TL, Maglott DR, Miller V, Mizrachi I, Ostell J, Pruitt KD, Schuler GD, Sequeira E, Sherry ST, Shumway M, Sirotkin K, Souvorov A, Starchenko G, Tatusova TA, Wagner L, Yaschenko E, Ye J. 2009. Database resources of the National Center for Biotechnology Information. Nucleic Acids Research 37: D5-15.

* Vogan AA, Ament-Velásquez SL, Granger-Farbos A, Svedberg J, Bastiaans E, Debets AJ, Coustou V, Yvanne H, Clavé C, Saupe SJ, Johannesson H. 2019. Combinations of Spok genes create multiple meiotic drivers in Podospora. eLife 8: e46454.