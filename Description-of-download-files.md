The download section of eggNOG v6.0 provides digested data for OG annotations, trees, alignments. 

To facilitate bulk processing, most files are either in Tab Delimited (TSV) or JSON format. 

 
### e6.all_raw_trees_and_algs.tsv (136G)
Contains phylogenetic trees and multiple sequence alignments for all OGs. Each file line represents one OG. Data is serialised in tab delimited columns: 
 
`ogname [TAB] taxlevel [TAB] Tree_in_newick_format [TAB] fasta_alignment_base64_encoded`

Python example to iterate on data and unpack base64 alignments:

```
from ete3 import Tree # for phylogenetic tree processing
import base64
import gzip

for line in open('e6.all_raw_trees_and_algs.tsv'):
    ogname, taxlevel, newick, packed_alg = line.split('\t')

    t = Tree(newick)

    fasta = gzip.uncompress(base64.b64decode(packed_alg)).decode()
    

    # ....

```

[e6.dup_profiles.json](http://eggnog6.embl.de/download/eggnog_6.0/e6.dup_profiles.json)                               16-Sep-2022 07:31      1G
[e6.func_profiles.json](http://eggnog6.embl.de/download/eggnog_6.0/e6.func_profiles.json)                              16-Sep-2022 07:55     17G
[e6.og2level.tsv](http://eggnog6.embl.de/download/eggnog_6.0/e6.og2level.tsv)                                    16-Sep-2022 16:22    198M
[e6.og2parents_and_children.new.tsv](http://eggnog6.embl.de/download/eggnog_6.0/e6.og2parents_and_children.new.tsv)                 14-Sep-2022 16:48    375M
[e6.og2seqs_and_species.tsv](http://eggnog6.embl.de/download/eggnog_6.0/e6.og2seqs_and_species.tsv)                         14-Sep-2022 16:51     10G
[e6.seq2ogs.tsv](http://eggnog6.embl.de/download/eggnog_6.0/e6.seq2ogs.tsv)                                     14-Sep-2022 16:49      4G
[e6.taxa_profiles.json](http://eggnog6.embl.de/download/eggnog_6.0/e6.taxa_profiles.json)                              16-Sep-2022 07:34      7G