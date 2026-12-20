---
layout: post
title:  "CDK 1.4.1: the changes, the authors, and the reviewers"
date:   2011-08-11
blogger-link: https://chem-bla-ics.blogspot.com/2011/08/cdk-141-changes-authors-and-reviewers.html
doi: 10.59350/c6bnv-vmb54
image: /blog/assets/images/inchiAtomNumbers.png
tags: cdk cheminf java
---

<img src="/blog/assets/images/inchiAtomNumbers.png" style="width: 30%; display: block; margin-left: auto; margin-right: auto; float: right" />
It seems I had forgotten to blog about the stable update for [CDK](http://cdk.sf.net/) 1.4,
but here it is for 1.4.1 ([download](https://sourceforge.net/projects/cdk/files/cdk/1.4.1/)).
I also finally get fed up with searching my blog each time for those git scripts
for commit statistics to write up this post, so I now posted them in [this gist](https://gist.github.com/1139002).
I also took the opportunity to now point to [GitHub commit](https://github.com/cdk/cdk/commits/cdk-1.4.x)
pages, rather than those on [SourceForge](http://www.sf.net/).

As a decent stable update release, nothing much happened. A good part is atom
types: I added a few myself, and the first bits of work of the [patch](https://sourceforge.net/tracker/?func=detail&aid=3374133&group_id=20024&atid=320024)
by Nimish and [Gilleain](http://gilleain.blogspot.com/) in Asad's team made
it in. Nimish has done a great job over the summer to find the details (some
details are still missing, such as hybridization info for many metallic elements)
for atom types found in [KEGG](http://chem-bla-ics.blogspot.com/2011/07/kegg-subscription-model.html).
Besides some minor code clean up, only one other thing happened. The addition
of [InChINumbersTool](https://github.com/cdk/cdk/commit/abcc0), which you can
read about already in [my book](http://chem-bla-ics.blogspot.com/2011/07/groovy-cheminformatics-3rd-edition.html)
(see figure), but I'll be blogging about that pretty soon too.

* Ge final [f3a8828](https://github.com/cdk/cdk/commit/f3a8828)
* K final [8bae588](https://github.com/cdk/cdk/commit/8bae588)
* Li final [2641484](https://github.com/cdk/cdk/commit/2641484)
* Hooked in iodine atom type detection [3d4f7a5](https://github.com/cdk/cdk/commit/3d4f7a5)
* I final [82a60f0](https://github.com/cdk/cdk/commit/82a60f0)
* Na final [c2554bb](https://github.com/cdk/cdk/commit/c2554bb)
* Hooked in As atom type detection [2ed384b](https://github.com/cdk/cdk/commit/2ed384b)
* As final [f0a327d](https://github.com/cdk/cdk/commit/f0a327d)
* Si final [c3d28b6](https://github.com/cdk/cdk/commit/c3d28b6)
* Added attribution [50ef575](https://github.com/cdk/cdk/commit/50ef575)
* Moved countTestedAtomTypes() to the end, to fix the checking if all atom types
  have been tests; also added a comment that is must be the last method [229f036](https://github.com/cdk/cdk/commit/229f036)
* Mn final [105850e](https://github.com/cdk/cdk/commit/105850e)
* Added missing dependency [a872522](https://github.com/cdk/cdk/commit/a872522)
* Added a helper class to get atom number for the heavy atoms, using the InChI
  algorithm [abcc00a](https://github.com/cdk/cdk/commit/abcc00a)
* Added the P.ane atom type: 5-coordinate neutral P [90371fd](https://github.com/cdk/cdk/commit/90371fd)
* Added a sp1 phosphor type, as found in PubChem CID 138843 (reported by [Julio](http://juliopeironcely.com/))
  [d0e0bf2](https://github.com/cdk/cdk/commit/d0e0bf2)
* Added a charged phosphor type, as found in PubChem CID 20643237 (reported
  by [Julio](http://juliopeironcely.com/)) [19e0875](https://github.com/cdk/cdk/commit/19e0875)
* Added missing atom type properties for Ne, Mn.2plus, Fe.2plus, Al, Ni.2plus,
  Mg.2plus, K.metallic, K.plus (addresses #3355759) [dae49f5](https://github.com/cdk/cdk/commit/dae49f5)
* More descriptive variable names (fixes #3310938) and full copyright statement
  [e871b67](https://github.com/cdk/cdk/commit/e871b67)

**The Authors**

```
12 Egon Willighagen
8 Gilleain Torrance
```

Gilleain extracted the small, single atom type patches, but, as said, much of
the work was done by Nimish.

**The Reviewers**

```
6 Egon Willighagen
6 Rajarshi Guha
```
