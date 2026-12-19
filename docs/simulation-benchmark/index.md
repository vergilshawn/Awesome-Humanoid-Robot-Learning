# Simulation Benchmark

**63 papers** in this category.

## Months

- [2026-12](/simulation-benchmark/2026-12) (13 papers)
- [2026-11](/simulation-benchmark/2026-11) (6 papers)
- [2026-10](/simulation-benchmark/2026-10) (7 papers)
- [2026-09](/simulation-benchmark/2026-09) (5 papers)
- [2026-08](/simulation-benchmark/2026-08) (4 papers)
- [2026-07](/simulation-benchmark/2026-07) (2 papers)
- [2026-06](/simulation-benchmark/2026-06) (4 papers)
- [2026-05](/simulation-benchmark/2026-05) (2 papers)
- [2026-03](/simulation-benchmark/2026-03) (3 papers)
- [2026-02](/simulation-benchmark/2026-02) (1 papers)
- [2025-12](/simulation-benchmark/2025-12) (1 papers)
- [2025-10](/simulation-benchmark/2025-10) (2 papers)
- [2025-07](/simulation-benchmark/2025-07) (1 papers)
- [2025-06](/simulation-benchmark/2025-06) (3 papers)
- [2024-12](/simulation-benchmark/2024-12) (2 papers)
- [2024-10](/simulation-benchmark/2024-10) (2 papers)
- [2024-07](/simulation-benchmark/2024-07) (2 papers)
- [2024-06](/simulation-benchmark/2024-06) (1 papers)
- [2024-04](/simulation-benchmark/2024-04) (1 papers)
- [2024-03](/simulation-benchmark/2024-03) (1 papers)

---

## Recent Papers

## ReSoccer: Learning Generalized Humanoid Soccer Skills via Human-in-the-Loop Recursive Improvement

- **Paper:** [arXiv](https://arxiv.org/abs/2612.28589)
- **Project:** [Project page](https://rsi-humanoid-soccer.github.io/rsi_humanoid_soccer/)
- **Repository:** [Code](https://github.com/rsi-humanoid-soccer/rsi_humanoid_soccer)
- **Code checked:** 2026-12-19

<details><summary>Code verification details / 核验依据</summary>

- No implementation files detected (documentation/assets only); review required

</details>

- **Authors:** Xiefeng Wu, Shu Zhang, Gengyou Liu, Yilan Lv, Qixiang Han, Zhiyang Han et al. (10 authors)
- **Published:** 2026-12
- **Tags:**
  - Locomotion
  - Humanoid
  - Dataset
  - PPO
  - Q-Learning
  - Simulation Benchmark
  - Human Motion Analysis and Synthesis

### Summary

Humanoid soccer skills are usually learned on top of a motion prior built from human motion capture, or one skill per run and then combined, and widening them to the full range of initial conditions stays manual and costly -- published systems report 158-192 GPU hours for one such skill -- because each redesign needs a mechanism built for the knowledge it reuses. We propose a human-in-the-loop recursive improvement loop built on parallel offline-to-online Q-learning that needs no motion-capture dataset and can converge in a few GPU hours.

---

## MooM: A Unified Multimodal Motion Engine for Heterogeneous Humanoids

- **Paper:** [arXiv](https://arxiv.org/abs/2612.26521)
- **Code checked:** 2026-12-19

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Tianyu Xiong, Yi Lu, Qiu Shen, Xun Cao
- **Published:** 2026-12
- **Tags:**
  - MuJoCo
  - Humanoid
  - Benchmark
  - Diffusion
  - Simulation Benchmark
  - Human Motion Analysis and Synthesis

### Summary

Scaling humanoid control requires executable motion across diverse inputs and robot morphologies. Yet conventional pipelines first reconstruct or generate human motion and then retarget it to each robot, creating an information bottleneck that can compound errors across two inference stages.

---

## Playing to Their Strengths: Matching Task Objectives to Humanoid Motion-Tracker Capabilities

- **Paper:** [arXiv](https://arxiv.org/abs/2612.22832)
- **Project:** [Project page](https://matcha-humanoid.github.io/)
- **Code checked:** 2026-12-19

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Xialin He, Runpei Dong, Wentao Ni, Saurabh Gupta, Ruihan Yang, C. Karen Liu
- **Published:** 2026-12
- **Tags:**
  - Manipulation
  - MuJoCo
  - Humanoid
  - Simulation Benchmark

### Summary

Long-horizon humanoid tasks need diverse capabilities, such as accurate wrist tracking for manipulation, whole-body interaction to carry large objects, and precise foot placement on stairs. Many pretrained motion trackers exist, but each excels at only some.

---

## UpMimic: Unified Physical Grounding of Heterogeneous Motion and Diverse Shapes in Human-Object Interaction

- **Paper:** [arXiv](https://arxiv.org/abs/2612.17239)
- **Project:** [Project page](https://yuxuan-xue.com/upmimic/)
- **Code checked:** 2026-12-19

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Junyu Zhang, Sirui Xu, Margaret Kostyrko, Xiaohan Zhang, Shichen Liu, Kai Xu et al. (10 authors)
- **Published:** 2026-12
- **Tags:**
  - Zero-Shot
  - Generative Models
  - Humanoid
  - Trajectory Optimization
  - Dataset
  - PPO
  - Simulation Benchmark
  - Human Motion Analysis and Synthesis

### Summary

Human-object interaction references from motion capture, video reconstruction, and generative models often contain inaccurate contacts and missing finger articulation. Reusing them on different body shapes introduces further mismatches in reach and contact.

---

## BodyHarness: An Efficient Path Toward General-Purpose Humanoid Autonomy

- **Paper:** [arXiv](https://arxiv.org/abs/2612.16041)
- **Code checked:** 2026-12-19

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Zhen Yang, Peizhong Ge, Muzi Wang, Yihan Fang, Ruixiang Wang, Hengyan Liu et al. (11 authors)
- **Published:** 2026-12
- **Tags:**
  - World Model
  - Humanoid
  - Vision-Language
  - Benchmark
  - Simulation Benchmark

### Summary

Enabling humanoid robots to perform diverse real-world tasks autonomously often requires carefully designed control hierarchies and large-scale model training, making it costly to deploy these capabilities on new humanoid embodiments. Building on the perception and planning capabilities of pretrained vision-language models (VLMs), we introduce BodyHarness, a simple, unified two-level framework that pairs a pretrained VLM with efficiently trained motor experts for diverse whole-body tasks.

---

## From a Rider's Manual to Riding Like a Pro: Skill-Retaining Reinforcement Learning for a Humanoid on a Self-Balancing Wheel

- **Paper:** [arXiv](https://arxiv.org/abs/2612.14151)
- **Project:** [Project page](https://aliarb.github.io/humanoid-ride/)
- **Code checked:** 2026-12-18

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Aliasghar Arab, Farshad Khorrami
- **Published:** 2026-12
- **Tags:**
  - Reinforcement Learning
  - Navigation
  - MuJoCo
  - Humanoid
  - Simulation Benchmark

### Summary

Can a humanoid learn to ride a self-balancing wheel the way a person does: from a few vague rules in a manual, through supervised practice, to riding like a pro? The rider never commands the wheel; it leans to move and twists its hips to turn. We write the manual as goal and failure predicates, a safe set, and sign rules, and pose each new skill as a constrained problem: improve it while every earlier skill keeps its certificate.

---

## RallyTT:A Motion-Capture Dataset with Benchmarks for Multi-Skill Control and Interaction Modeling in Humanoid Table Tennis

- **Paper:** [arXiv](https://arxiv.org/abs/2612.14158)
- **Code checked:** 2026-12-18

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Qilin Wang, Ziteng Feng, Yuming Chen, Yinghao Huang
- **Published:** 2026-12
- **Tags:**
  - Humanoid
  - Benchmark
  - Dataset
  - PPO
  - VAE
  - Simulation Benchmark
  - Physics-Based Character Animation

### Summary

Table tennis is a challenging testbed for embodied intelligence, requiring precise racket control, rapid responses to fast ball dynamics, diverse stroke execution, and opponent-aware decision-making. These capabilities require high-quality motion capture data.

---

## Humanoid World: A Comprehensive Benchmark for Humanoid Loco-Manipulation from Simulation to the Real World

- **Paper:** [arXiv](https://arxiv.org/abs/2612.11498)
- **Project:** [Project page](https://humanoidworld.github.io/)
- **Repository:** [Code](https://github.com/NTUMARS/HumanoidWorld)
- **Code checked:** 2026-12-16

<details><summary>Code verification details / 核验依据</summary>

- Repository inspection failed (404); API and public page unavailable

</details>

- **Authors:** Kuangji Zuo, Jiaqi Bai, Zhuoyuan Yu, Wenqi Liang, Chuhao Zhou, Bofan Lyu et al. (19 authors)
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Sim-to-Real
  - Teleoperation
  - Locomotion
  - Manipulation
  - Few-Shot
  - Zero-Shot
  - Humanoid
  - Gaussian Splatting

### Summary

Humanoid robots need to coordinate locomotion, posture, and dexterous hand actions in human environments, yet collecting demonstrations by teleoperation is costly and hard to scale across embodiments. Simulation is a scalable alternative, but existing humanoid benchmarks assemble scenes from modeled assets rather than real deployment spaces, lack visual and geometric fidelity, focus on rigid and articulated objects, and rarely support cross-embodiment or cross-scene evaluation.

---

## Learning What Rewards Cannot Teach: A Ball-Conditioned Motion Prior for Humanoid Racket Sports

- **Paper:** [arXiv](https://arxiv.org/abs/2612.08939)
- **Code checked:** 2026-12-13

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Kaiyan Zhang, Yumin Guo, Jinrui Han, Kai Han
- **Published:** 2026-12
- **Tags:**
  - Reinforcement Learning
  - Human Demonstration
  - Humanoid
  - Benchmark
  - Simulation Benchmark

### Summary

Humanoid robots commonly learn motor skills from human motion data and adapt them to specific tasks through reinforcement learning (RL). In racket sports, robots must decide which stroke to use, when to swing, and where to position themselves based on the incoming ball.

---

## 🌟 Who Moved the Robot? Humanoid Datasets Remember Their Operators

- **Paper:** [arXiv](https://arxiv.org/abs/2612.08583)
- **Project:** [Project page](https://unveil-humanoid-operators.github.io/)
- **Repository:** [Code](https://github.com/unveil-humanoid-operators/UNVEIL)
- **Code checked:** 2026-12-13

<details><summary>Code verification details / 核验依据</summary>

- Detected 32 source files; examples: Ablation/ablation_runner.py, Ablation/configs.py, Ablation/configs_gcn.py, Ablation/gcn_ablation_runner.py, Action_Recognition/eval_action_classifier.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Sihat Afnan, Unnat Jain, Habiba Farrukh
- **Published:** 2026-12
- **Tags:**
  - Whole-Body Control
  - Teleoperation
  - Motion Retargeting
  - Humanoid
  - Foundation Model
  - Dataset
  - Policy Learning
  - PPO

### Summary

Human-to-humanoid motion retargeting is the central operation in teleoperation data collection: it projects operator demonstrations onto a shared robot skeleton, discarding body-shape parameters, to produce training data for whole-body controllers and foundation models. We report a surprising property of this transform: operator movement dynamics survive retargeting.

---

## BeyondContact: Function-Aware Retargeting of Human-Object Interactions to Humanoids and New Objects

- **Paper:** [arXiv](https://arxiv.org/abs/2612.08389)
- **Project:** [Project page](https://daydreamer-f.github.io/BeyondContact/)
- **Repository:** [Code](https://github.com/Daydreamer-f/BeyondContact)
- **Code checked:** 2026-12-13

<details><summary>Code verification details / 核验依据</summary>

- No implementation files detected (documentation/assets only); review required

</details>

- **Authors:** Yusu Fang, Zhenyu Wei, Jingze Zhang, Jingya Wang, Baoxiong Jia, Siyuan Huang
- **Published:** 2026-12
- **Tags:**
  - Humanoid
  - Dataset
  - Large Language Model
  - Simulation Benchmark

### Summary

Teaching humanoid robots to interact with objects is bottlenecked by data, and motion capture of human-object interaction is the most scalable source of it. Yet each demonstration records one person with one object, whereas a robot has different proportions and meets objects that differ in shape, size and parts.

---

## 🌟 HuGEM: A Humanoid Manipulation Dataset with Paired Goal- and Execution-Level Instructions

- **Paper:** [arXiv](https://arxiv.org/abs/2612.05026)
- **Project:** [Project page](https://scholarchoi-yjchoi.github.io/HuGEM/)
- **Repository:** [Code](https://github.com/scholarchoi-yjchoi/HuGEM)
- **Code checked:** 2026-12-12

<details><summary>Code verification details / 核验依据</summary>

- Detected 4 source files; examples: examples/load_dataset.py, tests/test_paper_tables.py, tools/score_results.py, tools/validate_protocol.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Yeongjae Choi, Woo-han Yun, Jaeho Shin, Jaehong Kim, ByungOk Han
- **Published:** 2026-12
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Manipulation
  - Humanoid
  - Benchmark
  - Dataset
  - Simulation Benchmark

### Summary

Natural-language instructions for robot manipulation can vary in behavioral specificity, from specifying only a task goal to additionally describing execution details such as hand choice or handover. This raises two questions: how well does a policy transfer across instruction granularities, and how reliably does it follow specified execution details? We introduce HuGEM, a real-world humanoid manipulation dataset containing 33,365 demonstrations across four task families.

---

## 🌟 PersonaRobotBench: A Benchmark for User-Preference Inference and Personalized Robot Execution

- **Paper:** [arXiv](https://arxiv.org/abs/2612.01475)
- **Project:** [Project page](https://matraix-ai.github.io/PersonaRobotBench-website/)
- **Repository:** [Code](https://github.com/MatrAIx-ai/PersonaRobotBench-release)
- **Code checked:** 2026-12-10

<details><summary>Code verification details / 核验依据</summary>

- Detected 3169 source files; examples: examples/persona_bridge/fake_gr00t.py, examples/persona_bridge/gr00t_runner_policy.py, examples/persona_bridge/inspect_policy.py, home_backgrounds/assemble_persona_previews.py, home_backgrounds/build_home_rooms.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Haodi Hu, Haichao Zhang, Cong Wang, Zongtan Li, Qisen Cheng, Zhiwen Qiu et al. (29 authors)
- **Published:** 2026-12
- **Tags:**
  - Isaac Sim
  - Humanoid
  - Benchmark
  - Simulation Benchmark

### Summary

In the same scene and under the same command, serving different users often requires different physical behaviors in both final outcomes and execution processes, yet embodied benchmarks largely assume user invariance and only score generic completion of a single canonical goal. We introduce PersonaRobotBench, a benchmark for personalized robot execution that pairs 1,000 shared user profiles (20 MatrAIx background-and-habit attributes and multi-session HRI histories) with 100 daily tasks and 217 fixed-scene counterfactual personas on a Unitree G1 humanoid in NVIDIA Isaac Sim across five outcome-and-process criteria.

---

## 🌟 $\nabla$PO: Ultra-Efficient Policy Optimization Through Environment Gradients

- **Paper:** [arXiv](https://arxiv.org/abs/2611.39503)
- **Project:** [Project page](https://sailab.ai/nablapo/)
- **Repository:** [Code](https://github.com/sailab-ai/NablaPO)
- **Code checked:** 2026-12-08

<details><summary>Code verification details / 核验依据</summary>

- Detected 115 source files; examples: baselines/ppo.py, baselines/shac.py, src/nablapo/cli/eval.py, src/nablapo/cli/export.py, src/nablapo/cli/setup_warp.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Weyl Lu, Gao Zhu, Weijie Lai, Zaishuo Xia, Yubei Chen
- **Published:** 2026-11
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Simulator
  - MuJoCo
  - Humanoid
  - Fine-tuning
  - Benchmark
  - PPO
  - Simulation Benchmark

### Summary

Zeroth-order reinforcement learning methods such as PPO treat the simulator as a black box and require hours to days of compute for whole-body robot control, while existing first-order methods fail on contact-rich dynamics due to exploding gradients and slow differentiable simulators. We introduce NablaPO ($\nabla$PO), a first-order policy optimization framework built on three pillars: per-sample gradient clipping relative to the batch median, multi-step action-target regression that forms an automatic action-space trust region, and ultrafast exact adjoints in NablaEngine, our GPU physics engine that computes exact MuJoCo contact adjoints 8-12x faster and forward dynamics 5x faster than MuJoCo Warp on current GPUs.

---

## Who and Where Am I? Embodied Cognition-Aware Humanoid Agents

- **Paper:** [arXiv](https://arxiv.org/abs/2611.37012)
- **Project:** [Project page](https://embodiedhuman.github.io/)
- **Code checked:** 2026-12-06

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Fan Lu, Wentao Zhu, Kwan-Yee Lin, Wayne Wu, Yizhou Wang, Guang Chen
- **Published:** 2026-11
- **Tags:**
  - Humanoid
  - Simulation Benchmark

### Summary

The ability to simulate humanoid agents with human-like daily behavior is a crucial step toward developing intelligent robotic systems, as these systems are expected to operate and interact in human-centric environments. However, current humanoid agents in simulation environments typically emphasize either high-level reasoning or repeated low-level motion execution.

---

## Perceptive SONIC: Terrain-Aware Residual Adaptation of a Frozen Behavior Foundation Model

- **Paper:** [arXiv](https://arxiv.org/abs/2611.35752)
- **Project:** [Project page](https://perceptive-sonic.github.io/)
- **Code checked:** 2026-12-05

<details><summary>Code verification details / 核验依据</summary>

- Publication/project page: Code (coming soon

</details>

- **Authors:** Zikun Zhuang, Ming Lei, Jun Wang, Malin Wang, Zhiyun Lin
- **Published:** 2026-11
- **Tags:**
  - Humanoid
  - Foundation Model
  - Distillation
  - Dataset
  - PPO
  - Simulation Benchmark

### Summary

Humanoid behavior foundation models (BFMs) provide coordinated whole-body behavior, but terrain-independent references can prescribe contacts that are incompatible with the current scene. We present Perceptive SONIC, a perceptive joint-action residual framework that reuses off-the-shelf SONIC.

---

## PushMimic: Learning Adaptive Humanoid Box Pushing via Dynamic Motion Augmentation and Reference Distillation

- **Paper:** [arXiv](https://arxiv.org/abs/2611.30077)
- **Project:** [Project page](https://silvery107.github.io/pushmimic/)
- **Code checked:** 2026-11-30

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Yulun Zhuang, Hanyu Zhang, Jingyu Liu, Yanran Ding
- **Published:** 2026-11
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Humanoid
  - Trajectory Optimization
  - Distillation
  - Sampling-Based
  - Dataset
  - Simulation Benchmark

### Summary

Humanoid box pushing is challenging when the physical properties of the task, such as the box mass and the ramp inclination, are unknown before the push begins. This paper presents PushMimic, a framework that learns adaptive humanoid box pushing from a single level-ground kinematic reference motion.

---

## 🌟 LocoMuJoCo: A Comprehensive Imitation Learning Benchmark for Whole-Body Control

- **Paper:** [arXiv](https://arxiv.org/abs/2611.26293)
- **Repository:** [Code](https://github.com/robfiras/loco-mujoco)
- **Code checked:** 2026-11-28

<details><summary>Code verification details / 核验依据</summary>

- Detected 212 source files; examples: examples/replay_datasets/example.py, examples/replay_datasets/smpl_example.py, examples/speed_test.py, examples/training_examples/jax_amp/eval.py, examples/training_examples/jax_amp/experiment.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Firas Al-Hafez, Davide Tateo, Oleg Kaidanov, Aditya Bhatt, Artur Zelik, Zhengyi Luo et al. (7 authors)
- **Published:** 2026-11
- **Tags:**
  - Reinforcement Learning
  - Imitation Learning
  - Whole-Body Control
  - Sim-to-Real
  - Domain Randomization
  - MuJoCo
  - Humanoid
  - Benchmark

### Summary

LocoMuJoCo is an open-source benchmark for imitation learning (IL) and reinforcement learning (RL) on whole-body control. The library couples MuJoCo (CPU) with MJX and the MjWarp backend (GPU) under a single API, exposes 9 humanoid, 3 (musculo-)skeletal, and 4 quadruped embodiments, and ships a curated native motion-capture dataset for every humanoid, to which it can also retarget AMASS and LAFAN1.

---

## Social Humanoid: Socially Responsive Human-Humanoid Interaction

- **Paper:** [arXiv](https://arxiv.org/abs/2611.08407)
- **Project:** [Project page](https://von31.github.io/social-humanoid/)
- **Code checked:** 2026-12-13

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Vongani H. Maluleke, James Ni, Kie Horiuchi, Lea Wilken, Jiahui Lei, Evonne Ng et al. (10 authors)
- **Published:** 2026-11
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Humanoid
  - Contact Dynamics
  - Benchmark
  - Dataset
  - Simulation Benchmark

### Summary

Humanoid robots are typically trained as solitary agents, leaving them unable to coordinate physically with human partners who naturally anticipate and adjust to one another. To bridge this gap, we present Social Humanoid, a hierarchical system that generates and executes socially responsive whole-body motion on a 29-DoF Unitree G1 conditioned on a human partner's motion.

---

## $\nabla$Mimic: Ultra-Efficient Humanoid Control with Differentiable Simulation

- **Paper:** [arXiv](https://arxiv.org/abs/2610.41654)
- **Project:** [Project page](https://sailab.ai/nablamimic/)
- **Code checked:** 2026-12-12

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Weyl Lu, Yubei Chen
- **Published:** 2026-10
- **Tags:**
  - Whole-Body Control
  - Simulator
  - MuJoCo
  - Humanoid
  - Contact Dynamics
  - Policy Learning
  - PPO
  - Simulation Benchmark

### Summary

Robot policy learning is dominated by zeroth-order methods such as PPO, which treat the simulator as a black box and pay for it with enormous sample counts. First-order policy learning differentiates through the dynamics, but on contact-rich whole-body control it has rarely worked: its gradients explode.

---
