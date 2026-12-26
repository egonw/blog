---
layout: post
title:  "How should we draw that sulfur anyway?"
date:   2011-09-06
blogger-link: https://chem-bla-ics.blogspot.com/2011/09/how-should-we-draw-that-sulfur-anyway.html
doi: 10.59350/9c0qs-j4a14
image: /blog/assets/images/Sanyl.png
tags: cdk cheminf chemistry
---

I yesterday asked about the [existence of a particular sulfur compound](http://chem-bla-ics.blogspot.com/2011/09/does-this-sulphur-compound-even-exist.html).
Reference to it has not been found so far (a [patent](http://www.surechem.org/index.php?Action=document&docId=2895236&db=USPTO&tab=imag&lang=EN&db_query=4%3A2%3A0%3A%3A4%3A2%3A0%3A%3A4%3A2%3A0%3A&markupType=all)
was by Chris in the comments yesterday), but only shows a related compound),
but thanx to those who looked into it! [Nina](http://www.ideaconsult.net/web/ngn/blogs/-/blogs)
asked a colleague (organic chemist) who told us the compound could exist, and
pointed out that the sulfur in fact has a lone pair (much like the [sulfoxide](http://en.wikipedia.org/wiki/Sulfoxide))
which people often do not draw. Elsewhere, [David](https://twitter.com/#!/chemlynx)
reported inconsistency between stereochemistry of the sulfur compound between
PubChem and [ChemSpider](http://www.chemspider.com/Chemical-Structure.19213735.html),
which prompted [Antony](http://www.chemconnector.com/) noted that both structures
[give the same InChI](https://twitter.com/#!/ChemConnector/status/110881132106629120)
nevertheless.

Now, recall the lengthy [write up by Brecher](http://www.iupac.org/publications/pac/78/10/1897/)
on correctly drawing stereochemistry (which [I discussed before](http://chem-bla-ics.blogspot.com/search?q=brecher)).
I have not checked what it says about sulfurs. Also recall the discussion last
week about how sensitive the InChI code is to small angle changes with stereochemistry
perception (ping of there is online coverage; cannot find it right now).

Let's zoom in on this sulfur:

![](/blog/assets/images/Sanyl.png)

A clear tetrahedral stereochemistry is suggest, but is wrong. We must include
the lone pair too. It's stuff like this why I care so much about hydridization
hints in the [CDK](http://cdk.sf.net/). The CDK does report the lone pair on
the sulfur, but lists a sp3d2 hybridization, which seems wrong to me. Should
that not be sp3d instead, or so?

Now, importantly, is the sulfur still chiral in the true coordination? I think
it would be. The InChI library has its own opinion, causing it to give the same
InChI even if the input files show a different stereochemistry.

So, my question yesterday is very much about this sulfur. That's why we need
experimental data on existing compounds with such a sulfur. The compound I posted
yesterday just happened to be one of the lighter compounds I found in PubChem.

The search continues...
