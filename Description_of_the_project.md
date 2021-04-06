The project is based on the following article: Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral-Oxidizing Model Species Leptospirillum ferriphilum (Christel _et al_., 2017). Every step is inspired on their Material and Methodes.

# Project Plan
● What is the aim of your project? What question(s) do you want to answer with your research? 

The purpose of the project is to assemble the genome of _Leptospirillum ferriphilum_, a bacterial that is one of the most important iron oxidizers. To see the strategic adaptations for this bacteria to live in specific drastic environment (acid rock and mine drainage), we need to have a look at the functionnal level (mRNA transcripts and proteins). Why is this so important? This bacteria is used in biomining. This project is an applied research.  
   
● What type of analyses will you perform in order to answer these questions? And in which order? Which softwares will you use? Are there any time bottlenecks? If so, can you identify any analyses that will require longer times?

For the genome analysis: PacBio single-molecule real-time (SMRT) long-read sequencing - Canu software. To evaluate the assembly, we can use Quast or MUMmerplot (as recommanded in the student manual).
For the genome annotation: Prokka software (as in the paper) or eggNOGmapper (as recommanded in the student manual). 
For the RNA sequency: Illumina - Trimmomatic software. 
For the proteomics: MaxQuant software.
In the student plan, it is also recommanded for the aligner to use BWA and Htseq for the Differential Expression.
NB: in the paper and the student manual, the softwares used or recommandated are not similar... There are some extra in the manual and some are not mentionned...

 ● What is the time frame for your project? Can you define some time checkpoints for when you should have finished certain analyses? When do you need to have finished running all the softwares so you can start to analyze the data?

15/04 and 4/5 are two big important deadlines (genome analysis and RNA Mapping) where we need to show what we have done to the TA. Note that some programs need 8 hours to be run!!!
24/05 is the deadlines for the GitHub wiki and the slides uploaded on studentportalen

● What types of data will you be handling? How much space do you need in order to store the data? 

As written in the student manual, we might not know that in advance, but we have to pay attention to this as we work and we have to manage the available space!
 
● How will you organize your data? 

Genome analysis
1. data:
    1.1. raw_data
    1.2. trimmed_data
    1.3. other_data
2. analysis:
    2.1. genome_assembly
    2.2. structural_annotation
3. code:
    3.1. collecting_data
    3.2. genome_assembly
    3.3. structural_annotation

# Goals and hypothesis?
The goal is to assemble the genome of this specific bacteria and look if it has specifical adaptations by looking at the RNA and proteomic level on two batches of bacteria: some have been continuously in present of ferrous iron and others growing on culture containing chalcopyrite. 

# Analysis

# General thoughts, discusssions and speculation