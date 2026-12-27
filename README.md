# Word models, French and English

Counts of words and of short word sequences (pairs and triples), for text entry: predicting, correcting or ranking words.
About 54,000 words per language. Free to use, change and redistribute, commercially too, under
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Download them from the [releases](../../releases/latest):

| File | SHA-256 |
|---|---|
| `fr-model.npz` | `407defa5c64c80308c2c3433bf25826623b1d499b00be5eb41ef3cafc37c8d1c` |
| `fr-vocab.txt` | `96a18f99b578014863af5b9d5b95d300817f8d87de9ce38299641c7ec8acd89e` |
| `en-model.npz` | `3565222e2396ccae40bc671fa48f62ffda6829541a39cdca1085beab0c7b6685` |
| `en-vocab.txt` | `6c1d382b0e2888908e1333ed13e0e3f18ad02ccd75ad94074732c82355e6ed25` |

There is no copy protection and no extra condition on these files.

## Format

`vocab.txt` holds one word per line. The word on line *n* (counted from 0) has the number *n* + 2; 0 is the start or end
of a sentence, 1 an unknown word. `model.npz` is a NumPy archive, with *V* the number of words plus 2:

| Array | Content |
|---|---|
| `V` | *V* |
| `uni` | count of each word in the sentences |
| `sub` | count of each word in the subtitles |
| `uT` | number of different words seen after each word |
| `bk`, `bc` | pairs of words, as `first * V + second`, sorted, and their counts |
| `bT` | number of different words seen after each pair |
| `tk`, `tc` | triples of words, as `(first * V + second) * V + third`, sorted, and their counts |

Pairs and triples seen only once are left out; `uT` and `bT` were counted before that.

The vocabulary comes from real texts and was not filtered for coarse or offensive words.

## Sources

The counts are derived from the works below (changes made: words filtered, rare sequences removed, counts merged). Please
keep these credits when you redistribute the files or something made from them.

- [FrequencyWords](https://github.com/hermitdave/FrequencyWords) by Hermit Dave, lists `fr_50k` and `en_50k` of 2018,
  CC BY-SA 4.0. Its counts come from the OpenSubtitles 2018 corpus of OPUS, made of subtitles from
  [OpenSubtitles.org](http://www.opensubtitles.org/) (P. Lison and J. Tiedemann, 2016, *OpenSubtitles2016: Extracting
  Large Parallel Corpora from Movie and TV Subtitles*, LREC 2016).
- [Wikipedia](https://www.wikipedia.org/), French and English, articles as of 1 November 2023, by the Wikipedia
  contributors, CC BY-SA 4.0 (and GFDL): Wikimedia's export `wikimedia/wikipedia` on Hugging Face, files
  `20231101.fr/train-00008-of-00017` and `20231101.en/train-00010-of-00041`.
- [Tatoeba](https://tatoeba.org/), sentences by the Tatoeba contributors,
  [CC BY 2.0 FR](https://creativecommons.org/licenses/by/2.0/fr/), in the monolingual files `fr` and `en` of OPUS Tatoeba
  v2023-04-12 (J. Tiedemann, 2012, *Parallel Data, Tools and Interfaces in OPUS*, LREC 2012).
