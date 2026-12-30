---
layout: post
title:  "rrdf 1.5: Accessing SMW SPARQL end points behind LDAP authentication"
date:   2011-09-25
blogger-link: https://chem-bla-ics.blogspot.com/2011/09/rrdf-15-accessing-smw-sparql-end-points.html
doi: 10.59350/w1dvp-3zz88
image: /blog/assets/images/pkas.png
tags: jena rstats semweb sparql toxbank
---

We are using a [Semantic MediaWiki](http://semantic-mediawiki.org/wiki/Semantic_MediaWiki)
(SMW) for the Gold Compound selection task by the [ToxBank](http://chem-bla-ics.blogspot.com/2011/03/toxbank-data-warehouse-for.html)
in the [SEURAT-1](http://www.seurat-1.eu/) cluster, funded by [Colipa](http://www.colipa.eu/)
and the EC. I do stress that despite being funded by Colipa, they have no control
over my research; they just co-fund it. This Gold Compound wiki is hidden behind
a *cluster agreement*-wall, which is implemented with HTTP Basic Auth on the
front, and [LDAP](http://en.wikipedia.org/wiki/Lightweight_Directory_Access_Protocol)
authentication (at some point this data will become Open) in the background.
That actually combines nicely with (S)MW, and automatically logs in people into
their (linked) wiki account.

Now, the great thing about SMW is that it is machine readable. It basically
allows you a custom [DBPedia](http://dbpedia.org/About), and I am using this
to capture knowledge from the NanoQSAR literature, as blogged in [*Importing
Nanotoxicity Data with SPARQL into R for analysis*](http://chem-bla-ics.blogspot.com/2011/06/importing-nanotoxicity-data-with-sparql.html).
It turned out that the SMW wiki is simply using 'basic HTTP authentication'
for the part between web server and web client (thanx to chats with [Nina](http://www.ideaconsult.net/web/ngn/blogs)),
and LDAP between web server and authentication server. That meant that doing
the authentication in [Jena](http://jena.sourceforge.net/) was trivial too,
and I could simply use [QueryEngineHTTP.setBasicAuthentication()](http://openjena.org/ARQ/javadoc/com/hp/hpl/jena/sparql/engine/http/QueryEngineHTTP.html#setBasicAuthentication%28java.lang.String,%20char[]%29).

I updated [rrdf](http://cran.r-project.org/web/packages/rrdf/index.html) to
version 1.5 to support this too (see [this patch](https://github.com/egonw/rrdf/commit/c5bc0010901701ef17359235a3a560c0de62e873#diff-0);
and thanx to [Kurt Hornik](http://statmath.wu.ac.at/~hornik/) for taking care
of the [CRAN](http://cran.r-project.org/) incoming/). This mean that I can now
extract Gold Compound data directly into my favorite statistics software [R](http://www.r-project.org/)
(but it would equally work with other tools that have [SPARQL](http://en.wikipedia.org/wiki/SPARQL)
support, like [Bioclipse](http://www.bioclipse.net/)), and do all sorts of fun
stuff with the data, like validation, consistency checking, data mining, you
name it. Like plotting [pKa](http://en.wikipedia.org/wiki/Acid_dissociation_constant)
values (with rather uninformative segments :):

![](/blog/assets/images/pkas.png)

The wiki uses the [RDFIO](http://www.mediawiki.org/wiki/Extension:RDFIO) extension
for SMW written by my former M.Sc. student at [Uppsala University](http://farmbio.uu.se/),
[Samuel](http://saml.rilspace.org/), who [presented](http://saml.rilspace.org/my-smwcon-fall-2011-talk)
this module at [SMWCon](http://semantic-mediawiki.org/wiki/SMWCon_Fall_2011)
last week.

SEURAT-1 GCWG and ToxBank members can email me for details on how to link the
Gold Compound wiki to R (or other software). But it basically comes down to
running command like this:

```R
library(rrdf)
predicates = sparql.remote(
  someSemanticWiki,
  "SELECT DISTINCT ?predication WHERE { [] ?predicate [] }",
  user="user", password="password"
)
```
