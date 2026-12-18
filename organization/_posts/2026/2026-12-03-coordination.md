---
title: "HSF Coordination Meeting #317, 3 December 2026"
layout: plain_toc
---


## Attending

Present/Contributing: Caterina Doglioni, Stefan Roiser, Eduardo Rodrigues, Juraj Smiesko, Graeme Stewart, Saptaparna Battacharya, Michel Hernandez Villanueva, Prachi Vats, Dev Dwivedi

Apologies/Contributing: Claire Antel, Alexander Moreno

## 1/6 News, general matters, announcements

### Steering Group & Advisory Group

- Minutes of Nov. 20th SG meeting are available on the HSF page. [Direct link](https://hepsoftwarefoundation.org/organization/2026/11/20/steering.html).
  - Check there for key comments from the AG to us.

Q: follow-ups from the discussion with CERN management? Ongoing discussion, we will hear back in the New Year.

### WLCG/HSF workshop 2027

- Pencilled down for Nov. 2027. Call for hosts has been sent out. Decision likely by end of Jan. 2027.

## 2/6 HSF Affiliated Projects and Software

Status at <https://hepsoftwarefoundation.org/projects/projects.html> -  7 projects affiliated, 2 in progress.
- Phoenix event display affiliation granted this week.

Other potential projects: we have a rather comprehensive list of projects interested or to be approached. The list has been sent to the Advisory Group to receive feedback from the Engaged Communities (experiments and other relevant collaborations/projects):
- ACTS - being followed up by Caterina (as soon as AI guidelines are ready!)
- Clad
- CVMFS
- DD4hep
- EvtGen
- FastJet
- Gaudi - two reviewers assigned
- Geant4
- HepData
- HepMC3
- HERWIG
- hls4ml - 2 reviewers, review ongoing
- Invenio
- LHCb Conditions DB - 2 reviewers, review in progress
- LHAPDF
- Omnifold - being followed up by Sapta
- MCFM
- Millepede-II
- Needle - 2 reviewers, getting in touch with authors
- Phoenix - affiliated and badged on Tuesday! 
- PODIO - being followed up by Michel V.
- Rivet - 2 reviewers, review ongoing
- Rucio - being followed up (exchange with authors)
- Sherpa
- XRootD
- WHIZARD
- YODA

- Projects being approached - we need volunteers to contact them.
- Projects interested - we need volunteers to find reviewers and/or review them.

So kindly let the SG if you are willing to help ... and you may well receive an invitation email otherwise ... ;-)

Do not hesitate to discuss around you to identify relevant projects/libraries that could engage with the affiliation programme. AA conveners are in an excellent position to help us identify which projects to prioritise to join the affiliation programme.

## 3/6 AI in contributions to HSF repositories

We now have a `CONTRIBUTING.md` and `pull-request-template.md` for hsf.github.io:
- <https://github.com/HSF/hsf.github.io/blob/main/CONTRIBUTING.md>
- <https://github.com/HSF/hsf.github.io/blob/main/.github/pull_request_template.md>

A couple of PRs have gone in, with new pull-request-template - no complaints. 

Q: How do we link this to the AI-assisted coding guidelines (if at all)?

## 4/6 Forum discussion: Towards common responsible AI-assisted coding guidelines 

Progress: 
- feedback incorporated in working document
- first "test guideline" available on google doc
- draft of how "test guideline" would look like, in Caterina's fork

Q: does the coordination group like this format? If so, Caterina will go ahead with the other guidelines, and we can make a draft PR to the HSF site
- general feeling that the document is looking great

Ideally aim to finish internal review and publish before Christmas? Then we can distribute to the community and ask to file issues. 

Next steps: 

   * add preamble, and links to safety/security CERN guidelines (data privacy page at CERN has disappeared?)
   * see above, if we want to go ahead after today - we do, so we’ll finalise and get back to the HSF for comments 

Do we host another forum discussion in Dec/Jan?

Possible topic is government-level (or other) initiatives for resource provisions for scientific research with AI - e.g. Helmholtz AI (Graeme involved).

- Opportunities came up here and there during workshop but there was no structured discussion.
- This would be a good opportunity to invite CERN again and hear about future plans as well since the RCS AI strategy has been approved/finalised by now. 
 
## 5/6 Seminars and related events  

### HSF Seminar Series and Compute Accelerator Forum

To plan Pythia + other Generators: Building sustainable software seminar: Possibly Jan/Feb.

### WLCG environmental sustainability Forum

Link to [indico](https://indico.cern.ch/category/20295/)

December 16th: benchmarking with environmental sustainability quantities

January 13th: links to software projects - we will co-organise and co-advertise this (Caterina in SG and Forum conveners). 

Candidates for the agenda: 
   * LHCb’s real-time / energy-efficient online system (on GPU and CPU) 
   * SOFIE for inference acceleration
   * Discussion on ML scaling laws and "FLOPs per physics"
   * Madgraph/Pepper on GPU [postponed to a mini-workshop later, as we want to hear about different pieces of software]
   * AdePT/Celeritas  [postponed to a mini-workshop] 
 
## 6/6 Activities Updates


### GSoC 2026

Final event (lightning talks): December 9th [indico](https://indico.cern.ch/event/1756671/).
Eduardo has sent the advertisement to the Forum on behalf of the GSoC admins.

### Software Training

- Next Events
    - Next Hackathon - [Training on Effective AI-Assisted Coding in HEP and NP](https://indico.cern.ch/event/1756072/)
        -  December 7, after the Training Planning meeting
        -  Live notes: [HSF Hackathon - LLMs for HEP](https://docs.google.com/document/d/1iiOLJlN9eVGJwy1PN-ti3czcGcCSaOOGo8_3EPLKnAw/edit?usp=sharing)
    - [Agentic AI, Gigantic Aims (LLMs and Agents for HEP and beyond)](https://indico.cern.ch/event/1735622/) - Barcelona, 5-7 April, 2027 - There is a training component and the HSF is co-organizing it.
        - Abstract submission deadline: December 21
        - This workshop aims to bring together researchers working on agentic AI for physics analysis. With that in mind, we would like to submit abstracts together with other AAs! Please let us know if you would be interested!

    - We are already planning the next events for next year. If you have ideas and suggestions please let us know. Some ideas we have discussed so far:
        - Scikit-HEP
        - ROOT
        - Generative AI
        - Green software and AI (later on this year/Fall 2027, Caterina and others are working on a Carpentries course)
        - Software Basics at Labs: BNL, Fermilab, CERN?
        - HEP C++ Course, The Essentials, 8-12 March

- Papers
    - Collection “[Software Training in High Energy Physics for the AI Era](https://www.frontiersin.org/research-topics/82889/software-training-in-high-energy-physics-for-the-ai-era)” - Frontiers in Big Data:
        - HSF Training on Responsible AI-Assisted Coding - To be submitted this week 
        - Think Before You Train - Based on the recent [Machine Learning Training](https://indico.cern.ch/event/1706524/). Submitted 
    - [Training on Data Analysis Reproducibility via Containerization with Apptainer](https://arxiv.org/pdf/2604.06244) - The Journal of Open Source Education - It was submitted ~7 months ago. We are considering submitting it to a different journal.

### Physics Generators

- Work with potential GSoC student (Deep Dhamanwala) ongoing. Large scale sample production was just completed. Hopefully, we can get something out by spring. 
- Pythia seminar being organised via email.

### JuliaHEP

- [JuliaHEP meeting on December 8 at 16:00 CERN time](https://indico.cern.ch/event/1755244/):
    - Latest Geant4.jl development - Pere Mato
    - Summary of the JuliaHEP Mini at JuliaCon 2026 - Julia for Nuclear and Elementary Particle Physics: From Precision Science to High-Performance Tools - Uwe Hernandez Acosta
    - Gauge the interest for a JuliaHEP workshop in 2027
 
#### HSF calendar

Do not hesitate to get in touch with the SG if you have/know of events useful to add to the HSF calendar.
The calendar is used by very many to check for available dates, constraints, and plan events. Thank you in advance.

### HSF Promotional Poster

Sapta has a poster to promote the HSF. There is one version [here](https://indico.cern.ch/event/1606598/), but please contact her for the latest version.
- (Claire) A slightly edited version based on Sapta's poster: <https://cernbox.cern.ch/s/cNRZgeuiTKB22Gd>

### Physical Constants / HEPdata Library

There is now an early "proof of concept" version: [hep-constants](https://github.com/HSF/hep-constants). Some generally positive feedback was received, but no further development yet.
We are looking for contributors.

## Next Meeting

The next coordination meeting on the 17th Dec 2026.
