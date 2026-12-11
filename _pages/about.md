---
permalink: /
title: "Hi, I'm Vivek 👋"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I spend most of my time trying to make expensive things cheaper. Sometimes that means squeezing a large language model's memory until it fits, sometimes it means convincing a drone to take a shorter route, and sometimes it means persuading a solver with 300,000 constraints to finish before my coffee goes cold. (It's a 10-minute limit. The coffee usually loses.)

## The plot so far

I studied **Mechanical Engineering at IIT Kharagpur**, which is a perfectly normal place to start a career in machine learning, as everyone keeps reminding me. Somewhere between helping build a Formula Student car and running quadrotor sessions at the Aerial Robotics Lab, I realised I liked the control loop more than the CAD model. So I picked up a micro-specialization in AI, spent a summer at **IISc** teaching (simulated) underwater robots not to bump into things, and then wandered into efficient ML for my thesis with Prof. [Pabitra Mitra](https://cse.iitkgp.ac.in/~pabitra/).

That thesis turned into a research habit I haven't been able to kick. My collaborators and I worked on **KV-cache compression**, which is a fancy way of saying "LLMs remember too much, and memory isn't free." Our trick uses expander graphs, which are sparse but extremely well connected. Think of the friend who knows everyone at the party without talking to anyone for very long. The first version, **GEAR-X**, made it into a **NeurIPS 2025 workshop**. The sequel, **HEX**, went to ICLR 2026 and came back with reviewer notes, which I'm told is how all good sequels are made.

These days I'm a **Quantitative Strategist at Goldman Sachs**, working on large optimization models. It turns out the gap between "provably optimal" and "done before the meeting" is where most of the fun lives. Highlights so far: cutting portfolio churn by 74%, and building a monitor for 300K+ constraints, because someone has to keep an eye on them and it shouldn't be a person.

The common thread, if you squint: I like connecting ideas from fields that weren't supposed to meet. Robotics, efficient ML and optimization all ask the same question in different accents: *how do you get a good answer when compute, time or battery is limited?* That's the question I want to keep chasing, whether the answer runs on a GPU or on a robot.

## Papers (so far)

* **GEAR-X: Expanders for Next-Gen KV Cache Compression.** Vivek Mirani\*, Garima Bansal\*, Arindam Biswas, Pabitra Mitra, Amaljith E V. *NeurIPS 2025 Efficient Reasoning Workshop.* [[link]](https://neurips.cc/virtual/2025/loc/san-diego/126720)
* **HEX: Merging Heavy-Hitters and Expanders for Adaptive KV Cache Optimization in Long-Context Inference.** Garima Bansal\*, Vivek Mirani\*, Arindam Biswas, Pabitra Mitra, Amaljith E V. *ICLR 2026 submission.* [[OpenReview]](https://openreview.net/forum?id=YtBJHVbxf8)

<small>\* equal contribution, and equal amounts of late-night debugging</small>

I also review for the **COLM 2026 Workshop on Efficient Reasoning**, so I've now been on both sides of the reviewer comments. I'm much nicer on this side.

## Side quests

A few things I've built that don't fit neatly into the story above:

* **Offline RL that stays humble:** a blend of two Q-learning methods (IQL and CQL) so the agent stops being overconfident about actions it has never tried. Relatable.
* **Graph neural networks doing probabilistic inference:** close to Gibbs sampling accuracy, without the waiting around that Gibbs sampling involves.
* **Drones for indoor farming (ICUAS 2024 challenge):** trajectory tweaks that cut travel time by 10% and energy use by 16%. Very efficient drones. Still no tomatoes.
* **Inter IIT Tech Meet:** a **Gold** at the 12th edition, and captaining our crypto-trading team at the 13th. No, I won't tell you which coin to buy.
* **Formula Bharat 2023:** one of 30+ students who built a combustion race car. We finished 8th overall and 3rd in Cost and Manufacturing, so it was fast *and* reasonably priced.

The long version, with dates and bullet points, lives in my [CV](/files/Vivek_Mirani_Resume.pdf).

## When I'm not optimizing something

* **Basketball:** I played at the district level, and it's still my favourite way to switch off. My jump shot is not yet optimal, but the search continues.
* **Fantasy books:** I'm a big Brandon Sanderson fan. If I've gone quiet for a few hours, I'm probably somewhere in the Cosmere.
* **Hiking:** I love it. The hard part is convincing friends to come along.
* **Animal shelters:** I volunteer at them, and it's easily the most rewarding thing on this page.
* **People:** I love hearing people's stories and figuring out what drives them. Someday I'd like to build a deep-tech venture with a few people who care about the same problem. I don't have the idea or the team yet, and honestly that's part of the fun.

Want to talk about efficient inference, robots, Sanderson's magic systems, or how a Mechanical Engineer ended up staring at attention matrices? Drop me an email (link on the left). I reply faster than my solver.
