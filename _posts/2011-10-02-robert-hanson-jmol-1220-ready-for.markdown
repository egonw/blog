---
layout: post
title:  "Robert Hanson: \"Jmol 12.2.0 ready for release\""
date:   2011-10-02
blogger-link: https://chem-bla-ics.blogspot.com/2011/10/robert-hanson-jmol-1220-ready-for.html
doi: 10.59350/33zbx-1zm02
image: /blog/assets/images/jmolContacts.png
tags: bioclipse cheminf chemistry java jmol protein
---

[Robert Hanson](http://www.stolaf.edu/people/hansonr/) is, as most of my readers
now, the current project leader and lead developer of [Jmol](http://www.jmol.org/),
assisted by many translators ([you can help here](https://translations.launchpad.net/jmol/+translations))
and Nico as release manager. Robert just sent out the message that the next
stable series is ready for release. With [224 new features](http://jmol.svn.sourceforge.net/viewvc/jmol/trunk/Jmol/src/org/jmol/viewer/Jmol.properties?view=markup),
he shows his enthusiasm for Jmol has not quite slowed down yet :) I sometime
miss working on the successful Jmol, but I do not regret giving way to Miguel
Howard and Robert Hanson which have taken Jmol to higher levels.

One of the new cool features is the *[contact](http://chemapps.stolaf.edu/jmol/docs/#contact)*
command, which Robert [demoed](http://stolaf.edu/people/hansonr/jmol/contact/gordon.htm)
at the <i>Gordon Research Conference on Visualization In Science &amp; Education</i> earlier this summer
(yeah, autumn does not quite seem to have started in Europe yet). With this, supramolecular interactions
can be conveniently visualized (click the images for the Jmol applet version):

[![](/blog/assets/images/jmolContacts.png)](http://stolaf.edu/people/hansonr/jmol/contact/popup.htm?script=load%20Pictures/4water-test-vdw2.png&width=813&height=498&applet=Jmol12_1_51/JmolAppletSigned.jar)

And in protein:

[![](/blog/assets/images/jmolContacts2.png)](http://stolaf.edu/people/hansonr/jmol/contact/popup.htm?script=load%20Pictures/1M14.png&width=629&height=285&applet=Jmol12_1_51/JmolAppletSigned.jar)

Of course, creating the Jmol script to create these informative visualizations
is another story. The [online documentation](http://chemapps.stolaf.edu/jmol/docs/)
helps, as well as [Herrez' book](http://books.google.com/books/about/How_to_Use_Jmol_to_Study_and_Present_Mol.html?id=59kQFyfbsJMC).
I still hope to find time at some point to have interactive documention in [Bioclipse](http://www.bioclipse.net/),
perhaps based on content from [Proteopedia](http://proteopedia.org/), which
uses Jmol in a MediaWiki, and notice all the green links, which run a Jmol script
to highlight a particular bit of chemistry for that biological system. Recommended
reading.

Congratulations to all involved in this Jmol (upcoming) release!
