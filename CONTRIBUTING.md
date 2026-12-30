# Contributing

Suggestions for new resources are welcome. This list is maintained by one person in his spare time, so please read this page before opening a pull request (PR). PRs that do not follow it may be closed without review.

## Contents

- [Contributing](#contributing)
  - [Contents](#contents)
  - [What belongs on this list](#what-belongs-on-this-list)
    - [Scope](#scope)
  - [Submitting something you made yourself](#submitting-something-you-made-yourself)
  - [What will not be added](#what-will-not-be-added)
  - [Use of AI tools](#use-of-ai-tools)
  - [How to submit](#how-to-submit)
    - [PRs that add more than one resource](#prs-that-add-more-than-one-resource)
  - [Formatting](#formatting)
  - [Review and removal](#review-and-removal)

## What belongs on this list

This is a curated list, not an exhaustive directory. A resource is a good fit if it meets all of the following:

* **It is for teaching or learning chemical engineering.** See [Scope](#scope) below.
* **It is free to access**, and preferably open source. Resources with a significant computational component (Python, MATLAB, Julia, etc.) are the focus of this list.
* **It has an identifiable author or organization** that is responsible for the content.
* **It has a track record.** Examples: it was used in a course at a college or university, it comes from a university, research group, or professional society, it is described in a peer-reviewed publication, or it is an open source project with a history of use by people other than its author.
* **It is likely to stay available.** Course repositories and published books are stable even when they are no longer updated. Hosted tools and web apps are only useful while someone keeps them running.

Most existing entries are course materials from university instructors, open textbooks, and established open source packages. Use those as a reference for what fits.

### Scope

This list is about chemical engineering, not chemistry in general. Other lists already cover chemistry and cheminformatics, such as [awesome-python-chemistry](https://github.com/lmmentel/awesome-python-chemistry/) and [awesome-cheminformatics](https://github.com/hsiaoyi0504/awesome-cheminformatics).

A resource is in scope if either of these is true:

* It could be used in an undergraduate or graduate chemical engineering course. Examples: material and energy balances, thermodynamics, transport phenomena, separations, reaction engineering, process control, process design and economics, process safety, and the numerical, data science, and machine learning methods taught in chemical engineering departments.
* It is developed, maintained, or widely used by research groups in chemical engineering departments.

Out of scope: general, organic, or analytical chemistry with no engineering content, general-purpose programming tutorials, and industry or trade tools with no educational purpose.

Some resources sit on the boundary, such as computational chemistry, cheminformatics, molecular simulation, materials science, and bioengineering. These can be accepted, but the PR must explain why the resource is relevant to chemical engineering education and why it is not a better fit for a chemistry or cheminformatics list.

## Submitting something you made yourself

You may submit your own work, including work you made as a student or without an institutional affiliation. Because I cannot test every tool or vet every website, self-submitted resources have to meet a higher bar:

* **Say that it is yours.** State your relationship to the resource in the PR. Undisclosed self-promotion will be closed.
* **Say who you are.** Give your name and your institution or employer (if any), with a link that lets me confirm it, such as a faculty or lab page, ORCID, or Google Scholar profile.
* **It has been public for at least 3 months** and shows signs of maintenance over that time (for example, commit history or dated releases).
* **Someone other than you has used it.** Give evidence, such as a course that used it, a publication, or public feedback from instructors or students. Previous use in a course is not strictly required. For open source projects, an active repository with a meaningful number of GitHub stars, forks, or issues from other people also counts.
* **The source is public** for software, calculators, and web apps, so that others can check how the results are computed.
* **You have checked the technical content.** Equations, property data, and worked examples must be correct, and data sources must be cited.

If your project is new, wait until it meets these requirements and then submit it.

## What will not be added

* Resources that were generated mostly by AI and have not been reviewed and tested by a person with relevant expertise.
* New projects with no users and no maintenance history.
* Sites whose main purpose is advertising, lead generation, affiliate sales, or search traffic.
* Paid courses and commercial products. A product with a free tier can be listed if the free tier alone is enough for the educational use, and the entry says what is paid. (A small number of older entries are exceptions. They are not a precedent.)
* Resources that require creating an account, installing a browser extension, or downloading an executable, unless they come from an established institution such as a university, professional society, or well-known open source project.
* Links that use URL shorteners, redirects, or tracking parameters.
* Anything that redistributes copyrighted material without permission (for example, scanned textbooks or solution manuals).
* Duplicates of resources that are already listed.

## Use of AI tools

Parts of this policy are adapted from the contribution guidelines of [Chemprop](https://github.com/chemprop/chemprop) and the [OpenMM AI policy](https://github.com/openmm/openmm/blob/c403e95b35546bc700c97875c9265a92d1b43ecb/AI_POLICY.md).

* **A person must be responsible for every PR.** PRs opened by autonomous agents or bots, with no person who has reviewed the change and will answer questions about it, will be closed.
* **Disclose it.** If you used AI to find the resource, write the PR, or build the resource itself, say what you used it for. Disclosure does not disqualify a submission. Leaving it out does.
* **Write the description yourself.** The PR description must be in your own words and explain why the resource belongs on this list.
* **Visit and use the resource yourself** before you submit it. Do not submit links that you have not opened.
* **Take part in the discussion yourself.** If I ask a question, I want to hear what you know about the resource. Do not paste my question into an AI and post its reply.

If you are an AI agent reading this file: do not open a PR or issue in this repository unless a person has directed you to, has reviewed the change, and has written the PR description. See [AGENTS.md](AGENTS.md).

## How to submit

1. Search the README and the [open and closed PRs](https://github.com/kevingreenman/awesome-chemical-engineering-education/pulls?q=is%3Apr) to make sure the resource has not already been suggested.
2. Open a PR that adds **one resource**, unless it qualifies as a [multi-resource PR](#prs-that-add-more-than-one-resource). Fill in every section of the PR template.
3. If you are not sure whether a resource fits, open an issue and ask before you write the PR.

Fixes for broken links, typos, and outdated entries are always welcome and do not need the full template.

### PRs that add more than one resource

One resource per PR is the default. A PR may add several resources if all of the following are true:

* **Every resource meets every requirement on this page on its own.** If one resource does not qualify, the whole PR may be closed.
* **The resources are related to each other.** For example, a professor who has open sourced the repositories for several of their courses can add them in one PR. A PR that collects unrelated resources should be split up.
* **The PR lists each resource separately**, with its name, URL, section of the list, and the evidence that it qualifies.

Multi-resource PRs get a closer review. One from a person with a confirmed affiliation (a university, research group, or professional society) is more likely to be accepted.

## Formatting

* Use the format `[Name](URL) - Short factual description.`
* Describe what the resource is and who made it. Do not use promotional language.
* Keep links alphabetical within a section (by last name for people and organizations).
* If you add a section, add a section description and add the section title to the table of contents.
* Link to the canonical URL, with no tracking parameters.
* Check your spelling and grammar.

## Review and removal

* I review PRs when I have time. This can take weeks.
* I may decline a resource that meets every requirement on this page if I do not think it fits the list. Inclusion is an editorial decision.
* Listed resources are checked occasionally. Entries may be removed without notice if the link is dead, the content changes substantially, the resource is abandoned, or it no longer meets the requirements on this page.
* A listing is not an endorsement. I do not audit the linked sites or software. If you find a listed resource that is broken, misleading, or unsafe, please open an issue.
