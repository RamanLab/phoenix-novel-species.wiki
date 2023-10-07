Welcome to the novel_species wiki!


1. Genome characterisation

For genome characterisations, we obtained the following steps:

> We annotated 54 novel strains using the widely-used command-line annotation tool Prokka (https://github.com/tseemann/prokka)
```bash
# Prokka command

```

> We further identified the Cluster of Orthologous Genes (COGs) using the Prokka annotated genomes. We used python-package cogclassifier https://pypi.org/project/cogclassifier/)
```bash
# cogclassfier command

```
> We then predicted, annotated and analysed the secondary metabolite biosynthesis gene clusters in these novel strains using command-line antiSMASH 7.0 (https://antismash.secondarymetabolites.org/#!/about)
```bash
# antismash command

```
> Further, we employed the command-line tool Resistance Gene Identifier (RGI) (https://github.com/arpcard/rgi) to predict antibiotic resistome(s) in these novel genomes. We searched these antibiotic resistance genes (ARGs) against the Comprehensive Antibiotic Resistance Database (CARD)(https://card.mcmaster.ca/)
```bash
# rgi command

```



