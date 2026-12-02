Code used to recalculate genetic diversity values, focused on understanding the reasons behind the high F values.

```bash
# Download the compressed VCF file containing the filtered SNP dataset from the GitHub repository
wget https://raw.githubusercontent.com/Duhyadi/Olotillo-genetic-diversity/main/01_data_general_SNPs/mixplates_filtered_2x.vcf.gz
```

The wget command downloads the mixplates_filtered_2x.vcf.gz file directly from the Olotillo-genetic-diversity GitHub repository and saves it in the current working directory, preserving its compressed format (.gz).


```bash
# Extract and enumerate the first 50 sample identifiers from the VCF column header
zcat mixplates_filtered_2x.vcf.gz | grep '^#CHROM' | cut -f10-59 | tr '\t' '\n' | nl
```
This command extracts and enumerates the first 50 sample identifiers from the compressed VCF file (mixplates_filtered_2x.vcf.gz).
- zcat mixplates_filtered_2x.vcf.gz: reads the compressed VCF file without decompressing it to disk.
- grep '^#CHROM': extracts the column header containing the VCF field names and sample identifiers.
- cut -f10-59: selects columns 10 to 59, corresponding to the first 50 samples. By default, cut uses tabs as field delimiters.
- tr '\t' '\n': replaces tab characters with newline characters, displaying each sample identifier on a separate line.
- nl: assigns a sequential line number to each sample identifier.
This command is useful for inspecting sample identifiers, verifying their order within the VCF file, and checking sample identity before performing genetic diversity analyses.

Note: The first nine columns of a VCF file containing genotype data correspond to the standard fields (#CHROM, POS, ID, REF, ALT, QUAL, FILTER, INFO, and FORMAT). Sample identifiers begin at column 10. Therefore, selecting columns 10 to 59 retrieves the first 50 sample identifiers, provided that the dataset contains at least 50 samples.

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


