Code used to recalculate genetic diversity values, focused on understanding the reasons behind the high F values.

```bash
# Download the compressed VCF file containing the filtered SNP dataset from the GitHub repository
wget https://raw.githubusercontent.com/Duhyadi/Olotillo-genetic-diversity/main/01_data_general_SNPs/mixplates_filtered_2x.vcf.gz
```

The wget command downloads the mixplates_filtered_2x.vcf.gz file directly from the Olotillo-genetic-diversity GitHub repository and saves it in the current working directory, preserving its compressed format (.gz).

```bash
# Display the first 10 lines of the compressed VCF file without decompressing it to disk
zcat mixplates_filtered_2x.vcf.gz | head
```

The zcat command reads the compressed VCF file (mixplates_filtered_2x.vcf.gz) and sends its decompressed content to standard output without modifying the original file. The pipe operator (|) redirects this output to the head command, which displays the first 10 lines by default.

This command is useful for performing an initial inspection of the VCF file, particularly its metadata and header structure, without creating an uncompressed copy.

Note: If the VCF file contains more than 10 metadata lines (##), this command will not display the column header (#CHROM) or the genotype data.

```bash
# Display the first 20 lines of the compressed VCF file without decompressing it to disk
zcat mixplates_filtered_2x.vcf.gz | head -n 20
```

The zcat command reads the compressed VCF file (mixplates_filtered_2x.vcf.gz) and sends its decompressed content to standard output without modifying the original file. The pipe operator (|) redirects this output to the head command, while the -n 20 option specifies that only the first 20 lines should be displayed.

This command is useful for inspecting the metadata and header structure of the VCF file in greater detail, including information about the file format, filtering criteria, and definitions of the INFO and FORMAT fields, when available.

Note: The -n 20 option displays the first 20 lines of the file, not the first 20 SNPs, because metadata and header lines are also included in the count.


```bash
# Display the column header and the first nine variant records of the VCF file, excluding metadata lines
zcat mixplates_filtered_2x.vcf.gz | grep -v '^##' | head
```


```bash
# Extract and enumerate the first 50 sample identifiers from the VCF column header
zcat mixplates_filtered_2x.vcf.gz | grep '^#CHROM' | cut -f10-59 | tr '\t' '\n' | nl
```

```bash
# Check the installed version of VCFtools
vcftools --version
```

```bash
# Extract sample identifiers beginning with "CHIS" from the VCF header and save them to a text file
zcat mixplates_filtered_2x.vcf.gz   | grep "^#CHROM"   | tr '\t' '\n'   | grep '^CHIS'   > CHIS_individuals.txt
```

```bash
# Display the first 10 sample identifiers from the CHIS individuals list
head CHIS_individuals.txt
```

```bash
# Count the total number of individuals in the CHIS sample list
wc -l CHIS_individuals.txt
```

```bash
# Estimate individual inbreeding coefficients (F) for the CHIS population using VCFtools
vcftools   --gzvcf mixplates_filtered_2x.vcf.gz   --keep CHIS_individuals.txt   --het   --out CHIS_het
```

```bash
# Display the header and the first nine individual inbreeding coefficient records for the CHIS population
head CHIS_het.het
```

```bash
zcat mixplates_filtered_2x.vcf.gz   | grep "^#CHROM"   | tr '\t' '\n'   | grep '^CHIS_L'   > CHIS_L_individuals.txt
```

```bash
wc -l CHIS_L_individuals.txt

```


```bash
sort CHIS_R_individuals.txt | uniq -d
```

```bash
vcftools   --gzvcf mixplates_filtered_2x.vcf.gz   --keep CHIS_R_individuals.txt   --het   --out CHIS_R_het
```


