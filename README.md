# EV vs ICE: a three-agent AI debate

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/khaledabubukker/EV-vs-ICE/blob/main/Debate_on_EV_vs_Gas.ipynb)

Three AI agents debate whether electric vehicles beat petrol and diesel cars. Each agent has a fixed role, and the debate runs in a set order so every answer builds on the one before.

## How it works

| Agent | Job |
| --- | --- |
| **EV Advocate** | Makes the top three data-led arguments for electric vehicles |
| **ICE Specialist** | Rebuts each point and argues for the reliability and infrastructure of combustion cars |
| **Neutral Moderator** | Reads the whole debate and writes a balanced verdict |

Built with [CrewAI](https://github.com/crewAIInc/crewAI). Tasks run in sequence (`Process.sequential`), and each task receives the earlier ones as context, so the rebuttal answers the actual opening case instead of a generic one.

## Run it

1. Click **Open In Colab** above.
2. Add your OpenAI key as a Colab Secret named `OPENAI_API_KEY` (key icon in the left sidebar) and switch on notebook access.
3. Run the cells. A debate uses a small amount of OpenAI credit.

The key is read from Colab Secrets. It is never stored in the notebook.

## Make it your own

- Change the `goal` and `backstory` of each agent to debate a different topic.
- Add a fourth agent, such as a fact-checker that challenges both sides.
- Replace the moderator's task with a scored rubric to compare debates.

## Licence

See [LICENSE](LICENSE).
