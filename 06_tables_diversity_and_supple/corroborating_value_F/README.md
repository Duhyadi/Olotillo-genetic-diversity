Code used to recalculate genetic diversity values, focused on understanding the reasons behind the high F values.

```
# Download the compressed VCF file containing the filtered SNP dataset from the GitHub repository
wget https://raw.githubusercontent.com/Duhyadi/Olotillo-genetic-diversity/main/01_data_general_SNPs/mixplates_filtered_2x.vcf.gz
```

The wget command downloads the mixplates_filtered_2x.vcf.gz file directly from the Olotillo-genetic-diversity GitHub repository and saves it in the current working directory, preserving its compressed format (.gz).

```
# Display the first 10 lines of the compressed VCF file without decompressing it to disk
zcat mixplates_filtered_2x.vcf.gz | head
```

The zcat command reads the compressed VCF file (mixplates_filtered_2x.vcf.gz) and sends its decompressed content to standard output without modifying the original file. The pipe operator (|) redirects this output to the head command, which displays the first 10 lines by default.

This command is useful for performing an initial inspection of the VCF file, particularly its metadata and header structure, without creating an uncompressed copy.

Note: If the VCF file contains more than 10 metadata lines (##), this command will not display the column header (#CHROM) or the genotype data.

```
zcat mixplates_filtered_2x.vcf.gz | head -n 20
```

```
zcat mixplates_filtered_2x.vcf.gz | grep -v '^##' | head
```

```
zcat mixplates_filtered_2x.vcf.gz | grep '^#CHROM' | cut -f10-59 | tr '\t' '\n' | nl
```

```
vcftools --version
```

```
zcat mixplates_filtered_2x.vcf.gz   | grep "^#CHROM"   | tr '\t' '\n'   | grep '^CHIS'   > CHIS_individuals.txt
```

```
head CHIS_individuals.txt
```

```
wc -l CHIS_individuals.txt
```

```
vcftools   --gzvcf mixplates_filtered_2x.vcf.gz   --keep CHIS_individuals.txt   --het   --out CHIS_het
```

```
head CHIS_het.het
```

```
zcat mixplates_filtered_2x.vcf.gz   | grep "^#CHROM"   | tr '\t' '\n'   | grep '^CHIS_L'   > CHIS_L_individuals.txt
```

```
wc -l CHIS_L_individuals.txt

```


```
sort CHIS_R_individuals.txt | uniq -d
```

```
vcftools   --gzvcf mixplates_filtered_2x.vcf.gz   --keep CHIS_R_individuals.txt   --het   --out CHIS_R_het
```


