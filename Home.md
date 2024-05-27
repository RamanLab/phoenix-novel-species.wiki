Welcome to the Wiki page of Phoenix-Novel-Species. Please find the several code snippets used for characterising the 53 novel strains isolated from the NASA cleanroom Payload Hazardous Servicing Facility (PHSF) located in Kennedy Space Center (KSC), Florida, during the Phoenix mission spacecraft assembly.

## 1. Genome assembly

> We conducted quality checks of the raw reads (single-end) using FastQC v.0.12.0 (https://github.com/s-andrews/FastQC) 

```bash
fastqc --threads 16 $r1 -o qscores

```

> Further, Canu v.2.2 (https://github.com/marbl/canu), Flye v.2.9.1 (https://github.com/fenderglass/Flye), and Unicycler v.0.5.0 (https://github.com/rrwick/Unicycler) were utilised on the filtered reads for de novo assembly of the genomes

```bash
# Canu
canu -d ${assemblyDir} -p ${prefix} genomeSize=5m -nanopore ${lRead} useGrid=true minReadLength=5000 gridOptions="-t 72:00:00"

# Flye
flye --nano-corr ${lRead} -g 5m --asm-coverage 50 -o ${assemblyDir} --scaffold -t 8 -i 2

# Unicycler
unicycler -t 8  -l ${lR} -o ${assemblyDir}

```

> Genome dereplication was performed using dRep v. 3.4.5 (https://github.com/MrOlm/drep)

```bash
dRep dereplicate ${drepDir} -g ${genomeDir}/*.fasta -p 16

```

> Completion and contamination of the assembled genomes were identified using CheckM v.1.2.2 (https://github.com/Ecogenomics/CheckM)

```bash

```

> Further, the presence of plasmids was identified using MOB-suite v.3.1.8 (https://github.com/phac-nml/mob-suite)

```bash
mob_typer --infile ${genomeDir}/${sample}.fasta --out_file Plasmid/${sample}_mobtyper.txt

```

> The final genomes were considered for the calculation of related indices with other type strains.

## 2. Overall Genome Relatedness Indices (OGRI) calculation

> We collected all validly published representative genomes of the identified genera from NCBI using the command line tool bit (https://github.com/AstrobioMike/bit) and NCBI Entrez-direct

```bash
# installation
conda install -c bioconda entrez-direct 
conda install -c conda-forge -c bioconda -c defaults -c astrobiomike bit 

# esearch to get the list of representative species accession IDs
esearch -query '<Agrococcus>[ORGN] AND "representative genome"[filter] AND all[filter] NOT anomalous[filter]' -db assembly | esummary | xtract -pattern DocumentSummary -def "NA" -element AssemblyAccession > <Agrococcus>_repr.txt

# bit to fetch the genomes
bit-dl-ncbi-assemblies -w <Agrococcus>_repr.txt -f fasta -j 100

# unzipping
gunzip *.gz

```

> We calculated the Average Nucleotide Identity of the novel species with the other type strains using FastANI v.1.34 (https://github.com/ParBLiSS/FastANI)

```bash

```

> Further, Average Amino acid Identity (AAI) values were computed using aai.rb function from the Enveomics collection toolbox (https://github.com/lmrodriguezr/enveomics)

```bash

```

> We annotated 53 novel strains using the widely-used command-line annotation tool Prokka (https://github.com/tseemann/prokka)
```bash
# prokka command
# From the directory of the .fasta files
for file in *.fasta; do prokka --outdir ../Prokka_Annotation/"$file" --prefix "$file" --cpus 40 "$file"; done

```

> From the annotated genomes, 16S rRNA and DNA gyrase subunit-B (gyrB) genes were extracted for the novel species and the closest type strain, and sequence identity was estimated using Blast v.2.13.0

```bash
# 16S rRNA sequence extraction

# gyrB sequence extraction

# BLAST

```

## 3. WGS-based phylogeny

> We utilised GToTree v.1.8.2 (https://github.com/AstrobioMike/GToTree) for preparing the phylogenetic trees using single-copy core genes, followed by IQTREE-2 v.2.2.0.3 (https://github.com/iqtree/iqtree2) to perform 1000 ultrafast bootstrap replicates

```bash
# GToTree

# IQTREE-2

```

## 4. Genome characterisation

> We identified the Cluster of Orthologous Genes (COGs) using the Prokka annotated genomes. We used python-package cogclassifier https://pypi.org/project/cogclassifier/)
```bash
# cogclassfier command
# Once Prokka is over, utilise .faa files for COG identification
for file in ./*/*.faa; do cp "$file" ./../COGs/; done

# From the directory of the .faa files
for files in *.faa; do COGclassifier -i "$files" -o ./COG_Output/"$files"; done

```
> We then predicted, annotated and analysed the secondary metabolite biosynthesis gene clusters in these novel strains using command-line antiSMASH 7.0 (https://antismash.secondarymetabolites.org/#!/about)

```bash
# antismash command
# From the directory of the .fasta files
for file in *.fasta; do antismash "$file" --taxon bacteria --cpus 20 --genefinding-tool prodigal --cb-knownclusters --output-dir ./../antiSMASH/"$file" --cc-mibig --fullhmmer; done

```
> Further, we employed the command-line tool Resistance Gene Identifier (RGI) (https://github.com/arpcard/rgi) to predict antibiotic resistome(s) in these novel genomes. We searched these antibiotic resistance genes (ARGs) against the Comprehensive Antibiotic Resistance Database (CARD)(https://card.mcmaster.ca/)
```bash
# rgi command
# From the directory of the .fasta files
for file in *.fasta; do rgi main -i "$file" -o ./RGI_CARD/"$file" -t contig -a BLAST -n 50; done

```

## 5. Mapping metagenomics samples to novel isolates

> We used fastp v.0.22.0 (https://github.com/OpenGene/fastp) to filter the raw shotgun sequences obtained from NASA cleanrooms

```bash

```

> Then we utilised MetaCompass v.2.0 (https://github.com/marbl/MetaCompass) to align the filtered reads to newly identified genomes and determine their abundance in the NASA cleanrooms based on mapped reads

```bash

```



