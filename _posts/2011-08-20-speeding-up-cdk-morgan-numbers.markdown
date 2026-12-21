---
layout: post
title:  "Speeding up the CDK: Morgan numbers"
date:   2011-08-20
blogger-link: https://chem-bla-ics.blogspot.com/2011/08/speeding-up-cdk-morgan-numbers.html
doi: 10.59350/a8krx-n3104
image: /blog/assets/images/morganPatch.png
tags: cdk smiles
---

Thorsten Flügel found a nice speed up for the [CDK](http://cdk.sf.net/) as part
of the work in [Dortmund](http://www.tu-dortmund.de/uni/Uni/index.html) on [Scaffold
Hunter](http://scaffoldhunter.sourceforge.net/): calculation of Morgan numbers.
He has actually written a set of patches, and analyzed several bottlenecks.
I expect more of that work to enter the CDK. Below is my observation of the
speed up:

![](/blog/assets/images/morganPatch.png)

The [patch](https://github.com/cdk/cdk/commit/1c5ba83b2d8a5624dd75a7b3294648d70eed1f8d)
for this has been pushed to [cdk-1.4.x](https://github.com/cdk/cdk/tree/cdk-1.4.x)
now.

Calculation of Morgan numbers is used (canonical) SMILES generation, but also
in the isomorphism checker, so the performance boost is probably going to show
up at many places. Got numbers? Blog them!
