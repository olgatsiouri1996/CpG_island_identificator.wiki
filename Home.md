# **CpG_island_identification_pipeline**   
![](https://github.com/olgatsiouri1996/CpG_island_identification/blob/master/CpG.png) 
# **Depedences**
1. python3   
2. [bioconda](https://bioconda.github.io/user/install.html) 
2. pyfasta: `conda install -c bioconda pyfasta
`  
3. argparse: `pip3 install argparse`  
4. biopython: `conda install biopython` (do not install with pip as it may have trouble recognising the imported packages)
5. pandas: `conda install pandas` (for the same reason as above)  
# **Example code**  
Firstly we run pyfasta to create the windows that we will check for the CpG islands with their bp intervals. In the following example we split the sequence on 200 bp windows with 1 bp interval(the window moves 1bp each time):  
`pyfasta split -n 1 -k 200 -o 199 test.fasta`  
Then we are going to run the calculate_obs_exp_cpg.py script by selecting the %GC content, Obs/Exp ratio and window size (200 nt in this case):  
`calculate_obs_exp_cpg.py -in test.split.200mer.199overlap.fasta -out cpg_table.txt -win 200 -gc 55.00 -ratio 1.0`  
The output file will look like:  
![](https://github.com/olgatsiouri1996/CpG_island_identification_pipeline/blob/master/example.png)
# **Extra notes**  
You can create an alias in ~/.bash_aliases and then run the scripts as a part of a bash pipeline by running the scripts interactively: `bash -i pipeline.sh`  
# **Errors**   
The error that can arise if the calculations does not meet the createria of the users thresholds is   `IndexError: single positional indexer is out-of-bounds `. If this error appears rerun the program with other parameters and it will work.