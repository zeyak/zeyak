![AI school, an algorithm you can walk through. One tree that only splits in two carries the six moves. Seed at the root, write one word. Box at the first split, open one and find two. Apple at a join, join two with one word. Tree as the green path, walk from the seed to a leaf. Alien, a small ship that carries a word from this tree to another. Galaxy, other trees on gold rings around one word in the middle.](plate-school.png)

# AI school

**Gamified bioinformatics, designed by a researcher and built with an AI agent.**

AI school teaches abstract thinking, with bioinformatics as the first subject. It turns an algorithm into a space a person can move through.

Status: in development. A public release and testing with learners are still ahead.

## Play

The first product is the learning app [Let's Go to Mars](https://claude.ai/artifact/Eh1u8kjGSt7XE5UYRVutV5). The learner builds and reads a phylogenetic tree with their own words. The app gives one move at a time and keeps every answer.

- One self-contained web page
- No server, no account and no AI inside the app
- The learner's words stay in their own browser

![The cover of Let's Go to Mars on a night sky. A small grey ship floats above the word MARS. Under it the game asks "what do you dream?" and one word is typed in, agent.](plate-game.png)

## One move per view

Each toy model is one view of the game with one colour and one allowed move. The moves are the steps of the algorithm.

| Toy model | The only move | Algorithm underneath | Meaning in phylogenetics |
|---|---|---|---|
| seed | Name one word | Choose a root | The ancestor, the root of the tree |
| box | Open one word into two | Top-down binary splitting | A split and the trait that separates two lineages |
| apple | Join two words under one | Bottom-up agglomerative clustering | Joining the nearest pair (UPGMA by hand) |
| tree | Walk from the seed to a leaf | Root-to-leaf paths | A lineage, and what all descendants share |
| alien | Carry a word to another field and change it | Copy and modify (edit distance) | Mutation, gene duplication, transfer |
| galaxy | Link several trees | Trees linked by shared labels | Homologs, groups inside groups |

## The idea

The learner supplies the content and the design supplies the method.

- An algorithm is a way of seeing, and each step becomes one view
- The learner meets one question at a time, and every answer is kept as written
- The learner writes their own words, so the method is learned on material that matters to them
- Every word is stored with the word it came from, which gives a small association graph per learner

## What exists today

| Item | State |
|---|---|
| Let's Go to Mars, the fishing version, with seven worlds from the ship to the alien | Built and played through once in a phone sized browser. Not yet tested with learners. |
| Let's Go to Mars, the houses version | Built. Kept as an earlier line of the game. |
| Interaction log per learner, exportable as CSV | Built |
| Web platform prototype with a landing page, an application flow and a learner dashboard | Built as a prototype. Not deployed. |
| Short film series, six episodes, one per move | Episode 1 finished in English and Turkish. Episodes 2 to 6 are drafts. |
| The alien move as play, further algorithms, a phone app | Planned |

## How it grew

| When | Step |
|---|---|
| October 2026 | A web platform for gamified bioinformatics, through four design versions |
| November 2026 | The platform becomes a learning app, Let's Go to Mars |
| December 2026 | The game becomes one path with no menu, and fishing in one's own words becomes the last move |

## How the AI agent is used

Every page, app version and film was produced by directing an AI agent (Claude). The author designs the method, sets the rules and reviews each output.

- The agent works from Agent Skills, so every output follows one method
- Every change is saved as a new version beside the old one
- Extracted material carries its source file, its date and a note on who wrote it

## Link to research

The author is a computational biologist working in comparative genomics and molecular evolution. The game carries the core operations of that field into a form anyone can play.

- Splits, joins, lineages, shared ancestry and transfer are the moves of the game
- The same operations sit under decision trees, hierarchical clustering and tree traversal in machine learning

## Honest limits

- No learner testing yet and no evidence of learning outcomes.
- Data stays in one browser. There is no account, server or analytics in the app.
- The link between the game and AI models is a set of proposals.

## Related

- [between DATA DrEAMS](../between-data-dreams/README.md), the Agent Skills and the vision language behind this project
- Back to [Zeynep Akdeniz](../README.md)

## Licence

To be decided before the first public release.
