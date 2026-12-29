# PSD Operating System Family

**Procyberian Systems Distribution (PSD)** is a community-driven Free Software initiative developing and documenting an operating-system ecosystem. This repository hosts the PSD project profile, principles, and proposed governance charter.

![PSD butterfly emblem](../img/psd_new_butterfly_origami.svg)

The butterfly artwork is attributed to [Openclipart](https://openclipart.org/detail/168683/origami-butterfly) and is identified there as public domain. Use of this artwork does not itself establish ownership or registration of a PSD trademark.

> **Our commitment:** Free code, collectively governed identity, community-controlled infrastructure, dignified work, and accountable elected leadership.

## Join the Project

PSD aims to build a GNU/Linux operating-system ecosystem with a focus on systems programming, security, reliability, maintainability, and user freedom. Debian Stable is the current stated distribution base; architectural plans and implementation status must be documented separately rather than presented as completed features.

We welcome contributions in C, C++, Rust, Go, Python, Java, documentation, translation, testing, accessibility, operations, and community organizing. Technical competence matters for technical review; it does not confer permanent political authority.

- [Codeberg repositories](https://codeberg.org/PSD)
- [Community forum](https://forums.masscollabs.xyz/)
- [Discussion channel](https://t.me/procyberian_systems_distribution)

## Democratic Community Charter

### Article 1: Purpose and Free Software Principles

PSD exists to create, maintain, and share Free Software for the public benefit. Users must be able to run, study, modify, and redistribute software under its applicable free licenses. PSD rejects proprietary capture of community-developed code and seeks sustainable, democratically accountable production.

PSD's guiding principle is: **A community for communities, a company for companies, an institution for institutions, and Free Software for everyone.**

### Article 2: No BDFL, Permanent Leader, or Personal Veto

PSD shall have **no Benevolent Dictator for Life (BDFL)**, permanent executive office, hereditary position, founder veto, or privileged constitutional vote. All earlier provisions assigning final authority to a founder or BDFL are superseded by this charter upon its valid adoption.

Mert Gör may be acknowledged as a founder and may participate, stand for election, and contribute on the same terms as other eligible members. Founder status grants **no special voting weight, ownership entitlement, unilateral licensing power, appointment power, or veto**.

No single individual may override an elected decision except for narrowly defined, time-limited emergency actions subject to independent review and prompt ratification.

### Article 3: Membership and Participation

Membership is open to people who accept the community's code of conduct and contribute through development, testing, documentation, translation, design, accessibility, support, infrastructure, or other recognized community work. Financial donations do not purchase votes.

Membership eligibility shall use published, accessible, non-discriminatory criteria. A Membership Committee elected by members shall review applications and inactivity status; rejected applicants may appeal to an independent elected review panel. Eligibility decisions and appeals must protect personal data.

Each eligible member has **one vote**, regardless of job title, employer, financial contribution, or commit access. Users who are not members may submit proposals, attend open discussions, and participate in consultative polls. The Assembly shall periodically review barriers to user participation.

### Article 4: General Assembly

The **General Assembly of Members** is PSD's highest internal democratic decision-making body. It elects and recalls the Community Council, approves annual budgets and major strategic plans, and ratifies changes to this charter.

- Ordinary Assembly meetings: at least twice per year.
- Extraordinary meetings: may be requested by 10% of eligible members or one-third of the Council.
- Ordinary resolutions: simple majority of valid votes cast, with at least 25% of eligible members participating.
- Constitutional amendments, trademark transfers, or dissolution: two-thirds of valid votes cast, with at least 50% participation, plus any mandatory legal approvals.
- Members receive at least 21 days' notice of major votes, with published proposals and accessible discussion channels.
- No individual, including the founder, may veto an Assembly resolution.

If a quorum is not reached, the proposal is not approved; the Council must arrange renewed consultation and a new vote. These thresholds are proposed internal rules and require community ratification.

### Article 5: Elected Community Council

A **seven-member Community Council** coordinates community policy, finances, trademark stewardship, and organizational accountability. Members serve **two-year terms**, may stand for re-election, and must disclose relevant conflicts of interest. No more than two consecutive terms may be served without a full term away from the Council.

Council seats are elected by the General Assembly using a documented Condorcet-compatible ranked ballot procedure with published tie-breaking and recount rules. If insufficient candidates are available, vacancies remain open and are filled by a special election; no founder appointment fills them automatically.

Council members can be recalled by a majority of valid votes in a recall ballot requested by 15% of eligible members, with at least 25% turnout. The affected member has a right to respond before the vote.

Minutes, decisions, budgets, and conflicts-of-interest declarations are public except where privacy, security, or lawful confidentiality requires limited disclosure.

### Article 6: Technical Governance

Committers are trusted technical maintainers, **not a superior voting class**. Repository access is granted according to published review, security, and contribution criteria, and can be revoked through a documented process with appeal rights.

Technical Working Groups elect maintainers for renewable two-year terms. Project Lead Developers are elected or confirmed by the relevant working group's contributors under a published procedure, remain accountable to the Council and Assembly, and can be recalled. Architectural decisions should seek consensus, document alternatives, and use recorded votes when consensus fails.

Safety-critical changes may be temporarily paused by a designated incident team, but the action must be logged, reviewed within seven days, and may not become a permanent personal veto.

### Article 7: Copyleft and Licensing

PSD adopts a **copyleft-first** policy for newly authored software:

- GNU GPLv3-or-later for distributable programs where suitable.
- GNU AGPLv3-or-later for network-facing services where suitable.
- GNU LGPLv3-or-later for libraries when interoperability and community benefit justify it.
- Free documentation and cultural-work licenses selected per repository, with share-alike preferred where appropriate.

Exceptions for compatibility, upstream imports, firmware constraints, or other legitimate technical reasons require a public proposal, legal compatibility review, and recorded Council approval. Existing third-party license obligations remain binding. No contributor is required to assign copyright to an individual founder. Contributor rights and any necessary contribution agreements must be transparent and non-exclusive wherever feasible.

The community shall not unilaterally relicense code for which it lacks the required copyright permissions. A proprietary or open-core conversion of community-owned code is contrary to PSD policy; existing free licenses cannot be retroactively revoked from recipients.

**Commercial use remains permitted** under applicable Free Software licenses. PSD opposes exclusive enclosure, not lawful commercial use as such.

### Article 8: Trademarks, Names, and Identity

The names **Procyberian Systems Distribution**, **PSD**, associated logos, and official project identifiers should be stewarded for the community's benefit by an appropriate democratically accountable legal entity, once established and legally empowered.

**Transition requirement:** Any marks, domains, accounts, or assets currently registered or controlled by an individual or another entity remain legally under that holder's control until valid written assignments, licenses, registrar transfers, and other necessary formalities are completed. This charter does not claim that a transfer has already occurred.

The Assembly approves a public trademark policy that:

1. Permits truthful references to PSD and identification of compatibility or origin.
2. Allows modified versions and forks to exist and distribute code under applicable licenses.
3. Prevents misleading claims of official endorsement or origin, without using trademark rules to suppress legitimate software freedoms.
4. Sets transparent, appealable criteria for official branding and quality assurance.
5. Prohibits secret, exclusive trademark licenses or transfers without Assembly approval.

Trademark registration, assignment, and licensing shall be reviewed by qualified counsel under applicable law. PSD's governance model does not itself establish a legally registered **collective mark**.

### Article 9: Infrastructure and Operational Control

PSD seeks community-controlled infrastructure, with shared administrative responsibility, documented access policies, encrypted backups, disaster recovery, and published service-dependency information.

At least two independently elected or appointed, accountable administrators should hold recoverable access to critical services; no founder or vendor should be the sole irreversible gatekeeper. Sensitive credentials must never be published. An elected Infrastructure Team maintains an asset register and conducts regular access reviews.

Where infrastructure is hosted by outside providers, contracts and migration plans should minimize lock-in. Domain ownership, Codeberg organization permissions, signing keys, and backup custody require explicit transition plans and verifiable completion records.

### Article 10: Labor, Compensation, and Sustainability

PSD recognizes maintenance, security response, documentation, translation, and community support as valuable labor. Unpaid participation must be voluntary and must not conceal mandatory work.

When funds permit, paid work shall use published scopes, fair compensation criteria, written agreements, reasonable working hours, and applicable labor protections. Workers must be able to raise concerns without retaliation. Paid status does not buy additional votes.

The Council publishes an annual budget, funding sources, compensation policy, and expenditure report, subject to legitimate privacy protections. Donations and sponsorships cannot purchase architectural vetoes, trademark ownership, or governance seats.

### Article 11: Transparency, Conduct, and Appeals

PSD shall maintain a public code of conduct, a confidential reporting route, proportionate sanctions, and an independent appeals process. Affected parties must have a meaningful opportunity to respond, subject to safeguarding and privacy needs.

Governance proposals, election rules, voting results, and non-sensitive meeting records shall be archived in a publicly accessible format. Ballot secrecy must be preserved where required; verifiability must not expose voters.

### Article 12: Independence and Federation

PSD is institutionally independent from Dynacore, Mass Collaboration Labs, QB Networks, Masscollabs Services, and other organizations unless a separate, duly approved agreement says otherwise.

Cooperation, shared services, federation membership, or joint trademark programs require written terms covering scope, funding, decision rights, exit, and dispute resolution. No partner organization obtains automatic control of PSD's repositories, marks, or roadmap. PSD may withdraw from an arrangement through the applicable democratic and contractual procedures.

### Article 13: Adoption and Transition from Founder Control

This document is a **proposed replacement charter** until validly adopted. Publishing it does not prove that elections, legal transfers, or infrastructure migrations have occurred.

A practical transition should proceed as follows:

1. Publish the proposal and invite comments from contributors and users.
2. Publish an inventory of trademarks, domains, repositories, signing keys, hosting contracts, funds, and their current legal or technical controllers.
3. Establish a transparent initial voter roll and independently observed founding election, with reasonable appeals and privacy safeguards.
4. Elect the first Council and ratify the charter through a documented founding vote.
5. Select an appropriate legal entity and negotiate lawful transfers or non-exclusive stewardship agreements for marks and infrastructure.
6. Migrate repository permissions and critical credentials to accountable, multi-person control; test recovery procedures.
7. Publish a transition completion report, listing outstanding assets and risks.

During transition, existing controllers should commit publicly not to use their powers to override duly adopted community decisions, while recognizing that legal control does not disappear until transfers are completed. No single founder may declare the transition complete without documented verification.

### Article 14: Amendment, Dissolution, and Continuity

Charter amendments follow Article 4. Dissolution or transfer of substantial community assets requires the same enhanced vote and compliance with law. Where legally possible, remaining community assets should pass to an eligible nonprofit or democratically governed Free Software institution with compatible purposes, not to individual officers as private windfalls.

Fork rights under existing Free Software licenses survive organizational dissolution. No charter amendment may retroactively remove rights already granted under those licenses.

## Technical Scope

PSD's current technical interests include GNU/Linux distribution engineering, kernel and userspace integration, package maintenance, security, virtualization, cloud infrastructure, and cross-platform systems tooling. Working groups may use C, C++, Rust, Go, Python, Java, and other appropriate Free Software tools. Roadmaps and release readiness must be documented in project-specific repositories.

## Contributing

Open an issue or discussion describing your proposal, its expected user benefit, maintenance implications, and licensing considerations. Contributions are reviewed on technical merit and respectful collaboration. Non-code contributions are equally eligible for community membership under Article 3.

## License and Notices

Unless a repository or file states otherwise, **this repository's existing licensing notices should be preserved and verified against the actual copyright holders and LICENSE file**. The supplied prior README stated:

Copyright (C) 2026 PSD Authors

This program is free software: you can redistribute it and/or modify it under the terms of the GNU Affero General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU Affero General Public License for more details.

See the [GNU AGPL](https://www.gnu.org/licenses/agpl-3.0.html). Third-party material, including the butterfly image, retains its own applicable status or license. This charter does not change licenses of unrelated repositories.
