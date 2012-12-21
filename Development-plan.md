I'll try to detail an overall plan for how we'll develop the new camdram, and how we'll migrate over from the existing camdram (feel free to amend/discuss).

During the initial phases, the plan is to have both versions of camdram running side-by-side (i.e. we could launch 'new' camdram on http://beta.camdram.net/). This is because:
* If we wait until camdram is feature-complete before launching, it may never happen
* Camdram has a few commonly used features (show diary, production vacancies), and a long tail of less commonly used features (infobase, email list administration etc).

This means that, for now, any changes to the database have to be backwards-compatible so that both sites can access the data. (e.g. we can't delete fields/tables). I have a checkout of the existing camdram on my PC pointing at the same database for this purpose.

For milestone 1, we hope to implement:
* A refreshed design and UI
* Inter-linked pages for every show, person, venue and society
* Production vacancies / Auditions / Show Applications
* Redesigned home-page with news feed
* Authentication using external services (Facebook, Twitter, Google, Raven etc)
* Authorization and ACL
* Integration with Facebook/Twitter to pull in relevant content
* Show diary
* Universal search box

It is hoped that at this point, we can start to launch the site in phases (e.g. first to existing camdram admins, then society committees, then the gossip list, then everyone). From this point onwards, it may be harder to maintain backwards data compatibility, so we could opt to disable the relevant feature on the existing camdram when it's launched on the new one.

In milestone 2, we can move over/implementation other lesser-used features one by one
* Infobase (maybe milestone 1 if time)
* Role standardisation
* Search for people by role (opt-in) (new feature)
* OAuth + REST API + documentation
* Sign-out sheet generation

Once all the above features have been implemented, camdram should be feature-complete for 99% of end users, and we should move beta.camdram.net (or whatever) to www.camdram.net, and put the existing camdram on something like old.camdram.net so that the relevant people (e.g. email list admins) can still access it. At this point we'll also have to worry about URL mapping, so that search engines indexes and bookmarks still work.

Milestone 3 - mainly features that will require talking with the relevant people and reworking or maybe dropping completely in some cases
* Email lists
* Stores (props/costumes etc)
* Room booking
* API that ADC website uses (hopefully migrate it to REST API above)
* Forums

Now, camdram should be feature-complete compared to the old camdram, we can go through a process of dropping any unused database columns/fields and generally tidying up.

That's probably enough for now - we can perhaps review how to proceed from here at a later date. It might be that we move to a system of continuous integration at this point and do away with milestones per-se, apart from for any larger projects. Some long-term ideas:

* Automatically suggest production vacancies based on a user's history
* Send personalised e-mails based on a user's history and specialisms (e.g. sound designers / actors that do mainly musical theatre)
* On show pages show 'related shows' based on similar genre etc