# What is the Obscuro Roadmap?

The Obscuro roadmap is a summary of Obscuro development and key events. The roadmap is organised into Milestones (M1, M2, M3 etc.). Each Milestone focuses on enriching the functionality of Obscuro that will be delivered thereby increasing Obscuro's relevance and value.

While the Obscuro Milestones will be delivered sequentially there is a degree of parallelism between the Milestone workstreams with research, planning, prototyping and development often happening simultaneously across the team. This helps de-risk future Milestones as much as possible.

The world is imperfect and full of unknowns so we acknowledge there will some changes and updates to the roadmap as Obscuro evolves.

# High Level Roadmap

...image will go here...

## Milestone 1 (M1) - Obscuro PoC

M1 delivers some of the high-risk fundamentals of Obscuro in the form of a Proof of Concept, specifically a skeleton of the Proof of Block Inclusion (POBI) consensus protocol. The functionality will focus on a happy-path implementation so expect lots of bugs, edge cases and error messages. As the name suggests, M1 provides the opportunity to prove that the consensus design decisions in the [Obscuro Whitepaper](https://whitepaper.obscu.ro/) will result in a fully decentralised product.

More specifically, M1 will see a very small number of Obscuro Aggregator nodes running locally on a single machine and interacting according to a skeleton implementation of the Proof of Block Inclusion consensus protocol. These Aggregator nodes will:
1. Gossip to determine who wins the round to submit a Rollup.
2. Product Rollups.
3. Listen to a mock Layer 1 network for the publication of new blocks.
4. Submit Rollups to the mock Layer 1 network.
