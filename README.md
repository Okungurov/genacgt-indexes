# GenACGT's aligner indexes

Ready indexes of three human reference genomes for the aligners [GenACGT](https://github.com/Okungurov/GenACGT) uses, a second copy of what is on Zenodo ([24241986](https://zenodo.org/records/24241986), [25621328](https://zenodo.org/records/25621328)). GenACGT itself downloads from Zenodo.

The files are in this repository's [releases](https://github.com/Okungurov/genacgt-indexes/releases). GitHub takes at most 2 GB a file, so every archive is cut into parts:

```
cat chm13v2.0.fa.bwa-mem4.tar.xz.part-* > chm13v2.0.fa.bwa-mem4.tar.xz
shasum -a 256 -c --ignore-missing SHA256SUMS
tar -xf chm13v2.0.fa.bwa-mem4.tar.xz
```

`SHA256SUMS` has the sums of the whole archives, the same as on Zenodo, and of every part.

| Archive | Made for | Size | SHA-256 |
|---|---|---:|---|
| `GCA_000001405.15_GRCh38_no_alt_analysis_set.fna.bwa-mem4.tar.xz` | bwa-mem4 4.5.0 | 6.39 GB | `40a457b8f56bcaa59237e779e67dd4e03e496e48653d8071b2c59c81abe78932` |
| `chm13v2.0.fa.bwa-mem4.tar.xz` | bwa-mem4 4.5.0 | 6.44 GB | `77a6668051883237d844351313fdf187ee0294a53e0821b260701654fba7f35d` |
| `hs37d5.fa.minibwa.tar.xz` | minibwa 0.7-r421 | 4.17 GB | `f07e2c42b893ad0fb559846aad4672dc21ffe2e9d071cac73ce25c03a5480acd` |
| `GCA_000001405.15_GRCh38_no_alt_analysis_set.fna.minibwa.tar.xz` | minibwa 0.7-r421 | 4.08 GB | `a1b67af5f4d205dcbbe10e9701edcb549a7e96d070c516fed5d5edd6cafc63cc` |
| `chm13v2.0.fa.minibwa.tar.xz` | minibwa 0.7-r421 | 3.98 GB | `c48245bcdc4d1180b23dcf5a0843a688c4cb1d45efa32727be25e41824fc15ea` |
| `chm13v2.0.fa.bwa.tar.xz` | bwa 0.7.17-r1188 | 3.00 GB | `b55fe528b5b295dbce710dd36d2ef210e4c316d2d3749c77f9d90fe919128c85` |
| `GCA_000001405.15_GRCh38_no_alt_analysis_set.fna.bwa.tar.xz` | bwa 0.7.19-r1273 | 2.99 GB | `060bfd034f30cefc2a8d6c19f1e1eb606b71ff50badd4f96da09803e778fcd62` |

The indexes for bwa are for GenACGT 26.4 and older. CC BY 4.0, as the Zenodo records; the genomes are those of their own sources (GRC, the T2T Consortium).
