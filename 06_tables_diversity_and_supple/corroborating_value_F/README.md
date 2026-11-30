Code used to recalculate genetic diversity values, focused on understanding the reasons behind the high F values.

wget https://raw.githubusercontent.com/Duhyadi/Olotillo-genetic-diversity/main/01_data_general_SNPs/mixplates_filtered_2x.vcf.gz

zcat mixplates_filtered_2x.vcf.gz | head

zcat mixplates_filtered_2x.vcf.gz | head -n 20

zcat mixplates_filtered_2x.vcf.gz | grep -v '^##' | head

zcat mixplates_filtered_2x.vcf.gz | grep '^#CHROM' | cut -f10-59 | tr '\t' '\n' | nl


