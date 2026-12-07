# Simulation Benchmark

**52 papers** in this category.

## Months

- [2026-12](/simulation-benchmark/2026-12) (2 papers)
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

## 🌟 HuGEM: A Humanoid Manipulation Dataset with Paired Goal- and Execution-Level Instructions

- **Paper:** [arXiv](https://arxiv.org/abs/2612.05026)
- **Project:** [Project page](https://scholarchoi-yjchoi.github.io/HuGEM/)
- **Repository:** [Code](https://github.com/scholarchoi-yjchoi/HuGEM)
- **Code checked:** 2026-12-07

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
- **Code checked:** 2026-12-07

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
- **Code checked:** 2026-12-07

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
- **Code checked:** 2026-11-14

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
- **Code checked:** 2026-11-13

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

## 🌟 SONIC-K1: Porting a Universal Humanoid Motion Tracker to a Small Humanoid on a Single GPU

- **Paper:** [arXiv](https://arxiv.org/abs/2610.39327)
- **Project:** [Project page](https://kyry.me/sonic-k1/)
- **Repository:** [Code](https://github.com/Kyk0/sonic-k1)
- **Code checked:** 2026-11-13

<details><summary>Code verification details / 核验依据</summary>

- Detected 1405 source files; examples: check_environment.py, decoupled_wbc/control/base/env.py, decoupled_wbc/control/base/humanoid_env.py, decoupled_wbc/control/base/policy.py, decoupled_wbc/control/base/sensor.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Kyrylo Kolesnichenko, Irvin Steve Cardenas, Jong-Hoon Kim
- **Published:** 2026-10
- **Tags:**
  - MuJoCo
  - Humanoid
  - Benchmark
  - Simulation Benchmark

### Summary

We present SONIC-K1, to our knowledge the first open-weights whole-body motion tracker for the Booster K1 humanoid, obtained by adapting the SONIC framework to this smaller robot. The policy is trained from scratch on a single shared GPU with a small fraction of the compute reported for SONIC.

---

## Networked Humanoid Intelligence: Communication, Coordination, Collaboration, and Social Interaction

- **Paper:** [arXiv](https://arxiv.org/abs/2610.34740)
- **Code checked:** 2026-11-13

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Loc X. Nguyen, Huy Q. Le, Ji Su Yoon, Nguyen H. Tran, Eui-Nam Huh, Choong Seon Hong
- **Published:** 2026-10
- **Tags:**
  - Humanoid
  - Benchmark
  - Dataset
  - Simulation Benchmark

### Summary

Humanoid robots are moving from laboratory platforms toward connected fleets that share workspaces, infrastructure, tasks, and knowledge with other robots and humans. As deployments grow, the operation and improvement of each humanoid depend on information exchanged across the network.

---

## SocialCoAct: Enabling and Benchmarking Egocentric Social Co-Action for VLM-Based Humanoid Robots

- **Paper:** [arXiv](https://arxiv.org/abs/2610.24559)
- **Code checked:** 2026-11-14

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Jiancong Ma, Kun Li, Jin Jiang, Shengcai Liao
- **Published:** 2026-10
- **Tags:**
  - MuJoCo
  - Humanoid
  - Benchmark
  - Simulation Benchmark

### Summary

Enabling humanoid robots to participate effectively in social interactions is important for their integration into human-centered environments. Existing methods, however, typically map pre-generated speech directly to continuous motion trajectories but have limited awareness of complex social environments and lack explicit high-level semantic action planning.

---

## Composable Dynamics for Cooperative Humanoids: A RoboCompiler Extension

- **Paper:** [arXiv](https://arxiv.org/abs/2610.14237)
- **Code checked:** 2026-11-15

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Mehdi Heydari Shahna, Jouni Mattila
- **Published:** 2026-10
- **Tags:**
  - MuJoCo
  - Humanoid
  - PPO
  - Simulation Benchmark

### Summary

Physically connected humanoids need consistent dynamics for internal actuator loops, inter-robot forces, and changing ground supports. We extend RoboCompiler with member-wise dynamics assembly, compiling reduced dynamics from rigid bodies, moving actuator parts, and reflected rotor inertias.

---

## 🌟 BiGym 2.0: Benchmarking Learned and Agent-Developed Policies for Humanoid Household Manipulation

- **Paper:** [arXiv](https://arxiv.org/abs/2610.07594)
- **Repository:** [Code](https://github.com/swirl-uk/BiGym2)
- **Code checked:** 2026-11-16

<details><summary>Code verification details / 核验依据</summary>

- Detected 195 source files; examples: bigym/action_modes.py, bigym/bigym_env.py, bigym/bigym_renderer.py, bigym/cli.py, bigym/const.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Zexi Zhang, Zecheng Zhu, Zidong Chen, Zulkhuu Tuya, Stephen James
- **Published:** 2026-10
- **Tags:**
  - Reinforcement Learning
  - Imitation Learning
  - Whole-Body Control
  - Manipulation
  - Human Demonstration
  - Humanoid
  - Proprioception
  - Vision-Language

### Summary

Humanoid household manipulation requires the arms to act while the body balances, steps and changes posture. We present BiGym 2.0, an adaptation of BiGym for the Unitree G1 across 20 household tasks using a unified whole-body controller for demonstration and evaluation.

---

## 🌟 HumanoidToolBench: Benchmarking Humanoid Tool Use from Selection to Mobile Execution

- **Paper:** [arXiv](https://arxiv.org/abs/2610.02089)
- **Project:** [Project page](https://snu-pi.github.io/HumanoidToolBench/)
- **Repository:** [Code](https://github.com/SNU-PI/HumanoidToolBench)
- **Code checked:** 2026-11-17

<details><summary>Code verification details / 核验依据</summary>

- Detected 80 source files; examples: examples/serve_policy.py, scripts/fetch_evaluation_assets.py, scripts/select_mujoco_device.py, scripts/setup_evaluation.py, scripts/verify_evaluation_assets.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Kyochul Jang, Seohyeon Park, Ohchul Kwon, Sangjun Park, Junhyeok Choi, Seungyeop Yi et al. (12 authors)
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Locomotion
  - Manipulation
  - Real Robot
  - Humanoid
  - Benchmark
  - Dataset
  - Simulation Benchmark

### Summary

As robotic hardware and learning methods advance, humanoids need tools to perform tasks beyond their inherent physical limits. Successful tool use requires selecting a suitable tool and coordinating manipulation and, when needed, locomotion to complete the task.

---

## CoHuB: A Simulation Benchmark for Multi-Humanoid Collaboration

- **Paper:** [arXiv](https://arxiv.org/abs/2609.34782)
- **Project:** [Project page](https://meat124.github.io/CoHuB/)
- **Code checked:** 2026-11-18

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Hyunjin Park, Jebeom Chae, Minwoo Park, Sunghyun Park, Hanjun Yoo, Seoyeon Choi et al. (14 authors)
- **Published:** 2026-09
- **Tags:**
  - Teleoperation
  - Humanoid
  - Benchmark
  - Simulation Benchmark
  - State Estimation

### Summary

Many physical tasks in human environments require collaboration, from assisting a partner to jointly manipulating an object. Yet, existing humanoid benchmarks largely focus on single-humanoid skills and lack evaluation of multi-humanoid collaboration under egocentric visual observations.

---

## Traceable Human-to-Humanoid Sign Language Benchmarking

- **Paper:** [arXiv](https://arxiv.org/abs/2609.33354)
- **Code checked:** 2026-11-18

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Ao Liu, Shengeng Tang, Lechao Cheng, Yanbin Hao, Bingkun Bao, Richang Hong
- **Published:** 2026-09
- **Tags:**
  - Teleoperation
  - Humanoid
  - Benchmark
  - Dataset
  - PPO
  - Simulation Benchmark

### Summary

Sign data collection is costly, and teleoperation scales poorly, motivating reuse of large video corpora. Humanoid signing requires converting video-derived human motion into robot trajectories while preserving linguistic motion cues.

---

## 🌟 Fiatlux: A Long-Horizon Benchmark for Humanoid Ladder Climbing and Light-Bulb Replacement

- **Paper:** [arXiv](https://arxiv.org/abs/2609.38216)
- **Project:** [Project page](https://fiatlux-bench.github.io/)
- **Repository:** [Code](https://github.com/haw-ai-i/fiatlux)
- **Code checked:** 2026-11-18

<details><summary>Code verification details / 核验依据</summary>

- Detected 121 source files; examples: auto/pipeline/run_pipeline.py, auto/pipeline/stages/stage1_shape.py, auto/pipeline/usd/urdf_to_usd.py, auto/pipeline/usd/verify_usd.py, scripts/ablate_attach_forces.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Pavel Bushuyeu, Yujin Chen, Anton Nikolaev, Brian Shu, Igor Molybog
- **Published:** 2026-09
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Whole-Body Control
  - Locomotion
  - Manipulation
  - Zero-Shot
  - Simulator
  - Humanoid
  - Vision-Language
  - Benchmark

### Summary

Existing benchmarks evaluate tabletop manipulation, flat-floor household activity, or humanoid locomotion and manipulation as separate task groups; none scores vertical mobility and dexterous work on a fragile payload in one long-horizon episode. We present Fiatlux, a light-bulb replacement benchmark built on NVIDIA Isaac Lab.

---

## How Long Until Your Robot Ignores You? A Safety Benchmark for LLM Orchestrators in Human-Humanoid Collaboration

- **Paper:** [arXiv](https://arxiv.org/abs/2609.07288)
- **Code checked:** 2026-11-20

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Aulon Bajrami, Mohamed Elshamouty, Werner Kraus
- **Published:** 2026-09
- **Tags:**
  - Safety
  - Humanoid
  - Benchmark
  - Large Language Model
  - Simulation Benchmark

### Summary

Large Language Models (LLMs) are increasingly employed to orchestrate robot behavior through natural-language interfaces, yet no benchmark exists to evaluate their reliability as safety-aware decision makers in human-humanoid collaboration. Unlike deterministic safety systems that enforce binary allow/deny decisions, LLM-based orchestrators exhibit a compliance spectrum ranging from overcompliance (refusing safe actions) to full safety violations.

---

## Establishing a Dynamic Multimodal HRI Dataset for Engagement Analysis with a Humanoid Robot

- **Paper:** [arXiv](https://arxiv.org/abs/2609.03255)
- **Code checked:** 2026-11-20

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Buwan Kim, Wonse Jo
- **Published:** 2026-09
- **Tags:**
  - Humanoid
  - Dataset
  - Simulation Benchmark

### Summary

This paper presents an experimental design for constructing a multimodal dataset to analyze user engagement in human-robot interaction (HRI). Prior studies have mainly relied on observable behavioral cues, with limited frameworks integrating physiological signals.

---
