## Quick links:
1. [diff of the pull request](https://github.com/LingSIG/TEI/pull/2/files)
1. (static!) [text of the relevant chapter](https://lingsig.github.io/wordAttributes/html/AI.html#AILC)
1. (static!) [documentation of att.linguistic](https://lingsig.github.io/wordAttributes/html/ref-att.linguistic.html)
1. [[Susanne's note|regAttribute]] on the motivation for introducing the option of using `@reg` in synergy with the rest of the current proposal

## Ticket
The text below will be posted as an Issue (a feature request) to the TEI tracker.

### Context and motivation

The topic of the perceived inadequacy of the vanilla TEI recommendations (including the "Corpus" extension available from Roma) for building technologically effective (rather than merely theoretically "nice") linguistic resources has stirred some of the TEI community for years, essentially ever since the massively successful fork of the early TEI called CES (Corpus Encoding Standard). (X)CES and its variants have dominated the scene of light-weight language resources for years, gathering a large group of followers and producing an immense (for that time) amount of linguistic encoding.

Today, the TEI has a chance to take back a large part of the language resource market and to present an attractive offer not only to linguists as such, but also to philologists and text technologists who appreciate the added value that comes from enriching the existing structural markup with linguistic information. Especially in resources that already use the `<w>` element, enrichment with part-of-speech information in addition to lemma identification drastically expands search the search options, sorting of the results or investigating author-specific traits. Being able to provide local information on regularized forms affects search and display and makes the system far more user-friendly and useful.

Efforts targeting the enhancement of TEI markup for lexical resources as well as for constructing structurally robust linguistic annotation are the topics of other projects that the LingSIG is involved in. In this very ticket, we concentrate on the minimal extensions to the attribute repertoire of `<w>`, aiming at a compromise between the needs of modern-day language technology and the tendency to keep extensions to the mainstream TEI in check.

### Description of the proposed additions
We propose an attribute class that `<w>` by default should, and other token-level elements can, be added to in order to facilitate the addition of linguistic information. In this way, this proposal addresses both the future uses (extending the TEI offer towards corpus linguists) as well as the existing resources (enriching the existing markup with basic linguistic annotation).

The proposed class, att.linguistic, contains first of all two linguistic attributes originally defined inside `<w>`, namely @lemma and @lemmaRef. In addition to these, we suggest the following: 

* `@pos` (for part-of-speech)
* `@msd` (for morphosyntactic description)
* `@reg` (for the normalized form in e.g. historical corpora)
* `@join` to signal the absence of whitespace next to the element -- this is meant for all non-mixed-content contexts where the whitespace information is not conveyed by the actual presence of whitespace characters

### Existing alternatives to the proposed attributes
It might be suggested that the existing attributes `@ana`, `@corresp` and `@type` can be used for the purpose of providing lightweight linguistic markup. This section argues against that suggestion on several grounds.

Especially in literary resources that thanks to our proposal may easily be enriched with linguistic markup, the three attributes above, in any combination, may have already been put to work for the purposes of literary analysis, prosopography, etc. In such cases, the devil-advocate suggestion would be "use those of them that happen to be available and squeeze linguistic analysis into them". This is by all means a valid last-resort strategy, but the present proposal aims at creating well-defined and user-friendly (thus easily processable) information containers that enhance the attractiveness of the TEI for the purpose of linguistic markup rather than enhancing the feeling that "anything goes". Reserving some of these attributes for our purposes (aside from being impossible for reasons mentioned below, but let us assume that nevertheless, for the sake of argument) would mean (a) removing them from the general pool of attributes available for non-linguistic uses and (b) cutting off some of the legacy literary resources that already use those attributes.

Furthermore, delegating linguistic markup to these arguments means opening the way to ad-hoc applications, while our goal, to repeat, is to provide a structured and well-documented proposal for information containers which represent basic and frequent features of linguistic analysis.

Finally, `@ana` and `@corresp` are pointer-based, and a large part of our motivation is to create a _processing-friendly_ and _self-contained_ system, with no need of pulling information from any outside sources.

--------------
Action points remaining from the list constructed during Susanne and Piotr's telco:
* we will use Martin's and Susanne's data for the initial illustration of the proposal; once it is there, we will count on the community to supply more examples, also those with `@feats`

* Susanne has a real-life argument for why it would be a blessing to be able to use `@reg` as an attribute instead of deploying the complex element-level choice/reg machinery

* we drop `@head`, because once you have that, you also need to have an information container for the label,and that pulls us too far into graph encoding and negatively affects the chances of this ticket to get accepted



* `@pos`, `@feats` and `@reg` will be `teidata.text`, while `@join` will have a closed list of options (right, left, both)

* collecting these information containers into a single attribute class will make it easy to extend the existing (e.g. literary) resources which use both `<w>` and `<pc>`, because most of the properties discussed here are applied to punctuation marks by linguistic annotation tools (a fullstop has a lemma and a pos, and taggers standardly use a "-" or equivalent for their `@feats`).