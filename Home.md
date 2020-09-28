# partition_prep

### This simple Python script creates PartitionFinder2 data blocks from simple Geneious annotation file.

Example of input file ('partition.txt'):

The file should contain two types of subsets: 'noncoding' and 'coding'.

```
noncoding	1	2676
coding	2677	3156
noncoding	3157	3260
coding	3261	4354
noncoding	4355	6320
coding	6321	8227
```

Desired output example ('pf.cfg'):
```
sub_1 = 1-2676;
sub_2_pos1 = 2677-3156\3;
sub_2_pos2 = 2678-3156\3;
sub_2_pos3 = 2679-3156\3;
sub_3 = 3157-3260;
sub_4_pos1 = 3261-4354\3;
sub_4_pos2 = 3262-4354\3;
sub_4_pos3 = 3263-4354\3;
sub_5 = 4355-6320;
sub_6_pos1 = 6321-8227\3;
sub_6_pos2 = 6322-8227\3;
sub_6_pos3 = 6323-8227\3;
```