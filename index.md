---
title: |
  The VIT^L Research Framework: How a new way of sharing research can make
  science easier to check and build on
---

:::{tip} Open for comment
This document is open for comment, and we are actively seeking feedback to incorporate into future versions. Please share any comments, questions or other feedback on the [open GDoc version of the framework](https://docs.google.com/document/d/1IlxSo56cTFjprXRBt3WvyB4BPDFsRw958KmqbFISmIc/edit?tab=t.z8kqz5y8r66a#heading=h.p6ayezruz3qm).
:::

(summary)=
# Summary

This report—coming from an Action Collaborative born out of the National Academies of Sciences, Engineering, and Medicine (NASEM) Roundtable on Aligning Incentives for Open Scholarship—sets out a vision for research communication at a time when AI systems are beginning to produce research and already read it at scale. Over the past year, the researchers, funders, and infrastructure builders in the group aligned around a framework called VIT^L (pronounced "vital"). VIT^L describes the properties research outputs should have: **Versioned, Interoperable, Timely, Auditable, AI-Actionable, Attributable,** and **Linked**. This framework is meant to be implemented by existing infrastructure through shared standards, rather than through a new platform. VIT^L promotes the conditions under which rigor and integrity can be seen, checked, and rewarded.

This report presents the framework through two main components: **Research Assembly** describes the automated packaging of modular, machine-actionable research outputs (including narrative, data, code, and more), with a visible history of versions; and **Signals** attach auditable assertions, including automated checks and human reviews, to the outputs themselves. Once outputs are linked and checkable, new forms of curation and synthesis can build on them, such as living evidence reviews that update as new results arrive.

Many of the components required to achieve this vision already exist, but connections are still needed and can be built through coordinated efforts focused on interoperability and standards. Early governance is critical to ensure stability and safeguard against risks such as gaming and political or corporate capture. Clear messaging, sustainable funding, and incentive reform are all complementary but separate efforts. We invite the community to respond through public comment and to continue this work with us at the [Convergence Conference in Montreal in June 2027](https://convergescience.org).

(introduction)=
## Introduction

Researchers are the engine of science; every dataset and protocol that moves science forward, and every discovery that advances our understanding of the world, depends on them. In recent years, they have been asked to do more than ever: compete for scarce funding, share data and code, comply with a complex set of policies, review an ever-increasing volume of manuscripts, and sustain public confidence in science amid mounting pressure on the research enterprise. They are asked to do all of this within a research communication system that was neither designed for these demands nor evolved to accommodate them.

The challenges facing research communication are myriad and well documented (misaligned incentives, a strained peer review system, failures of reproducibility and integrity, commodification of articles, professional propaganda, political capture, surveillance publishing, exploitative financial structures). \[NB: For overviews on these topics, see [International Science Council 2021](https://council.science/wp-content/uploads/2020/06/202104_Opening-the-Record-of-Science-Summary_01-ENGLISH-online.pdf); [European Commission 2019](https://op.europa.eu/en/publication-detail/-/publication/464477b3-2559-11e9-8d04-01aa75ed71a1); NASEM [2017](https://www.nationalacademies.org/projects/PGA-DSC%20B-09-02), [2019](https://www.nationalacademies.org/read/25303/chapter/1)]. We note that all of these issues reflect shortcomings of the structures _surrounding_ researchers — not of researchers or of science itself. But structures can be rebuilt, and there is good reason to believe that now is an opportune time.

Researchers increasingly work in digital environments and routinely produce data, analyses, code, and protocols that are, at best, nominally linked to the articles they support, but often left out entirely. Improvements in metadata infrastructure, along with advances in tooling through AI mean these outputs can be packaged, checked, linked, and credited at a scale previously unfeasible. Advances in AI also raise the stakes. AI tools make hypotheses, literature syntheses, and drafts trivial to produce, while experiments, replication, and peer review remain slow, so counting outputs increasingly measures production capacity [more than scientific progress](https://issues.org/artificial-intelligence-ai-scientific-discovery-aiken-batalis-tananbaum-forum/#daniel-lee). A record that shows how each output was checked and what it builds on makes the difference between more output and more progress visible and measurable. As machines become [primary consumers of the research record](https://coar-repositories.org/news-updates/open-repositories-are-being-profoundly-impacted-by-ai-bots-and-other-crawlers-results-of-a-coar-survey/), how that record is structured and how auditable it is matters more than ever. Meanwhile, some [funders are changing](https://sparcopen.org/impact-story/funders-roll-out-next-gen-open-policies/) what they require and reward – prioritizing author-released preprints and non-article outputs – and a growing community of platforms, service providers, standards bodies, and individual researchers are building the pieces of a better system.

This report presents the VIT^L (pronounced "vital") framework as a way to knit together the work of these builders and name the properties that maximize the potential for reproducibility and integrity in a world of AI-assisted research. VIT^L describes the properties research outputs should have: **Versioned, Interoperable, Timely, Auditable, AI-Actionable, Attributable,** and **Linked**. In short, it describes what research output would look like if it were designed around researchers' needs and for the benefit of science. After a year of monthly discussions bisected by an intensive two-day workshop, the members of this Action Collaborative aligned around the VIT^L framework.

:::{tip #what-vital-research-looks-like-in-action} What VIT^L research looks like in action
_The following scenario is assembled from the group's discussions to illustrate a potential future._

A researcher finishes months of analysis. Instead of waiting several more months to write up a full manuscript, her data, analysis code, protocols, and results are automatically recorded, stably archived and shared as she records them, each output with its own identifier and metadata explaining what was done. Automated checks run as outputs are deposited. The data are accessible and well structured, the statistics are appropriate for the analysis, the reagents are properly identified, and the metadata are accurate and complete. Errors appear in several places in the code, so the researcher corrects them, rechecks her analysis, and creates a new version. The results of those checks are themselves recorded as metadata that anyone — human or machine — can see and interrogate. Colleagues in her field download and ask a question about one of her datasets and a community review group comments on a specific figure. After several weeks, her corrections, amendments and improvements are instantiated as another version, and the history of what changed is visible as a change log. Months later, another lab imports one of her results directly into its own analysis, and the system automatically attributes her contribution. An automated synthesis tool ingests the study's claims and assembles related claims across hundreds of studies, showing which claims are well supported, which are contested, and where the gaps lie. A funder uses this claim map to identify where the evidence is thin or needs further investigation. When her results are independently reproduced, the status of the respective package moves from "validated" to "reproduced."

Each component of this future vision already exists in some form or another. What does not yet exist is a framework to connect these pieces. This connectivity is critical to the knowledge discovery and dissemination cycle. Experiments produce results, results feed synthesis, synthesis reveals gaps, gaps prompt new proposals, and new proposals yield new experiments and new results. The tighter the loop, the faster researchers can build upon each other's work and make progress.
:::

(vital-research-about-the-framework)=
# VIT^L Research: About the Framework

Many initiatives have sought to make research outputs more [findable, reusable](https://www.go-fair.org/fair-principles/), and [transparent](https://unesdoc.unesco.org/ark:/48223/pf0000379949), ensure data and knowledge are [responsibly stewarded](https://doi.org/10.1038/s41597-020-0486-7) and [equitably shared](https://doi.org/10.5334/dsj-2020-043), and make the research record [more trustworthy](https://www.nationalacademies.org/projects/DBASSE-BBCSS-17-03) and its evaluation [fairer](https://sfdora.org/about-dora/). These initiatives have built on and sharpened the FAIR (Findable, Accessible, Interoperable, Reusable) Principles ([2016](https://doi.org/10.1038/sdata.2016.18)); the U.S. National Academies' own [Open Science by Design](https://doi.org/10.17226/25116) called for openness throughout the research lifecycle. A [2018 cost-benefit study for the European Commission](https://doi.org/10.2777/02999) estimated that not having FAIR research data costs the European economy at least €10.2 billion a year, and that unquantified effects could add roughly €16 billion more. This work builds on those efforts by outlining practical, actionable steps to capture greater research value for the public benefit. To do that, the VIT^L research framework focuses on the properties that research outputs must have to be assembled, checked, and built upon by humans and machines.

Long before any work is distilled into a journal-ready report, VIT^L enables the collection of research outputs for auditable sharing as they are produced. Each output is stored independently in a decentralized network with local support linked to related outputs to ensure reproducibility and reusability. This approach complements and extends the many efforts (e.g., on persistent identifiers, metadata standards, and community-owned repositories) over the last 30 years to leverage digital innovation to facilitate the day-to-day work of scholars.

The VIT^L framework describes a set of properties research communication needs to carry so that its rigor can be assessed, its provenance traced, and its data and claims understood and built upon:\
**Versioned.** Research is shared as a series of labeled and identifiable releases, so its development, corrections, and updates are visible and searchable.\
**Interoperable.** Outputs and signals follow open standards and share metadata formats, so they can move between platforms without losing context or provenance.\
**Timely.** Research outputs are openly shared as soon as the researcher deems them ready. Checks, reviews, and content curation follow and accumulate on the record as signals. Where materials cannot be open, the record still identifies them and states who may grant access and how to request access.\
**Auditable\*.** The record of checks performed on outputs can be interrogated; claims can be traced to their evidence; data can be traced to its provenance. Work must be auditable to be checked and verified.\
**Attributable\*:** Each contribution (dataset, method, figure, or check) is credited to, and ideally signed by, the people, organization, or precise AI system that created it, so that credit and accountability travel with the work as it is reused.\
**AI-Actionable\*:** Research is shared in forms that both humans and machines can act on directly, rerunning an analysis, reusing data or code, testing a claim, or importing a result into new work without having to reconstruct it from a narrative.\
**Linked.** Outputs are connected to one another, to the people who produced them, to the larger body of work within which they belong, and to the work they build on or that build upon them.

Though we agreed these are features of an effective research communication system, they alone do not produce high-quality research. VIT^L promotes the conditions under which rigor and integrity can be seen, checked, and rewarded. It describes a set of practices, and defines what open research should look like to be useful. It creates the environment required to run checks and gather signals to validate outputs and build confidence in the work. A further caveat is that we do not mean to imply that VIT^L research is the only way to perform research well, nor that it is the best fit for every discipline and in every context. There are rich traditions of qualitative and humanistic research that may or may not fit with this way of working.

(how-vital-research-is-assembled-and-shared)=
# How VIT^L Research is Assembled and Shared

(rethinking-the-article-as-the-unit-of-research-communication)=
## Rethinking the article as the unit of research communication

Researchers increasingly work in digital spaces, recording data, code, protocols, and analyses, and generating tables and figures in computational environments. However, dissemination of research is generally constrained to a static narrative that does not meaningfully connect to its supporting outputs that would enable the research community to leverage emerging AI and advanced computational tools. The operative problem facing research communication is fundamentally a structural one: today's dissemination system was optimized for print and has changed only incrementally compared with what the web and natural language processing make possible.

The current format for research communication - the scientific article - is an abstraction from the complex components that underlie it. The traditional article is not built to hold the linked information needed to review a figure, dataset, or piece of code, and there is no standard place or process for sharing such component-level checks so that others can build on them. Instead, the process works backwards: researchers write the narrative last, and everything that would let others validate or reuse the work gets stripped out or relegated to supplementary material.

From the researcher's point of view, sharing open science outputs represents extra labor. Someone must prepare various outputs (data, code, research materials, and so on) for sharing after the fact in a way that doesn't fit with other workflows. The research process is, inefficiently, reconstructed for the article.

The advent of AI and its rapid disruption of every facet of the research process has changed the stakes. LLMs can now [generate](https://www.researchinformation.info/news/arxiv-imposes-submission-limits-amid-surge-in-ai-generated-papers/) plausible articles in minutes, so the standard for an authentic record must be changed. Requiring provenance-rich formats that include data, code, methods, and substantive claims, raises the cost of fabrication while making the record auditable. As [machines become readers](https://doi.org/10.1371/journal.pbio.3003152) of the scientific record, we need to rethink the very building blocks of scientific knowledge. What makes a scientific claim trustworthy? What evidence must stand behind it? And when tomorrow's machines turn to the literature to build their understanding of science, what foundation can we trust them to build on?

(what-research-assembly-means)=
## What "research assembly" means

_Research assembly_ refers to how research outputs (data, code, protocols, analyses, and narratives) are packaged, described, and connected so they can be shared, checked, and reused as pieces of a coherent whole. It depends on a shared, open standard that lets the tools researchers work in platforms to organize and exchange scientific content. It sets rules for describing a file's parts, such as text, figures, equations, and references, in a machine-readable format. The goal is to make it easier to move scientific work from the tools researchers use into the systems that publish it. The ideal workflow would offer a modular pathway for researchers to share continuously, iteratively, and as early as they choose. A shared standard for packaging, like the [Open Exchange Architecture (OXA) specification](https://www.oxa.dev/) [@10.25080/ejwp2755], would allow research to "travel" between platforms with its full provenance intact.

The recurring theme of transformation toward modularity, claims, and machine readiness prompts consideration of how preprints should evolve to support machine actionability. Approaches such as [Modular Interoperable Research Attribution (MIRA)](https://www.mira.science/) represent scientific knowledge as graphs of claims, evidence, and requests - each of which can be cited, checked, reused and credited on its own. Existing publications can be represented using this modular framework, which also paves the way for researchers to build on subgraphs of modules beyond their narrative container. We frame these directions - preprint evolution and the shift to modularity - as pathways that can and should be pursued in parallel.

Several efforts are already underway to implement parts of this idea. openRxiv has converted the entire bioRxiv and medRxiv preprint corpora into structured documents using an early, evolving version of OXA. The Neurolibre platform and its successor, Evidence, host articles with integrated data, code, and interactive figures. eLife Pathways and the [PLOS Knowledge Stack](https://explore.plos.org/practical-pathways-to-open-science) both propose infrastructure that aims to extend, not replace, the article.

(evaluating-success-by-putting-researchers-first)=
## Evaluating success by putting researchers first

Researchers must be the starting point for these initiatives. We frame this as "better, easier, cheaper" for researchers and society at large, with a low barrier to entry being key. We propose four evaluation criteria for the VIT^L framework:

1. **Rigor:** Do researchers report that it helps them find weaknesses in their own work and that of other groups?
2. **Effort:** How much time must researchers invest relative to current open science practices? Are there time savings?
3. **Cost:** What is the total cost per output relative to current open science practice?
4. **Uptake:** Do we observe voluntary uptake where adoption is not mandatory?
5. **Equity:** Can people and communities with different levels of resources, infrastructure, and institutional support participate in shaping, adopting, and benefiting from VIT^L?

We see this effort as a socio-technical bridge that meets researchers where they are while building capacity to go further. The Center for Open Science's [Strategy for Culture Change](https://www.cos.io/about) offers a framework for adoption that this effort can draw from: a five-tiered system that progresses stepwise from "make it possible" to "make it required."

(record-of-versions)=
## Record of versions

The [Version of Record](https://doi.org/10.3789/niso-rp-8-2026) has generally been a single, static, peer-reviewed article produced and published by a journal. Although journal articles are unlikely to disappear from scholarly communication, calls for a [Record of Versions](https://doi.org/10.3233/ISU-220164) have sparked interest in moving toward auditable pipelines that [show research as it unfolds over time](https://www.timeshighereducation.com/opinion/journal-article-too-static-world-it-now-serves).

Defining standardized protocols for research packaging that provide transparent provenance and create norms in which researchers publicly release discrete versions of their work will allow human and machine readers and evaluators to understand its evolution. The history, limitations, and development of reported research become visible, reducing scientific waste and normalizing self-correction.

Descriptions and definitions across open science have included taxonomies of research outputs and the concept of a "constellation" of related works. We propose a flexible network of linked objects where the central node depends on who queries the network and what they are looking for. Much of the critical metadata for this network already exists but is poorly connected, so the core problem is improving the information layer and linking the nodes. We borrow heavily from software versioning concepts, including major, minor, and patch or trivial releases (version X, Y, Z), researcher control over what is released and when it is ready, and a metadata "card" that carries all persistent identifiers and related information for a package. Ultimately, having a complete Record of Versions helps to flesh out "the knowledge graph" (i.e., the network or constellation of research outputs).

(the-signals-applied-to-vital-research)=
# The Signals Applied to VIT^L Research

(what-signals-are)=
## What signals are

Signals are pieces of information attached to research outputs that tell people and machines what is checkable and what has been checked, by whom/what, using what method, when, and with what result. A signal might indicate that the underlying data have been deposited, that the statistics were checked, or that the authors' identities were verified. Signals may also reflect that the work has been reviewed and what the reviewers concluded. A claim's standing can change as checks, replications, disputes, corrections, and new supporting and opposing evidence accumulate, and the record keeps each change with its source. Our working definition is "a machine-readable, verifiable assertion about the content, complete with information about the source (provenance) of that assertion." Signals rely on openly shared research outputs that are 'Auditable' in the language of the VIT^L framework. Signals also depend on 'Interoperability' and 'Linking' in order to travel across digital locales losslessly.

Signals fall into four broad categories, from basic to most evaluative: 1) Auditability means an item can be found and assessed, since what cannot be located cannot be checked. 2) Verification refers largely to automated checks that an output is what it claims to be, its metadata are accurate and complete, and its location is persistent. 3) Validation covers deeper analysis that builds assurance in an output's rigor and reliability, with approaches varying widely across output types and disciplines. 4) Significance and impact covers a wide range of human and machine activities that attempt to determine the importance of work over time.

Signals can represent a binary check of whether a piece of information is present or a more evaluative judgement of whether something is correct or appropriate. Importantly, a signal should apply to specific outputs themselves (articles, datasets, code) and not to the venue that publishes them. This is a crucial application of recommendations from our colleagues in research assessment reform (e.g., [DORA, 2012](https://sfdora.org/read/)). For signals to be useful at scale, they should be represented as metadata so that they can be indexed, discovered, and filtered. The [NISO Trust Markers Working Group](https://www.niso.org/niso-io/2026/05/niso-approves-working-group-develop-recommended-practice-trust-markers), formed in 2026, is working towards this. It is developing a Recommended Practice that sets out common definitions, a framework, and associated metadata for trust markers that show readers what integrity and verification checks have been applied to a piece of scholarly content. Shared standards like this will allow signals to be applied and interpreted consistently across publishers, preprint servers and platforms.

AI is well suited to help verify technical and procedural aspects of research, while the question of allowing AI to adjudicate on significance or impact remains contentious. Rather than attempt to draw a hard line between what is technical/procedural and what is significant, we hold that every check and assessment should carry its methodology and provenance, so that users downstream (like research assessors) can weigh them accordingly (the Auditable and Attributable in VIT^L). Initiatives such as DORA and [CoARA](https://www.coara.org/), among [others](https://www.scios.tech/minimum-viable-scientific-record), have encouraged broadening the evidence base when measuring researcher contributions, moving beyond simple metrics and brand heuristics.

(the-case-for-signals)=
## The case for signals

The signals researchers have become accustomed to under the current research communication paradigm are mostly proxies: the journal's name and reputation and the affiliations or reputations of the authors. These proxies are opaque; they say little about any given research output, and they will reliably fail in a world where fabricated research is easy to produce.

But proxies have persisted because they are immediate and simple, so any surrogate must be at least as convenient and more useful. The transformation we are working toward replaces proxies with attributable signals about the outputs themselves, which together tell a nuanced story about the research. In this world, automated checks would surface information as outputs are shared, while slower evaluations accumulate over time, so the record of a piece of research grows richer rather than being fixed at a single decision point.

Signals would be decoupled from any single publisher and visible to anyone. Instead of a single metric, readers and assessors could see a manageable set of readouts, each signaling something meaningful about the work's integrity, rigor, or significance. We describe an architecture with three types of actors connected in both directions: repositories that host research outputs, independent checkers that assess them, and metadata authorities that record and exchange assessment results. Open indexes ingest and communicate signals in a standardized way so that they are visible and comprehensible across the ecosystem. Independent checkers could be either registered entities trusted by the community or individuals who are made accountable for their work by signing it. In both cases, checkers publish their methods and known error rates, so that readers, repositories, and indexes can decide whose signals to weight or display. VIT^L research outputs are auditable by checkers, but signals are auditable as well; enough information is provided to check their accuracy and reliability.

(review-as-one-signal-among-many)=
## Review as one signal among many

We deliberately collapse activities associated with verification and judgment-based review under a single heading of "Signals." Peer and other forms of review are signals in their own right, but review under the new paradigm is envisioned to evolve. From the 1970s to present, peer review has largely been performed as a private interaction between a journal editor and volunteer reviewers. It served to certify quality, to help authors improve their work, and - most importantly - to inform editorial decisions about acceptance or rejection. The review process can be repeated many times until an author receives an acceptance decision, but the insights from each round are generally not made public, making the system slow, wasteful, and ineffective as a quality-control measure. Moreover, that system has been [under strain](https://doi.org/10.1186/s41073-021-00118-2) for over a decade: the growing volume of research outputs long outstripped reviewers' capacity and is now exacerbated by AI-generated material.

[A recent analysis](https://doi.org/10.6084/m9.figshare.32685351) of the future of peer review argues for a layered approach to quality assurance that combines trust signals, ongoing engagement among peers, and evidence synthesis; efforts around preprint review and publish-review-curate models are steps in that direction. In line with this analysis, our vision is a connected, community-driven ecosystem in which reviews are open and published as research objects with their own identifiers; readers can find existing reviews and start new ones; reviewers can address specific components (a dataset, a figure, a method) instead of a whole article; work can be shared first within trusted circles before being made more widely available. AI-based tools will help check reporting standards and procedural details, but people disagree on the extent to which judgments of significance and impact should be outsourced to machines.

(what-it-will-take-to-achieve-vital-research)=
# What It Will Take to Achieve VIT^L Research

(progress-so-far)=
## Progress so far

Many components of VIT^L research are already being built, and a promising incipient community is forming around them. The entire corpus of bioRxiv and medRxiv has been converted to an open, modular format, and the standard behind it is moving through community review. Institutions are [building tools](https://sparcopen.org/impact-story/funders-roll-out-next-gen-open-policies/) to help researchers share complete, machine-readable work upstream of journals and emphasizing the importance of all research outputs. [Review platforms](https://prereview.org/en-us) are publishing reviews as citable objects and experimenting with modular review. The National Information Standards Organization (NISO) has launched [a working group](https://www.niso.org/press-releases/niso-approves-working-group-for-trust-markers) on 'trust markers', metadata infrastructure is [beginning to support versions](https://blog.openalex.org/linking-the-worlds-research-to-the-code-it-runs-on/), and [funders are changing](https://sparcopen.org/impact-story/funders-roll-out-next-gen-open-policies/) what they [require and reward](https://doi.org/10.5281/zenodo.20451484). Researchers are [sharing more of their work openly](https://explore.plos.org/open-science-indicators) and seeing the value in [machine accessibility](https://doi.org/10.64898/2026.01.30.702911). The gap that persists is connection: most efforts proceed independently, with little collective action, coordinated funding, or convergence around shared standards.

(collective-action-needs)=
## Collective action needs

The proposals in this report will require collective action in a number of areas:

**Coordination and convening**. Coordination of existing and emerging efforts to keep development coherent and identify gaps collectively. We propose a first convening of technologists and critical stakeholders, including researchers, to build a minimum viable product (see Milestones), followed by satellite convenings that demonstrate the workflow in different settings and build support for the approach. The work should draw on the communities already leading relevant initiatives (see case studies) and on potential partners named in our discussions, including CERN, Zenodo, ORCID, Crossref, DataCite, OpenAlex, COMET, NISO, La Referencia, and ROR as well as builders of manuscript checks and claim-extraction tools. It will need sustained development and project-management support.

**Standards and infrastructure**. Development of shared specifications for packaging research, versioning, review metadata, and signal exchange, built on open infrastructure, including:

- _Versions:_ an audit of existing metadata and versioning protocols across output types; a protocol that interoperates with existing efforts (e.g., COMET, the OpenAIRE Knowledge Graph); and global alignment on basic metadata standards and taxonomies, including where packages and their metadata are stored, discovered, and accessed.
- _Signals:_ a metadata schema for exchanging signals across the ecosystem, and open indexes that ingest signals for repositories to display.
- _Review:_ review as an independent, openly licensed, and attributable scholarly contribution with its own identifier; interoperable review metadata to enable exchange between systems; participation that extends beyond editorially mediated peer review, including community and component-level review with lowered barriers for diverse expertise, recognition of reviewers, and contributors retaining agency over how their contributions are used.

**Pilots and evidence gathering**. Review of existing signals and checks by output type and user research on which signals the research community finds useful. Documented pilots should follow, starting with a single chosen signal used to refine an initial extensible framework across fields and research organizations and following common standards for design, metrics, and reporting. Evaluation of outcomes should be shared, along with analyses comparing related checks and practices.

**Governance**. Community stewardship of standards and signals, built into their design from the outset: principles safeguarding against concentrations of power, capture, exclusion and misuse set before pilots begin; open processes for vetting and registering checkers and preventing misuse; a formal governing body that develops as pilots mature.

**Messaging.** Clear explanations of the new paradigm and promotion of the VIT^L framework, with field-specific messaging for different research communities.

**Funding.** A map of what activities cost and how costs can be shared, for example with funders supporting infrastructure and institutions supporting services.

(standards-and-infrastructure)=
## Standards and infrastructure

Seamless interoperability is what coheres discrete initiatives into a system. The system we imagine will need specifications for packaging (e.g., OXA) and ones for linking records and their relationships (e.g., MIRA); persistent identifiers for people, organizations, outputs, and reviews (ORCID, ROR, DOIs and other PIDs); metadata schemas that support versions and review; protocols for exchanging updates and notifications between systems (such as COAR Notify); and open indexes that make metadata freely discoverable (such as OpenAlex). The goal is a protocol layer that can be implemented by many organizations, rather than a platform that any one organization owns and controls. The group noted that the open governance models applied to web standards may offer a useful precedent for this.

(ethical-and-equity-issues)=
## Ethics and knowledge sovereignty in a VIT^L approach

In a framework that prioritizes early sharing, modular units of research that can stand alone, and highly automated processes, there is a potential for existing power imbalances to be exacerbated. Knowledge that emerges from research involving Indigenous, minoritized, or other marginalized communities has historically been vulnerable to exploitative and extractive practices that leverage those imbalances. The [CARE principles](https://www.gida-global.org/careprinciples) (collective benefit, authority to control, responsibility, and ethics) hold that the communities that are subjects of knowledge collection should maintain authority over how that knowledge is used. Openness alone does not secure this control, and in some cases can even undermine a community's authority to decide what is shared, when, and with whom. Control of knowledge has already eroded with the explosion of web scraping and text and data mining to train AI models, with Indigenous communities being [among the first affected](https://doi.org/10.1007/s00146-026-02931-z). Because what we make machine-actionable and interconnected now will shape what future AI systems recognize, surface, and amplify, assumptions about what counts as knowledge, who can validate it, and what constitutes evidence are more consequential than ever. There is an opportunity - through careful governance - for VIT^L to make a positive impact through its standards for traceable provenance and auditable credit, where data's origins and contribution travel with it.

(messaging)=
## Messaging

Open science has evolved faster than the story we tell about it. For many outside the open science community, "open" still sounds like another requirement to satisfy, rather than a powerful response to urgent challenges: research claims we cannot easily verify, results we struggle to reproduce, and new risks introduced by AI. We need to shift the conversation from what openness requires to what it makes possible: claims others can check, research outputs the community can build on, contributions recognized earlier and more precisely, faster cycles of discovery, and knowledge that compounds with every reuse. The VIT^L framework offers one way to tell this story, but no single message will resonate with everyone. Researchers, institutional leaders, policymakers, and the public each need to see how openness addresses the problems they care about. We hope to build a shared narrative that can adapt to these audiences while supporting complementary efforts, such as the [PRC Alliance](https://publish-review-curate.org/), which launched in October 2026.

(incentives)=
## Incentives

Any effort seeking to change research communication must acknowledge that researchers will always respond to what hiring, promotion, and funding decisions reward. By making datasets, code, protocols, and reviews visible and attributable on the record, VIT^L lets institutions reward the substance of science. Changing those incentives is a dependency for everything in this report. We recognize that scholarly communication providers, including VIT^L infrastructures, have a complementary role to play in supporting our colleagues, like those in HELIOS, DORA, CoARA and other research assessment reform initiatives. It's crucial that we work together to achieve meaningful changes in how researchers are assessed. We recognize that assessors will still need simple, understandable signals, but a small, customizable set of computable, machine-readable signals may complement other sources of evidence, and some institutions and funders are [already showing](https://www.oecd.org/en/publications/reforming-research-assessment-for-better-science_f6202159-en.html) what it looks like to use these kinds of data.

(possible-futures)=
## Possible futures: Curation, synthesis, and application

In a future where research outputs adhere to the VIT^L framework and include an array of trustworthy signals, new models of curation and synthesis become possible. We deliberately avoid predicting exactly what those mechanisms would be, but several potential directions have been put forward. Researchers could import specific results, data, or code into their own work as easily as software developers import packages, with [attribution following automatically](https://doi.org/10.48550/arXiv.1407.5117). Citations could record whether one result supports, reuses, or contradicts another, so impact could be measured by real dependencies between contributions rather than by citation counts without such context. Literature could become ["woven"](https://doi.org/10.52294/001c.146072), with papers that update as new evidence arrives. Curated collections could reflect how researchers actually collaborate across many outputs, not only on individual articles. Synthesis would become more accessible and easier to parse for funders, policymakers, industry, patients, and the public. New participants, including AI agents, would join the synthesis work.

In the VIT^L paradigm, authors would receive credit for smaller, more specific contributions and see them applied to new research. Trainees and newcomers would face lower barriers to entry in showing productivity, and reviewers would have smaller, more defined tasks. Funders and policymakers would get a clearer picture of where evidence is strong and where it is missing. Communities benefiting from research, including patients, could more easily help shape it at several points. Some aspects of effective curation are likely to remain in the human domain for a long time to come, making them expensive. Funding models for it therefore must be accounted for as part of this future. We propose starting small: prototype tools that move from notes to claims, demonstrate their value with early career researchers, and retrofit existing papers to show what a modular, linked literature makes possible.

(risks-and-pitfalls)=
## Risks and pitfalls

Modularizing and automating research assembly and diversifying and decentralizing signals each carry risks. The table below lists these risks, along with potential mitigations.  A more formal risk register - a living record of anticipated risks - should be compiled as we move these ideas forward. Some of these risks can be managed by robust governance, though we acknowledge that governance for a distributed protocol will be challenging. [The Principles of Open Scholarly Infrastructure (POSI)](https://openscholarlyinfrastructure.org/) framework offers a set of principles on which VIT^L can capitalize.

(research-assembly)=
### Research Assembly

| Risk                                                                                                                                       | Mitigation                                                                                                  |
| :----------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------- |
| Errors such as autocorrected gene names propagate into modular pieces of research that are then reused                                     | Impose structured standards upstream, for example, automated verification against reference databases       |
| Modularity multiplies the links and references researchers must evaluate, increasing their burden                                          | Automate early processes with structured pipelines, data standards, and integrated electronic lab notebooks |
| Well-structured outputs suggest rigor where it does not exist                                                                              | Be transparent about the absence of verifications and validations as well as their presence                 |
| Uneven adoption across fields, driven by differing practices, data sovereignty concerns, and the STEM focus of emerging standards          | Intentionally involve researchers from across disciplines that stand to benefit from the approach           |
| AI frontier labs build closed environments where research is done with their tools, applying little openness, attribution, or auditability | Require openness as a property of the outputs rather than the tools used                                    |

(signals)=
### Signals

| Risk                                                                                                                                             | Mitigation                                                                                                                                                                                  |
| :----------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Publishers define which signals matter and embed them in their own ecosystems, creating lock-in and reproducing existing concentrations of power | Make signals part of the public metadata record, defined through open, community-governed standards, available independent of publishing venue; a diversity of checkers should be supported |
| Governments or other actors co-opt signals to discredit research, or signals give false legitimacy to flawed or fraudulent research              | Build governance that accounts for this from the start; be clear about what a signal can and cannot attest                                                                                  |
| Gaming and false precision, as any single number becomes a target and loses its meaning                                                          | Provenance and auditability                                                                                                                                                                 |
| Re-creation of gatekeeping and bias in a new form                                                                                                | Maintain a diverse set of registered checkers providing detailed information on their methodology                                                                                           |
| Vulnerability of poorly supported infrastructure                                                                                                 | Advocate for improved models for sustaining open infrastructure (easier to make this case once researchers and institutions begin to embrace VIT^L)                                         |
| Overreliance on AI before it performs consistently at high quality                                                                               | Ensure auditability and transparency regarding the origin of checks                                                                                                                         |
| Backlash from researchers who disagree with their signal readouts                                                                                | Not specified                                                                                                                                                                               |

## Acknowledgments

The VIT^L Framework is a community-owned project. The first published version
emerged from the collective work of the authors, with input and feedback from
a wider group of experts to whom we are deeply grateful. Their perspectives,
suggestions and critiques have strengthened the work, and demonstrated the
value of ongoing engagement with the ideas presented as we pursue a better
future for research communication.

**Our thanks to:** \
Allison Langham-Putrow, University of Minnesota \
Ashley Farley, Gates Foundation \
Athena Jackson, UCLA \
Bodo Stern, HHMI \
Bryn Geffert, University of Vermont \
Catherine Mitchell, CDL \
Chris Bourg, MIT Libraries \
Chris Marcum, Consultant \
Devin Savage, Illinois Institute of Technology \
Geeta Swamy, HELIOS \
Karen Estlund, Colorado State University \
Karla Hagan, NASEM \
Kate McCready, BTAA \
Ludo Waltman, Centre for Science and Technology Studies (CWTS), Leiden University/Research on Research  \Institute (RoRI)
Michelle Durborow, MJFF \
Nick Shockey, SPARC \
Paolo Mengiafico, Duke University \
Raym Crow, SPARC/S20 \
Ross Mounce, Arcadia \
Sharla Lair, Lyrasis \
Sonya Dumanis, ASAP \
Zach Chandler, Stanford University \
Zoe Ancion, ANR

**Organizational support provided by:** \
![National Academies of Sciences, Engineering, and Medicine](./images/nasem.png) \
![Schmidt Sciences](./images/schmidt.png) \
![SPARC](./images/sparc.png) \
![Howard Hughes Medical Institute](./images/hhmi.png)
