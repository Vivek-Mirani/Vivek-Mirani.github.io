---
permalink: /
title: "Hi, I'm Vivek 👋"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I like making big things run on small budgets: large language models that fit in less memory, robots that get where they're going with less energy, and optimizers that solve 300K-constraint problems before the clock runs out.

I graduated from **IIT Kharagpur** in 2025 with a B.Tech in Mechanical Engineering and a micro-specialization in **AI and Applications**. Since July 2025 I've been a **Quantitative Strategist at Goldman Sachs** (Global Markets, Bengaluru), where I work on large-scale inventory optimization. On the side of a day job, I keep doing research on **efficient ML systems**, mostly KV-cache compression for long-context LLM inference.

My path started with hardware. I've taught quadrotor building, designed PID controllers for underwater vehicles, and helped build a Formula Student car, before I ended up deep in sparsity patterns and attention matrices. These days I'm interested in where those two worlds meet: **efficient learning and inference, optimization, and robotics**.

Want to chat about efficient inference, robot learning, or how a Mechanical Engineer ended up staring at attention matrices? Drop me an email (link on the left).

---

## What's new

* **2026:** Peer reviewer for the **COLM 2026 Workshop on Efficient Reasoning**.
* **2025:** **GEAR-X** accepted at the **NeurIPS 2025 Efficient Reasoning Workshop**.
* **Jul 2025:** Joined **Goldman Sachs** as a Quantitative Strategist.
* **Jul 2025:** Graduated from **IIT Kharagpur** (CGPA 8.60/10, Institute Order of Merit in Technology).

---

## Things I think about

* **Efficient ML:** structured sparsity, KV-cache compression, quantization, making LLM training and inference cheaper
* **Optimization:** mixed-integer programming at scale, and the gap between "optimal" and "solves in 10 minutes"
* **Robotics and autonomy:** control, navigation, and learning policies that work across sensors
* **Reinforcement learning:** offline RL and keeping Q-values honest

---

## Publications

* **Vivek Mirani\*, Garima Bansal\*, Arindam Biswas, Pabitra Mitra, Amaljith E V.**
  **GEAR-X: Expanders for Next-Gen KV Cache Compression.**
  *NeurIPS 2025 Efficient Reasoning Workshop.*
  [[NeurIPS page]](https://neurips.cc/virtual/2025/loc/san-diego/126720)

* **Garima Bansal\*, Vivek Mirani\*, Arindam Biswas, Pabitra Mitra, Amaljith E V.**
  **HEX: Merging Heavy-Hitters and Expanders for Adaptive KV Cache Optimization in Long-Context Inference.**
  *ICLR 2026 submission.*
  [[OpenReview]](https://openreview.net/forum?id=YtBJHVbxf8)

(\* equal contribution)

---

## Research and work

**Quantitative Strategist, Goldman Sachs, Global Markets** *(Jul 2025 to now)*
I work on the inventory optimizer for the Synthetics Products Group. Highlights so far: onboarded $4.8B in new flows, cut portfolio churn by 74%, tightened the MILP so it reliably solves within a 10-minute limit, and built a monitoring system for 300K+ constraints that saves the team about 6 hours a week. I also mentored the build of a tool-grounded LLM agent that explains what the optimizer did and why.

**Bachelor's thesis, IIT Kharagpur** *(with Prof. [Pabitra Mitra](https://cse.iitkgp.ac.in/~pabitra/), CSE)*
Efficient LLM training and inference with structured sparsity. I fine-tuned RoBERTa with LoRA matrices up to 85% sparse at near-baseline accuracy, then co-developed **HEX**, a KV-cache compression framework that combines expander-graph sparsity, dynamic heavy-hitter retention and 3-bit quantization to shrink the cache to 25% of FP16. Bonus: an error bound showing why expanders keep the compression error from piling up in a few channels.

**Research Intern, IISc Bangalore, AI and Robotics Lab** *(Summer 2023, with Prof. [Suresh Sundaram](https://aero.iisc.ac.in/people/suresh-sundaram/))*
Control and navigation for autonomous underwater vehicles: a cascaded PID controller in Simulink, waypoint navigation and sonar-based obstacle avoidance (Dynamic Window Approach) in Gazebo, and early work on navigation policies that align sparse point clouds and camera images in a shared latent space.

---

## Projects I enjoyed

* **Conservative Implicit Q-Learning:** mixed IQL's expectile updates with CQL's out-of-distribution penalty for offline RL. Faster convergence and smoother returns on D4RL tasks in PyBullet.
* **GNNs for approximate inference:** a graph neural network that does inference on Markov random fields, getting close to Gibbs sampling accuracy at a fraction of the time and scaling to 100-node graphs.
* **UAVs for indoor farming (ICUAS 2024 challenge):** waypoint tracking and obstacle avoidance with a finite state machine, plus trajectory optimization that cut travel time by 10% and energy use by 16%. *(Aerial Robotics Lab, with Prof. Somesh Kumar)*

---

## Off the clock

* **Inter IIT Tech Meet 13.0:** captained our crypto-trading team (BTC and ETH strategies with Sharpe above 5).
* **Inter IIT Tech Meet 12.0:** **Gold** in the University Project Ecosystem Challenge.
* **Formula Bharat 2023:** one of 30+ students who designed and built a combustion Formula Student car. We finished 8th overall and 3rd in Cost and Manufacturing among 70+ teams.
* Headed a 40+ person team promoting robotics and AI on campus, mentored 200+ students, and ran quadrotor-building sessions as hardware lead at the Aerial Robotics Lab.

Full details are in my [CV](/files/Vivek_Mirani_Resume.pdf).
