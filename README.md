# Summary

The Danish UD treebank is a conversion of the Danish Dependency Treebank.

# Introduction

The Danish UD treebank has been converted from the Danish
Dependency Treebank (Buch-Kromman,2003) into Universal Dependencies
(UD). It consists of 5,512 sentences (100k words). The Danish
source texts and the Danish part-of-speech tags were created by the PAROLE-DK
project (Keson 1998) by the Danish Society for Language and Literature.

In the DDT formalism, determiners head nouns, and auxiliaries head
verbs. In order to promote content words to heads, we have applied a
cascade of graph transformations that make function words (determiners,
auxiliaries, conjunctions, etc) leaves in the dependency tree, instead
of intermediate elements between content heads.

The part-of-speech tags and labels from the original treebank have been
partially converted using mappings, and partially using the new
calculated tree structure as a reference to assign labels.

The Danish Dependency Treebank was released under the GNU GPL license, hence that license
can be used for UD_Danish as well. However, since GPL is more suitable for programs than for
data (see https://github.com/UniversalDependencies/docs/issues/296 for a discussion), we asked
for and Matthias Buch-Kromann was kind enough to grant the permission to use the Creative Commons
license as an alternative.

# Data split

The sentences of DDT come from the documents of the Copenhagen Dependency Treebank
(CDT). In earlier releases, the sentences of a document were spread over the training,
development and test data, so a model trained on the training data had seen other
sentences of the same documents as the test sentences. For instance, 10% of the named
entities in the test sentences also occur in a training sentence from the same
document. This is described in more detail in
https://centre-for-humanities-computing.github.io/DaCy/blog/2026-11-25-train-test-split/index.html.

The sentences are now grouped into their documents, in the order of the text, and the
split follows the documents, as recommended in the UD guidelines: the test data has
at least 10K words, the development data 10% of the remaining words, and the rest is
training data. The split is stratified by the medium of the documents in the PAROLE
corpus (newspaper, book, magazine and the rest), so each medium has about the same
share of each part. 75 sentences could not be placed in a document and are documents
of their own.

Each document starts with a `newdoc id` (`cdt-` and the number of the CDT document,
or `unplaced-` for the sentences that could not be placed) and the medium, genre and
topic of the text in the PAROLE corpus, as `meta::medium`, `meta::genre` and
`meta::topic`. The `sent_id` of each sentence is the document id and the position of
the sentence in the document, and the sentence id of earlier releases is kept as
`orig_sent_id`.

The same split is used in the dataset https://huggingface.co/datasets/chcaa/dacy-data,
which also adds coreference (DaCoref) to the documents.

# Named entities

The MISC column contains the named entities of DaNE (Hvingelby et al., 2020), which
annotates all sentences of DDT with the entity types `PER`, `LOC`, `ORG` and `MISC`. The
entities are given as BIO tags in the attribute `name`, as in the Norwegian treebanks
annotated with NorNE: `name=B-PER` for the first token of a person name, `name=I-PER`
for the following tokens, and `name=O` for tokens outside a named entity.

# Acknowledgments

Contributors

- Anders Johannsen
- Héctor Martínez Alonso
- Rasmus Hvingelby
- Amalie Brogaard Pauli
- Maria Barrett
- Christina Rosted
- Lasse Malm Lidegaard
- Anders Søgaard
- Kenneth Enevoldsen
- Barbara Plank

## References

* Johannsen, Anders, Martínez Alonso, Héctor and Plank, Barbara.
  "Universal Dependencies for Danish". TLT14, 2015.

* Buch-Kromann, Matthias T., Line Mikkelsen, and Stine Kern Lynge.
  "Danish dependency treebank.". TLT. 2003.

* Hvingelby, Rasmus, Amalie Brogaard Pauli, Maria Barrett, Christina Rosted, Lasse
  Malm Lidegaard, and Anders Søgaard. "DaNE: A Named Entity Resource for Danish".
  LREC 2020.

* Keson, Britt (1998). Documentation of The Danish Morpho-syntactically Tagged PAROLE Corpus.
Technical report, DSL

# License

GNU Public License, version 2 OR
CC BY-SA 4.0

# BASIC STATISTICS

Tree count:  5512
Word count:  100733
Token count: 100733
Dep. relations: 39 of which 5 language specific
POS tags: 17
Category=value feature pairs: 46

# CHANGELOG

### NOTES FOR THE NEXT RELEASE

- new data split that keeps the documents of CDT together and is stratified by the
  medium of the texts (see "Data split"); the annotation of the sentences is unchanged
- the sentences are grouped into documents, with `newdoc id` and the PAROLE medium,
  genre and topic of each document as `meta::` comments
- new sentence ids, with the previous ids as `orig_sent_id`
- added the named entities of DaNE as BIO tags in MISC (`name=B-PER`, ...)

### NOTES FOR RELEASE 2.11

- reattached nonprojective punctuation using udapy ud.FixPunct
- replaced goeswith relations that were used wrongly between number and %
- fixed left-headed appos relations
- fixed numeral-like ADJ to NUM
- fixed: clausal (VERB) adverbial modifiers should be advcl, not advmod
- fixed: nominal (NOUN|PROPN|PRON|DET|NUM) adverbial modifiers should be obl, not advmod
- fixed non-leaf case and mark
- fixed: pronouns cannot be mark

### NOTES FOR RELEASE 2.8
- adverbs attach as advmod, not obl
- obl:lmod instead of obl:loc (compatibility with other languages)

### NOTES FOR RELEASE 2.0
Changes for this version include:
- CCONJ attach to the second conjunct
- harmonized POS and labels to v2.0
- added obl / nmod distinction
- resolved punctuation bugs
- included ~4K words from the trailing train section into test and dev, marked with
  dev2 and test2 in the sentence comments

next release should improve the labels of subordinate clauses,
and resolve the attachment of relative clauses dependending
on pronouns like "det".

### NOTES FOR RELEASE 1.2

From v1.1 to v1.2, many improvements were made and integrated in the
conversion scripts. In particular, we split multiword units, fixed
issues with AUX and DET (some words that are not closed-class items
were labeled as such), changed the headness of infinitive phrases (for
at gøre), and added heuristics to introduce clausal dependency
relations. Further smaller modifications include the change of POS for
"som" and "der" from PART to "PRON", and fixing the lemma of quotes
from HTML-escaping to plain quotes (&quot => "). Release v1.1
contained many "dep" relations for constructions that were not yet
labeled in the first release (e.g. clausal dependents). The current
release reduces the number of "dep" rels significantly, from over 7k
in v1.1 to only 77 remaining cases in v1.2.

### NOTES FOR RELEASE 1.1 (first release for UD_Danish) -- 2015-05-15

This first release contains the original tokenization of DDT, where
multiword units like *i_dag* (today) or *selv_om* (even though) have
been underscored together. These units are made up of more than one
syntactic word and need to be split, with a subsequent reattaching of
the dependency tree, for the treebank to be fully compliant with UD
tokenization.

Relations across clauses are not labeled in this scheme, i.e., the
current conversion does not assign labels like csubj.



-------------------------------------------------------------------------------
# ARCHIVE: LICENSE PERMISSION, from Matthias Buch-Kromann, 11 Sep 2016:

Dear Dan,

The GPL seemed to be the best (and possibly only) license around when we
created the DDT a long time ago. But I certainly don't mind
double-licensing the DDT under a CC-BY license as well. Is there anything
you want me to do, other than giving you this permission in an email as I
have done now?

Best regards,
Matthias


On Fri, Sep 9, 2016 at 10:58 PM, Dan Zeman <zeman@ufal.mff.cuni.cz> wrote:

> Dear Matthias,
>
> I am writing to you regarding the license of the Danish Dependency
> Treebank. We have been playing with this data, converting it first to the
> Prague style in the HamleDT project (http://ufal.mff.cuni.cz/hamledt),
> then Barbara Plank and others converted it to Universal Dependencies (
> http://universaldependencies.org/).
>
> All this happened with the GPL license in mind, which means we also attach
> the same license to any conversions we create. However, the vast majority
> of treebanks in UD are under one of the CreativeCommons licenses, and there
> is now a discussion about how much GPL is actually suitable for data (as
> opposed to software code). The discussion is here:
>
> https://github.com/UniversalDependencies/docs/issues/296#issuecomment-
> 245569728
>
> Hence I was wondering whether you would mind allowing a CreativeCommons
> license as an alternative to GPL?
>
> Thanks and all the best,
>
> Dan Zeman
-------------------------------------------------------------------------------



<pre>
=== Machine-readable metadata (DO NOT REMOVE!) ================================
Data available since: UD v1.1
License: CC BY-SA 4.0
Includes text: yes
Parallel: no
Genre: news fiction spoken nonfiction
Lemmas: converted from manual
UPOS: converted from manual
XPOS: not available
Features: converted from manual
Relations: converted from manual
Contributors: Johannsen, Anders; Martínez Alonso, Héctor; Hvingelby, Rasmus; Pauli, Amalie Brogaard; Barrett, Maria; Rosted, Christina; Lidegaard, Lasse Malm; Søgaard, Anders; Enevoldsen, Kenneth; Plank, Barbara
Contributing: here
Contact: zeman@ufal.mff.cuni.cz
===============================================================================
</pre>
