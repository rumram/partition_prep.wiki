# partition_prep

This simple Python script creates PartitionFinder2 data blocks from simple Geneious annotation file.

Example of input file (the file should contain two types of subsets: 'noncoding' and 'coding':

`noncoding	1	2676<br/>
coding	2677	3156<br/>
noncoding	3157	3260<br/>
coding	3261	4354<br/>
noncoding	4355	6320<br/>
coding	6321	8227`

Desired output example:

`sub_1 = 1-2676;`
`sub_2_pos1 = 2677-3156\3;`
`sub_2_pos2 = 2678-3156\3;`
`sub_2_pos3 = 2679-3156\3;`
`sub_3 = 3157-3260;`