# DESCRIPTION
       The pipeline contains a set of steps (functions) that can be called
       individually to complete a GBS analysis given multiplexed paired-end
       read data.

       The GBS_Pipeline should be placed in a new directory created
       specifically for the GBS analysis to be performed. Running all steps of
       the pipeline will create the following directories:

       trim/ align/ variants/

   ## FUNCTIONS
       ### function1 sample_name barcode_file read1_file read2_file
             Demultiplex reads based on a barcode file (provided by Illumina
             to distinguish samples used in sequencing).

             sample_name can be any name assigned to the reads, to be used in
             naming output files.  Avoid use of whitespace (Ex: lens culinaris
             => lens_culinaris)

             read1_file and read2_file should be provided in FASTQ format
             version Illumina 1.8+

       ### function2 trimmomatic_path trim_file [options]
             Trim low quality bases and remove Illumina adaptors from raw
             FASTQ reads using a command-line tool called Trimmomatic (Bolger,
             A. M., Lohse, M., & Usadel, B. (2014).  Trimmomatic: A flexible
             trimmer for Illumina Sequence Data. Bioinformatics, btu170.)

             trimmomatic_path is the full pathname to the user's copy of
             Trimmomatic. If Trimmomatic is not found at the trimmomatic_path,
             the user is prompted to install the latest version to the current
             working directory.

             trim_file is the filename for a list of Illumina adaptor
             sequences or other sequences in FASTA format which are desired to
             be trimmed from the raw reads.

             Keep in mind that some output from the previous step
             (demultiplexing reads) is also needed as input into the trimming
             step. The input files are expected in the current working
             directory with the following formats:
             index_samplename_R1-clip.fastq and index_samplename_R2.fastq

             The following parameters are given to trimmomatic as defaults,
             but may be altered as command- line options. Refer to the manual
             for trimmomatic for full option descriptions.
             
             Options:
                 -seed_mismatches [2]
                 -palindrome_clip_threshold [30]
                 -simple_clip_threshold [10]
                 -window_size [4]
                 -required_quality [15]
                 -leading [3]
                 -trailing [3]
                 -minlen [36]
                 -version [0.32]

      ###  function3 bowtie2_dir reference_genome [-- options]
             Aligns FASTQ reads to a reference genome using a command-line
             tool called bowtie2 (Langmead B, Salzberg S. Fast gapped-read
             alignment with Bowtie 2. Nature Methods. 2012, 9:357-359.)

             bowtie2_dir is the full path of the directory with the user's
             copy of bowtie2, and is required.

             reference_genome is the pathname of the reference genome
             sequence, normally in FASTA format.  bowtie2 also requires index
             files of the genomes, which it will use to align the reads to the
             reference (and thus completely ignore the original sequence FASTA
             file). If index files have not been pre-built, then the program
             will produce them using the reference genome provided (they will
             have the same basename as the reference, with suffixes such as
             .1.bt2).  If index files ARE already present, ensure they are in
             the same directory as the reference with the same basename as the
             provided reference genome file (ie. reference_genome_file.1.bt2
             etc... as well as reference_genome_file.FASTA).

             The user has the option to provide specific parameters to
             bowtie2. If no options are given, bowtie2 is run with the
             following default options:
                 --end-to-end:
                         requires the entire read align from one end to the
                         other without any more trimming, all alignment
                         scores are =< 0
                 --no-mixed:
                         disallows bowtie2 from finding alignments for
                         individual mates
                 --no-discordant:
                         limits bowtie2 to only make concordant alignments
                 -X [11000]:
                         max fragment length for valid paired-end alignment
                 -R [5]:
                         max number of times reads with repetitive seeds
                         will be re-seeded
                 -k [1]:
                         search for at most k distinct, valid alignments for
                         each read
                 -p [4]:               
                         the number of parallel search threads to run

             The --no-sq and --no-hd options are also supplied by default to
             suppress SAM header lines for downstream processing (and
             therefore should not be supplied by the user as they will be
             called regardless if custom parameters are given).

             To provide custom options, note that the above listed options
             will no longer be set as defaults, meaning that the user may need
             to re-specify some default options that they may wish to keep.
             For example, to change -X to 1000 but keep the remaining defaults
             as they are, they will have to also be given as parameters.
             Additional parameters can also be passed to bowtie2 in the same
             format as running bowtie2 from the command line. For a full list
             of options, run bowtie2 --help or refer to the manual at
             http://bowtie-bio.sourceforge.net/bowtie2/manual.shtml .

             You MUST begin the list of custom options with a double dash '--'
             such that the main program will ignore the options and pass them
             along to bowtie2. For example:
                 ./GBS_Pipeline.pl f3 ~/BINF/Tools/bowtie2-2.2.3 \
                 ../Reference_genome.fasta -- --end-to-end --no-mixed -X \
                 10000 -k 2 -p 8 --very-sensitive

             Finally, one parameter is unique to this function:
                 --index-files [path/to/index-files/basename]
                         specifies the full path and basename (no extension)
                         of index files for the reference genome. This option
                         is only required if they have been pre-built in
                         another directory or with a different basename than
                         the reference genome. Use this option BEFORE listing
                         bowtie2 custom options (ie. prior to the '--')

       ### function4 samtools_dir
             Bowtie2 outputs alignments in SAM file format, which is a generic
             format for storing sequence alignments against a reference
             genome. This SAM file can be sorted, indexed, compressed, and
             more using SAMtools (Li H.*, Handsaker B.*, Wysoker A., Fennell
             T., Ruan J., Homer N., Marth G., Abecasis G., Durbin R. and 1000
             Genome Project Data Processing Subgroup (2009) The Sequence
             alignment/map (SAM) format and SAMtools. Bioinformatics, 25,
             2078-9.)

             This step will filter the alignments, convert to BAM format, sort
             and index them so they can be viewed using the samtools tview
             command. Additionally, genotype likelihoods are calculated and
             output in binary call format (bcf) and variant call format (vcf),
             which can be viewed with the bcftools view command.

             samtools_dir is the location of the user's version of SAMtools
             and should contain both samtools and bcftools.
