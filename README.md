# Football Expected Goals (xG) Model ⚽

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/HoneyBadger0718/football-xg-model/blob/main/xG_Project_Step_by_Step.ipynb)

I've been playing football since I was young, mostly as a goalkeeper, so I've seen a lot of shots from the wrong end. This project was my way of looking at those shots through data and asking a simple question: how good was that chance, really?

That's what xG (expected goals) answers. It gives every shot a number between 0 and 1: the chance that a shot like that goes in, based on thousands of similar shots. A penalty is worth about 0.75, a header from 12 yards about 0.10 and a 30-yard strike about 0.03. Add them up and you can see who created the best chances, and who finished better (or luckier) than expected.

I built my own xG model in Python on **7,509 shots** from six men's tournaments (the 2018 and 2022 World Cups, Euro 2020 and 2024, Copa América 2024 and AFCON 2023), using StatsBomb's free open data. It ended up within touching distance of StatsBomb's own commercial model: **AUC 0.783 against their 0.797**.

<p>
  <img src="images/shots_on_pitch.png" width="48%" alt="Every non-penalty shot, goals in orange">
  <img src="images/xg_pitch_map.png" width="48%" alt="The pitch through the model's eyes">
</p>

## How I built it

I downloaded every event from 314 matches and kept only the shots, 7,863 of them. Then I took out the penalties and shootout kicks. A penalty is always taken from the same spot, so there's nothing to predict, and analysts usually just give it a fixed xG of about 0.75. That left 7,509 shots with 668 goals. Only about 1 shot in 11 goes in (8.9%), so a model that says 0.09 for every shot is the baseline to beat.

The two features that matter most are **distance** to the goal and **angle**: how much of the goal the shooter can actually see. On top of that I added yes/no details: header, direct free kick, volley, counter-attack, set piece, under pressure and first-time shot.

The step that made the biggest difference was StatsBomb's **freeze frames**, which show where every visible player was at the moment of the shot. From those I added four more features:

- defenders standing between the ball and the posts
- defenders within 3 yards of the shooter
- how far the keeper was from the centre of the goal
- whether the keeper was in the way

That's 13 features in total, fed into a logistic regression, the classic approach for xG.

One trap I ran into on the way: headers actually went in more often than foot shots (10.0% against 8.6%). That's only because headers are usually taken much closer to goal. From the same distance, a header is harder to score. Looking at one thing at a time can mislead you like that (it's called confounding), which is why the model looks at all the features together.

<p>
  <img src="images/goal_rate_by_distance.png" width="48%" alt="The closer you shoot, the more often you score">
  <img src="images/feature_weights.png" width="48%" alt="What the model thinks makes a good chance">
</p>

## Did it actually work?

I hid a quarter of the shots (1,878) while training and judged the model only on those. I compared it with a baseline that gives every shot the same xG, and with StatsBomb's own xG for exactly the same shots.

| Model (tested on 1,878 unseen shots) | Log loss ↓ | AUC ↑ | Brier ↓ | Total xG (actual: 167 goals) |
|---|---|---|---|---|
| Baseline: same xG for every shot | 0.300 | 0.500 | 0.081 | 167.1 |
| Distance + angle | 0.273 | 0.719 | 0.075 | 165.0 |
| + shot details | 0.261 | 0.754 | 0.073 | 162.0 |
| **+ defenders and keeper (final)** | **0.250** | **0.783** | **0.070** | **162.1** |
| StatsBomb xG (commercial) | 0.243 | 0.797 | 0.067 | 166.5 |

Distance and angle alone do most of the work. The freeze frames then take it to within 0.014 AUC of StatsBomb, using only free data and a simple model.

<img src="images/model_comparison.png" width="90%" alt="Each step gets closer to the professional model">

I also checked calibration: when the model says a shot is worth 0.2, those shots should go in about 20% of the time. The points sit close to the diagonal, much like StatsBomb's. (This chart uses the model just before the freeze-frame step.)

<img src="images/calibration.png" width="55%" alt="Calibration check">

**The honest part:** StatsBomb's model is still ahead, which is no surprise for a professional model. On the test shots my total xG came out a little low (162 against 167 goals). And all of this data comes from international tournaments, so the model might not transfer perfectly to club football.

## What I found

To rate players, I gave every shot an xG using 5-fold cross-validation, so no shot was ever scored by a model that had already seen it. Then I compared non-penalty goals with non-penalty xG (npxG).

- **Most chances:** Mbappé got the most, with 8.2 npxG from 74 shots, and scored 10. Lukaku (7.7 npxG, 7 goals) and Harry Kane (6.8 npxG, 10 goals) were next.
- **Best finishers** (at least 15 shots): Cody Gakpo scored 6 from just 1.6 xG, and Shaqiri 6 from 1.9. Kane was third, 3.2 goals above his xG.
- **Chances that got away:** Neymar scored 3 from 6.5 xG.
- **World Cup 2022:** the Netherlands scored 10 non-penalty goals from only 4.7 xG. France created the most (9.7 xG, 14 goals), while Brazil scored just 7 from 9.5.
- **What the model learned:** a footed shot from the penalty spot is worth about 0.21, from the edge of the box about 0.10 and from a tight angle about 0.06. A central shot inside the 6-yard box is worth about 0.68.

The notebook can draw a shot map for any player. Here's Messi: 57 shots, 5 non-penalty goals from 5.1 npxG.

<img src="images/player_shot_map.png" width="55%" alt="Messi shot map">

## About the data

- Every event comes from [StatsBomb Open Data](https://github.com/statsbomb/open-data), which is free to use.
- StatsBomb's pitch is 120 × 80, with teams always attacking towards x = 120 and the goal centre at (120, 40).
- I left out penalties and penalty shootouts, so everything here is non-penalty xG.

## Try it yourself

Click **Open in Colab** at the top and press **Runtime → Run all**. It downloads the data by itself, which takes a minute or two.

```bash
pip install -r requirements.txt
jupyter notebook xG_Project_Step_by_Step.ipynb
```

## What I'd do next

- Add more data, like the Indian Super League 2021/22 or a few La Liga seasons.
- Try a gradient-boosted model and see whether it beats logistic regression on log loss.
- Plot an xG timeline for a single match, minute by minute.
- Build expected assists (xA), crediting each chance to the player who made the pass.

After this, I tried the same idea in cricket: [IPL expected runs and expected wickets](https://github.com/HoneyBadger0718/ipl-expected-runs-wickets).

---

If you work in football analytics and have feedback, I'd love to hear it.

**Sai Sarvesh**, 2nd-year B.Tech Mechanical Engineering, VIT Chennai · [LinkedIn](https://www.linkedin.com/in/sai-sarvesh-33a444385)
