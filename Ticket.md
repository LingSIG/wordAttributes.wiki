## Quick links:
1. [diff of the pull request](https://github.com/LingSIG/TEI/pull/2/files)
1. (static!) [text of the relevant chapter](https://lingsig.github.io/wordAttributes/html/AI.html#AILC)
1. (static!) [documentation of att.linguistic](https://lingsig.github.io/wordAttributes/html/ref-att.linguistic.html)
1. [[Susanne's note|regAttribute]] on the motivation for introducing the option of using `@reg` in synergy with the rest of the current proposal

## Ticket
The text below will be posted as an Issue (a feature request) to the TEI tracker.

### Context and motivation

The topic of the perceived inadequacy of the vanilla TEI recommendations (including the "Corpus" extension available from Roma) for building technologically effective, rather than merely theoretically "nice", linguistic resources has stirred some of the TEI community for years, essentially ever since the massively successful fork of the early TEI called CES (Corpus Encoding Standard). (X)CES and its variants have dominated the scene of light-weight language resources for years, gathering a large group of followers and producing an immense (for that time) amount of linguistic encoding.

Today, the TEI has a chance to take back a large part of the language resource market and to present an attractive offer not only to linguists as such, but also to philologists and text technologists who appreciate the added value that comes from enriching the existing structural markup with linguistic information. Especially in resources that already use the `<w>` element, enrichment with part-of-speech information in addition to lemma identification drastically expands search options, sorting of the results, or investigating author-specific traits. Being able to provide local information on regularized forms affects search and display and makes the system far more user-friendly and useful.

Efforts targeting the enhancement of TEI markup for lexical resources as well as for constructing structurally robust linguistic annotation are the topics of other projects that the LingSIG is involved in. In this very ticket, we concentrate on the minimal extensions to the attribute repertoire of `<w>`, aiming at a compromise between the needs of modern-day language technology and the tendency to keep extensions to the mainstream TEI in check.

### Description of the proposed additions
We propose an attribute class that `<w>` by default should, and other token-level elements can, be added to in order to facilitate the addition of linguistic information. In this way, this proposal addresses both the future uses (extending the TEI offer towards corpus linguists) as well as the existing resources (enriching the existing markup with basic linguistic annotation).

The proposed class, att.linguistic, contains first of all two linguistic attributes originally defined inside `<w>`, namely @lemma and @lemmaRef. In addition to these, we suggest to add the following: 

* `@pos` (for part-of-speech)
* `@msd` (for morphosyntactic description)
* `@reg` (for the normalized form in e.g. historical corpora)
* `@join` to signal the absence of whitespace next to the element -- this is meant for all non-mixed-content contexts where the whitespace information is not conveyed by the actual presence of whitespace characters

#### pos and msd
"POS" stands for "part of speech" and the attribute contains a symbol that classifies the content of the given `<w>` in opposition to other elements in the POS space, according to predefined criteria (typically a mixture of lexical, syntactic, and semantic ones). Typical, textbook-level parts of speech include the familiar "noun" and "verb", but for linguistic-technological purposes the divisions are more fine-grained. The number of symbols in a tagset depends on what criteria are taken into account and on how much morphosyntactic information is mixed into the POS tagset (the latter is possible practically only in languages with relatively simple morphosyntax). A very simple repertoire of POS values can be found in the so-called [Universal POS Tagset](http://universaldependencies.org/u/pos/), where no morphosyntactic information is present. On the other end of the scale, one could place e.g. the [CLAWS-8 tagset](http://ucrel.lancs.ac.uk/claws8tags.pdf), which mixes parts of speech with morphosyntax, and thus distinguishes, e.g., between "base form of a lexical verb" and "past tense of a lexical verb" and "past participle of lexical verb" (all three of which would be just a "verb" in the 'Universal Tagset'). We mention this information here in order to explain why, for certain languages, for certain uses, and for certain tools, POS information and morphosyntactic information can be merged.

Most parts of speech have sets of morphological or morphosyntactic categories associated with them (prepositions in English do not, verbs do). Information on the particular values of those categories constitutes morphosyntactic description and `@msd` is the place for it. Recall that some extended POS tagsets incorporate morphosyntactic description directly, but that is not an option for all languages. Tens of projects have followed the CES guidelines which distinguish between POS and MSD. See [the original CES documentation (only mildly helpful)](https://www.cs.vassar.edu/CES/CES1-4.5.html#ToCmsd) and a [fragment of T. Erjavec's tutorial on morphosyntactic tagging](http://nl.ijs.si/ME/Vault/CD/docs/mte-d23f/node5.html) for the Multext-East project (using CES at that time, note that 'ctag' was CES's name for 'pos'):

```xml
  <tok type=WORD>
      <orth>glass</orth>
      <disamb><base>glass</base><msd>Afp</msd><ctag>ADJE</ctag></disamb>
      <lex><base>glass</base><msd>Afp</msd><ctag>ADJE</ctag></lex>
      <lex><base>glass</base><msd>Ncns</msd><ctag>NN</ctag></lex>
     </tok>
```
Above, `<lex>` lists output of the morphological analyser, whereas `<disamb>` encloses a disambiguated sequence. This is still mild, now compare a case from the [National Corpus of Polish](http://nlp.ipipan.waw.pl/TEI4NKJP/) (file `ann_morphosyntax.xml`; warning: the file is HUGE), a set of potential interpretations of the adjectival form 'kategoryczne':

```xml
       <f name="interps">
          <fs type="lex" xml:id="morph_p-7.208-seg_0-lex">
           <f name="base">
            <string>kategoryczny</string>
           </f>
           <f name="ctag">
            <symbol value="adj"/>
           </f>
           <f name="msd">
            <vAlt>
             <symbol value="pl:nom:m2:pos"/>
             <symbol value="pl:nom:m3:pos"/>
             <symbol value="pl:nom:f:pos"/>
             <symbol value="sg:nom:n:pos"/>
             <symbol value="pl:nom:n:pos"/>
             <symbol value="pl:acc:m2:pos"/>
             <symbol value="pl:acc:m3:pos"/>
             <symbol value="pl:acc:f:pos"/>
             <symbol value="sg:acc:n:pos"/>
             <symbol value="pl:acc:n:pos"/>
             <symbol value="pl:voc:m2:pos"/>
             <symbol value="pl:voc:m3:pos"/>
             <symbol value="pl:voc:f:pos"/>
             <symbol value="sg:voc:n:pos"/>
             <symbol value="pl:voc:n:pos"/>
            </vAlt>
           </f>
          </fs>
        </f>
```
The first option denotes a bundle of features "plural+nominative+animate masculine+positive" (see the [tagset documentation](http://nkjp.pl/poliqarp/help/ense2.html) for other categories and values).

Among current approaches to linguistic encoding, Universal Dependencies distinguish strictly between [POS](http://universaldependencies.org/u/pos/all.html) and morphosyntactic [features](http://universaldependencies.org/u/feat/all.html).

#### reg
The `@reg` attribute is argued for in a separate [[note by Susanne Haaf|regAttribute]].
The key issue to bear in mind is: we are looking for an encoding compromise that will allow numerous language encoding projects to embrace TEI nearly out-of-the-box.

#### join
Consider a version of an example used in Chapter 17: "What did you make up?" (unlike the Guidelines, we retain the punctuation).
```xml
<s><w>What</w> <w>did</w> <w>you</w> <w xml:id="mk01">make</w> <w xml:id="up01">up</w><pc>?</pc></s>
```
Now contrast this with the version actually provided there (we add the `<pc>` for completeness, but the argument would hold for `<w>` as well, in compounds written together, but commonly analysed as composed of separate tokens).
```xml
<s>
 <w>What</w>
 <w>did</w>
 <w>you</w>
 <w>make</w>
 <w>up</w>
 <pc>?</pc>
</s>
```
The first, inline example provides more information than the second -- it uses additional typographical markup, namely whitespace. The second, sequential example only lists the tokens in the order found in the sentence, but loses the information on the lack (or the presence) of whitespace (note also that in some cases, we want to render the original text _as it was written_ rather than as it should be written, with proper management of whitespace -- this is to eliminate speculation on the default use of punctuation characters, because that is completely orthogonal to the issue at hand; or think about compounds sometimes spelt with an intervening whitespace, and sometimes without -- the information is lost during the mapping from inline into sequential representation).

In order to preserve this kind of information, we adopt the `@join` attribute from ISO MAF (Morphological Annotation Framework, ISO 24611:2012), with the values: 'left', 'right', and 'both'. With this attribute, our sequential example would be rendered as follows:
```xml
<s>
 <w>What</w>
 <w>did</w>
 <w>you</w>
 <w>make</w>
 <w join="right">up</w>
 <pc join="left">?</pc>
</s>
```

Two issues arise: (1) do we suggest that `<pc>` should also be a member of the proposed class? Ideally yes, because the existing literary markup uses them often and they are also the subject of linguistic analysis. Please see the section on potential strategies at the end of the ticket. (2) Is it not redundant to mark the absence of whitespace on two elements? Answer: from the top-down, global perspective, it is. From the bottom-up, "streamable" perspective, it is not redundant, and it is the latter perspective that we assume overall: we want to make the TEI more attractive for the linguistic enrichment of massive amounts of text that are submitted to rapid processing in a streaming fashion. Nothing precludes project-specific approaches to this, if the `@join` attribute is available on `<pc>` as well.

### Existing alternatives to the proposed attributes
It might be suggested that the existing attributes `@ana`, `@corresp` and `@type` can be used for the purpose of providing lightweight linguistic markup. This section argues against that suggestion on several grounds.

#### A fixed, homogeneous set of linguistic features
Especially in the existing literary resources, which may become subject to enrichment with linguistic markup, the three attributes above, in any combination, may have already been put to work for the purposes of literary analysis, prosopography, etc. In such cases, the devil-advocate suggestion would be "use those of them that happen to be available and squeeze linguistic analysis into them". Such an approach, however, would immediately lead to heterogeneity exactly where we need order and homogeneity: linguistic annotation would generally start with information on lemma, POS, often also morphosyntactic description and (especially for texts with non-standardized orthography) the regularized form. The set of terms used to name these features is quite well established among linguists. Giving up this homogeneity already at the start in favour of _ad hoc_ arrangements would have severe effects on the interoperability of the resulting corpora.

Our goal here is to provide a structured and well-documented proposal for information containers which represent basic and frequent features of linguistic analysis, and in doing so, to increase the attractiveness of the TEI for those interested in quickly and efficiently creating resources with lightweight linguistic markup, than enhancing the feeling that "anything goes".

Reserving some of the generic attributes for linguistic purposes would mean (a) removing them from the general pool of attributes available for non-linguistic uses and (b) cutting off some of the legacy literary resources that already use those attributes.

#### Avoiding pointers
Finally, `@ana` and `@corresp` are pointer-based, and a large part of our motivation is to create a _processing-friendly_ and _self-contained_ system, with no need of pulling information from any outside sources.

Consider an example from [section 17.4](http://www.tei-c.org/release/doc/tei-p5-doc/en/html/AI.html#AILA) (v. 3.1.0, generated on 2016-12-15):

```xml
<s>
 <w ana="#AT0">The </w>
 <w ana="#NN1">victim</w>
 <w ana="#POS">'s</w>
 <w ana="#NN2">friends </w>
 <w ana="#VVD">told </w>
 <w ana="#NN2">police </w>
 <w ana="#CJT">that </w>
 <w ana="#NP0">Kruger </w>
 <w ana="#VVD">drove </w>
 <w ana="#PRP">into </w>
 <w ana="#AT0">the </w>
 <w ana="#NN1">quarry </w>
 <w ana="#CJC">and </w>
 <w ana="#AV0">never </w>
 <w ana="#VVD">surfaced</w>
</s>
```

We set aside the absolutely non-linguistic practice of random inclusion of the following whitespace inside `<w>`, which betrays the made-up status of this example, and focus on the use of `@ana` here. The pointers in the examples are resolved in <interpGrp> within the TEI Header. For POS tagging this means, on average, minimally about 50 URIs to resolve within the TEI Header (50 for the German basic STTS, over 160 for the English CLAWS-8). In practice, however, for efficient further processing, analysis tools would probably just have to be adjusted to not resolve the links but rather pre-parse them by cutting off the leading '#' and treat the rest as atomic values (comprising all the information needed for most scenarios). Thus, the original TEI design would be circumvented for pragmatic reasons.

Next, the question would be where to place the results of further analysis, such as morphosyntactic information. POS and MSD could be packed into a single @ana attribute, probably as a sequence of two URIs (and we put aside the fact that attaching semantics to a position in a chain of URIs inside a single attribute value smells of malpractice): the Polish example of multiple values of @msd is by no means an extreme one -- the number of combinations is literally in the order of hundreds. Do we expect that all these URIs are resolvable somewhere in the corpus header? And if we do not assume that, but rather treat the leading '#' as a necessity imposed by the datatype of the attribute, it means that in practice we're saying, "well, if you want to encode your corpus in the TEI, we have this kludge here prepared for you, you just need to pretend that these URLs aren't URLs...". Note also that we can only offer this kludge to freshly built corpora that haven't used `@ana` for any other purpose -- but why build a fresh corpus upon kludges?

Summing up, aside from resigning from the proposed homogeneity of feature names and feature values that we focused on in the previous section, `@ana` _could_ be made to work for the indicated purpose in a project that would (i) clearly narrow its semantics (as we can see in ch. 17, `@ana` is used for many purposes, including various kinds of literary analysis) and that would adjust its analysis tools not to resolve the links but rather to pre-parse them by cutting off the leading '#' and treat the rest as atomic values. But this shows exactly how and where our suggestion is superior: first of all, the above scenario works only for corpora that have been designed for (sparse) linguistic markup from the beginning: the attribute `@ana` is not used for literary analysis there, and processing/analysis tools must be sensitive to the internal make-up of its value. This alone excludes legacy literary corpora and off-the-shelf linguistic tools. 

### Potential deployment strategies
This section sketches a minimal approach, and we expect and hope that the Council would advise on the ultimate scope of the additions.

Minimally, we expect that the only impact visible in the schema will be four new attributes usable for the `<w>` element. Because these attributes are (together with `@lemma` and `lemmaRef`) gathered into a separate class, however, they will be available to ODD designers for inclusion into other elements. So, for example, people who plan to base their tokenization on the `<seg>` element, will be able to add it to `att.linguistic`. Those who would rather stay with `<w>` may choose to add `<pc>` there (most if not all POS tagsets provide one or several POS symbols for punctuation marks, and the common value of MSD for them is "--").

This is not to say that we have something against adding `<pc>` and `<seg>` to this class from the start -- in fact, we would be quite happy to see that happen. But a minimalistic approach sketched above is already a vast improvement on the current state of affairs and opens up a very simple path of further customization.

### Illustration
The fragment below comes from "[His Majesties declaration: to all his loving subjects, of the causes which moved him to dissolve the last Parliament. Published by His Majesties speciall command](https://github.com/martinmueller39/English-Civil-War/blob/master/A22/A22757.xml)", part of TCP Phase I, 1640-1660 texts, published on GitHub by Martin Mueller in the English-Civil-War repository, with some enhancement in the form of the `@join` attribute:
```xml
<p xml:id="A22757e-50">
  <w lemma="publish" pos="j_vn" reg="Published" xml:id="A22757-001-b-0230">Published</w>
  <w lemma="by" pos="acp-p" reg="by" xml:id="A22757-001-b-0240">by</w>
  <w lemma="his" pos="po" reg="his" xml:id="A22757-001-b-0250">His</w>
  <w lemma="majesty" pos="n1g" reg="majesty's" xml:id="A22757-001-b-0260">Majesties</w>
  <w lemma="special" pos="j" reg="special" xml:id="A22757-001-b-0270">speciall</w>
  <w lemma="command" pos="n1" reg="command" xml:id="A22757-001-b-0280" join="right">command</w>
  <pc unit="sentence" xml:id="A22757-001-b-0290">.</pc>
</p>
```

The next fragment comes from "[A most notable and worthy example of an vngratious sonne, who in the pride of his hart denied his owne father and how God for his offence turned his meate into loathsome toades. To the tune of Lord Darley.](https://github.com/martinmueller39/Early17thcentury/blob/master/ma-1610/mabd-A00476.xml)", part of the [EarlyPrints](https://github.com/martinmueller39/Early17thcentury) repository.

```xml
<l xml:id="mabd-e110">
  <w lemma="to" pos="acp-cs" reg="to" xml:id="mabd-001-a-0880">to</w>
  <w lemma="weep" pos="vvi" reg="weep" xml:id="mabd-001-a-0890">weepe</w>
  <w lemma="and" pos="cc" reg="and" xml:id="mabd-001-a-0900">and</w>
  <w lemma="wring" pos="vvi" reg="wring" xml:id="mabd-001-a-0910">wring</w>
  <w lemma="their" pos="po" reg="their" xml:id="mabd-001-a-0920">their</w>
  <w lemma="hand" pos="n2" reg="hands" join="right" xml:id="mabd-001-a-0930">handes</w>
  <pc unit="sentence" xml:id="mabd-001-a-0940">.</pc>
</l>
```