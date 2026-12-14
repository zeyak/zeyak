![A vision language for an AI agent. Six toy models carry the six questions the agent asks of any project. Each toy model turns one step of an algorithm from comparative genomics into a picture to think with.](between-agent.png)

# between DATA DrEAMS

**A vision language for an AI agent. Six toy models carry the six questions the agent asks of any project. Each toy model turns one step of an algorithm from comparative genomics into a picture to think with.**

The vision language works in both directions. The researcher gives the agent a project to read, and the agent answers in the same six toy models, as drawings the researcher can follow by eye.

Here the agent is Claude, an AI model made by Anthropic, equipped with six Agent Skills written for this project. An Agent Skill is a folder of written instructions and helper scripts that the agent loads when a task calls for it. The author wrote the Agent Skills in conversation with the agent, and directs and reviews every change.

Status: in development, with one author. A public release, outside testing and peer review are still ahead.

## In one look

| Toy model | The question the agent asks | The move in the game | The algorithm underneath | One gene, followed through |
|---|---|---|---|---|
| **seed** | what is the unit? | write one word | choose a root | one gene in the Hexamita inflata genome |
| **box** | what is inside? | open one, find two | split from the top down | the gene family it belongs to |
| **apple** | what do these two share? | join two with one word | join from the bottom up, as in clustering | the same family in a parasitic relative |
| **tree** | who came from whom? | walk from the seed to a leaf | follow a path from root to leaf | the tree of that family across diplomonads |
| **alien** | what does it become elsewhere? | carry a word into another field | copy and change, as in edit distance | a copy carried in from another lineage |
| **galaxy** | what repeats across them? | plant a house and find the word between two | link several trees by what they share | the pattern across many genomes |

## See it

The vision language is shown as a small book that plays one round of the game on the word agent. One screen shows the agent at work on a real fishing round. [Open the book](https://claude.ai/artifact/XhdMq4TcYF4iBs1X1gtTnJ).

## How the agent reads a project

The fishing skill treats one project as a database and the six toy models as the query list. Each toy model is a structure with slots, and a catch has to fill those slots with items from the project records. The agent returns a catch table, and the researcher marks each catch as kept or discarded.

- Every row carries its source file, the author's exact words and a note on who wrote them
- Two columns stay empty for the researcher's mark and note
- Kept catches are planned to become a dictionary and the queries of the next round

## The vision library

The vision library is the visual record of the work, with one book per project.

- Each map, toy model run and fishing round is shelved as a short sequence of pictures
- The agent builds each page from the Agent Skills
- Every book shares one look

## Two projects, one body of work

The same six toy models are the six moves of the game and the six questions of the agent.

| Project | Role | Holds |
|---|---|---|
| AI school | what a learner sees | the learning app Let's Go to Mars, the platform prototype, the films |
| between language research | the engine behind it | the Agent Skills, the fishing tables, the vision library |

## The six Agent Skills

| Skill | What it does |
|---|---|
| vision language | six toy models to think with |
| fishing | reads a project by structure |
| toy model | turns a word into a model to play with |
| frames | one fixed frame per format |
| story reel | one short film per idea |
| presentation | one sentence at the centre |

## What exists today

**Built**

- Let's Go to Mars, a learning app in two versions, with no AI inside the app
- Six Agent Skills (vision language, fishing, toy model, frames, story reel, presentation), with drawing and table helpers in Python
- A vision library of toy models, seven books
- Two fishing rounds, 20 and 37 catches, with the author's marks still open

**Planned**

- The alien move in the app
- A dictionary of kept catches
- Public release of the Agent Skills

## How it grew

| When | Step |
|---|---|
| October 2026 | A web platform for teaching bioinformatics, through four design versions |
| November 2026 | The platform becomes a learning app, Let's Go to Mars |
| December 2026 | The rules behind the app are written down as Agent Skills, and the vision library opens |

## Link to research

The author trained in comparative genomics and molecular evolution and built two pipelines for diplomonad genomes, [GenoDiplo](https://github.com/zeyak/GenoDiplo) and [CompareDiplo](https://github.com/zeyak/CompareDiplo). The six toy models come from the daily questions of that work, and the agent now asks them of any project. One gene from the Hexamita inflata genome is enough to show all six.

| Toy model | Its question | In the genome |
|---|---|---|
| seed | what is the unit? | one gene in the Hexamita inflata genome |
| box | what is inside? | the gene family it belongs to |
| apple | what do these two share? | the same family in a parasitic relative |
| tree | who came from whom? | the tree of that family across diplomonads |
| alien | what does it become elsewhere? | a copy carried in from another lineage |
| galaxy | what repeats across them? | the pattern across many genomes |

## Honest limits

- One person has built and used it so far.
- The agent runs on one AI model, Claude.
- It makes no measurements.
- The six structures of the fishing skill are a first version that the author has yet to confirm.

## Author

Zeynep Akdeniz, PhD, computational evolutionary biology
ORCID [0000-0002-5279-6077](https://orcid.org/0000-0002-5279-6077)
[github.com/zeyak](https://github.com/zeyak)

## Licence

To be decided before the first public release.

Back to [Zeynep Akdeniz](../README.md).
