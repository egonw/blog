---
layout: post
title:  "Rough guide to writing CDK descriptors"
date:   2011-08-13
modified_date: 2026-12-20
blogger-link: https://chem-bla-ics.blogspot.com/2011/08/rough-guide-to-writing-cdk-descriptors.html
doi: 10.59350/mmn04-fmt27
tags: cdk qsar
---

Some time ago [Andrew asked](http://friendfeed.com/egonw/ecf0becc/cdk-1-2-9-release-now-downloadable-from)
me how to write molecular descriptor implementations for the CDK. I have no
such chapter in my book yet, and at that time wrote up a quick overview of the
general steps. In the near future I will elaborate on those steps, but just
to have them more easily recoverable, here are those steps as I replied on [FriendFeed](http://friendfeed.com/)
at the time:

> 1. get yourself a working CDK development environment in NetBeans or [Eclipse](http://www.eclipse.org/)
> (I got experience only with the last) - [You <i class="fa-solid fa-box-archive fa-xs"></i>](https://web.archive.org/web/20110714171103/http://friendfeed.com/egonw)
>
> 2. create a new class extending the interface: [IMolecularDescriptor](http://pele.farmbio.uu.se/nightly/api/org/openscience/cdk/qsar/IMolecularDescriptor.html) -
> [You <i class="fa-solid fa-box-archive fa-xs"></i>](https://web.archive.org/web/20110714171103/http://friendfeed.com/egonw)
> 
>    (or IAtomDescriptor, IBondDescriptor) - [You <i class="fa-solid fa-box-archive fa-xs"></i>](https://web.archive.org/web/20110714171103/http://friendfeed.com/egonw)
> 
> 3. register your descriptor in the descriptor ontology (a [Blue Obelisk](http://www.blueobelisk.org/)
> project) - [You <i class="fa-solid fa-box-archive fa-xs"></i>](https://web.archive.org/web/20110714171103/http://friendfeed.com/egonw)
> 
>     3a: open the file [descriptor-algorithms.owl](https://github.com/cdk/cdk/blob/master/src/main/org/openscience/cdk/dict/data/descriptor-algorithms.owl)
>        and look for an existing &lt;Descriptor>, e.g. atomCount - [You <i class="fa-solid fa-box-archive fa-xs"></i>](https://web.archive.org/web/20110714171103/http://friendfeed.com/egonw)
> 
>     3b. not the resource ID, which must be unique, and represents a full URI like
>        [http://www.blueobelisk.org/ontolog...](http://www.blueobelisk.org/ontologies/chemoinformatics-algorithms/#BCUT) -
>        [You <i class="fa-solid fa-box-archive fa-xs"></i>](https://web.archive.org/web/20110714171103/http://friendfeed.com/egonw)
> 
>     3c. that URI you will use in your descriptor impl class .getSpecification()
>        method, see e.g. in the [BCUTDescriptor](https://github.com/cdk/cdk/blob/master/src/main/org/openscience/cdk/qsar/descriptors/molecular/BCUTDescriptor.java).java -
>        [You <i class="fa-solid fa-box-archive fa-xs"></i>](https://web.archive.org/web/20110714171103/http://friendfeed.com/egonw)
> 
> 4. decide if your descriptor has parameters, which it does not have to - [You <i class="fa-solid fa-box-archive fa-xs"></i>](https://web.archive.org/web/20110714171103/http://friendfeed.com/egonw)
> 
>     if it does not .getParameters() should return a zero length Object[] array -
>     [You <i class="fa-solid fa-box-archive fa-xs"></i>](https://web.archive.org/web/20110714171103/http://friendfeed.com/egonw)
> 
> 5. .getDescriptorNames() should return labels for each value you return, e.g.
> some descriptor algorithms return multiple values, like the BCUTDescriptor,
> while others return a single value, like the [XLogP descriptor](https://github.com/cdk/cdk/blob/master/src/main/org/openscience/cdk/qsar/descriptors/molecular/XLogPDescriptor.java) -
> [You <i class="fa-solid fa-box-archive fa-xs"></i>](https://web.archive.org/web/20110714171103/http://friendfeed.com/egonw)
> 
>     oh, and I guess step: 0. decide which version you like to develop against. Recommended
>     is against the cdk-[1.4,x branch](https://github.com/cdk/cdk/tree/cdk-1.4.x)
>     at this moment, but [master](https://github.com/cdk/cdk) is good too. <strike>If you must, cdk-1.2.x is possible too, which is against the current stable release.</strike> -
>     [You <i class="fa-solid fa-box-archive fa-xs"></i>](https://web.archive.org/web/20110714171103/http://friendfeed.com/egonw)
> 
> 6. decide what your descriptor will return... also discussed in step 5. A single
> value? A double, or an integer? A boolean perhaps? Or an array of integers?
> this is what the methods .getDescriptorResultType() is about. - [You <i class="fa-solid fa-box-archive fa-xs"></i>](https://web.archive.org/web/20110714171103/http://friendfeed.com/egonw)
> 
>     Check the implementations of [IDescriptorResult](http://pele.farmbio.uu.se/nightly/api/org/openscience/cdk/qsar/result/IDescriptorResult.html).java:
>     BooleanResultType, DoubleArrayResultType, etc -[You <i class="fa-solid fa-box-archive fa-xs"></i>](https://web.archive.org/web/20110714171103/http://friendfeed.com/egonw)
> 
>     if you return an array of values, make sure the length of getDescriptorNames()
>     is the same! - [You <i class="fa-solid fa-box-archive fa-xs"></i>](https://web.archive.org/web/20110714171103/http://friendfeed.com/egonw)
> 
> 7. implement .calculate() -> that's where your code will do its thing - [You <i class="fa-solid fa-box-archive fa-xs"></i>](https://web.archive.org/web/20110714171103/http://friendfeed.com/egonw)
> 
>     this method will return a [DescriptorValue](http://pele.farmbio.uu.se/nightly-1.2.x/cdk-javadoc-1.2.10/org/openscience/cdk/qsar/DescriptorValue.html),
>     which will wrap provenance and the actual value - [You <i class="fa-solid fa-box-archive fa-xs"></i>](https://web.archive.org/web/20110714171103/http://friendfeed.com/egonw)
> 
>     the actual value is an impl of [IDescriptorResult](http://pele.farmbio.uu.se/nightly/api/org/openscience/cdk/qsar/result/class-use/IDescriptorResult.html),
>     but make sure to take the subclass of the FooType. - [You <i class="fa-solid fa-box-archive fa-xs"></i>](https://web.archive.org/web/20110714171103/http://friendfeed.com/egonw)
> 
>     That is, if your descriptor returns something of BooleanResultType, the actual
>     value is a BooleanResult -[You <i class="fa-solid fa-box-archive fa-xs"></i>](https://web.archive.org/web/20110714171103/http://friendfeed.com/egonw)
> 
>     Check existing impl, and don't be afraid for making mistakes in initial versions...
>     we all do, like this bad code in the BCUT descriptor I just discovered :) ->
>     [https://gist.github.com/984635](https://gist.github.com/984635) - [You <i class="fa-solid fa-box-archive fa-xs"></i>](https://web.archive.org/web/20110714171103/http://friendfeed.com/egonw)
> 
> 8. in case your descriptor calculation cannot be completed (e.g. needs 3D coordinate,
> but none in the input), it must return NaNs, ensuring that the resulting descriptor
> matrix keeps rectangular - [You <i class="fa-solid fa-box-archive fa-xs"></i>](https://web.archive.org/web/20110714171103/http://friendfeed.com/egonw)
> 
>     That's more or less it... questions? - [You <i class="fa-solid fa-box-archive fa-xs"></i>](https://web.archive.org/web/20110714171103/http://friendfeed.com/egonw)
> 
> Thanks Egon - I'm sure I will have questions. :) - [Andrew Lang](http://friendfeed.com/hirosheridan)
> 
> Make sure to check the Padel project, which already has a number of descriptors
> implemented in CDK API, but not yet ported to the CDK: [http://padel.nus.edu.sg/software/padeldescriptor/](http://padel.nus.edu.sg/software/padeldescriptor/)...
> We started an attempt here → [https://github.com/cdk...](https://github.com/cdk/cdk/commits/dev-1.4.x-padel) -
> [You <i class="fa-solid fa-box-archive fa-xs"></i>](https://web.archive.org/web/20110714171103/http://friendfeed.com/egonw)
> 
> Oh, and add a unit test like this: [https://gist.github.com/985200](https://gist.github.com/985200)
> (that will automatically detect inconsistency problems, and helps you get your
> implementation right) - You
