Why do we need the `@reg` attribute?
====================================

With the usage of `//choice/reg|orig` for the annotation of regularized word forms text annotation might swell significantly since there may already be further (elaborate) annotation on token level which adds to the annotation with `<choice>`. With `<choice>` these existing annotations will then be even represented twice: once in `<reg>` and once in `<orig>`. Thus texts might be significantly extended due to such (unnecessary) repetitions. 


Example 1: Tagging of highlighting within a word 
------------------------------------------------
(here: switch from Fraktur to Antiqua typeface)

	Wohl-<hi rendition="#aq">&#x017F;tyli&#x017F;i</hi>rende

Image 1: [`<w>` with subelements](http://www.deutschestextarchiv.de/marperger_correspondent_1717/655)

Example 2: Word syllabification and hyphenation at the end of a page
-------------------------------------------------------------------
In cases of word syllabification and hyphenation at the end of a page, comparably large amounts of text material have to be included in the `<w>` element (like running titles, catchwords, pagebreaks). `<choice>` would mean even extending this by repetition. 

	<w>Flecken</w> <w>oder</w> <w>Dorff</w> 
	<w>deſ-<lb/>
		<fw place="bottom" type="catch">ſelbi-</fw>
		<pb facs="#f0672" n="656"/>
		<fw place="top" type="header">
			<hi rendition="#b"><w>Von</w> <w>der</w></hi>
			<w><hi rendition="#aq #i">Præſtan</hi><hi rendition="#b">tz</hi></w>   
			<hi rendition="#b"><w>und</w> <w>Vortreflichkeit</w></hi>
		</fw><lb/>
		&#x017F;elbigen</w> 
	<w>Landes</w>

Image 2.1: [`<w>` at page break &#x2013; part A](http://www.deutschestextarchiv.de/marperger_correspondent_1717/671)

Image 2.2: [`<w>` at page break &#x2013; part B](http://www.deutschestextarchiv.de/marperger_correspondent_1717/672)

When using `<choice>` one would always have to include the additional text parts twice in the transcription (once in `<orig>` and once in `<reg>`; and there are further tokens in the running titles as well …). Or one would have to try and find a workaround (maybe close and re-open `<choice>` and link the `<choice>`s, `<orig>`s and `<reg>`s with `@xml:id/@prev/@next` or the like).

Solution: Offer `@reg` as well and let the users decide, whether they want to use `@reg` oder `//choice/reg`