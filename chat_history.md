# Conversation summary: platform selection and homepage

## Context

We are considering a gastrectomy dataset subchallenge under EndoVis at MICCAI 2027. The discussion compared Synapse and Grand Challenge and outlined a GitHub Pages homepage alongside the official challenge platform.

## Platform selection

- **EndoVis does not appear to mandate one platform for every subchallenge.** Its 2026 materials list subchallenges using both Grand Challenge and Synapse. SurgVu's Grand Challenge site is an example of its own operational setup, not a blanket EndoVis recommendation.
- **Grand Challenge** is a strong candidate when participants submit containerized algorithms that should run on hidden test inputs, with defined inputs/outputs, automated evaluation, challenge phases, and leaderboards.
- **Synapse** is a strong candidate when the workflow centers on a research project, controlled data access, participant teams, project documentation, files, evaluation queues, and submission views. It can accept file or Docker submissions, but organizers should verify how code execution, compute, scoring, and leaderboard updates will work for the specific challenge.
- **Provisional choice:** investigate Grand Challenge first if GastroVis will run participant containers on held-out videos. Prefer Synapse if controlled research-data access and project-based collaboration are the main needs. This is conditional; confirm platform expectations with EndoVis and platform support before deciding.
- For clinical recordings, verify institutional data-governance approval, de-identification, data-use terms, and platform hosting/processing conditions. Platform access controls do not replace institutional approval.

## Roles of the websites

Use three complementary layers:

1. **EndoVis umbrella page:** establish the MICCAI/EndoVis relationship and link the subchallenge.
2. **GitHub Pages homepage:** public-facing discovery and concise, readable challenge information; version-controlled and easy to update.
3. **Chosen official platform:** canonical place for registration, participant/data permissions, submissions, evaluation, and leaderboard.

The GitHub site should be a small, navigable challenge microsite—not merely a static poster and not a substitute for the submission platform. Keep key facts synchronized, but direct participants to the platform for current operational instructions.

## Suggested homepage sections

- Overview: challenge title/acronym, EndoVis/MICCAI affiliation, short pitch, key facts, and clear calls to action.
- Tasks: task definitions, clinical/scientific motivation, inputs and expected outputs.
- Data: dataset overview, annotations, splits, access conditions, and permitted use—without exposing restricted data.
- Evaluation: metrics, ranking, validation/final test phases, and submission limits.
- Participation: eligibility, team registration, agreements, submission format, and official-platform links.
- Important dates.
- Resources: baselines, starter code, papers, and FAQ.
- Organizers/contact, updates, and final results/archive.

The iMED site is a useful information-architecture reference: it separates **Overview, Data, Evaluation, and Participation**, while linking Synapse for operational registration and updates.

## References consulted

- [EndoVis home](https://opencas.dkfz.de/endovis/)
- [EndoVis 2026 subchallenge list](https://opencas.dkfz.de/endovis/challenges/2026/)
- [EndoVis 2026 structured challenge-design document](https://opencas.dkfz.de/endovis/wp-content/uploads/2026/05/305-Endoscopic_Vision_Challenge_2026_update.pdf)
- [iMED Challenge homepage](https://imed-challenge.github.io/)
- [SurgVu 2026 on Grand Challenge](https://surgvu26.grand-challenge.org/challenge-categories/)
- [Synapse challenge documentation](https://docs.synapse.org/synapse-docs/running-a-challenge)
- [Grand Challenge challenge documentation](https://grand-challenge.org/documentation/challenges/)
