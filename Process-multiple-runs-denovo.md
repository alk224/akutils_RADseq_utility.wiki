###Process multiple, combined runs denovo  

This tutorial will guide you through combining data from different runs, followed by denovo analysis.

**Commands:**

    cd /scratch/userid					# Change to your scratch directory on Monsoon (or preferred working directory)
    ls -l								# List directory contents
    mkdir RADtest_combined/				# Make new target directory for combined data output

**Run demult-derep on all runs to be combined:**

    RADseq_utility demult-derep [mapping_file] [index_read] [read1] [read2] [filename1.fastq]	# read2 is optional
    RADseq_utility demult-derep [mapping_file] [index_read] [read1] [read2] [filename2.fastq]	# read2 is optional

**Copy multiple runs of quality filtered fastq files from demult-derep step into new target directory for analysis:**
    
    RADseq_utility [filename1.fastq] RADtest_combined/	
    RADseq_utility [filename2.fastq] RADtest_combined/

**Check that all fastq files have been added (optional):**

    cd RADtest_combined/demult-derep_output/dereplicated_combined_data/		# Change directory
    ls -l 																	# Lists output fastq files & number of lines per file

**Load modules from Monsoon. (If working on another cluster, make sure these modules are available.):**

    module load ea-utils/1.1.2-537 
    module load stacks/1.37-gcc-5.2.0

**Process the combined runs denovo:**

    RADseq_utility workflow RADtest_combined denovo
	