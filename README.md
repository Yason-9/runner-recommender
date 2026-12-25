# Runner Recommender

A conversational running coach that builds a 5K, 10K, half or full marathon plan, then revises it as you talk to it. It runs on a **local Qwen3.5-4B** with no API keys.

> **Runner:** I hate hill repeats
>
> **Coach:** **Updated:** removed: Hills; added: Fartlek. This revised plan replaces the hills you avoid with Fartlek to keep your running fresh and engaging. [...]

See [DEMO.md](DEMO.md) for a full conversation.

## How it works

```mermaid
graph LR
  A[classify_intent<br/>Qwen + regex] --> B[abstain]
  A --> C[answer_question]
  A --> D[check_profile]
  D --> E[ask_followup]
  D --> F[retrieve_workouts] --> G[build_plan] --> H[explain_plan<br/>Qwen]
```

- **The LLM understands and explains; Python plans.** One structured-output call returns the intent and the runner's profile facts. Workout retrieval and plan building are deterministic, so limits on injuries, available days and weekly volume are enforced in code.
- **At most two LLM calls per turn.** Follow-up questions and refusals need no second call.
- **81 curated workouts**, tagged by race, level, training phase, impact and injury.
- **Paces** come from Jack Daniels' VDOT equations. **Volume norms** come from 36k marathon finishers in a [public Figshare dataset](https://doi.org/10.6084/m9.figshare.16620238).

## Results

Turn understanding on 32 hand-labelled turns. Qwen figures are the mean ± SD of 5 seeds on a Colab T4.

| | Intent accuracy | Intent macro-F1 | Slot precision | Slot recall | Slot F1 |
|---|---|---|---|---|---|
| Regex rules (baseline) | 68.8% | 0.704 | **0.963** | 0.684 | 0.800 |
| Qwen3.5-4B + regex safety net | **83.1% ± 1.8** | **0.805 ± 0.016** | 0.910 ± 0.039 | **0.942 ± 0.012** | **0.925 ± 0.025** |

**Planner:** 0 of 1,000 plans for random synthetic runners broke a hard constraint (injury-contraindicated or disliked workouts, unavailable days, too many run days, weekly jumps over 10%, long runs over the cap). Weeks following a cutback week are exempt from the 10% check.

Raw numbers are in [eval_results.json](eval_results.json).

### Limitations

- The test set is small: Qwen gets 26–27 of 32 intents right, the rules get 22. The authors also wrote both the test set and the prompt, so expect lower scores on real users.
- Five intent labels are arguable (for example, "My knee has been sore since my last long run" could be context or critique). Accepting either reading gives 92.5% for Qwen and 75.0% for the rules.
- Qwen labelled "I want to run a 100 mile ultra next year" as context in all five runs. A separate keyword check still declines unsupported distances.
- Plans are general guidance, not medical advice.

## Run it

Open `runner_recommender.ipynb` in Google Colab, choose a **T4 GPU** runtime, then *Run all*. The last demo cell opens a Gradio chat. `runner_recommender_eval.ipynb` reproduces the table above in about 20 minutes, including the model download.

| File | What it is |
|---|---|
| `runner_recommender.ipynb` | The full system, demo and evaluation code |
| `runner_recommender_eval.ipynb` | Five-seed evaluation and 1,000-plan check |
| `workouts.csv` | The workout library |
| `DEMO.md` | A real conversation from the T4 run |

## Credits

Built as a team course project at the University of Toronto. The `QwenChat` LangChain wrapper was supplied by course staff. Dataset: Afonseca, Watanabe and Duarte (2022), doi:10.6084/m9.figshare.16620238.
