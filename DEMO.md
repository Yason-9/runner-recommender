# Demo conversation

Real output from Qwen3.5-4B on a Colab T4 (seed 0). Plan tables are shortened to four weeks, and the workout descriptions and notes are left out.

**Runner:** I'm training for a half marathon in 12 weeks

**Coach** (`context`, 1 LLM call): Got it: a half (half marathon), 12 weeks out. A couple of quick questions so I can tailor it: What's your running background (beginner, intermediate or advanced), and roughly how much do you run per week (km or miles)? A recent race or goal time (e.g. '10K in 52:00') lets me set exact paces. Any current or past injuries, or workout types you'd rather avoid?

---

**Runner:** About 35 km a week over 4 days, and I ran a 10K in 52:10. No injuries

**Coach** (`answer`, 2 LLM calls): Welcome to your first half-marathon plan, designed to take you from your current 5:29/km pace toward a specific goal time you provide. Over these 12 weeks, we will gradually build your volume to a peak of 60 km while incorporating key workouts like a tune-up race in weeks 6 and 9. [...]

| Wk | Phase | Total | Mon | Tue | Wed | Thu | Fri | Sat | Sun |
|---|---|---|---|---|---|---|---|---|---|
| 1 | base | 35 | Rest | H02 Hills 10 | H01 Easy+sprints 4 | S01 Strength | T02 Tempo 7 | Rest | L10 Long 14 |
| 2 | base | 38 | Rest | H03 Hills 9 | H01 Easy+sprints 7 | S01 Strength | T02 Tempo 7 | Rest | L01 Long 15 |
| 3 | base | 41 | Rest | H06 Hills 8 | H01 Easy+sprints 9.5 | S01 Strength | T02 Tempo 7 | Rest | L10 Long 16 |
| 4 | build (cutback) | 33 | Rest | E03 Easy+strides 4.5 | T05 Tempo 11 | Rest | E01 Easy 4.5 | Rest | L08 Long 13 |

Pace targets per km: easy 6:21-6:59, threshold 5:18, half pace 5:29, 5K pace 5:02. Predicted half: 1:55:41.

---

**Runner:** I hate hill repeats

**Coach** (`critique`, 2 LLM calls): **Updated:** removed: Hills; added: Fartlek.

This revised plan replaces the hills you avoid with Fartlek to keep your running fresh and engaging. [...]

| Wk | Phase | Total | Mon | Tue | Wed | Thu | Fri | Sat | Sun |
|---|---|---|---|---|---|---|---|---|---|
| 1 | base | 35 | Rest | F01 Fartlek 9 | E01 Easy 5 | S01 Strength | T02 Tempo 7 | Rest | L10 Long 14 |
| 2 | base | 38 | Rest | F02 Fartlek 6 | E01 Easy 10 | S01 Strength | T02 Tempo 7 | Rest | L01 Long 15 |
| 3 | base | 41 | Rest | F01 Fartlek 9 | E01 Easy 8.5 | S01 Strength | T02 Tempo 7 | Rest | L10 Long 16 |
| 4 | build (cutback) | 33 | Rest | E03 Easy+strides 4.5 | T05 Tempo 11 | Rest | E01 Easy 4.5 | Rest | L08 Long 13 |

---

**Runner:** I can only run 3 days a week now

**Coach** (`refine`, 2 LLM calls): **Updated:** running days Tue/Wed/Fri/Sun -> Tue/Thu/Sun; peak week 60 -> 48 km.

This revised plan shifts your running days to Tue/Thu/Sun and reduces your peak week volume from 60 to 48 km to better manage your load. [...]

---

**Runner:** What's a tempo run?

**Coach** (`other`, 2 LLM calls): A tempo run is a steady, "comfortably hard" effort held for 20–30 minutes. It builds endurance and speed endurance without being too exhausting. Since you dislike hills, we could do this on flat ground or on the treadmill. Would you like to add a tempo run to your current plan?
