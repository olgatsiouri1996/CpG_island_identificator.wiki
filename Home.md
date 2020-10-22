# **CpG_island_identificator**   
![](https://github.com/olgatsiouri1996/CpG_island_identification/blob/master/arguments.png) 
# **Depedences**
1. pythonb3.8 or later
2. [bioconda](https://bioconda.github.io/user/install.html) 
3. argparse: `pip3 install argparse`  
4. biopython: `conda install biopython` (do not install with pip as it may have trouble recognising the imported packages)
5. pandas: `conda install pandas` (for the same reason as above)  
# **Example code**  
With the following script CpG islands are identified by selecting the %GC content, Obs/Exp ratio  window and step size. In this example sequence the existence of CpG islands is checked on 200 bp windows with 1 bp interval(the window moves 1bp each time):                     
`cpg_island_identificator.py -in test.fasta -out cpg_table.txt -win 200 -step 1 -gc 55.00 -ratio 1.0`
This script can be run also as GUI by running: `python3 cpg_island_identificator_gui.py` and a window will pop up                                                      
The output file will look like:  
![](https://github.com/olgatsiouri1996/CpG_island_identification_pipeline/blob/master/example.png)
# **Extra notes**  
You can create an alias in ~/.bash_aliases and then run the script as a part of a bash pipeline by running the script interactively: `bash -i pipeline.sh`. Also you can reverse complement the sequence to search the minus strand by using: [reverse_complement_fasta.py](https://github.com/olgatsiouri1996/biomisc/blob/main/fasta_manipulation/reverse_complement_fasta.py) or [reverse_complement_fasta_gui.py](https://github.com/olgatsiouri1996/bioinfo_gui_scripts/blob/master/fasta_manipulation/reverse_complement_fasta_gui.py)
# **Errors**   
The error that can arise if the calculations does not meet the createria of the users thresholds is   `IndexError: single positional indexer is out-of-bounds `. If this error appears rerun the program with other parameters and it will work.