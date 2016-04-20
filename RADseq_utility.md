### RADseq_utility  

**Process RADseq data through a Stacks pipeline.**  

This script assumes you already have Stacks functioning with all of its
dependencies such as mysql, php, and apache2.

**Usage (order is important):**  

    RADseq_utility [command] [arguments]

**Commands:**  

    workflow        -- workflow command will first look for demult-derep output. 
                       If not present, will attempt to generate it, and will look 
                       for index.fastq, read1.fastq, and read2.fastq. If files are 
                       named otherwise, script will fail. Also requires a sample map 
                       file (any file that starts with "map").
    default-derep
    db-load
    db-unload
    help

**Command-specific arguments:**  

    workflow [databasename] [reference]		                     -- databasename should NOT include "_radtags" suffix
                                                                 -- reference is absolute path to bowtie2-indexed    
                                                                    reference or specify "denovo" for denovo analysis
    demult-derep [mapping_file] [index_read] [read1] [read2]     -- Mapping file MUST be in the following format (VERY IMPORTANT!):
                                                                    #WellPosition  SampleID   IndexSequence	    Rep  PopulationID
                                                                     A1	           Sample1.1  TTCATCCGTAACGGGA  1	 Pop1
                                                                     B1	           Sample2.1  TTCATCCGGTACCTCA  1	 Pop1
                                                                  -- read2 is optional

Additional metadata categories can be added subsequent to the PopulationID field.