# Background

Internal (for the time being at least) notes on working with the
Norwegian Dependency Treebank at LTG.

# Compiling REPP and RESA

      autoreconf -i
      ./configure
      make

# Segmentation and Tokenization

      cat ../data/txt/nob/ap001.txt \
      | ./src/sentence-split_no.perl \
      | while read line; do \
          echo "$line" | ./src/repp/src/repp -c repp/nob.set --format line; \
        done \
      > ap001.t

      ./src/resa/src/resa \
        -r ../data/txt/nob/ap001.txt \
        -g ../data/conll/nob/ap001.conll -G CONLLX \
        -t ap001.t -T TAB
