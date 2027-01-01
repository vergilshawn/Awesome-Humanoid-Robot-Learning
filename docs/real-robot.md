# Real Robot Papers

Papers with real humanoid robot deployment and experiments.

## Platforms

- **ASIMO:** 1 papers
- **Atlas:** 1 papers
- **Booster:** 4 papers
- **Digit:** 5 papers
- **Figure:** 30 papers
- **HRP:** 1 papers
- **NAO:** 1 papers
- **UBTECH:** 1 papers
- **Unitree G1:** 134 papers
- **Unitree H1:** 2 papers
- **Unknown Platform:** 30 papers
- **iCub:** 1 papers

---

## All Real Robot Papers

## AnthroVLA: Towards Human-Like Whole-Body Intelligence

- **Paper:** [arXiv](https://arxiv.org/abs/2612.49157)
- **Project:** [Project page](https://galaxygeneralrobotics.github.io/anthrovla/)
- **Code checked:** 2027-01-01

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Xuchuan Chen, Zekun Qi, Yintianrun Zhang, Ruixi Yu, Dairu Liu, Luyang Niu et al. (14 authors)
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Teleoperation
  - Locomotion
  - Manipulation
  - Human Demonstration
  - Real Robot
  - Humanoid
  - Walking
  - Loco-Manipulation and Whole-Body Control

### Summary

Humanoid loco-manipulation systems have steadily improved in task success, yet on real robots their motion often remains jerky, pauses between action chunks, and deviates from the planned trajectory during locomotion. Humans, in contrast, show whole-body intelligence (WBI): spatially, they coordinate the whole body to accomplish a task, and temporally, they move smoothly and continuously.

---

## OmniTree: Overcoming Cross-Motion Optimization Conflicts in Humanoid Motion Tracking via Conflict-Driven Expert Tree

- **Paper:** [arXiv](https://arxiv.org/abs/2612.46645)
- **Code checked:** 2027-01-01

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Ziming Wang, Wei Sui, Chuanchen Luo, Yuxi Liu, Lijun Han, Shixiang Tang et al. (12 authors)
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Humanoid
  - Locomotion

### Summary

General-purpose humanoid robots require motion-tracking policies capable of executing a broad repertoire of whole-body behaviors. However, jointly training a single policy on heterogeneous motions often leads to compromise solutions, where compatible motions are learned effectively while motions with conflicting optimization demands remain underfit.

---

## FlashMimic: Fast and Precise General Humanoid Motion Tracking with Model-Free RL

- **Paper:** [arXiv](https://arxiv.org/abs/2612.45543)
- **Project:** [Project page](https://flashmimic.github.io/)
- **Code checked:** 2027-01-01

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Zhanxiang Cao, Simiao Wang, Mingrui Yu, Jiaxi Huang, Liangyu Qin, Xiaofan Li et al. (20 authors)
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - World Model
  - Domain Randomization
  - Humanoid
  - Fine-tuning
  - Locomotion

### Summary

Generalist humanoid whole-body tracking seeks one onboard controller for hundred-thousand-clip motion libraries. Differentiable world-model reinforcement learning (MBRL) has compressed such training from week-long GPU clusters to a single GPU, but learned dynamics surrogates trade fidelity for speed: prediction errors can compound into closed-loop global drift, and discontinuous contacts, strong domain randomization, non-flat terrain, and new morphologies strain surrogate accuracy.

---

## Bilaterally Equivariant and Modular Architecture for Learning General-Terrain Humanoid Locomotion

- **Paper:** [arXiv](https://arxiv.org/abs/2612.45000)
- **Project:** [Project page](https://biham2027.github.io/)
- **Code checked:** 2027-01-01

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Yoonyoung Cho, Dongjae Moon, Beomjoon Kim
- **Published:** 2026-12
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Locomotion
  - Humanoid

### Summary

General-terrain humanoid locomotion requires coordinated control to accommodate diverse terrain constraints, such as elevation changes, obstacles, and overhead clearances. When learning behaviors that satisfy such diverse conditions, two challenges arise: first, conflicting control constraints across terrains can hinder optimization and potentially yield suboptimal behavior; second, the bilateral morphology of humanoids creates redundancy in skill acquisition, as behaviors for contralateral limbs may need to be learned independently despite their underlying symmetry.

---

## Hi-AM: Efficient World-Action Modeling for Humanoid Loco-Manipulation

- **Paper:** [arXiv](https://arxiv.org/abs/2612.44425)
- **Code checked:** 2027-01-01

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Zhaowei Lu, Ziluo Ding, Xin Deng, Ming Yang, Weicong Liang, Siyu Chen et al. (15 authors)
- **Published:** 2026-12
- **Real Robot:** ✅
- **Tags:**
  - Manipulation
  - Robustness
  - Biped
  - Humanoid
  - Benchmark
  - VAE
  - Loco-Manipulation and Whole-Body Control

### Summary

World--action models (WAMs) guide robot control by jointly predicting visual dynamics and actions, but their large video-generation backbones limit real-time onboard deployment, and existing efficient WAMs may trade robustness for speed. We present \textbf{Hi-AM}, a compact WAM for humanoid loco-manipulation that rethinks how world dynamics are represented, modeled, and leveraged for action generation.

---

## 🌟 Gamma-Zero ($γ_0$): A Coarse-to-Fine World-Action Model for Humanoid Loco-Manipulation

- **Paper:** [arXiv](https://arxiv.org/abs/2612.44265)
- **Project:** [Project page](https://gamma0-robotics.github.io/)
- **Repository:** [Code](https://github.com/Gamma-Robot/Gamma-Zero)
- **Code checked:** 2027-01-01

<details><summary>Code verification details / 核验依据</summary>

- Detected 26 source files; examples: benchmark/humanoidarena/catalog.py, benchmark/humanoidarena/observation.py, benchmark/humanoidarena/policy.py, benchmark/humanoidarena/run_eval.py, benchmark/humanoidarena/server.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Jiakun Zheng, Zehao Yu, Feng Jian, Jiyuan Shi, Chenjia Bai, Xuelong Li
- **Published:** 2026-12
- **Real Robot:** ✅
- **Tags:**
  - Locomotion
  - Manipulation
  - Human Demonstration
  - Humanoid
  - Loco-Manipulation and Whole-Body Control

### Summary

Humanoid whole-body loco-manipulation requires continuous coordination between how a robot moves through its environment and how it interacts with objects. Learning such coordination across diverse tasks and environments remains challenging, particularly given the cost of collecting large-scale whole-body demonstrations.

---

## WareVerse: From Seeing to Interacting via Digital Twin Refinement for Warehouse Humanoids

- **Paper:** [arXiv](https://arxiv.org/abs/2612.41737)
- **Code checked:** 2027-01-01

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Lingjun Zhao, Yanwei Du, Andrew Li, Yanyu Zhang, Patricio Vela, James Hays et al. (7 authors)
- **Published:** 2026-12
- **Real Robot:** ✅ — Digit
- **Tags:**
  - World Model
  - Humanoid
  - Gaussian Splatting
  - Contact Dynamics
  - Dataset
  - Simulation Benchmark

### Summary

Deploying humanoids safely in warehouses requires digital twins with accurate appearance, geometry, and contact physics. However, existing real-to-sim pipelines primarily focus on visual fidelity, while metric geometry and contact dynamics remain insufficiently constrained by passive perception.

---

## AWKN-Mark: A Stage-Level Benchmark for Whole-Body Humanoid Loco-Manipulation with Real-to-Sim Validation

- **Paper:** [arXiv](https://arxiv.org/abs/2612.41209)
- **Project:** [Project page](https://engineai-robotics.github.io/Awaken/)
- **Code checked:** 2027-01-01

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Haoyin Fan, Yifan Zhang, Xu Yang, Zilong Huang, Xianyu Shu, Longtao Zeng et al. (29 authors)
- **Published:** 2026-12
- **Real Robot:** ✅
- **Tags:**
  - Locomotion
  - Manipulation
  - Zero-Shot
  - Simulator
  - Real Robot
  - Humanoid
  - Benchmark
  - Loco-Manipulation and Whole-Body Control

### Summary

Humanoids must coordinate locomotion, balance, and object manipulation throughout long-horizon tasks. To guide policy improvement and selection, simulation benchmarks must reveal differences in performance that whole-task success rates obscure and reflect how policies compare on real robots.

---

## What Should We Collect Next? Budget-Aware Data Mixture Allocation for Policy Hill Climbing

- **Paper:** [arXiv](https://arxiv.org/abs/2612.39999)
- **Code checked:** 2027-01-01

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Xinyuan Liu, Ransalu Senanayake
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Humanoid
  - Vision-Language
  - Diffusion
  - Locomotion

### Summary

Robot policies are often improved through hill climbing, an iterative process of collecting new demonstration data, updating the policy, and evaluating it. Each hill-climbing step typically has a limited collection budget, and some demonstrations cost substantially more to obtain than others.

---

## 🌟 SSPARC: Stable Streaming Parallel Text-to-Motion Humanoid Robot Controller

- **Paper:** [arXiv](https://arxiv.org/abs/2612.39819)
- **Project:** [Project page](https://rcl-robotics.github.io/ssparc-project/)
- **Repository:** [Code](https://github.com/Ce1estia1/SSPARC_Pub)
- **Code checked:** 2027-01-01

<details><summary>Code verification details / 核验依据</summary>

- Detected 13 source files; examples: scripts/run_controller.py, src/controller/tracker.py, src/controller/tracking_video.py, src/controller/unisupermimic/rl/algos/supermimic/geometry.py, src/controller/unisupermimic/rl/algos/supermimic/networks.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Jinyi Sun, Zuxing Lu, Yangsong Zhang, Han Zhou, Kangjie Ye, Ivan Laptev et al. (7 authors)
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Whole-Body Control
  - World Model
  - Zero-Shot
  - Humanoid
  - Fine-tuning
  - PPO
  - Loco-Manipulation and Whole-Body Control
  - Physics-Based Character Animation

### Summary

Natural language offers an intuitive interface for controlling humanoid robots, yet real-world interaction demands more than executing isolated prompts: a robot must incorporate newly arriving instructions on the fly while concurrently coordinating independent actions across body parts. However, existing generator-tracker approaches still face two key limitations: kinematic motion generators struggle to jointly support streaming and multi-track composition directly in robot space without retargeting artifacts, while whole-body controllers often degrade on unfamiliar generated compositions and lack autonomous recovery from falls.

---

## Body-of-Thought: Benchmarking Agentic Programming with Whole-body Physical Reasoning

- **Paper:** [arXiv](https://arxiv.org/abs/2612.37604)
- **Code checked:** 2026-12-31

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Bowen Li, Ziyong Ma, Yifan Lin, Jonathan Li, Zihan Wang, Carlton Cort et al. (19 authors)
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Manipulation
  - Simulator
  - Humanoid
  - Benchmark
  - Large Language Model
  - Simulation Benchmark
  - Loco-Manipulation and Whole-Body Control

### Summary

While large language model (LLM)-based coding agents show promise in robotic manipulation, their whole-body physical reasoning capabilities remain poorly understood. We introduce Body-of-Thought (BoT), an integrated benchmark (BoTBench) and deployment framework (BoTSys) examining how coding agents rely on control abstractions at training time and adapt via real-world execution feedback at test time.

---

## HomeBody: A Humanoid That Explores, Remembers, and Acts on Its Own

- **Paper:** [arXiv](https://arxiv.org/abs/2612.36163)
- **Code checked:** 2026-12-31

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Gio Huh, Cayden Gu, Takara E. Truong, Justin Gu, C. Karen Liu, Guy Tevet
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Humanoid
  - Vision-Language
  - PPO
  - Locomotion

### Summary

We introduce HomeBody, a platform that enables humanoids to perform open-ended tasks in unfamiliar environments. Our method combines off-the-shelf frontier vision-language models (VLMs), self-collected scene context, and reusable robot skills to support generalization across tasks and environments without task-specific training or human intervention.

---

## CoLM: Controllable Generation for Text-Driven Humanoid Loco-Manipulation

- **Paper:** [arXiv](https://arxiv.org/abs/2612.35354)
- **Project:** [Project page](https://colm-humanoid.github.io/)
- **Repository:** [Code](https://github.com/CoLM-Humanoid/CoLM)
- **Code checked:** 2026-12-30

<details><summary>Code verification details / 核验依据</summary>

- No implementation files detected (documentation/assets only); review required

</details>

- **Authors:** Han Jiang, Siheng Zhao, Ting-Hsuan Chen, Yue Wang
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Teleoperation
  - Manipulation
  - Humanoid
  - Dataset
  - PPO
  - SAC
  - Loco-Manipulation and Whole-Body Control

### Summary

Humanoid loco-manipulation requires coordinated whole-body motion that is semantically aligned, contact-consistent, spatially controllable, and physically executable. However, collecting such motion data through teleoperation or motion capture is costly, while existing generative approaches do not model or control the manipulated object.

---

## From Dive to Rise: Motion-Driven Humanoid Goalkeeping with Diving Saves and Whole-Body Recovery

- **Paper:** [arXiv](https://arxiv.org/abs/2612.35238)
- **Code checked:** 2026-12-30

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Shihe Zhou, Yichao Zhong, Haoguang Mai, Zhiqiang Zhang, Hongyang Li, Zhenjie Yang
- **Published:** 2026-12
- **Real Robot:** ✅ — Booster
- **Tags:**
  - Simulator
  - Real Robot
  - Humanoid
  - Walking
  - Fine-tuning
  - Friction
  - PPO
  - DAgger

### Summary

Humanoid goalkeeping needs fast ball prediction, dynamic whole-body saves that may end on the ground, and a way back up for the next shot. We present a goalkeeping system for the Booster K1 humanoid that dives for hand-thrown balls, gets up after the dive, and hands over to walking, without motion capture and without a camera in the loop.

---

## WBC-Agent: Scaling Self-Improving Agents for Humanoid Whole-Body Control

- **Paper:** [arXiv](https://arxiv.org/abs/2612.32725)
- **Project:** [Project page](https://wbc-agent.github.io/)
- **Repository:** [Code](https://github.com/sihengz02/WBC-Agent)
- **Code checked:** 2026-12-29

<details><summary>Code verification details / 核验依据</summary>

- No implementation files detected (documentation/assets only); review required

</details>

- **Authors:** Siheng Zhao, Toan Nguyen, Ting-Hsuan Chen, Louison Lu, Daniel Seita, Yue Wang
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Whole-Body Control
  - Locomotion
  - Manipulation
  - Humanoid
  - Distillation
  - Benchmark
  - Loco-Manipulation and Whole-Body Control
  - Simulation Benchmark

### Summary

Scaling autonomous self-improvement offers a path toward general-purpose humanoids whose capabilities continually expand through experience. Existing agentic frameworks developed primarily for robotic manipulation struggle to bridge the gap between agent reasoning and the real-time, high-dimensional demands of whole-body control.

---

## EgoTrack: Learning Humanoid Loco-Manipulation from Human Egocentric Demonstrations

- **Paper:** [arXiv](https://arxiv.org/abs/2612.25410)
- **Code checked:** 2026-12-24

<details><summary>Code verification details / 核验依据</summary>

- Publication/project page: code and demo are coming soon

</details>

- **Authors:** Bin Wang, Zenghao Tang, Pingrui Zhang, ZiRui Wang, Zhangrui Chen, Furui Xu et al. (14 authors)
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Teleoperation
  - Manipulation
  - Human Demonstration
  - Humanoid
  - Loco-Manipulation and Whole-Body Control

### Summary

We present EgoTrack, a two-stage framework for learning humanoid loco-manipulation from egocentric human demonstrations with limited teleoperation. A shared whole-body action space connects public videos, task demonstrations recorded without a robot, and teleoperated episodes.

---

## SoloXR: Streamlined XR Teleoperation for Humanoid Data Collection

- **Paper:** [arXiv](https://arxiv.org/abs/2612.21978)
- **Code checked:** 2026-12-23

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Matteo Calabria, Marvin Lichtsteiner, Hao Zhu, Jorge Peña Queralta
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Teleoperation
  - Humanoid
  - Collision
  - Manipulation

### Summary

Extended reality (XR) headsets offer a reusable interface for teleoperating high-DoF bimanual and humanoid robots, yet turning live teleoperation into scalable real-world data collection remains a workflow bottleneck. Existing XR setups often need a second operator at a keyboard to start and save episodes and to reset the scene, while the operator wearing the headset must teleoperate the arms back inside every episode, which lengthens episodes and risks collisions with the workspace.

---

## PATH: Probabilistic Assistance for Teleoperated Humanoids via Hierarchical Intent Beliefs

- **Paper:** [arXiv](https://arxiv.org/abs/2612.21807)
- **Code checked:** 2026-12-23

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Mincheol Kim, Junwon Yang, Gyuhyeun Song, Cheolmin Park, Chang Ki Sung, Chanhyuk Lee et al. (9 authors)
- **Published:** 2026-12
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Teleoperation
  - Manipulation
  - Humanoid
  - Inverse Kinematics
  - Physics-Based Character Animation

### Summary

Humanoid teleoperation is an important tool for collecting whole-body manipulation demonstrations for large-scale robot learning. However, most existing systems mainly focus on reproducing human motion.

---

## AGenCode: Agents Synthesize Generalizable Low-Level Code Policies for Dexterous Manipulation and Humanoid Control

- **Paper:** [arXiv](https://arxiv.org/abs/2612.20951)
- **Code checked:** 2026-12-22

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Zixuan Liu, Mingkai Jia, Ziyue Zhu, Lizhi Bi, Rui Wang, Jinlin Wang et al. (8 authors)
- **Published:** 2026-12
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Manipulation
  - Humanoid
  - Vision-Language
  - Policy Learning

### Summary

Learning policies for dexterous manipulation and humanoid control requires collecting representative data and tuning training procedures, both of which are challenging in high-dimensional state and action spaces. Recent advances in vision-language models (VLMs) suggest a different approach to policy learning.

---

## Learning Contact-Guided Blind Navigation for Humanoid Robots

- **Paper:** [arXiv](https://arxiv.org/abs/2612.20769)
- **Code checked:** 2026-12-22

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Shaohang Xu, Shing Ming Wong, Chung Yui Yeung, Wai Nam Tung, Gabriel Lai, Chin Pang Ho
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Locomotion
  - Navigation
  - Safety
  - Humanoid

### Summary

Humanoid navigation typically relies on cameras, depth sensors or LiDARs to avoid obstacles before physical interaction. These sensing modalities, however, may become unreliable in darkness, smoke, or environments containing transparent and reflective objects.

---

## PINE: Learning Humanoid State Estimation from Collocation Points under Physical Constraints

- **Paper:** [arXiv](https://arxiv.org/abs/2612.18951)
- **Code checked:** 2026-12-20

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Seokju Lee, Jeongtae Lee, Jeonghyeok Lim, Dongil Park, Kyung-Soo Kim
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - State Estimation
  - Humanoid

### Summary

Estimating a humanoid robot's orientation, velocity, and position from proprioceptive measurements remains challenging due to accumulated inertial errors and changing contact conditions. Existing learning-based estimators generally require recorded motion data for training, even without ground-truth state supervision.

---

## Thinker-RSI: A Self-Improving Agentic Harness for Humanoid Robot

- **Paper:** [arXiv](https://arxiv.org/abs/2612.18668)
- **Project:** [Project page](https://thinkercosmos.ubtrobot.com/thinker-rsi/)
- **Code checked:** 2026-12-20

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:**  Thinker Team, Peng Gao, Jichao Jiao, Wenhao Li, Chen Liao, Daqin Luo et al. (13 authors)
- **Published:** 2026-12
- **Real Robot:** ✅ — UBTECH
- **Tags:**
  - Manipulation
  - Humanoid
  - Inverse Kinematics
  - Vision-Language
  - Motion Planning
  - Benchmark
  - Physics-Based Character Animation
  - Loco-Manipulation and Whole-Body Control

### Summary

Building autonomous humanoid robots requires not only diverse motor skills but also the ability to reason, coordinate, and improve through experience. We introduce Thinker-RSI, a self-improving agentic robot harness that unifies high-level reasoning, skill orchestration, and real-time control for tabletop manipulation and whole-body loco-manipulation.

---

## RPGNav: Reference-Route Progress Guidance for Online Topological Vision-Language Navigation

- **Paper:** [arXiv](https://arxiv.org/abs/2612.18229)
- **Code checked:** 2026-12-20

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Jiankun Peng, Yuechuan Ma, Minjing Dong, Jing Han, Jufeng Yang, Ming Gao et al. (7 authors)
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Navigation
  - Humanoid
  - Vision-Language
  - DAgger

### Summary

Online topological Vision-Language Navigation (VLN) enables long-horizon planning through structured spatial memory, yet its training largely relies on step-wise expert-action supervision. While effective for learning navigation decisions, such supervision underutilizes the rich sequential structure embedded in reference trajectories, which provides valuable cues about the relative stages of different locations along a route.

---

## Beyond Physiological Feedback: A Closed-Loop Heart-Rate-Adaptive Humanoid Robot Pacer for Exercise Regulation

- **Paper:** [arXiv](https://arxiv.org/abs/2612.14487)
- **Code checked:** 2026-12-18

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Jinghao Huang, Haozhe Li, Mary Lin, Jiyao Wang, Dengbo He
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Humanoid
  - Locomotion

### Summary

Heart-rate (HR) feedback is widely used to regulate running intensity, yet runners may still exceed prescribed intensity during low-intensity training. Conventional wearables present physiological and pacing information but leave runners to interpret it and execute pace changes, creating an experience-dependent feedback-to-action gap.

---

## Proprioceptive Generalist Humanoid Skateboarding Trick Lines Distilled from Reference-Free Specialist RL Trick Policies

- **Paper:** [arXiv](https://arxiv.org/abs/2612.13867)
- **Code checked:** 2026-12-17

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** William Thibault, William Melek, Katja Mombaur
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Manipulation
  - Transformer
  - MuJoCo
  - Humanoid
  - Distillation
  - DAgger
  - Loco-Manipulation and Whole-Body Control

### Summary

Whole-body loco-manipulation for humanoid robots is becoming more complex with the advancement of the technical skills that can be produced. Performing skateboard tricks is one case where the robot must manipulate a skateboard, which is articulated and unactuated, with the feet through a series of unilateral contacts while maintaining balance.

---

## ProxyPilot: Render-Aware Physical Adversarial Patches for Robot Policies

- **Paper:** [arXiv](https://arxiv.org/abs/2612.12375)
- **Code checked:** 2026-12-17

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Chence Yang, Yuhao Lei, Xiaomeng Yang, Jingwu Luo, Yi Gao, Ci Zhang et al. (10 authors)
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Humanoid
  - Vision-Language
  - Locomotion

### Summary

Visual adversarial patches optimized through digital image overlays can lose effectiveness during physical robot execution, as they overlook perspective projection, spatial-frequency attenuation from image resampling, and dynamic occlusions in uncalibrated environments. We present ProxyPilot, a render-aware physical patch approach against vision-language-action (VLA) models and world action models (WAMs).

---

## Forget-Me-Not: Long-horizon Visual Memory for Humanoid Control with Large-Scale Reinforcement Learning

- **Paper:** [arXiv](https://arxiv.org/abs/2612.12774)
- **Code checked:** 2026-12-17

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Nico Bohlinger, Jan Peters, Carmelo Sferrazza
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Locomotion
  - Manipulation
  - Transformer
  - Humanoid
  - Loco-Manipulation and Whole-Body Control

### Summary

Reinforcement Learning enables humanoids to learn agile whole-body skills directly from depth images. However, the real world is highly partially observable, so policies must be able to remember observations multiple seconds or even minutes ago.

---

## HU2NUT: Human-Aware Humanoid Navigation Over Uneven Terrain via Hierarchical Deep Reinforcement Learning

- **Paper:** [arXiv](https://arxiv.org/abs/2612.12609)
- **Code checked:** 2026-12-17

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Wei Zhu, Zhongkai Gu, Irfan Tito Kurniawan, Mitsuhiro Hayashibe
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Sim-to-Real
  - Locomotion
  - Navigation
  - Humanoid
  - Gait
  - Benchmark

### Summary

This article introduces HU2NUT, a hierarchical deep reinforcement learning (H-DRL) framework for HUman-aware HUmanoid Navigation over Uneven Terrain. Conventional humanoid navigation frameworks plan motions on simplified robot models, neglecting the low-level whole-body dynamics and the roughness of the terrain, while locomotion controllers trained with pure DRL tend to produce unnatural gaits.

---

## 🌟 AgentMimic: Cross-Embodiment Transfer for Humanoid Whole-Body Control with Agentic Weight Editing

- **Paper:** [arXiv](https://arxiv.org/abs/2612.12289)
- **Project:** [Project page](https://agentmimic.github.io/)
- **Repository:** [Code](https://github.com/jasoon-chen/AgentMimic)
- **Code checked:** 2026-12-17

<details><summary>Code verification details / 核验依据</summary>

- Detected 19 source files; examples: agentmimic/assets.py, agentmimic/edits/ankle_damping.py, agentmimic/edits/ankle_roll_offset.py, agentmimic/edits/context.py, agentmimic/edits/exact_ankle_map.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Jason Chen, Toan Nguyen, Yue Wang, Daniel Seita
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Whole-Body Control
  - Sim-to-Real
  - Humanoid
  - Gradient-Based
  - Loco-Manipulation and Whole-Body Control

### Summary

Whole-body motion tracking enables humanoids to imitate diverse behaviors, yet extending existing trained policies to a new embodiment typically requires substantial retraining with large-scale motion data and compute. We present AgentMimic, which transfers a tracking policy pretrained on one humanoid to new humanoids by directly editing its weights, without gradient-based training.

---

## Kinodynamic Motion Diffusion via Temporal-Difference Learning

- **Paper:** [arXiv](https://arxiv.org/abs/2612.12040)
- **Code checked:** 2026-12-16

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Firas Al-Hafez, Matteo Pirotta, Jan Peters, Alessandro Lazaric
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - World Model
  - Real Robot
  - Humanoid
  - Goal-Conditioned
  - Diffusion
  - Locomotion

### Summary

Autoregressive motion diffusion models act as kinematic world models, typically controlled through in-distribution conditioning such as a future pose of the same recorded trajectory. Such models must generalise to compose motions that do not appear together in one demonstration, and their plans ignore what a robot can execute.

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

## Learning Natural Humanoid Locomotion across Morphologies: From Whole-Body Walking to Perceptive Stair Traversal

- **Paper:** [arXiv](https://arxiv.org/abs/2612.11355)
- **Code checked:** 2026-12-16

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Duarte Santos, Rita Cunha, Pedro U. Lima
- **Published:** 2026-12
- **Real Robot:** ✅ — Booster
- **Tags:**
  - Reinforcement Learning
  - Motion Retargeting
  - Locomotion
  - Manipulation
  - Humanoid
  - Gait
  - Walking
  - Loco-Manipulation and Whole-Body Control

### Summary

Natural humanoid locomotion requires more than stable velocity tracking: upper-body coordination, energetic efficiency and gait characteristics depend on the robot's morphology, while uneven terrain introduces additional constraints on foot placement. We investigate these aspects through a reinforcement learning framework centered on the Booster T1 manipulation variant, whose long, heavy arms differ substantially in proportion from those of humans.

---

## OneExo: From One Demonstration to Generalizable Humanoid Loco-Manipulation with Exocentric Imagination

- **Paper:** [arXiv](https://arxiv.org/abs/2612.10940)
- **Code checked:** 2026-12-16

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Xuhang Chen, Yinghao Li, Zhizhao Liang, Yuanxiao Liu, Tianyu Li, Dan Niu et al. (8 authors)
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Sim-to-Real
  - Locomotion
  - Manipulation
  - Zero-Shot
  - Humanoid
  - Proprioception
  - Gaussian Splatting
  - Dataset

### Summary

Achieving generalizable humanoid loco-manipulation across diverse workspaces remains constrained by the scarcity of high-quality robot interaction data and limited onboard observations. Existing methods, often relying on costly real-world data collection and predominantly egocentric observations, struggle to acquire data efficiently and fail to handle body-aware spatial reasoning.

---

## Physics-Aware Retargeting and Minute-Scale Motion Tracking on a Real Robot

- **Paper:** [arXiv](https://arxiv.org/abs/2612.09601)
- **Code checked:** 2026-12-15

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Huy Quang Dao, Le Chuong Nguyen
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Domain Randomization
  - Real Robot
  - Humanoid
  - Friction
  - Collision
  - Locomotion

### Summary

We show that a whole-body motion tracking policy trained in 15 minutes on one GPU can run on a real humanoid robot when two things match the hardware: the reference motions and the training robot. The reference motions come from physics-aware retargeting performed on a model of the target robot, with its joint friction and self-collisions; the tracking policy is trained with InstantTrack, a minute-scale world-model trainer, on a training robot with the same physical effects and domain randomization.

---

## 🌟 LoopVLN: A Dual-Brain Harness Coupling Reasoning and VLA Execution Loops for Agentic Vision-and-Language Navigation

- **Paper:** [arXiv](https://arxiv.org/abs/2612.08956)
- **Project:** [Project page](https://yangning-k.github.io/LoopVLN/)
- **Repository:** [Code](https://github.com/Yangning-k/LoopVLN_Code)
- **Code checked:** 2026-12-13

<details><summary>Code verification details / 核验依据</summary>

- Detected 31 source files; examples: loopvln/__main__.py, loopvln/artifacts.py, loopvln/config.py, loopvln/diagnostics.py, loopvln/evaluation.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Ning Yang, Ziheng He, Jianhua Yang, Jiabing Yang, Qisen Ma, Bing Wang et al. (9 authors)
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Navigation
  - Zero-Shot
  - Robustness
  - Humanoid
  - Vision-Language
  - Foundation Model
  - Fine-tuning

### Summary

Recent agentic vision-and-language navigation (VLN) methods improve the flexibility of conventional VLN by invoking general-purpose foundation models to interpret observations, select actions, and revise routes. However, relying on the same high-level reasoner for primitive-action control requires frequent, expensive model invocations even for routine local movements.

---

## AgentHOI: A Promptable Agentic Framework for Robust Humanoid-Object Interaction

- **Paper:** [arXiv](https://arxiv.org/abs/2612.07435)
- **Project:** [Project page](https://agenthoi.github.io/)
- **Code checked:** 2026-12-13

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Yufei Liu, Xieyuanli Chen, Zilong Zhang, Ang Li, Hainan Pan, Kaihong Huang et al. (9 authors)
- **Published:** 2026-12
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Reinforcement Learning
  - Manipulation
  - Humanoid
  - Proprioception
  - Foundation Model
  - PPO
  - State Estimation

### Summary

Humanoid robots for general-purpose applications must handle interactions beyond their predefined skills, but acquiring new skills should not require retraining the controller. We present AgentHOI, an agentic framework for humanoid loco-manipulation that integrates an interaction behavior foundation model (BFM) with an agent for skill acquisition and reuse.

---

## CURRY: A Vision-Conditioned Residual Learning Framework for Agile Whole-Body Loco-Manipulation

- **Paper:** [arXiv](https://arxiv.org/abs/2612.06923)
- **Code checked:** 2026-12-13

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Zhixing Zhang, Yinhuai Wang, Zixuan Zhuang, Yansong Zhang, Qihan Zhao, Jiayang He et al. (8 authors)
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Manipulation
  - Humanoid
  - Proprioception
  - Distillation
  - Residual Learning
  - Loco-Manipulation and Whole-Body Control
  - State Estimation

### Summary

Agile whole-body loco-manipulation requires a humanoid robot to use egocentric perception to time contact with objects while maintaining balance. Existing approaches often learn complete pixel-to-action policies through computationally expensive visual reinforcement learning or policy distillation, or compress visual feedback into low-frequency motion commands that may respond slowly during dynamic interactions.

---

## Thor2: Force-Aware Humanoid Whole-Body Control from Aligned Motion-Force Priors

- **Paper:** [arXiv](https://arxiv.org/abs/2612.05666)
- **Code checked:** 2026-12-12

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Gangyang Li, Weitao Zhang, Hongwu Wang, Hongzhe Shi, Chenhao Yu, Zhongyuan Wang et al. (7 authors)
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Imitation Learning
  - Whole-Body Control
  - Manipulation
  - Zero-Shot
  - Real Robot
  - Humanoid
  - Vision-Language
  - Loco-Manipulation and Whole-Body Control

### Summary

Humanoid robots performing contact-rich tasks must maintain motion tracking accuracy and whole-body balance under external loads. However, conventional imitation learning relies on kinematic-only demonstrations lacking synchronized forces, whereas heuristic synthetic forces in simulation fail to capture realistic motion-force phase coupling and often degrade unloaded tracking fidelity.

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

## EgoCo: From Egocentric Perception to Object-Centric Collaborative Carrying

- **Paper:** [arXiv](https://arxiv.org/abs/2612.04361)
- **Project:** [Project page](https://chloeqxq.github.io/egoco/)
- **Code checked:** 2026-12-12

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Qixin Xiao, Zhengjie Xu, Ye Li, Haochen Liu, Stella X. Yu
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Navigation
  - Humanoid
  - Proprioception
  - PPO
  - GAN
  - State Estimation

### Summary

Two humanoids carrying a long object through unfamiliar rooms must navigate narrow passages, coordinate their motions, and maintain stable support. Existing methods typically rely on external tracking or prescribed motion guidance.

---

## SomaWAM: Learning How the Body Meets the World

- **Paper:** [arXiv](https://arxiv.org/abs/2612.04358)
- **Project:** [Project page](https://wang-yinxi.github.io/SomaWAM/)
- **Code checked:** 2026-12-12

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Yinxi Wang, Yiming Zhang, Jiaming Liu, Hao Chen, Zeping Xi, Zean Xi et al. (13 authors)
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Manipulation
  - Transformer
  - Humanoid
  - Robust Control
  - Benchmark
  - PPO
  - Loco-Manipulation and Whole-Body Control

### Summary

Humanoid loco-manipulation requires understanding whole-body motion and physical interactions with the environment. Recent World Action Models (WAMs) have shown promise in this domain by jointly predicting future video and action, yet their egocentric representations only partially capture whole-body dynamics and leave body-environment relationships implicit.

---

## 🌟 What Matters for Sim-to-Real Locomotion on Your Newly Built Humanoid

- **Paper:** [arXiv](https://arxiv.org/abs/2612.03747)
- **Repository:** [Code](https://github.com/menloresearch/cyclotron)
- **Code checked:** 2026-12-12

<details><summary>Code verification details / 核验依据</summary>

- Detected 48 source files; examples: scripts/benchmark.py, scripts/list_envs.py, scripts/mujoco_sim2sim.py, scripts/rsl_rl/cli_args.py, scripts/rsl_rl/export.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Ariel Bowen Hu, Ishneet Sukhvinder Singh, Jasshan Kumeresh, Zhi Yoong Lim, Alejandro Elias Garcia, Jia Qi Yip et al. (7 authors)
- **Published:** 2026-12
- **Real Robot:** ✅ — ASIMO
- **Tags:**
  - Reinforcement Learning
  - Sim-to-Real
  - Locomotion
  - Domain Randomization
  - Real Robot
  - Humanoid
  - Walking
  - PPO

### Summary

Humanoid locomotion policies trained with reinforcement learning in simulation are increasingly deployed on real robots, supported by sim-to-real techniques such as domain randomization and actuator modeling. Most such deployments use commercial humanoids that ship with firmware and reference training code, so the interface and training choices that decide transfer are already made.

---

## SplatSlopes: A Real2Sim2Real RGB-D Test-Time Training Framework for Humanoid Locomotion on Challenging Terrain

- **Paper:** [arXiv](https://arxiv.org/abs/2612.03074)
- **Project:** [Project page](https://aneeshc12.github.io/SplatSlopes/)
- **Code checked:** 2026-12-12

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Aneesh Chavan, Claudia Castagna, Rohan Chandra
- **Published:** 2026-12
- **Real Robot:** ✅
- **Tags:**
  - Locomotion
  - Humanoid
  - Proprioception
  - Gaussian Splatting
  - Sim-to-Real
  - State Estimation

### Summary

We aim to enable humanoid robot locomotion policies trained in simulation to generalize to unseen, real-world environments by overcoming domain shift, also known as closing the sim2real gap. A growing area of research focuses on doing so through test-time training via Real2Sim2Real environment generation.

---

## ReSOAR: Towards Responsive and Self-organizing Agentic Robot Systems

- **Paper:** [arXiv](https://arxiv.org/abs/2612.02952)
- **Code checked:** 2026-12-12

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Jan Stiefel, Arthur Alleaume, Jonathan Allen, Qi Wu, Brendan Tidd, Jiajun Liu
- **Published:** 2026-12
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Humanoid
  - Walking
  - Large Language Model
  - GAN
  - Locomotion

### Summary

Agentic robot systems, in which multimodal large language models (MLLMs) plan and act through tools, can follow open-ended instructions. When controlling a physical robot that works alongside people, however, they are slow to react and hard to extend: a capable model needs seconds per decision, so a robot told to stop keeps walking until the model finishes its turn, and every new behavior still requires new code or training data.

---

## Persistent Belief Filtering for Proprioceptive Humanoid Locomotion over Structured Terrain

- **Paper:** [arXiv](https://arxiv.org/abs/2612.02168)
- **Code checked:** 2026-12-10

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Seokju Lee, Jeonghyeok Lim, Jeongtae Lee, Byungwook Lee, Dongil Park, Kyung-Soo Kim
- **Published:** 2026-12
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Locomotion
  - Humanoid
  - Walking

### Summary

This letter proposes Persistent Belief Filtering (PBF) for humanoid locomotion over structured terrains, such as regular staircases and continuous slopes, without relying on exteroceptive sensors. Existing proprioceptive locomotion methods leverage observation histories to infer terrain information but do not explicitly maintain spatially aligned terrain estimates across successive robot motions.

---

## DQ-Flow: Depth-Supervised Query Flow Matching for Humanoid Whole-Body Loco-Manipulation

- **Paper:** [arXiv](https://arxiv.org/abs/2612.01427)
- **Code checked:** 2026-12-10

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Xinyi Liao, Yibo Wang, Hongyi Chen, Kairan Yao, Jincheng Fu, Xiaoyu Ren et al. (7 authors)
- **Published:** 2026-12
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Manipulation
  - Humanoid
  - Proprioception
  - Flow Matching
  - Loco-Manipulation and Whole-Body Control

### Summary

Humanoid loco-manipulation requires a robot to coordinate object manipulation with whole-body motions, which continuously change the viewpoint and body configuration, making it challenging for visuomotor policies to maintain reliable execution. To address these challenges, we present an integrated framework that couples a hybrid whole-body execution interface with \textbf{DQ-Flow}, a depth-supervised visuomotor policy for reference generation.

---

## RAPID: Architecture-Agnostic Post-Training for Real-World Humanoid Manipulation

- **Paper:** [arXiv](https://arxiv.org/abs/2611.41658)
- **Project:** [Project page](https://song-kun.github.io/RAPID/)
- **Code checked:** 2026-12-09

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Kun Song, Luyao Zhang, Wenqi Ge, Yin Zhang, Zejia Liu, Tengye Xu et al. (10 authors)
- **Published:** 2026-11
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Manipulation
  - Humanoid
  - Vision-Language
  - Fine-tuning
  - Distillation
  - Q-Learning

### Summary

Humanoid robots promise versatile deployment across domestic and industrial settings by unifying legged mobility with bimanual dexterity. While pretrained vision-language-action (VLA) models, world action models (WAMs), and agentic policies provide broad visuomotor priors, their performance degrades sharply under real-world distribution shifts.

---

## HoloMotion-2 Technical Report

- **Paper:** [arXiv](https://arxiv.org/abs/2611.41643)
- **Code checked:** 2026-12-09

<details><summary>Code verification details / 核验依据</summary>

- Publication/project page: code and model will be released

</details>

- **Authors:** Liu Liu, Xihan Ma, Lulu Cao, Xuyuan Miao, Bo Zhang, Zhengchen Wu et al. (10 authors)
- **Published:** 2026-11
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - World Model
  - Robustness
  - Humanoid
  - Foundation Model
  - Benchmark
  - Behavior Cloning
  - DAgger
  - Locomotion

### Summary

Achieving general purpose humanoid control requires moving beyond rigid, single format tracking interfaces to serve diverse upstream systems, from teleoperators and motion planners to high level embodied agents. This calls for a universal wholebody controller capable of executing any command spanning spatially and temporally sparse pose targets, task level goals, and ultimately multimodal instructions such as natural language.

---

## RoboNoid: Scaling Humanoid Intelligence through Agentic Composition and Adaptation

- **Paper:** [arXiv](https://arxiv.org/abs/2611.41507)
- **Code checked:** 2026-12-09

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Yu Bai, Ziyi Bai, Ming-Ming Yu, Chaojie Li, Chaoyi Xu, Jintao Li et al. (13 authors)
- **Published:** 2026-11
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Locomotion
  - Manipulation
  - Humanoid
  - Foundation Model

### Summary

Despite considerable advances in robotics and foundation models, there is still limited understanding of what data, representations, and architectures are necessary for general-purpose humanoid intelligence. Addressing this challenge requires studying humanoids as autonomous systems operating in realistic settings, rather than merely as collections of individually learned tasks.

---

## Holosoma-Tracker: Open, Reproducible, and Deployable Humanoid Whole-body Tracking

- **Paper:** [arXiv](https://arxiv.org/abs/2611.40248)
- **Code checked:** 2026-12-09

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Jinkun Cao, Shibo Zhao, Adam Setapen, Guanya Shi, Karen Liu, Pieter Abbeel et al. (8 authors)
- **Published:** 2026-11
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Teleoperation
  - Real Robot
  - Humanoid
  - Dataset
  - PPO
  - SAC
  - Loco-Manipulation and Whole-Body Control
  - Human Motion Analysis and Synthesis

### Summary

Whole-body motion trackers turn human motion into commands for humanoid robots, and have become a core tool for teleoperation and data collection. In this work, we present Holosoma-Tracker, an open, reproducible, and deployable whole-body tracker for the Unitree G1.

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

## Say It Differently, Move the Same: Trustworthy Motion Generation for Language-Driven Humanoids

- **Paper:** [arXiv](https://arxiv.org/abs/2611.39480)
- **Code checked:** 2026-12-08

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Wenshuo Chen, Zhuo Chen, Honglin Chu, Shaofeng Liang, Lei Wang, Shang Gao et al. (14 authors)
- **Published:** 2026-11
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - MuJoCo
  - Humanoid
  - Walking
  - Distillation
  - Physics-Based Character Animation
  - Locomotion

### Summary

Trustworthy humanoids must follow a command however it is phrased. Changes in wording or syntax can leave a physical robot stalled in place or cause a fall during simulated tracking.

---

## Intent-Aware Whole-Body Coordination for Human-Humanoid Collaborative Transport

- **Paper:** [arXiv](https://arxiv.org/abs/2611.39356)
- **Project:** [Project page](https://intent-aware-transport.github.io/)
- **Code checked:** 2026-12-08

<details><summary>Code verification details / 核验依据</summary>

- Publication/project page: Code Coming soon

</details>

- **Authors:** Zhiyuan Song, Dezhi Qin, Zhihai Bi, Jinglan Xu, Kai Chen, Hang Zhao et al. (7 authors)
- **Published:** 2026-11
- **Real Robot:** ✅
- **Tags:**
  - Whole-Body Control
  - Humanoid
  - Dataset
  - PPO
  - Loco-Manipulation and Whole-Body Control

### Summary

Human-humanoid collaborative transport combines human guidance with robotic load support to alleviate the physical demands of object transport. However, human partners convey motion intent through interaction forces, which also increase their physical burden and make reliable intent inference with reduced guiding force challenging.

---

## Predicting Body-Part Engagement for Humanoid Loco-Manipulation

- **Paper:** [arXiv](https://arxiv.org/abs/2611.37025)
- **Project:** [Project page](https://impel-humanoid.github.io/)
- **Code checked:** 2026-12-06

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Xinzhe Chen, Liangming Zhao, Xinyi Jiang, Shaozheng Zheng, Xue Ren, Qiongjie Cui et al. (9 authors)
- **Published:** 2026-11
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Teleoperation
  - Manipulation
  - Real Robot
  - Humanoid
  - Proprioception
  - Vision-Language
  - Loco-Manipulation and Whole-Body Control
  - State Estimation

### Summary

Humanoid loco-manipulation requires the torso, arms, wrists, hands and base to coordinate their motions throughout a task, with each part serving a distinct role and following its own timing. The prevailing approaches use vision-language-action models (VLAs) or world action models (WAMs) to generate high-dimensional whole-body actions directly from their intermediate representations.

---

## HuScale: Scalable Task-Level Data Generation for Humanoid Loco-Manipulation with KeypointVLA

- **Paper:** [arXiv](https://arxiv.org/abs/2611.36260)
- **Code checked:** 2026-12-05

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Guanyu Cai, Zheng Cao, Quanbao Lin, Tengjie Zhu, Guanzhu Ren, Yu Zhang et al. (8 authors)
- **Published:** 2026-11
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Manipulation
  - Zero-Shot
  - Humanoid
  - Policy Learning
  - PPO
  - Loco-Manipulation and Whole-Body Control

### Summary

Scaling humanoid loco-manipulation requires diverse demonstrations of whole-body interaction. However, reliance on human motion demonstrations or per-trajectory engineering remains a major bottleneck to scaling up data generation.

---

## A general-purpose safe manipulator planning framework for diverse environments without retraining

- **Paper:** [arXiv](https://arxiv.org/abs/2611.33721)
- **Code checked:** 2026-12-04

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Mingkang Long, Rong Su, Luhang Hong, Qingqing Wang, Ruochen Tai
- **Published:** 2026-11
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Manipulation
  - Humanoid

### Summary

Nowadays, robots need to be retrained whenever their operating environment changes, and this prohibitive training cost keeps them far from daily use. The community is calling for innovations that bestow on a robot the ability to safely grasp different objects under different conditions without excessive training data and computing power.

---

## Learning a Whole-Body Pivot-Walking Gait for Heavy-Box Transport with a Humanoid

- **Paper:** [arXiv](https://arxiv.org/abs/2611.33828)
- **Project:** [Project page](https://uni963.github.io/pivot-walking/)
- **Code checked:** 2026-12-04

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Rikuto Hidaka, Tsung-Yuan Chen, Kento Kawaharazuka
- **Published:** 2026-11
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Reinforcement Learning
  - Manipulation
  - Safety
  - Real Robot
  - Humanoid
  - Gait
  - Walking
  - Locomotion

### Summary

Through pivot walking, humans can transport objects that are too heavy to lift. Previous humanoid studies have relied on planned sequences in which object manipulation and stepping are executed separately and the object is brought to rest between successive rotations.

---

## CHAMP: Coordinated Humanoid Loco-Manipulation with Whole-Body Motion Priors

- **Paper:** [arXiv](https://arxiv.org/abs/2611.30449)
- **Code checked:** 2026-11-30

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Lijun Han, Muyuan Ma, Zichen Wang, Siyuan Liu, Yuxi Liu, Yutong Wang et al. (9 authors)
- **Published:** 2026-11
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Locomotion
  - Manipulation
  - Humanoid
  - Vision-Language
  - Dataset
  - Loco-Manipulation and Whole-Body Control

### Summary

Coordinating locomotion and dexterous manipulation is fundamental to humanoid robots operating in human environments. A key challenge is learning motion priors from diverse data and using them effectively for coordinated robot control.

---

## 🌟 Motion Mamba 2.0: Autoregressive Diffusion Mamba for Long-Horizon Humanoid Control

- **Paper:** [arXiv](https://arxiv.org/abs/2611.29897)
- **Project:** [Project page](https://aigeeksgroup.github.io/MotionMamba2.0/)
- **Repository:** [Code](https://github.com/AIGeeksGroup/MotionMamba2.0)
- **Code checked:** 2026-11-30

<details><summary>Code verification details / 核验依据</summary>

- Detected 240 source files; examples: benchmarks/bones.py, benchmarks/evaluate.py, benchmarks/hiphi.py, benchmarks/humanml3d.py, benchmarks/metrics.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Yue Huang, Tianshan Zhang, Zeyu Zhang, Jayeon Kang, Akide Liu, Sungjoon Choi et al. (8 authors)
- **Published:** 2026-11
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Locomotion
  - Humanoid
  - Diffusion

### Summary

Long-horizon, real-time controllable motion generation is essential for interactive animation and humanoid robotics, where an agent must respond to changing instructions and spatial goals while moving. Existing autoregressive diffusion methods generate motion incrementally, but bounded attention caches limit access to distant history, while repeated denoising introduces substantial inference overhead.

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

## 🌟 $ζ_0$: A Framework for World Action Models with Joint Scene and Body Foresight in Humanoid Control

- **Paper:** [arXiv](https://arxiv.org/abs/2611.29277)
- **Project:** [Project page](https://chenyizhi123.github.io/zeta0-project/)
- **Repository:** [Code](https://github.com/chenyizhi123/Zeta0)
- **Code checked:** 2026-11-30

<details><summary>Code verification details / 核验依据</summary>

- Detected 462 source files; examples: real/deploy/brainco_hand_bridge.py, real/deploy/place_doll_sonic_client.py, real/g1/GR00T-WholeBodyControl/gear_sonic/camera/composed_camera.py, real/g1/GR00T-WholeBodyControl/gear_sonic/camera/drivers/dummy.py, real/g1/GR00T-WholeBodyControl/gear_sonic/camera/drivers/oak.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Yizhi Chen, Zhanxiang Cao, Yitong Wang, Junyu Liu, Hongchu Zeng, Xinyi Peng et al. (22 authors)
- **Published:** 2026-11
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Humanoid
  - Vision-Language
  - Locomotion

### Summary

World Action Models anticipate visual outcomes to guide robot actions, yet humanoid interaction also depends on how the robot's body responds. Visual foresight alone can miss body motion, while latent-distance losses do not directly supervise action responses.

---

## Humanoid robots for safety-critical electrical switching: A perception-informed runtime constraint filter

- **Paper:** [arXiv](https://arxiv.org/abs/2611.27845)
- **Code checked:** 2027-01-01

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Songyang Liu, Yu Hou, Yuqing Hu, Shuai Li
- **Published:** 2026-11
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Teleoperation
  - Safety
  - Humanoid

### Summary

Humanoid robots can reduce personnel exposure in electrical switching, but safe control is challenging because the tool must reach a target switch next to similar devices, where an imprecise operator command can contact a non-target switch. This study proposes a runtime safety filter that checks each operator command during virtual-reality teleoperation of a humanoid robot.

---

## 🌟 Trust What Repeats: Capped World-Model Policy Gradients for Humanoid Motion Tracking

- **Paper:** [arXiv](https://arxiv.org/abs/2611.27648)
- **Repository:** [Code](https://github.com/XZDang13/trustmimic)
- **Code checked:** 2027-01-01

<details><summary>Code verification details / 核验依据</summary>

- Detected 12 source files; examples: runs/combo/compare.py, runs/combo/compare_eval.py, runs/combo/plot_curves.py, runs/full/compare.py, scripts/benchmark.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Xuzhe Dang, Stefan Edelkamp
- **Published:** 2026-11
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - World Model
  - Simulator
  - Humanoid
  - Locomotion

### Summary

Training a humanoid motion tracker by backpropagating imagined returns through a learned world model is fast, because the model gives a first-order policy gradient. We ask how much of that gradient holds in the simulator.

---

## HumanoidPose: Monocular 3D Pose Estimation for Humanoid Robots

- **Paper:** [arXiv](https://arxiv.org/abs/2611.27181)
- **Code checked:** 2027-01-01

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Jinlin Gan, Mingzhe Li, Junsheng Zhang, Zhibo Zhou, Jiahan Geng, Yuhua Luo et al. (11 authors)
- **Published:** 2026-11
- **Real Robot:** ✅ — HRP
- **Tags:**
  - Zero-Shot
  - Humanoid
  - Pose Estimation
  - Benchmark
  - Dataset
  - PPO
  - Human Motion Analysis and Synthesis
  - State Estimation

### Summary

As humanoid robots increasingly enter real-world environments, recovering their 3D whole-body pose from monocular imagery is becoming increasingly important for external state perception, motion analysis, and robot learning. However, Humanoid Robot Pose Estimation (HRPE) lies at the intersection of conventional Robot Pose Estimation (RPE) and Human Pose Estimation (HPE), while not being fully addressed by either paradigm: RPE primarily focuses on non-humanoid robots, particularly fixed-base manipulators, whereas HPE is built upon human-specific skeletal topologies, body models, and motion priors.

---

## PGX: Physically Grounded Execution for Long-Horizon Humanoid Loco-Manipulation

- **Paper:** [arXiv](https://arxiv.org/abs/2611.26596)
- **Project:** [Project page](https://kl-research.github.io/pgx/)
- **Code checked:** 2026-12-31

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Kai Lu, Chenyang Ma, Ioannis Havoutis
- **Published:** 2026-11
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Manipulation
  - Navigation
  - Humanoid
  - Vision-Language
  - Loco-Manipulation and Whole-Body Control

### Summary

Robotic vision-language-action (VLA) models can execute diverse individual manipulation skills, yet they still struggle with long-horizon loco-manipulation tasks, where temporal structure, skills, and precision are tightly coupled within a monolithic model. We propose Physically Grounded Execution (PGX), a framework that offloads temporal and precision control to two classical training-free components, allowing the VLA to focus on stage-specific skill dynamics.

---

## Autonomous Track Racing with a Commercially Available Humanoid: System Design and Real-World Deployment

- **Paper:** [arXiv](https://arxiv.org/abs/2611.22445)
- **Code checked:** 2026-12-28

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Koki Inami, Takashi Sato, Hiroyuki Oka, Shota Takizawa, Yuya Takahashi, Amon Suzuki et al. (10 authors)
- **Published:** 2026-11
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Humanoid
  - State Estimation

### Summary

Learning-based methods now let humanoids run robustly, and they have begun to compete in athletic events. Yet few reports describe a complete autonomous humanoid running system in an actual race, where the robot must follow a lane at a new venue, pace itself within hardware limits, and finish without intervention.

---

## ROSE: A Shared Cross-Embodiment Facial-Motion Latent Space for Humanoid Robot Expression

- **Paper:** [arXiv](https://arxiv.org/abs/2611.20950)
- **Code checked:** 2026-12-27

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Yongji Fu, Man Cao, Yi Zhou, Fei Lin, Mark F. Hansen, Guanqun Cao
- **Published:** 2026-11
- **Real Robot:** ✅ — Digit
- **Tags:**
  - Humanoid
  - VAE
  - Representation Learning
  - Locomotion

### Summary

Natural, coherent full-face dynamic expressions are central to making humanoid robots socially approachable, yet existing systems commonly realize only limited lip motion or scripted expressions. The limitation is both physical and algorithmic.

---

## Driving the Style: Velocity-Conditioned Whole-Body Control from Motion Demonstrations

- **Paper:** [arXiv](https://arxiv.org/abs/2611.20888)
- **Code checked:** 2026-12-27

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Murad Dawood, Oezge Drama Berkenkamp, Antonio Gonzales Marin, Nutan Chen
- **Published:** 2026-11
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Whole-Body Control
  - Locomotion
  - Safety
  - Real Robot
  - Humanoid
  - Walking
  - Distillation

### Summary

Achieving human-like behavior on humanoid robots has advanced rapidly by leveraging motion-capture demonstrations rather than hand-crafted cost functions. Adversarial imitation supplies a style signal that lets a policy fulfill a task while adhering to a desired style, but is difficult to transfer to hardware.

---

## MoViC: Real-Time Humanoid Whole-Body Control from Monocular Video Streams

- **Paper:** [arXiv](https://arxiv.org/abs/2611.19998)
- **Project:** [Project page](https://movicproject.github.io/)
- **Code checked:** 2026-12-26

<details><summary>Code verification details / 核验依据</summary>

- Publication/project page: Code (coming soon

</details>

- **Authors:** Yimin Han, Jiahui Zhang, Wanyue Li, Zeren Luo, Yeke Chen, Liu Zhao et al. (13 authors)
- **Published:** 2026-11
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Whole-Body Control
  - Teleoperation
  - Manipulation
  - Transformer
  - Humanoid
  - Foundation Model
  - Loco-Manipulation and Whole-Body Control

### Summary

Real-time whole-body imitation from monocular video requires both a robust universal tracker and high-quality real-time reconstruction. We present MoViC, a framework that uses live RGB video as a control signal for humanoid robots without wearable tracking devices.

---

## Ego2Sim2Humanoid: Agentic Real-to-Sim for Learning Loco-Manipulation VLAs without Robot Demonstrations

- **Paper:** [arXiv](https://arxiv.org/abs/2611.19196)
- **Project:** [Project page](https://robonana.github.io/ego2sim2humanoid/)
- **Repository:** [Code](https://github.com/robonana/ego2sim2humanoid)
- **Code checked:** 2026-12-25

<details><summary>Code verification details / 核验依据</summary>

- Project page inspection failed: HTTPError
- Repository inspection failed (404); API and public page unavailable

</details>

- **Authors:** Chen Liu, Nikolaus Correll
- **Published:** 2026-11
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Imitation Learning
  - Teleoperation
  - Locomotion
  - Manipulation
  - Human Demonstration
  - Humanoid
  - Proprioception
  - Collision

### Summary

Imitation learning for visuomotor policies typically relies on teleoperated robot demonstrations, which are costly because every episode requires a trained operator controlling a physical robot in real time through teleoperation interfaces and wearable body-tracking hardware. Egocentric glasses capture human demonstrations without a robot or handheld grippers, yet they track only the head and in-view human hands, and directly copying human motion to a robot with different stature, arm reach and hand morphology fails to produce feasible contacts.

---

## Leaning Over to Reach Far-Away Objects

- **Paper:** [arXiv](https://arxiv.org/abs/2611.19100)
- **Project:** [Project page](https://h12leaner.github.io/)
- **Code checked:** 2026-12-25

<details><summary>Code verification details / 核验依据</summary>

- Publication/project page: Code (coming soon

</details>

- **Authors:** Allen Devaraj, William Xie, Nikolaus Correll
- **Published:** 2026-11
- **Real Robot:** ✅ — Unitree H1
- **Tags:**
  - MPC
  - Sim-to-Real
  - Manipulation
  - Humanoid
  - Pose Estimation
  - Sampling-Based
  - PPO
  - Loco-Manipulation and Whole-Body Control

### Summary

We study supported reaching to extend a humanoid robot's workspace by bracing against the environment for stabilization using a straightforward yet capable whole-body model predictive control (MPC) approach, exclusively with local sensing and fiducial markers. While typical solutions for whole body humanoid control aim at avoiding or accommodating contact, contact is explicitly required to reach objects placed on surfaces far out of normal reach.

---

## TMA: Sim-to-Real Forceful Humanoid Manipulation via Tactile-Driven Motor Adaptation

- **Paper:** [arXiv](https://arxiv.org/abs/2611.18976)
- **Project:** [Project page](https://humanoid-tma.github.io/)
- **Code checked:** 2026-12-24

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Yiting Chen, Kelin Yu, Sarthak Kaingade, Bryan Trinh, Kaiyu Hang, Roberto Martin-martin et al. (8 authors)
- **Published:** 2026-11
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Sim-to-Real
  - Locomotion
  - Manipulation
  - Zero-Shot
  - Humanoid
  - Friction
  - Benchmark
  - Policy Learning

### Summary

Recent humanoid loco-manipulation in articulated environments has largely focused on geometry-dominant interactions, where success is primarily determined by geometric alignment and motion execution. In contrast, forceful multi-finger manipulation requires the robot to adapt to real-world uncertainties in contact and interaction dynamics.

---

## X-Nav Technical Report: Real-World Long-Horizon Indoor-to-Outdoor Navigation on a Humanoid Robot

- **Paper:** [arXiv](https://arxiv.org/abs/2611.17598)
- **Project:** [Project page](https://jingyu198.github.io/jingyu.github.io/x-nav/en/index.html)
- **Code checked:** 2026-12-23

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Jiaxin Huang, Chengxing Lin, Xiaoyu Luo, Sirui Chen, Jingyu Guo, Aolin Li et al. (13 authors)
- **Published:** 2026-11
- **Real Robot:** ✅ — Digit
- **Tags:**
  - Navigation
  - Real Robot
  - Biped
  - Humanoid
  - Gait
  - Benchmark
  - Locomotion

### Summary

Long-horizon navigation from indoors to outdoors remains an open problem for humanoid robots: one instruction covers rooms, doors and roads, and the camera moves with the gait. Worken, AGIBOT's measure of productive robot work, depends on robots that reach their workplaces autonomously.

---

## ILA: A Transferable Interface-Level Adapter for Compliant Humanoid Motion Tracking

- **Paper:** [arXiv](https://arxiv.org/abs/2611.14985)
- **Code checked:** 2026-12-22

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** ZhuoChang Cai, Zihao Yan, Jinxuan Zhu, Yanjie Li, Hao Xiong
- **Published:** 2026-11
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Teleoperation
  - Humanoid

### Summary

Humanoid motion tracking is fundamental to reproducing human motions on humanoid robots and serves as an important tool for teleoperation and motion data collection. However, directly tracking reference motions can be unsafe in constrained environments or during physical human--robot interaction, motivating the need for compliant motion tracking.

---

## ReACT: Reflection-Consistent Modulation and Cross-Load Consistency for Humanoid Velocity Tracking Under Asymmetric Loads

- **Paper:** [arXiv](https://arxiv.org/abs/2611.13929)
- **Code checked:** 2026-12-19

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Xianghui Wang, Aoran Fu, Liyou Luo, Shanze Wang, Xiaoyu Shen, Dan Zhang et al. (7 authors)
- **Published:** 2026-11
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Locomotion
  - Manipulation
  - Navigation
  - Humanoid
  - Collision
  - Loco-Manipulation and Whole-Body Control

### Summary

In recent years, humanoid loco-manipulation has progressed to whole-body grasping, lifting, and transport. A basic requirement underlying these tasks is carrying the object to its destination, which depends on the locomotion controller accurately executing velocity commands from the navigation policy.

---

## AHEADance: Anticipatory Humanoid Dance from Streaming Audio

- **Paper:** [arXiv](https://arxiv.org/abs/2611.13370)
- **Project:** [Project page](https://ihcr.github.io/AHEADance/)
- **Code checked:** 2026-12-18

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Tianhu Peng, Yukun Wang, Lingfan Bao, Yiyang Jia, Chengxu Zhou
- **Published:** 2026-11
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Humanoid
  - Locomotion

### Summary

A humanoid that dances to streamed music must commit each motion chunk before it has heard the music that chunk accompanies, and must continue from motion it has already committed. We present AHEADance, a robot-native streaming dance generator executed on a humanoid robot by a whole-body tracker.

---

## LHNav: Long-Horizon Humanoid Navigation via Multirate Coordination and Physics-Grounded Action Data

- **Paper:** [arXiv](https://arxiv.org/abs/2611.12136)
- **Project:** [Project page](https://robbyant-research.github.io/LHNav/)
- **Repository:** [Code](https://github.com/robbyant-research/LHNav)
- **Code checked:** 2026-12-18

<details><summary>Code verification details / 核验依据</summary>

- No implementation files detected (documentation/assets only); review required
- Publication/project page: coming soon Code

</details>

- **Authors:** Xueyang Wang, Zehong Shen, Dingkun Wei, Huaijin Pi, Changpeng Wang, Xing Zhu et al. (9 authors)
- **Published:** 2026-11
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Whole-Body Control
  - Navigation
  - Zero-Shot
  - Humanoid
  - Task Planning
  - Collision
  - GAN
  - Loco-Manipulation and Whole-Body Control

### Summary

We study humanoid navigation across multiple destinations under long-horizon language instructions. This task is challenging because robots must maintain progress across successive goals while continuously producing natural, stable whole-body motion through confined spaces.

---

## Kimodo-Policy: Learning Kinematic Action Models for Humanoid Loco-Manipulation

- **Paper:** [arXiv](https://arxiv.org/abs/2611.11554)
- **Project:** [Project page](https://kimodo-policy.github.io/)
- **Repository:** [Code](https://github.com/kimodo-policy/kimodo-policy)
- **Code checked:** 2026-12-16

<details><summary>Code verification details / 核验依据</summary>

- README: Training &amp; Evaluation (Coming Soon
- Detected 1172 source files

</details>

- **Authors:** Yunheng Wang, Jiaxi Zhang, Wei Lu, Yuetong Fang, Taowen Wang, Yixiao Feng et al. (15 authors)
- **Published:** 2026-11
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Locomotion
  - Manipulation
  - Multi-Task
  - Humanoid
  - Vision-Language
  - PPO
  - Physics-Based Character Animation
  - Loco-Manipulation and Whole-Body Control

### Summary

Humanoid loco-manipulation requires continuous coordination of high-dimensional whole-body motion to realize task objectives. While vision-language-action models and world action models transfer semantic and visual-dynamics priors to robot control, these priors do not necessarily capture the structure of robot motion.

---

## From Festival Video to the Stage: A Sim-to-Real Ladder for Long-Horizon Expressive Whole-Body Dance on a Commercial Humanoid

- **Paper:** [arXiv](https://arxiv.org/abs/2611.11127)
- **Code checked:** 2026-12-16

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Hesham Shehata
- **Published:** 2026-11
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Sim-to-Real
  - Humanoid
  - Walking
  - PPO
  - Loco-Manipulation and Whole-Body Control
  - Locomotion

### Summary

We present a pipeline for transferring Awa Odori, a traditional Japanese festival dance, from monocular video to a commercial Unitree G1 EDU humanoid. The pipeline combines human mesh recovery, kinematic retargeting, reinforcement learning for motion tracking in simulation, and onboard deployment via ONNX.

---

## ForPC: Force-Aware Whole-Body Control for Precise Humanoid Cart Pushing

- **Paper:** [arXiv](https://arxiv.org/abs/2611.08664)
- **Project:** [Project page](https://roboforpc.github.io/)
- **Code checked:** 2026-12-13

<details><summary>Code verification details / 核验依据</summary>

- Publication/project page: Code Coming soon

</details>

- **Authors:** ZhenYu Zou, Xing Liu, ShiChuang Wang, YunLong Dong, LiNan Deng, Feng Hua et al. (8 authors)
- **Published:** 2026-11
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Whole-Body Control
  - Locomotion
  - Human Demonstration
  - Humanoid
  - Fine-tuning
  - PPO
  - Loco-Manipulation and Whole-Body Control

### Summary

Humanoid robots are expected to take over strenuous material handling in manufacturing, logistics, and healthcare, where operating existing wheeled carts would let them move heavy loads without modifying the workplace. However, humanoid cart pushing remains challenging because the bimanual grasp closes a force-coupled loop in which the contact wrenches that drive the cart also disturb the robot's balance, and payload changes alter the coupled dynamics.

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

## AffectiveVLA: Safe and Intent-Aware VLA Control for Human-Humanoid Social Interaction

- **Paper:** [arXiv](https://arxiv.org/abs/2611.07712)
- **Code checked:** 2026-12-13

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Nikita Kuzmin, Georgii Demianchuk, Mariya Lezina, Yara Mahmoud, Iana Zhura, Miguel Altamirano Cabrera et al. (7 authors)
- **Published:** 2026-11
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Teleoperation
  - Humanoid
  - Vision-Language

### Summary

Social touch interactions, such as handshakes, fist bumps, and hugs, require humanoid robots to infer human intent, generate contact-rich motions, and maintain safe physical contact. We present AffectiveVLA, an intent-gated Vision-Language-Action (VLA) pipeline deployed on a Unitree G1 humanoid with dexterous hands.

---

## PhySA: Decoupling Aesthetic and Physical Rewards for Humanoid Locomotion

- **Paper:** [arXiv](https://arxiv.org/abs/2611.07679)
- **Code checked:** 2026-12-13

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Yunwan Fu, Sicheng He, Jiageng Mao, Yue Wang
- **Published:** 2026-11
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Locomotion
  - Simulator
  - MuJoCo
  - Humanoid
  - Gait
  - Vision-Language
  - PPO
  - Simulation Benchmark

### Summary

Humanoid locomotion policies trained without an explicit smoothness objective tend to produce jerky, high-energy gaits that stress actuators. Vision-language models (VLMs) offer an appealing reward source: given a rendered rollout, a VLM returns an aesthetic quality score on [0,10] without task-specific feature engineering.

---

## Playing Soccer Like Humans Do: Learning Versatile and Agile Humanoid Soccer via Latent Motion Priors

- **Paper:** [arXiv](https://arxiv.org/abs/2611.06564)
- **Code checked:** 2026-12-12

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Haoyu Shao, Yunshen Wang, Jingze Zhang, Shaohang Zhu, Yong-Lu Li, Tianzhu Zhang et al. (8 authors)
- **Published:** 2026-11
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Locomotion
  - Manipulation
  - Zero-Shot
  - Robustness
  - Humanoid
  - Contact Dynamics
  - Impact

### Summary

Humanoid soccer requires a robot to seamlessly combine agile locomotion, ball manipulation, and impact-rich contact dynamics across a continuous, dynamic behavioral spectrum. Yet existing approaches either cover only a limited set of skills, or forego motion priors entirely and produce unnatural behaviors, leaving the combination of a unified skill set and human-like motion quality unaddressed.

---

## ReGATE: Recurrent Gated Visual Fusion for Reactive Humanoid-Object Interaction

- **Paper:** [arXiv](https://arxiv.org/abs/2611.02871)
- **Code checked:** 2026-12-12

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Hao Zhu, Jorge Peña-Queralta
- **Published:** 2026-11
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Whole-Body Control
  - Locomotion
  - Manipulation
  - State Estimation
  - Humanoid
  - Proprioception
  - Loco-Manipulation and Whole-Body Control

### Summary

Humanoid loco-manipulation requires coordinating object acquisition, transport, and release from onboard sensing while responding to user commands and incomplete visual observations. We present ReGATE, a whole-body controller that combines egocentric depth, proprioception, and online locomotion and contact commands.

---

## Why Koopman Structure Does Not Help Differentiable World Models for Humanoid Whole-Body Tracking

- **Paper:** [arXiv](https://arxiv.org/abs/2611.00951)
- **Code checked:** 2026-12-12

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Haizhou Ge, Mengshuo Wang, Yufei Jia, Lei Han, Lu Shi, Guyue Zhou et al. (7 authors)
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - World Model
  - Humanoid
  - Loco-Manipulation and Whole-Body Control

### Summary

We test whether Koopman structure helps a differentiable world model used to train a simulated Unitree G1 whole-body tracking policy by backpropagation through imagined rollouts, replacing the MLP world model of an otherwise unchanged pipeline. It does not: return is at best equal (0.823 versus 0.830), one-step error on identical data is 1.3 to 1.6 times the MLP's, and training is about 15% slower.

---

## ROOF: Learning Humanoid Fall Recovery under Overhead Constraints

- **Paper:** [arXiv](https://arxiv.org/abs/2610.42097)
- **Project:** [Project page](https://lu-yidan.github.io/ROOF/)
- **Code checked:** 2026-12-12

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Yidan Lu, Jiayuan Yu, Zongrui Cai, Jingwen Sun, Jinrui Han, Jing Wang et al. (8 authors)
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Humanoid
  - Proprioception
  - PPO
  - GAN
  - State Estimation

### Summary

A fallen humanoid beneath an overhead obstacle faces a coupled recovery problem. It must create clearance while organizing support for a stable rise, since attempting to stand before making room can further increase obstruction.

---

## REA: A Routed Embodied Agent Runtime for Asynchronous Brain-Cerebellum Control

- **Paper:** [arXiv](https://arxiv.org/abs/2610.42053)
- **Code checked:** 2026-12-12

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Pengfei Zhou, Yixing Ma, Zhengfeiyang Zhang, Haoyuan Chen, Zhenglin Wan, Hexin Wang et al. (8 authors)
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Whole-Body Control
  - Humanoid
  - Foundation Model
  - Loco-Manipulation and Whole-Body Control

### Summary

Foundation models are becoming remarkably reliable at high-level reasoning, yet they remain too slow and costly to serve as fine-grained controllers. Conversely, fast policies like VLAs and whole-body controllers offer more efficient reflexes, but struggle to generalize.

---

## Humanoid Dodgeball: Learning Fast Dynamic Obstacle Avoidance Motions for Humanoids

- **Paper:** [arXiv](https://arxiv.org/abs/2610.40003)
- **Code checked:** 2026-12-12

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Aoqian Zhang, Chunzheng Wang, Haoran Chen, Annan Tang, Cheng Xiang, Fan Shi et al. (7 authors)
- **Published:** 2026-10
- **Real Robot:** ✅
- **Tags:**
  - Reinforcement Learning
  - Robustness
  - Humanoid
  - Locomotion

### Summary

Humanoids have become increasingly agile and capable in real-world environments. To operate safely in dynamic scenarios, they must rapidly evade fast-moving obstacles while maintaining stability and physically feasible whole-body motion.

---

## HumiMimic: Mimetic Embodiment Transfer of Human-Humanoid Interaction from In-the-Wild Videos

- **Paper:** [arXiv](https://arxiv.org/abs/2610.36615)
- **Project:** [Project page](https://aioznetwork.github.io/HumiMimic/)
- **Repository:** [Code](https://github.com/AIOZNetwork/HumiMimic)
- **Code checked:** 2026-12-12

<details><summary>Code verification details / 核验依据</summary>

- No implementation files detected (documentation/assets only); review required

</details>

- **Authors:** Nghia Le, Khang Nguyen, Ba Long Tran, Thi Quynh Nhu Pham, Binh Nguyen, Tuong Do et al. (12 authors)
- **Published:** 2026-10
- **Real Robot:** ✅
- **Tags:**
  - Real Robot
  - Humanoid
  - Collision
  - Dataset
  - PPO
  - Physics-Based Character Animation

### Summary

Enabling a humanoid to interact naturally with human partners requires preserving not only individual motions but also the spatial, semantic, and contact relationships underlying the interaction (i.e., hugging, dancing, hand-shaking, etc.). Furthermore, a practical solution should generalize across various humanoid embodiments with distinct morphologies and kinematic constraints.

---

## REACH: An RL-based Hierarchical Humanoid Crawling Framework for Adaptable Confined Space Traversal

- **Paper:** [arXiv](https://arxiv.org/abs/2610.36546)
- **Project:** [Project page](https://aislab-sustech.github.io/REACH/)
- **Code checked:** 2026-12-12

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Shengzhang Xu, Yuning Guo, Weiyi Hu, Yifeng Xu, Zhongyu Li, He Kong
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Locomotion
  - Biped
  - Humanoid
  - Walking
  - Point Cloud
  - Collision

### Summary

Humanoid locomotion in confined spaces requires continuous height adaptation across multiple locomotion modes, yet most existing approaches remain limited to height-adjustable bipedal walking. We present REACH, an RL-based hierarchical framework that enables a Unitree G1 humanoid to traverse height-constrained environments through variable-height bipedal walking and crawling.

---

## GRAFT: Geometry-Aware Residual Adaptation for Foundation Trackers

- **Paper:** [arXiv](https://arxiv.org/abs/2610.36507)
- **Project:** [Project page](https://graft-humanoid.github.io/)
- **Code checked:** 2026-12-12

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Liang Li, Guoyao Zhang, Xingyu Chen, Sikai Wu, Qianyang Wu, Yuhang Lin et al. (9 authors)
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Teleoperation
  - Locomotion
  - Humanoid
  - Foundation Model
  - Fine-tuning

### Summary

Humanoid behavior foundation models (BFMs) provide reusable whole-body motion priors: given a kinematic reference, they generate coordinated joint commands for motion replay, teleoperation, and VLA control. However, trained primarily on flat-ground motion, BFMs lack an explicit mechanism to adapt foot placement, swing clearance, and contact timing to local terrain.

---

## Whole-Body Humanoid Control via Stochastic Motion Tokenization

- **Paper:** [arXiv](https://arxiv.org/abs/2610.36452)
- **Code checked:** 2026-12-12

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Michael Drolet, Oleg Arenz, Jan Peters
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Humanoid
  - Walking
  - VAE
  - Loco-Manipulation and Whole-Body Control
  - Locomotion

### Summary

While velocity-commanded RL policies are effective for controlling quadrupeds, they are a limited interface for humanoids that need to perform complex whole-body motions. Furthermore, RL tracking policies for whole-body motions typically have limited information about the desired future motion, preventing them from performing controlled deviations to achieve long-term task success; such information is particularly relevant when a controller must prepare for transitions between behaviors.

---

## 🌟 Zero-HLM: Generalizable Humanoid Loco-Manipulation without Real Robot Data

- **Paper:** [arXiv](https://arxiv.org/abs/2610.35075)
- **Project:** [Project page](https://young-bit.github.io/zero-hlm/)
- **Repository:** [Code](https://github.com/BIGAI-General-Vision-Lab/Zero-HLM-Bench)
- **Code checked:** 2026-12-12

<details><summary>Code verification details / 核验依据</summary>

- Detected 110 source files; examples: integrations/groot/gr00t/configs/base_config.py, integrations/groot/gr00t/configs/data/data_config.py, integrations/groot/gr00t/configs/data/embodiment_configs.py, integrations/groot/gr00t/configs/model/gr00t_n1d7.py, integrations/groot/gr00t/configs/training/training_config.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Dianyi Yang, Mengya Liu, Zhumei Wang, Yu Liu, Xiaochen Zhang, Yixuan Li et al. (12 authors)
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Sim-to-Real
  - Manipulation
  - Zero-Shot
  - Real Robot
  - Humanoid
  - Loco-Manipulation and Whole-Body Control

### Summary

Learning generalizable humanoid loco-manipulation remains bottlenecked by costly real-world demonstrations. Simulation provides a scalable alternative, but requires visually faithful, physics-ready scenes and executable whole-body motions.

---

## HuGe: Scaling Humanoid Generalist Vision-Language-Action Models with Egocentric Experience

- **Paper:** [arXiv](https://arxiv.org/abs/2610.34186)
- **Code checked:** 2026-12-12

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Yang Liu, Jiacheng Liu, Hengtao Li, Yuheng Huang, Zijian Yang, Ji Dai et al. (17 authors)
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Whole-Body Control
  - Human Demonstration
  - Humanoid
  - Proprioception
  - Vision-Language
  - Pre-training
  - Fine-tuning
  - Benchmark

### Summary

Extending Vision-Language-Action models (VLAs) to humanoid robots requires coordinated whole-body control and diverse demonstrations that are costly to collect in real-world scenarios. Although egocentric human demonstrations provide a complementary source of task experience, differences in visual embodiment and missing robot proprioception complicate transfer to humanoid policies.

---

## HumanoidNDM: Closing the Training-Deployment Gap of Motion Tracking via Humanoid Neural Dynamics Model

- **Paper:** [arXiv](https://arxiv.org/abs/2610.34126)
- **Code checked:** 2026-12-12

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Chao Chen, Zhenrong Wang, Jilong Wang, Yusen Feng, Jiangran Lyu, Li Yi et al. (7 authors)
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Humanoid
  - Fine-tuning
  - Human Motion Analysis and Synthesis

### Summary

Humanoid robots have recently achieved remarkable success in motion tracking. However, during real-world deployment, robots inevitably encounter dynamics gaps arising from either extra physical disturbances or inaccurate simulation modeling, resulting in a significant training-deployment gap.

---

## Active Reachability Learning for Humanoid Recoverability Monitoring

- **Paper:** [arXiv](https://arxiv.org/abs/2610.33317)
- **Code checked:** 2026-12-13

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Zeyuan Feng, Baljeet Singh, Sarthak Ranjeet Kaingade, Somil Bansal, Bryan Trinh
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Zero-Shot
  - Humanoid
  - Benchmark
  - PPO
  - Locomotion

### Summary

Deploying humanoid task policies requires reliable runtime monitors that anticipate unrecoverable falls in time to trigger a fallback. We formulate this task as learning the stochastic, finite-horizon recoverability envelope of a given fallback policy.

---

## RAIWAY: A Large-Wheeled Bipedal Robot with Contact-Informed Blind Locomotion

- **Paper:** [arXiv](https://arxiv.org/abs/2610.33172)
- **Project:** [Project page](https://www.youtube.com/watch?v=Ch0divLg64w&feature=youtu.be)
- **Code checked:** 2026-12-13

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Kyungmin Nam, Jiseong Lee, Donghyuk Choi, Jeongsoo Park, Woojin Kim, Jemin Hwangbo
- **Published:** 2026-10
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Locomotion
  - Biped
  - Proprioception
  - State Estimation

### Summary

We present RAIWAY, an in-house wheeled bipedal robot with 20-inch wheels, together with a contact-informed control approach for rolling locomotion across irregular and discontinuous terrain. Such locomotion is fundamentally contact-dominated, governed by local wheel--terrain interaction that is impractical to instrument directly and depends on more than terrain geometry alone.

---

## CoCarry: Contact-Support-Structured Retargeting for Dual-Humanoid Cooperative Carrying

- **Paper:** [arXiv](https://arxiv.org/abs/2610.32460)
- **Code checked:** 2026-12-13

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Ziyu Lin, Shihang Du, Tianhang Wang, Xiaodong Liu, Runze Zhang, Zongyou Yu et al. (9 authors)
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Whole-Body Control
  - Motion Retargeting
  - Humanoid
  - Dataset
  - PPO
  - Loco-Manipulation and Whole-Body Control
  - Simulation Benchmark

### Summary

Recent advances in large-scale human motion data, motion retargeting, and motion imitation have enabled increasingly capable whole-body control for individual humanoids. Cooperative carrying is more challenging because successful coordination requires not only plausible individual motions, but also consistent cross-agent and agent-object relations, including shared grasp, relative configuration, and whole-body support.

---

## Not an Accident: Exploiting Safety Filter Inadequacy in Humanoid Robots

- **Paper:** [arXiv](https://arxiv.org/abs/2610.31923)
- **Code checked:** 2026-12-13

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Tiffany Bao, Shangtao Li, Yifan Sun, Mengwen He, Bowei Li, Alden Wang et al. (9 authors)
- **Published:** 2026-10
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Safety
  - Humanoid
  - Collision
  - Dataset
  - Locomotion

### Summary

As humanoid robots move from research laboratories toward deployment in human-centered environments such as homes, hospitals, and warehouses, safe operation around nearby people and objects becomes a fundamental requirement. Safety filters have emerged as a promising technique to address this challenge by providing mathematical guarantees that generated control actions do not result in collisions.

---

## 🌟 Memory before Goal: Role of Pre-History Memory for Humanoid Loco-Manipulation

- **Paper:** [arXiv](https://arxiv.org/abs/2610.31166)
- **Project:** [Project page](https://memory-before-goal.github.io/)
- **Repository:** [Code](https://github.com/crystalccy1/MemoryBeforeGoal)
- **Code checked:** 2026-12-13

<details><summary>Code verification details / 核验依据</summary>

- Detected 187 source files; examples: examples/replay_episode.py, real/deploy/client/core.py, real/deploy/client/run_client.py, real/deploy/client/sources.py, real/deploy/client/test_client.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Chenyuan Chen, Ran Ding, Lechen Zhang, Zewen He, Yoshihiko Nakamura
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Manipulation
  - Real Robot
  - Humanoid
  - Vision-Language
  - Benchmark
  - Loco-Manipulation and Whole-Body Control
  - Simulation Benchmark

### Summary

Humanoid loco-manipulation in dynamic scenes is non-Markovian: cues vanish as objects change or are hidden, or leave the view as the robot turns and walks, yet whole-body vision-language-action (VLA) policies see only the present. We present WholeBodyMem, an object-guided perceptual memory that keeps the pre-history of object events seen before the robot acts on its goal.

---

## Motion Retargeting with Spatiotemporal Preferences for Humanoid Loco-Manipulation

- **Paper:** [arXiv](https://arxiv.org/abs/2610.30540)
- **Code checked:** 2026-12-13

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Xiongbo Shi, Shihang Du, Zongyou Yu, Ziyu Lin, Ao Zhou, Xudong Zhang et al. (9 authors)
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Whole-Body Control
  - Motion Retargeting
  - Manipulation
  - Human Demonstration
  - Humanoid
  - Vision-Language
  - Loco-Manipulation and Whole-Body Control

### Summary

Human motion retargeting bridges the embodiment gap between humans and humanoid robots by converting human demonstrations into reference trajectories for whole-body control and loco-manipulation. For object-interaction tasks, successful execution depends on accurately preserving body--object relations at critical stages.

---

## Test-Time Motion Steering for Perceptive Humanoid Fall Recovery

- **Paper:** [arXiv](https://arxiv.org/abs/2610.30061)
- **Project:** [Project page](https://osheraz.github.io/RISE/)
- **Code checked:** 2026-12-13

<details><summary>Code verification details / 核验依据</summary>

- Publication/project page: Code   Coming soon

</details>

- **Authors:** Osher Azulay, Cheng-Lin Hsieh, Stella X. Yu
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Humanoid
  - PPO
  - Diffusion
  - Locomotion

### Summary

Humanoid fall recovery requires selecting a motion that suits both the surrounding scene and the task. The same fallen pose can admit several ways to stand, with different routes, support transitions, and final headings.

---

## PHD-Hand: A Printable Humanoid Dexterous Hand with Linkage-Driven 3-DOA Digits

- **Paper:** [arXiv](https://arxiv.org/abs/2610.29030)
- **Project:** [Project page](https://www.linkedin.com/posts/neeladwani_humanoids2026-robotics-humanoidrobots-ugcPost-7514419716610797568-7apZ/?highlightedUpdateUrn=urn%3Ali%3Aactivity%3A7514419822374559744&highlightedUpdateType=SOCIAL_SHARE&origin=SOCIAL_SHARE&utm_source=share&utm_medium=member_desktop&rcm=ACoAABtRrmIBntFjKL2yy-iArTo9aTDQ0oLPOcA)
- **Code checked:** 2026-12-13

<details><summary>Code verification details / 核验依据</summary>

- Publication/project page: Code: coming soon

</details>

- **Authors:** Neel Adwani, Muhaiminul Islam Akash, Saffia Ouali, Ethan Liu, Cong Wang
- **Published:** 2026-10
- **Real Robot:** ✅ — Digit
- **Tags:**
  - Manipulation
  - Humanoid
  - Hardware Design

### Summary

Currently, dexterous humanoid robot hands are widely considered the final hardware bottleneck that hampers generalist robots from physically assisting people at home and work. As conventional tendon-driven designs suffer from high cost, demanding maintenance, poor reliability, and short durability, alternative linkage-driven designs have increasingly gained attention.

---

## 🌟 Fast Motion Retargeting Pipeline for Scalable Humanoid Robot Learning

- **Paper:** [arXiv](https://arxiv.org/abs/2610.28470)
- **Project:** [Project page](https://daroslab.github.io/frdv/)
- **Repository:** [Code](https://github.com/DARoSLab/FRDV)
- **Code checked:** 2026-12-15

<details><summary>Code verification details / 核验依据</summary>

- Detected 48 source files; examples: src/frdv/_fused.py, src/frdv/_jit.py, src/frdv/_jit_kernels.py, src/frdv/_native.c, src/frdv/_native.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Daniel Marew, Sangjun Park, Nisal Perera, Donghyun Kim
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Sim-to-Real
  - Motion Retargeting
  - Humanoid
  - Trajectory Optimization
  - Collision
  - Dataset
  - Teleoperation

### Summary

While large-scale human motion capture datasets provide a rich source of demonstrations for humanoid robot learning, retargeting the diverse motions to different humanoid robots remains a nontrivial challenge. Existing kinodynamic trajectory optimization pipelines are computationally expensive and often require manual adjustments per motion.

---

## EmbodyHOI: Embodiment-Aware Generation of Hand-Object Interactions for Humanoid Dexterous Manipulation

- **Paper:** [arXiv](https://arxiv.org/abs/2610.27242)
- **Project:** [Project page](https://embodyhoi.github.io/)
- **Code checked:** 2026-12-15

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Chaitanya Chawla, Kartik Sharma, Ananya Bal, Laszlo A. Jeni, Guanya Shi
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Manipulation
  - Humanoid
  - Policy Learning

### Summary

Humanoid dexterous manipulation needs reference motions that are both semantically rich and kinematically feasible for the target robot. Text-conditioned hand-object interaction (HOI) generators supply diverse, language-specified demonstrations, but they synthesize motion in human (MANO) space.

---

## HAF-VLA: Hierarchical Action Flow Framework for Humanoid Vision-Language-Action Control

- **Paper:** [arXiv](https://arxiv.org/abs/2610.26584)
- **Code checked:** 2026-12-15

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Langzhe Gu, Chengkai Hou, Meng Li, Xinhua Wang, Xinyuan Lv, Shuanghao Bai et al. (15 authors)
- **Published:** 2026-10
- **Real Robot:** ✅
- **Tags:**
  - Locomotion
  - Manipulation
  - Humanoid
  - Vision-Language
  - Loco-Manipulation and Whole-Body Control

### Summary

Humanoid robots hold great promise as general-purpose agents in human-centered environments, yet adapting generalist vision-language-action (VLA) policies to real-world humanoid loco-manipulation remains challenging. Unlike fixed-base or wheeled manipulators, humanoids must coordinate locomotion, posture, gaze, and dual-arm manipulation over a high-dimensional whole-body action space, where inaccurate base or waist motions can easily induce unstable and aggressive upper-body compensation.

---

## Data-Efficient Learning from Demonstration for Humanoid Robots via Feature-Level Perception and Prompt-Based Object Detection

- **Paper:** [arXiv](https://arxiv.org/abs/2610.26170)
- **Code checked:** 2026-12-15

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Keyhan Rayati, AliReza Beigy, Anoosheh Saadati, Pourya Shahverdi, Mehdi Tale Masouleh, Ahmad Kalhor et al. (7 authors)
- **Published:** 2026-10
- **Real Robot:** ✅ — NAO
- **Tags:**
  - Manipulation
  - Humanoid
  - Deep Learning
  - Dataset
  - State Estimation
  - Simulation Benchmark

### Summary

Learning from Demonstration (LfD) allows robots to learn new skills from human examples; however, many vision-based methods require large datasets and resource-intensive end-to-end training. This paper introduces a data-efficient LfD framework for humanoid robots that learns manipulation skills from compact, task-specific features instead of raw images.

---

## OmniInteract: Towards Unified Whole-Body Interaction Control for Dual Humanoids

- **Paper:** [arXiv](https://arxiv.org/abs/2610.26043)
- **Project:** [Project page](https://calvinyhli.github.io/omniinteract.github.io/)
- **Code checked:** 2026-12-15

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Yinghao Li, Tianyu Zhang, Zhuohao Li, Yi-Lin Wei, Fa-Ting Hong, Qing Zhang et al. (7 authors)
- **Published:** 2026-10
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Humanoid
  - Policy Learning
  - Flow Matching
  - Loco-Manipulation and Whole-Body Control

### Summary

Physical interaction is a key capability for humanoid collaboration, requiring coordinated whole-body motion and precise contact. However, learning diverse dual-humanoid interactions faces two major challenges: (1) human-robot morphological differences disrupt contact interfaces and spatial relationships during retargeting, and (2) jointly learning motor skills and partner coordination makes it difficult to retain control fidelity as interaction diversity grows.

---

## DiPLO: Self-distilled Diffusion Planning for Loco-manipulation

- **Paper:** [arXiv](https://arxiv.org/abs/2610.24847)
- **Code checked:** 2026-12-15

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Shafeef Omar, Sebastian Sanokowski, Elham Daneshmand, Dian Yu, Daniel Cremers, Cordelia Schmid et al. (7 authors)
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Diffusion Policy
  - Locomotion
  - Manipulation
  - Humanoid
  - Fine-tuning
  - Distillation
  - PPO

### Summary

Humanoid loco-manipulation is particularly challenging because it requires coordinating locomotion, balance, and object interaction, making it difficult to learn from limited demonstrations or from scratch through Reinforcement Learning (RL). We introduce DiPLO (self-distilled Diffusion Planning for Loco-manipulation), a framework that combines a self-distilled diffusion planner with a low-level whole-body tracking policy.

---

## Action-Aligned Latent Planning for Versatile Humanoid Loco-Manipulation

- **Paper:** [arXiv](https://arxiv.org/abs/2610.24675)
- **Project:** [Project page](https://fiberaa.github.io/)
- **Repository:** [Code](https://github.com/Yutang-Lin/FIBER)
- **Code checked:** 2026-12-15

<details><summary>Code verification details / 核验依据</summary>

- README: Code coming soon
- Detected 0 source files

</details>

- **Authors:** Yutang Lin, Guanya Shi, C. Karen Liu
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Whole-Body Control
  - Sim-to-Real
  - Manipulation
  - Humanoid
  - Foundation Model
  - PPO
  - Loco-Manipulation and Whole-Body Control

### Summary

Learning a single perceptive policy for diverse humanoid loco-manipulation requires unifying high-level task decisions without losing the state-dependent physical responses that make each interaction succeed. This makes the representation between high-level planning and whole-body control critical: kinematic or contact targets provide compact abstractions but do not directly encode interaction-specific control responses, while directly predicting low-level actions requires the planner to model high-frequency closed-loop feedback.

---

## CoEvolve: Self-Evolving Code Policies from Skills to Strategies for Humanoid Robots

- **Paper:** [arXiv](https://arxiv.org/abs/2610.23288)
- **Code checked:** 2026-12-15

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Zicheng Liu, Haochen Wu, Jiawei He, Suyun Zhao, Huan Yang, Cheng Chi et al. (7 authors)
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Manipulation
  - Humanoid
  - Vision-Language
  - Foundation Model
  - PPO
  - Locomotion

### Summary

Recent advances in Vision-Language-Action (VLA) models and World Action Models (WAMs) have expanded the manipulation and whole body capabilities of individual robots. Yet a single robot remains limited by its embodiment, and many real world tasks require capabilities that can only emerge through cooperation.

---

## Whole-Body Dexterity

- **Paper:** [arXiv](https://arxiv.org/abs/2610.22184)
- **Code checked:** 2026-12-15

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Conor Mc Gartoll, An Dang, Pranay Thangeda, Arjun Gupta, Carolina Higuera, Nima Fazeli et al. (8 authors)
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Whole-Body Control
  - Sim-to-Real
  - Manipulation
  - Zero-Shot
  - Humanoid
  - Proprioception
  - Dataset
  - Loco-Manipulation and Whole-Body Control

### Summary

Current humanoid dexterous manipulation remains largely confined to end-effectors and simple grasps, falling short of humans' ability to engage the entire body by bracing and sliding bulky objects against the arms and torso. We introduce Whole-Body Dexterity (WBD), a general framework that uses the robot's body and appendages as contact surfaces to grasp and manipulate objects.

---

## Modeling and Understanding Neural Weights of Humanoid Policies with Diffusion

- **Paper:** [arXiv](https://arxiv.org/abs/2610.20606)
- **Project:** [Project page](https://humanoid-weight-diffusion.github.io/)
- **Code checked:** 2026-12-16

<details><summary>Code verification details / 核验依据</summary>

- Publication/project page: Code · coming soon

</details>

- **Authors:** Huixuan Cheng, Bike Zhang, Shankar Sastry, Koushil Sreenath
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Imitation Learning
  - Transformer
  - Humanoid
  - Walking
  - Diffusion
  - Locomotion

### Summary

Recent advances in robot learning have driven rapid progress in humanoid control, enabling increasingly agile behaviors in the real world. However, humanoid control networks are typically obtained through conventional training procedures, while comparatively little attention has been given to directly modeling the distribution of their learned weights and generating functional networks in weight space.

---

## PingpongDuo: Agile Humanoid Table Tennis Doubles with Safe Team Coordination

- **Paper:** [arXiv](https://arxiv.org/abs/2610.20579)
- **Project:** [Project page](https://www.archon.tech/research/pingpongduo)
- **Code checked:** 2026-12-16

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Haoran Jiang, Yichao Zhong, Kai Zhang, Cheng Liu, Yixuan Pan, Zhenjie Yang et al. (9 authors)
- **Published:** 2026-10
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Simulator
  - Humanoid
  - Collision
  - PPO
  - Locomotion

### Summary

Unlike singles, humanoid table tennis doubles requires teammates to strike in strict alternation while sharing a confined workspace. Rapid repositioning can compromise striking accuracy, while uncoordinated teammate movements introduce collision risks.

---

## KinoGen: Customizable Humanoid Loco-Manipulation References via Kinematically Grounded Video Generation

- **Paper:** [arXiv](https://arxiv.org/abs/2610.20552)
- **Project:** [Project page](https://kinogen-humanoid.github.io/)
- **Code checked:** 2026-12-16

<details><summary>Code verification details / 核验依据</summary>

- Publication/project page: Code coming soon

</details>

- **Authors:** Qi Wu, Lulu Zhao, Sanghyun Hahn, Rishi Yennu, Emmy Yang, Dingqi Zhang et al. (9 authors)
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Manipulation
  - Humanoid
  - Loco-Manipulation and Whole-Body Control
  - Physics-Based Character Animation

### Summary

We present KinoGen, a framework that synthesizes customizable humanoid loco-manipulation references through kinematically grounded video generation. KinoGen conditions a pretrained video generator on calibrated renders of the target robot and object in a simulated task instance and recovers the reference by fitting the same models to the generated two-view video, so that the reference lies in the robot configuration space by construction without a human body proxy or retargeting.

---

## Beyond Kinematic Tracking: Preserving Expressive Characteristics in Humanoid Whole-Body Control

- **Paper:** [arXiv](https://arxiv.org/abs/2610.19393)
- **Code checked:** 2026-12-16

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Lingfan Bao, Hanshang Zhu, Yan Pan, Jincheng Wang, Jingyang Yu, Tianhu Peng et al. (9 authors)
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Whole-Body Control
  - Humanoid
  - Residual Learning
  - Loco-Manipulation and Whole-Body Control
  - Physics-Based Character Animation

### Summary

Whole-body control plays a crucial role in enabling humanoid robots to execute expressive motions. Faithful execution requires preserving both the intended action and its expressive characteristics.

---

## 🌟 Contact-UAN: Unsupervised Actuator Networks as a Residual World Model for Humanoid Control

- **Paper:** [arXiv](https://arxiv.org/abs/2610.18991)
- **Project:** [Project page](https://contact-uan.csail.mit.edu/)
- **Repository:** [Code](https://github.com/nolie-rolie/contact-uan)
- **Code checked:** 2026-12-16

<details><summary>Code verification details / 核验依据</summary>

- Detected 1071 source files; examples: deploy/base_controller.py, deploy/data_collector.py, deploy/deploy_force_control.py, deploy/deploy_jumping_track.py, deploy/deploy_velocity.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Nolan Fey, Khai Nguyen, Yash Prabhu, Gabriel B. Margolis, Pulkit Agrawal
- **Published:** 2026-10
- **Real Robot:** ✅
- **Tags:**
  - Sim-to-Real
  - World Model
  - Robustness
  - Simulator
  - Humanoid
  - Walking
  - Impedance Control
  - Proprioception

### Summary

Humanoid policies trained in simulation can transfer qualitatively to hardware while failing to transfer the force interactions learned during training, compromising torque efficiency, load regulation, and robustness to impacts. This failure can arise from actuator sim-to-real gaps because forces depend on actuator torques.

---

## 🌟 $λ_0$: Scaling Open-World Egocentric Human Data for Humanoid Loco-Manipulation

- **Paper:** [arXiv](https://arxiv.org/abs/2610.18950)
- **Project:** [Project page](https://lambdahumanoid.github.io/)
- **Repository:** [Code](https://github.com/LambdaHumanoid/openlambda)
- **Code checked:** 2026-12-16

<details><summary>Code verification details / 核验依据</summary>

- Detected 128 source files; examples: data_collection/human/data_alignment/src/correction/arm_ik.py, data_collection/human/data_alignment/src/correction/arm_trajectory.py, data_collection/human/data_alignment/src/correction/feet.py, data_collection/human/data_alignment/src/data/dataset.py, data_collection/human/data_alignment/src/data/reference.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Lambda-humanoid Team,  :, Chongyang Xu, Jin Chen, Jinhui Ye, Yilun Chen et al. (17 authors)
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Locomotion
  - Manipulation
  - Zero-Shot
  - Human Demonstration
  - Humanoid
  - Foundation Model
  - Dataset
  - Loco-Manipulation and Whole-Body Control

### Summary

Humanoid loco-manipulation requires coordinated whole-body interaction with the physical world, yet collecting robot demonstrations at scale remains costly. Human demonstrations offer a scalable alternative, but existing egocentric human supervision often omits locomotion and posture, while embodiment differences and controller dynamics hinder accurate end-effector execution.

---

## 🌟 Human-Like Redundancy Resolution for Real-Time Bimanual Humanoid Teleoperation

- **Paper:** [arXiv](https://arxiv.org/abs/2610.16855)
- **Project:** [Project page](https://human-like-redundancy.github.io/)
- **Repository:** [Code](https://github.com/IAIE-PhysicalAI/Bimanual-Teleoperation)
- **Code checked:** 2026-12-16

<details><summary>Code verification details / 核验依据</summary>

- Detected 14 source files; examples: bimanual_teleop/core/teleop_controller.py, bimanual_teleop/filters/pose.py, bimanual_teleop/ik/jparse.py, bimanual_teleop/io/xr_client.py, bimanual_teleop/kinematics_backend.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Chao Tan, Ming Shin Cindy Sung, Shuxian Liang, Chaoqun Wan, Zhen Huang, Xian-Sheng Hua
- **Published:** 2026-10
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Teleoperation
  - Humanoid
  - Manipulation

### Summary

Real-time bimanual humanoid teleoperation requires accurate wrist tracking while keeping arm configurations predictable. Because a 7-DoF arm admits multiple elbow configurations for the same wrist pose, wrist-only tracking can cause elbow drift or abrupt configuration changes.

---

## P-BFM: Perceptive Behavioral Foundation Models for Humanoid Control via Unsupervised Reinforcement Learning

- **Paper:** [arXiv](https://arxiv.org/abs/2610.15833)
- **Project:** [Project page](https://roboparty.github.io/P-BFM/)
- **Repository:** [Code](https://github.com/Roboparty/P-BFM)
- **Code checked:** 2026-12-16

<details><summary>Code verification details / 核验依据</summary>

- README: training and hardware validation pending
- Detected 172 source files

</details>

- **Authors:** Xue Wang, Yitang Li, Yiming Zhang, Siqin Wang, Junhan Sun, Zhihao Liu et al. (10 authors)
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Teleoperation
  - Zero-Shot
  - Humanoid
  - Foundation Model
  - PPO

### Summary

Behavioral foundation models (BFMs) provide humanoids with reusable repertoires of whole-body behaviors; in real-world humanoid control, the same behavioral intent may require fundamentally different motions under different terrain constraints. Covering such variation with terrain-matched demonstrations requires enumerating a combinatorial space of behaviors and terrain geometries.

---

## RoboFake: Are Deepfake Detectors Ready for Humanoid Face Robots?

- **Paper:** [arXiv](https://arxiv.org/abs/2610.14269)
- **Code checked:** 2026-12-16

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Hao Chen, Junnan Xu
- **Published:** 2026-10
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Humanoid
  - Locomotion

### Summary

Humanoid face robots can now move their lips in sync with speech and show detailed facial expressions. Give such a robot the face of a real person and drive it with generated speech, and you get a face forgery that happens in front of the camera: the camera records a real object, and no pixel is edited.

---

## FAITH: Feasibility-Aware Safety-Filtered RL for High-Dimensional Systems

- **Paper:** [arXiv](https://arxiv.org/abs/2610.12432)
- **Code checked:** 2026-12-16

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Songyuan Zhang, Baljeet Singh, Sarthak Ranjeet Kaingade, Chuchu Fan, Bryan Trinh
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Safety
  - Humanoid
  - Walking
  - SAC
  - Locomotion

### Summary

Safe reinforcement learning commonly places safety and task performance in the same policy objective, where they can introduce competing updates. Safety filters separate them at action execution, but classical designs require an analytic safety function and dynamics model, and standard minimal-intervention filters are myopic to long-horizon task return because they minimize only instantaneous action deviation.

---

## Being-M0.7: A Latent World-Action Model for Humanoid Robots

- **Paper:** [arXiv](https://arxiv.org/abs/2610.11283)
- **Code checked:** 2026-12-16

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Junpeng Yue, Boyuan Li, Yuxuan Wang, Zepeng Wang, Yuhui Fu, Feiyang Xie et al. (14 authors)
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Locomotion
  - Manipulation
  - Humanoid
  - Proprioception
  - Pre-training
  - Dataset
  - Loco-Manipulation and Whole-Body Control

### Summary

Humanoid loco-manipulation requires coordinated locomotion and manipulation informed by future scene evolution and whole-body motion, yet learning these capabilities is constrained by scarce robot demonstrations. Human video and motion datasets offer scalable supervision, but many contain only video or motion rather than paired video-motion data.

---

## HuMBLE: Human Motion-Driven Behavior Learning for Embodied Locomotion

- **Paper:** [arXiv](https://arxiv.org/abs/2610.10489)
- **Code checked:** 2026-12-16

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Mike Zhang, Dongho Kang, Kevin Bergamin, Nicola Burger, Robin Deits, Jonathan Foster et al. (22 authors)
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Locomotion
  - Multi-Task
  - Robustness
  - Humanoid
  - Gait
  - Proprioception
  - Goal-Conditioned

### Summary

Despite recent advances in humanoid locomotion, controllers optimized for command tracking and robustness tend to produce mechanical gaits, whereas controllers tied to human motion data often fail to generalize to commands outside the data distribution. This work introduces a learning framework that balances these competing objectives to synthesize real-time steerable, robust, and biomimetic locomotion policies from human data.

---

## Precise SE(3) End-Effector Tracking in Whole-Body Humanoid Control

- **Paper:** [arXiv](https://arxiv.org/abs/2610.09479)
- **Project:** [Project page](https://resgac.github.io/ResGAC-website/)
- **Code checked:** 2026-12-16

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Joohwan Seo, Xiaofeng Guo, Jinkun Cao, Roberto Horowitz, Rocky Duan, Guanya Shi et al. (7 authors)
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Locomotion
  - Manipulation
  - Humanoid
  - Admittance Control
  - Benchmark
  - Loco-Manipulation and Whole-Body Control

### Summary

Precise end-effector tracking during humanoid whole-body motion is challenging due to floating-base oscillations, gravity, dynamic coupling, and locomotion-induced disturbances. We propose ResGAC, a whole-body humanoid controller for precise end-effector pose tracking that combines geometric admittance control (GAC) with residual reinforcement learning.

---

## From Legs to Wheels: Embodiment-Aware Human Motion Retargeting for Mobile-Base Humanoids

- **Paper:** [arXiv](https://arxiv.org/abs/2610.08381)
- **Code checked:** 2026-12-16

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Jiyeon Koo, Eunseom Pyo, Jeonghee Seo, Taehwa Kim, Andrew Jaeyong Choi
- **Published:** 2026-10
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Motion Retargeting
  - Humanoid
  - Walking
  - Teleoperation
  - Human Motion Analysis and Synthesis
  - Locomotion

### Summary

Human video offers a scalable source of robot demonstrations, yet most human-to-humanoid retargeting methods assume a legged robot with human-like kinematics. This assumption does not hold for mobile-base humanoids equipped with a wheeled base, vertical lift, and two arms.

---

## BRACE: Adapting Whole-Body References for Force and Terrain Aware Humanoid Motion Tracking

- **Paper:** [arXiv](https://arxiv.org/abs/2610.07052)
- **Code checked:** 2026-12-16

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Sudarshan Harithas, Chen Yu, Juan Borbon, Shubhankar Mondal, Winston Zha, Srinath Sridhar et al. (8 authors)
- **Published:** 2026-10
- **Real Robot:** ✅
- **Tags:**
  - Real Robot
  - Humanoid
  - Proprioception
  - DAgger
  - Loco-Manipulation and Whole-Body Control
  - State Estimation

### Summary

Whole-body tracking has become the interface through which operators drive humanoid robots, yet the references it consumes are recorded on level ground and carrying nothing, so the tracker is aware of neither the forces the robot must exchange with objects nor the terrain it must stand on. Existing controllers address one side of this gap: force-capable policies command an end-effector force but prescribe no whole-body pose, while terrain-adaptive trackers treat loads as disturbances to reject rather than wrenches to command.

---

## I-BFM: Reward-Conditioned Robust Humanoid Interaction via Unsupervised Reinforcement Learning

- **Paper:** [arXiv](https://arxiv.org/abs/2610.06129)
- **Code checked:** 2026-12-17

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Ziqi Han, Yitang Li, Junhan Sun, Fanrong Dong, Yaojie Shen, Lei Ye et al. (11 authors)
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Whole-Body Control
  - Manipulation
  - Humanoid
  - Foundation Model
  - PPO
  - Loco-Manipulation and Whole-Body Control

### Summary

Behavioral foundation models (BFMs) have recently shown that a single humanoid policy can support diverse whole-body control, but extending such generality to physical interaction remains challenging. We introduce I-BFM, to our knowledge the first BFM for humanoid-object interaction.

---

## Continual Humanoid Motion Learning

- **Paper:** [arXiv](https://arxiv.org/abs/2610.04231)
- **Project:** [Project page](https://anonymous.4open.science/r/continual-humanoid-learning-35D3)
- **Code checked:** 2026-12-17

<details><summary>Code verification details / 核验依据</summary>

- Project page inspection failed: HTTPError
- Link discovery incomplete; absence of code cannot be confirmed

</details>

- **Authors:** Zhewen He, Hao Huang, Geeta Chandra Raju Bethala, Chong Yu, Tao Chen, Anthony Tzes et al. (7 authors)
- **Published:** 2026-10
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Whole-Body Control
  - Humanoid
  - Loco-Manipulation and Whole-Body Control

### Summary

Humanoid whole-body controllers can now track a diverse set of dynamic motions, but they are typically trained offline and then frozen, so teaching such a controller a new skill tends to erode the skills it already mastered. We study continual learning for humanoid whole-body motion, where a single controller must acquire skills from a sequential task stream without revisiting past data.

---

## 🌟 HumanoidToolBench: Benchmarking Humanoid Tool Use from Selection to Mobile Execution

- **Paper:** [arXiv](https://arxiv.org/abs/2610.02089)
- **Project:** [Project page](https://snu-pi.github.io/HumanoidToolBench/)
- **Repository:** [Code](https://github.com/SNU-PI/HumanoidToolBench)
- **Code checked:** 2026-12-17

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

## Locomotion-Grounded Humanoid Soccer: Task-Gated Reinforcement Learning of a Multi-Directional Kicking Library

- **Paper:** [arXiv](https://arxiv.org/abs/2609.38852)
- **Code checked:** 2026-12-17

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Abu Hanif Muhammad Syarubany, Jaehyun Jang, Hwanhee Kim, Kyuwon Kim, Seungyeon Ryu, Chang D. Yoo
- **Published:** 2026-09
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Locomotion
  - Humanoid
  - Gait

### Summary

Recent humanoid soccer systems make motion tracking the substrate and derive locomotion from it, typically by steering a motion-reference anchor toward the ball. This yields strong shooting results, but locomotion is trained only on the narrow, deterministic command distribution ball approach induces, never evaluated as a capability in its own right.

---

## CEER2: Directional and Tunable End-Effector and Root Compliance for Humanoid Loco-Manipulation

- **Paper:** [arXiv](https://arxiv.org/abs/2609.38709)
- **Code checked:** 2026-12-17

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Xinyuan Luo, Chunyuan Yang, Boyuan Chen, Xianyi Cheng
- **Published:** 2026-09
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Reinforcement Learning
  - Manipulation
  - Humanoid
  - Loco-Manipulation and Whole-Body Control

### Summary

Humanoids are increasingly capable of tracking complex whole-body motions, but physical interaction introduces a different challenge. When a robot makes contact with a person or the environment, it needs to respond to external forces while preserving the motion needed for the task.

---

## 🌟 Counterfactual Video Generation Enables Scalable Humanoid Loco-Manipulation

- **Paper:** [arXiv](https://arxiv.org/abs/2609.38172)
- **Project:** [Project page](https://prism-real2sim2real.github.io/)
- **Repository:** [Code](https://github.com/amazon-far/PRISM)
- **Code checked:** 2026-12-17

<details><summary>Code verification details / 核验依据</summary>

- Detected 64 source files; examples: scripts/_rollout.py, scripts/_runtime_source.py, scripts/_student.py, scripts/_teacher.py, scripts/_training.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Zihan Wang, Zhen Wu, Pieter Abbeel, Rocky Duan, Jitendra Malik, Carmelo Sferrazza et al. (9 authors)
- **Published:** 2026-09
- **Real Robot:** ✅
- **Tags:**
  - Sim-to-Real
  - Manipulation
  - Real Robot
  - Humanoid
  - Fine-tuning
  - Loco-Manipulation and Whole-Body Control

### Summary

Teaching humanoids loco-manipulation skills, such as carrying diverse objects, via visual imitation is a promising path toward generalist robots. However, collecting diverse, high-quality interaction videos, such as clips that clearly show a person's full body and unoccluded interactions with objects, poses a practical barrier to scaling this approach.

---

## Track-and-Complete: Learning Humanoid Skills from a Single Failed Human Video

- **Paper:** [arXiv](https://arxiv.org/abs/2609.36924)
- **Project:** [Project page](https://tracc-humanoid.github.io/)
- **Code checked:** 2026-12-17

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Sarmad Idrees, Jongeun Choi
- **Published:** 2026-09
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Human Demonstration
  - Humanoid
  - Dataset
  - Locomotion

### Summary

Learning humanoid skills from videos typically requires a successful human demonstration, which often demands custom data collection. Although failures have traditionally been treated only as negative examples in robot learning, they can still reveal a usable trajectory prefix before the task fails, as well as the intended outcome.

---

## DexWeave: Learning Dexterous Humanoid Loco-Manipulation from Human Demonstrations

- **Paper:** [arXiv](https://arxiv.org/abs/2609.34724)
- **Project:** [Project page](https://dexweave.github.io/)
- **Repository:** [Code](https://github.com/WU-CVGL/DexWeave)
- **Code checked:** 2026-12-18

<details><summary>Code verification details / 核验依据</summary>

- README: [ ] Release Sim2Real hardware deployment code
- Detected 229 source files

</details>

- **Authors:** Naichuan Sun, Haotian Shen, Yizhang Zhang, Luying Feng, Haoze Wang, Yuanbo Xiangli et al. (8 authors)
- **Published:** 2026-09
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Motion Retargeting
  - Manipulation
  - Transformer
  - Human Demonstration
  - Humanoid
  - Distillation
  - Policy Learning

### Summary

Learning dexterous humanoid loco-manipulation from human demonstrations requires transferring not only human motion, but also the coordinated interaction structure underlying the demonstrated behavior. This is challenging because embodiment differences distort the coupling among body motion, wrist placement, finger articulation, and object interaction, while kinematically accurate references may still be difficult to realize under robot dynamics.

---

## GAE: General Action Expert for Real-Time Humanoid Teleoperation

- **Paper:** [arXiv](https://arxiv.org/abs/2609.34233)
- **Project:** [Project page](https://wangyf0928.github.io/gae-wlrobotics/)
- **Code checked:** 2026-12-18

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Yuefan Wang, Huaicheng Zhou, Xiao He, Zhijie He, Mingchuan Yang, Huayi Zhang et al. (9 authors)
- **Published:** 2026-09
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Teleoperation
  - Domain Randomization
  - Humanoid
  - Dataset
  - Simulation Benchmark
  - Human Motion Analysis and Synthesis

### Summary

Humanoid avatars extend human physical presence beyond the body, enabling people to participate in social, service, and labor activities through remotely operated robots. This requires teleoperation systems capable of realizing diverse and dynamic whole-body behaviors while maintaining responsive human-robot synchronization.

---

## SocialHumanoid: Towards Expressive Humanoid Behavior via One-Step Co-Speech Motion Generation

- **Paper:** [arXiv](https://arxiv.org/abs/2609.33311)
- **Project:** [Project page](https://rex0191.github.io/SocialHumanoid/)
- **Code checked:** 2026-12-18

<details><summary>Code verification details / 核验依据</summary>

- Publication/project page: Code (coming soon

</details>

- **Authors:** Chengqun Yang, Tengjie Zhu, Liang Xu, Fulong Liu, Guanzhu Ren, Yitong Xing et al. (13 authors)
- **Published:** 2026-09
- **Real Robot:** ✅ — Digit
- **Tags:**
  - Whole-Body Control
  - Humanoid
  - Dataset
  - PPO
  - Physics-Based Character Animation
  - Human Motion Analysis and Synthesis
  - Loco-Manipulation and Whole-Body Control

### Summary

Humanoid robots are increasingly expected to serve as embodied social agents that communicate naturally with humans through face-to-face interaction. During such communication, humanoid robots require body behaviors that are synchronized with speech, affectively expressive, and suitable for real-time execution.

---

## Q-WAM: 4-Bit Quantization of World Action Models with Action-Subspace Protection

- **Paper:** [arXiv](https://arxiv.org/abs/2609.33269)
- **Code checked:** 2026-12-18

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Arash Akbari, Arman Akbari, Jingwu Luo, Yuhao Lei, Yi Gao, Weiwei Chen et al. (10 authors)
- **Published:** 2026-09
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Manipulation
  - Humanoid
  - Benchmark
  - Diffusion
  - Simulation Benchmark

### Summary

World Action Models (WAMs) jointly generate video and robot actions through iterative diffusion and perform strongly in robotic manipulation. However, their prohibitive compute and memory costs pose substantial deployment challenges.

---

## 🌟 Fiatlux: A Long-Horizon Benchmark for Humanoid Ladder Climbing and Light-Bulb Replacement

- **Paper:** [arXiv](https://arxiv.org/abs/2609.38216)
- **Project:** [Project page](https://fiatlux-bench.github.io/)
- **Repository:** [Code](https://github.com/haw-ai-i/fiatlux)
- **Code checked:** 2026-12-18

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

## Humanoid Badminton: Learning Dynamic Racket Skills from Limited Human Motion Data

- **Paper:** [arXiv](https://arxiv.org/abs/2609.31840)
- **Code checked:** 2026-12-18

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Jingzhi Cui, Zhexiong Wang, Bangjie Xu, Pengyu Zhao, Youyuan Li, Zhi Su et al. (12 authors)
- **Published:** 2026-09
- **Real Robot:** ✅
- **Tags:**
  - Reinforcement Learning
  - Humanoid
  - Human Motion Analysis and Synthesis

### Summary

High-speed racket sports provide a demanding testbed for humanoid robots, requiring time-critical decisions, precise striking, and dynamic whole-body coordination. In badminton, fast-changing shuttle trajectories require timely contact decisions, while successful returns demand precise racket pose and velocity within a brief contact window and across a broad three-dimensional striking workspace.

---

## Bundled Contact Gradients: Stabilizing Differentiable Simulation for Deployable Dynamic Tasks

- **Paper:** [arXiv](https://arxiv.org/abs/2609.30951)
- **Project:** [Project page](https://bundledcontactgradients.github.io/)
- **Code checked:** 2026-12-18

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Dyuman Aditya, Jin Cheng, Clemens Schwarke, Quan Nguyen, Gaurav Sukhatme, Stelian Coros et al. (7 authors)
- **Published:** 2026-09
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Zero-Shot
  - Humanoid
  - Contact Dynamics
  - Policy Learning
  - State Estimation
  - Simulation Benchmark

### Summary

Differentiable simulation provides analytic gradients of robot dynamics, enabling fast and sample-efficient first-order policy optimization. However, obtaining smooth and informative gradients through rigid-body contact typically requires softened contact models, often at the expense of physical fidelity and thereby limiting learned policies largely to simulation.

---

## Aerial Manipulation in the Wild with Onboard Perception, Policy Learning, and Whole-Body Control

- **Paper:** [arXiv](https://arxiv.org/abs/2609.30521)
- **Code checked:** 2026-12-18

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Yuanzhu Zhan, Yufei Jiang, Zemu Zhang, Junyi Geng
- **Published:** 2026-09
- **Real Robot:** ✅
- **Tags:**
  - Imitation Learning
  - Diffusion Policy
  - MPC
  - Whole-Body Control
  - Manipulation
  - State Estimation
  - Policy Learning
  - Diffusion

### Summary

Aerial manipulation in outdoor environments remains challenging due to the simultaneous requirements of reliable state estimation, stable aerial motion, and precise manipulation under external disturbances. In this work, we present a real-world outdoor aerial manipulation framework that integrates imitation learning, onboard LiDAR-inertial state estimation, and whole-body model predictive control.

---

## 🌟 Rolling-WAM: World Action Models with Rolling Imagination

- **Paper:** [arXiv](https://arxiv.org/abs/2609.30247)
- **Project:** [Project page](https://rolling-wam.github.io/)
- **Repository:** [Code](https://github.com/zyinghua/Rolling-WAM)
- **Code checked:** 2026-12-18

<details><summary>Code verification details / 核验依据</summary>

- Detected 65 source files; examples: experiments/g1/action_layout.py, experiments/libero/eval_libero_single.py, experiments/libero/libero_utils.py, experiments/libero/run_libero_manager.py, experiments/libero/summarize_results.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Yinghua Zhou, Junjie Ye, Yiqi Zhao, Hao Dong, Celina Shiyu Wang, Ruohai Ge et al. (11 authors)
- **Published:** 2026-09
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Manipulation
  - Humanoid
  - Locomotion

### Summary

World Action Models (WAMs) couple action generation with future visual prediction for robotic manipulation. However, completing the joint video-action denoising process at each replanning cycle incurs substantial latency, delaying action updates and limiting closed-loop responsiveness.

---

## 🌟 ForgetMimic: Motion Unlearning for Reinforcement Learning Humanoid Control

- **Paper:** [arXiv](https://arxiv.org/abs/2609.28378)
- **Repository:** [Code](https://github.com/Zili1000/ForgetMimic)
- **Code checked:** 2026-12-18

<details><summary>Code verification details / 核验依据</summary>

- Detected 62 source files; examples: scripts/eval_unlearning.py, src/wbc_mjlab/data_paths.py, src/wbc_mjlab/demo_assets.py, src/wbc_mjlab/deploy_paths.py, src/wbc_mjlab/env/mdp/actions.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Xukun Luan, Zhongxiang Lei, Chen Gong, Shaowei Li, Yuanguo Bi, Jinyan Liu
- **Published:** 2026-09
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Locomotion
  - Human Demonstration
  - Safety
  - Humanoid

### Summary

Humanoid control, leveraging human demonstrations, has achieved diverse, agile, and natural locomotion behaviors through reinforcement learning (RL). While this paradigm has yielded remarkable performance in physical humanoid control, how to eliminate specific motions from learned policies remains insufficiently explored.

---

## DAVIS: A Depth-Only End-to-End Active-Vision Framework for Humanoid Soccer Skills

- **Paper:** [arXiv](https://arxiv.org/abs/2609.28175)
- **Project:** [Project page](https://thusi-lab.github.io/DAVIS/)
- **Code checked:** 2026-12-19

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Jiakang Jin, Yixiao Huo, Pengyuan Wang, Yinan Han, Tingxuan Zhang, Zhuobing Zhao et al. (15 authors)
- **Published:** 2026-09
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Humanoid
  - Impact
  - Locomotion

### Summary

Humanoid soccer contact skills require more than producing high-impact foot-ball contacts: the robot must close the loop over perception, approach, alignment, impact, and recovery while its own motion induces substantial viewpoint changes, frequent loss of the ball from view, and uncertain contact outcomes. In this work, we ask a compact yet stricter question: can a humanoid learn soccer contact skills using only a head-mounted depth image, proprioceptive history, and an optional low-dimensional task command, and directly output 25-DoF joint PD targets without extra runtime perception or planning modules? To this end, we propose DAVIS, a depth-only end-to-end framework for humanoid soccer skills that learns visibility-aware auxiliary geometry during training, and combines GT-to-prediction annealing, task curricula, and AMP-style motion priors to smoothly bridge privileged supervision and real deployment.

---

## HOTICE: Whole-Body Humanoid Object Transportation in Cluttered Environments

- **Paper:** [arXiv](https://arxiv.org/abs/2609.25363)
- **Code checked:** 2026-12-19

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Toan Nguyen, Weiduo Yuan, Siheng Zhao, Yue Wang, Daniel Seita
- **Published:** 2026-09
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Manipulation
  - MuJoCo
  - Humanoid
  - Distillation
  - Collision
  - Loco-Manipulation and Whole-Body Control
  - Simulation Benchmark

### Summary

Object transportation is a fundamental capability for humanoid robots operating in real-world, human-centric environments, yet existing methods struggle when clutter constrains free space around both the robot and its carried payload. We present HOTICE, a whole-body humanoid learning framework for transporting objects through such cluttered environments.

---

## Smoothness as a Constraint for Stable Humanoid Locomotion

- **Paper:** [arXiv](https://arxiv.org/abs/2609.24552)
- **Code checked:** 2026-12-19

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Utsav Panchal, Denis Kleyko, Unal Artan, Amy Loutfi
- **Published:** 2026-09
- **Real Robot:** ✅
- **Tags:**
  - Reinforcement Learning
  - Whole-Body Control
  - Locomotion
  - Embodied AI
  - Humanoid
  - Loco-Manipulation and Whole-Body Control

### Summary

Embodied AI systems, particularly humanoid robots deployed in real world scenarios require whole-body control policies that are both task-responsive and physically smooth. However, smoothness is not uniform across the body: lower body must remain sufficiently reactive, while the upper body must be tightly regulated to preserve stability.

---

## UniPoint: Unified Point-Level Sensor Fusion for Humanoid Locomotion Across Challenging Terrains

- **Paper:** [arXiv](https://arxiv.org/abs/2609.23666)
- **Project:** [Project page](https://www.youtube.com/watch?v=Rd9YyfOxvmY&feature=youtu.be)
- **Code checked:** 2026-12-19

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Sicen Li, Zhen Chu, Chao Li, Qiuguo Zhu, Jun Wu
- **Published:** 2026-09
- **Real Robot:** ✅
- **Tags:**
  - Locomotion
  - Zero-Shot
  - Domain Randomization
  - Humanoid
  - Proprioception
  - Fine-tuning
  - State Estimation

### Summary

Open-world deployment requires humanoid robots to cross highly heterogeneous terrain safely, with perception that simultaneously provides wide coverage, local accuracy, and redundancy against sensor failure. Existing approaches struggle to satisfy all three: one forward depth camera or nearby height sampling covers too little; odometry-corrected elevation maps drift under aggressive motion and miss thin vertical structures; image-level encoding costs grow with camera count.

---

## Whole-Body UMI: Transferring UMI Manipulation Skills to Humanoid Whole-Body Manipulation via Real-Time Motion Generation

- **Paper:** [arXiv](https://arxiv.org/abs/2609.22829)
- **Code checked:** 2026-12-19

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Yuxuan Nai, Leixin Chang, Liangjing Yang, Shuo Yang, Zhongyu Li
- **Published:** 2026-09
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Diffusion Policy
  - Whole-Body Control
  - Teleoperation
  - Manipulation
  - Humanoid
  - PPO
  - Diffusion
  - Loco-Manipulation and Whole-Body Control

### Summary

Collecting whole-body demonstrations for humanoid manipulation mostly relies on teleoperation, which is costly and hard to scale up. The Universal Manipulation Interface (UMI) provides a scalable data collection paradigm, but end-effector trajectories alone underdetermine humanoid whole-body coordination, which is insufficient for whole-body demonstration collection.

---

## FootQuery: Future-Touchdown-Guided Retrieval from Depth History for Perceptive Humanoid Locomotion

- **Paper:** [arXiv](https://arxiv.org/abs/2609.21447)
- **Code checked:** 2026-12-19

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Tao Dong, Jia Yu, Yuxuan Fan, Linna Zhao, Jiaqi Gong, Andong Yang et al. (8 authors)
- **Published:** 2026-09
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Locomotion
  - Humanoid
  - Proprioception
  - PPO
  - GAN
  - State Estimation

### Summary

Humanoid locomotion over complex terrain requires anticipating footholds that may no longer be visible at touchdown. Limited camera coverage and self-occlusion make it necessary to retrieve relevant terrain information from earlier observations.

---

## Learning Distance-Conditioned Object Transport for Humanoid Loco-Manipulation from a Single Motion Clip

- **Paper:** [arXiv](https://arxiv.org/abs/2609.21467)
- **Code checked:** 2026-12-19

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Yuhyeon Hwang, Daniel Sungho Jung, YongHyeok Seo, Mingi Jung, Chang Nho Cho, Jung-Hoon Hwang et al. (7 authors)
- **Published:** 2026-09
- **Real Robot:** ✅
- **Tags:**
  - Manipulation
  - Robustness
  - Simulator
  - Humanoid
  - Fine-tuning
  - Behavior Cloning
  - Loco-Manipulation and Whole-Body Control

### Summary

Motion tracking can reproduce humanoid loco-manipulation from a single retargeted motion clip, but a policy trained on a fixed reference primarily reproduces its demonstrated transport outcome. Although the source trajectory visits intermediate object displacements, transport termination is demonstrated only at its endpoint.

---

## Learning Scene-Aware Humanoid Locomotion through 3D Clutter from Immersive Human Demonstrations

- **Paper:** [arXiv](https://arxiv.org/abs/2609.21107)
- **Code checked:** 2026-12-19

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Beichen Wang, Tong Xu, Daniel Kosukhin, Yuen-Hei Yeung, Yuanjie Lu, Xuesu Xiao
- **Published:** 2026-09
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Motion Retargeting
  - Locomotion
  - Human Demonstration
  - Humanoid
  - Collision

### Summary

While learning from human motions has enabled highly dynamic humanoid skills such as dancing and martial arts in obstacle-free space, traversal through densely cluttered environments remains underexplored. These spaces are three-dimensional and geometrically constrained, requiring scene-aware locomotion that tightly couples whole-body motion with scene geometry for obstacle avoidance.

---

## Learning Slope-Adaptive Whole-Body Locomotion for Humanoid Robots in Roofing Construction

- **Paper:** [arXiv](https://arxiv.org/abs/2609.20558)
- **Code checked:** 2026-12-19

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Songyang Liu, Shuai Li
- **Published:** 2026-09
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Teleoperation
  - Locomotion
  - Zero-Shot
  - Human Demonstration
  - Humanoid
  - Walking
  - PPO

### Summary

Roofing requires workers to coordinate locomotion, balance, and work-related body motions on pitched surfaces, creating a challenging application for humanoid robots. Directly retargeted human demonstrations, however, may preserve motion appearance while placing the robot's feet or hands incorrectly relative to the roof.

---

## ViLoMan: Learning Visual-Proprioceptive Whole-Body Loco-Manipulation Skills for Humanoid Robots

- **Paper:** [arXiv](https://arxiv.org/abs/2609.19340)
- **Project:** [Project page](https://viloman-anonymous.pages.dev/)
- **Code checked:** 2026-12-19

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Zejie Tian, Ruibing Hou, Bingpeng Ma, Börje F. Karlsson, Shiguang Shan
- **Published:** 2026-09
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Whole-Body Control
  - Locomotion
  - Manipulation
  - Humanoid
  - Proprioception
  - Distillation
  - Loco-Manipulation and Whole-Body Control
  - State Estimation

### Summary

Humanoid loco-manipulation requires adaptive whole-body coordination to seamlessly integrate locomotion and physical interaction. Despite recent advances, learning autonomous loco-manipulation remains challenging due to the scarcity of diverse, physically executable robot-object interaction data and the difficulty of learning unified whole-body control directly from onboard observations.

---

## WholeBodyWAM: Generalizing Pre-trained World-Action Priors to Humanoid Loco-Manipulation via WBC-Grounded Coordination

- **Paper:** [arXiv](https://arxiv.org/abs/2609.16644)
- **Project:** [Project page](https://wholebodywam.github.io/)
- **Code checked:** 2026-12-20

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Zhuo Li, Yiming Yao, Jim Tan, Mengjie Jing, Zhipeng Dong, Fei Chen
- **Published:** 2026-09
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Whole-Body Control
  - Manipulation
  - Humanoid
  - Loco-Manipulation and Whole-Body Control

### Summary

World Action Models (WAMs) offer a promising approach to general-purpose robot manipulation by jointly modeling visual dynamics and actions. However, most WAM studies focus on tabletop or arm-centric manipulation, while humanoid loco-manipulation remains less explored.

---

## DWMP: Leveraging Dual World Models for Humanoid Obstacle Traversal

- **Paper:** [arXiv](https://arxiv.org/abs/2609.12347)
- **Code checked:** 2026-12-20

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Rongjun Jin, Jianming Ma, Yue Gao
- **Published:** 2026-09
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - World Model
  - Humanoid
  - PPO
  - Locomotion

### Summary

Humanoid robots must traverse cluttered obstacle fields using onboard proprioceptive and visual observations, yet existing methods usually process multimodal observations without explicitly considering their different characteristics: proprioceptive observations are low-dimensional but governed by highly nonlinear robot dynamics, while egocentric visual observations are high-dimensional, noisy, and redundant. We propose DWMP (Dual World Model Policy), a framework that provides the actor with separate but complementary world-model representations for humanoid obstacle traversal.

---

## CAP: Continuously Adaptive Perception-Blind Humanoid Locomotion via Learned Denoising

- **Paper:** [arXiv](https://arxiv.org/abs/2609.11553)
- **Code checked:** 2026-12-20

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Hongjin Chen, Zijun Xu, Shihao Ma, Yi Zhao, Xilai Liu, Ke Ma et al. (11 authors)
- **Published:** 2026-09
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Locomotion
  - Humanoid

### Summary

Humanoid locomotion across complex terrain demands forward-looking exteroception to anticipate obstacles, yet this signal is unreliable in real-world deployment, failing partially and intermittently. Existing perceptive policies often assume that depth observations remain clean and in-distribution, while recent attempts to unify perceptive and blind control typically route or switch between separate sub-policies, leaving recoverable information in partially corrupted depth unexploited.

---

## GM-Loco: Terrain-Adaptive Humanoid Locomotion on Granular Media

- **Paper:** [arXiv](https://arxiv.org/abs/2609.10286)
- **Project:** [Project page](https://humanoid-gm-locomotion.github.io/HUMANOID-GM/)
- **Code checked:** 2026-12-20

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Junnosuke Kamohara, Feiyang Wu, Andy Ningan Zong, Daniel I. Goldman, Yashwanth Nakka, Seth Hutchinson et al. (7 authors)
- **Published:** 2026-09
- **Real Robot:** ✅
- **Tags:**
  - Reinforcement Learning
  - Locomotion
  - Zero-Shot
  - Humanoid
  - Contact Dynamics

### Summary

Humanoid locomotion on granular terrain remains a significant challenge due to its complex foot-terrain interaction dynamics that are difficult to model. Existing approaches either ignore granular contact dynamics or incorporate simplified normal force models with heuristic tangential components.

---

## TANGO: Humanoid Navigation in Cluttered Environments with a Whole-Body Vision-Language-Action Model

- **Paper:** [arXiv](https://arxiv.org/abs/2609.09158)
- **Code checked:** 2026-12-20

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Anqi Li, Yuxin Chen, Zhaobo Li, Zhuo Cao, Junli Ren, Masayoshi Tomizuka et al. (7 authors)
- **Published:** 2026-09
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Whole-Body Control
  - Navigation
  - Zero-Shot
  - Humanoid
  - Gait
  - Path Planning
  - Language-Conditioned
  - Vision-Language

### Summary

We study the problem of navigating cluttered indoor environments with a humanoid robot. Unlike conventional methods that model navigation as a 2D path planning problem, humanoid traversal in cluttered environments requires continuous geometry-aware whole-body adaptation, including coordinated arm placement, torso adjustment, and gait modulation for collision-free movement through complex 3D spaces.

---

## Visible-Reachable Workspace for Perception-Aware Humanoid Design

- **Paper:** [arXiv](https://arxiv.org/abs/2609.08905)
- **Project:** [Project page](https://generalroboticslab.com/DukeHumanoidv2)
- **Code checked:** 2026-12-20

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Boxi Xia, Zijiang Yang, Ryan Shin, Bokuan Li, Eric Wun-Hao Lu, Jacob Lee et al. (8 authors)
- **Published:** 2026-09
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Manipulation
  - Humanoid
  - Benchmark
  - Locomotion

### Summary

Workspace analysis measures where a robot can place its end effector. For visually guided manipulation, reachability alone is insufficient: a kinematically reachable target may not be visible in the specific pose required to reach it.

---

## PGMT: Perceptive General Motion Tracking for Humanoid Robots

- **Paper:** [arXiv](https://arxiv.org/abs/2609.08511)
- **Project:** [Project page](https://luyili.github.io/pgmt/)
- **Code checked:** 2026-12-20

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Hongyi Li, Li Peizhuo, Yucheng Tao, Ze Wang, Fangzhou Xu, Jinyi Chen et al. (12 authors)
- **Published:** 2026-09
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Teleoperation
  - Locomotion
  - Zero-Shot
  - Humanoid
  - PPO

### Summary

Humanoid motion trackers can reproduce diverse whole-body motions, but their performance degrades on complex terrain where terrain-agnostic references become physically infeasible. We present PGMT, a Perceptive General Motion Tracking pipeline for humanoid robots that learns terrain adaptation from independently selected motion references and terrains.

---

## RoboDreamer: Anticipatory Humanoid Locomotion with Predictive State-Space Models

- **Paper:** [arXiv](https://arxiv.org/abs/2609.07096)
- **Code checked:** 2026-12-20

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Zhe Li, Yangyang Wei, Xichen Yuan, Zhenzhe Zhang, Weihao Yuan, Shanghang Zhang et al. (7 authors)
- **Published:** 2026-09
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Locomotion
  - MuJoCo
  - Humanoid
  - Distillation
  - Simulation Benchmark

### Summary

Humanoid locomotion requires control policies that remain stable under imperfect sensing while exploiting temporal context for consistent motion. We present RoboDreamer, a two-stage teacher--student framework that combines next-observation consistency with randomized continuous temporal masking.

---

## Development of a Humanoid Robot Prototype for Multimodal Human-Robot Interaction

- **Paper:** [arXiv](https://arxiv.org/abs/2609.05361)
- **Code checked:** 2026-12-21

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Thang Tran Viet, Thanh Nguyen Canh, Huy Uong Gia, Phuc Dinh Van, Son Tran Duc, Ngoc Minh Do et al. (7 authors)
- **Published:** 2026-09
- **Real Robot:** ✅
- **Tags:**
  - Manipulation
  - Humanoid
  - Large Language Model
  - PPO

### Summary

Human-robot interaction (HRI) enables intuitive and intelligent collaboration between humans and robots in real-world environments. This paper introduces a humanoid robot prototype designed as a flexible testbed for developing and integrating artificial intelligence (AI) modules in HRI tasks.

---

## FWBC-VLA: Force-Aware Whole-Body Compensation for Contact-Rich Loco-Manipulation

- **Paper:** [arXiv](https://arxiv.org/abs/2609.03889)
- **Code checked:** 2026-12-21

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Yutian Zhang, Siyuan Ma, Liwen Yang, Yang Li, Ce Hao, Haozhen Chi et al. (9 authors)
- **Published:** 2026-09
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Whole-Body Control
  - Manipulation
  - Vision-Language
  - Dataset
  - Loco-Manipulation and Whole-Body Control

### Summary

Contact-rich loco-manipulation requires a bridge between semantic action generation and physical interaction control. Existing Vision-language-action (VLA) models generate task-level actions from visual and linguistic observations, but cannot interpret the physical interactions induced by those actions.

---

## FOCUS: Foot Observation Confidence for Robust Humanoid Proprioceptive Odometry

- **Paper:** [arXiv](https://arxiv.org/abs/2609.02222)
- **Code checked:** 2026-12-21

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Kaixin Feng, Angsong Li, Shaopeng Zhang, Enyu Li, Peiwen Lin, Chuang Wang et al. (8 authors)
- **Published:** 2026-09
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Locomotion
  - Simulator
  - Humanoid
  - Walking
  - PPO
  - State Estimation

### Summary

Foot forward kinematics (FK) is widely used to improve proprioceptive legged odometry by providing reliable velocity constraints during foot support. Existing contact-aided estimators generally rely on binary contact decisions to determine whether the FK measurements of an entire foot should be trusted.

---

## Design of a Biomimetic Joint-Covering Skin with Tissue-Like Structure to Enhance Proprioception in a Musculoskeletal Humanoid

- **Paper:** [arXiv](https://arxiv.org/abs/2608.23304)
- **Project:** [Project page](https://poyotamu000.github.io/musashiw-joint-covering-skin/)
- **Code checked:** 2026-12-08

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Akihiro Miki, Shun Hasegawa, Yoshimoto Ribayashi, Kento Kawaharazuka, Kei Okada
- **Published:** 2026-08
- **Real Robot:** ✅
- **Tags:**
  - State Estimation
  - Humanoid
  - Proprioception
  - PPO

### Summary

Proprioception in musculoskeletal humanoids is typically estimated primarily from muscle sensing, while the role of cutaneous deformation around joints remains insufficiently explored. In biological systems, mechanoreceptors distributed within soft tissue complement muscle feedback and support reliable joint state estimation.

---

## GOLEM: Modular Humanoid Autonomy Towards Electric Vehicle Battery Disassembly

- **Paper:** [arXiv](https://arxiv.org/abs/2608.21550)
- **Project:** [Project page](https://golem-humanoid.github.io/)
- **Code checked:** 2026-12-21

<details><summary>Code verification details / 核验依据</summary>

- Publication/project page: Code coming soon

</details>

- **Authors:** Max Conway, William Xie, Allen Devaraj, Yutong Zhang, Niraj Pudasaini, Mateo Feit et al. (17 authors)
- **Published:** 2026-08
- **Real Robot:** ✅ — Unitree H1
- **Tags:**
  - MPC
  - Manipulation
  - Navigation
  - MuJoCo
  - Humanoid
  - Walking
  - Sampling-Based
  - Simulation Benchmark

### Summary

Disassembling end-of-life electric vehicle (EV) battery packs is dull and dangerous work, performed almost entirely by humans. We present GOLEM (Generalized Open Library of Embodied Modules), an end-to-end, open-source system architecture for EV battery disassembly with the Unitree H1-2 humanoid robot in which walking, manipulation, dynamic stability, navigation, and spatial memory are independent modules with abstract interfaces, so that methods are easily developed, interchanged, and compared.

---

## Demonstration-Guided Humanoid Stand-Up on an Emulated Deformable Surface

- **Paper:** [arXiv](https://arxiv.org/abs/2608.20852)
- **Code checked:** 2026-12-22

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Aniruddh Kushwah, Vyankatesh Ashtekar, Ashish Dutta
- **Published:** 2026-08
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Human Demonstration
  - MuJoCo
  - Humanoid
  - Position Control
  - PPO
  - Simulation Benchmark

### Summary

This paper presents a reference-guided reinforcement learning framework to generate stand-up motion for a 29-DOF Unitree G1 humanoid on deformable soft ground, using a human demonstration recorded on hard ground. The terrain compliance is modelled using solref and solimp parameters from MuJoCo's rigid body soft-contact model.

---

## 🌟 Towards Professional Tennis Styles for Humanoid Robots with Adaptive Motion Planning and Tracking

- **Paper:** [arXiv](https://arxiv.org/abs/2608.20087)
- **Project:** [Project page](https://humanoidtennis.github.io/AdaPT/)
- **Repository:** [Code](https://github.com/noitom-robotics/AdaPT)
- **Code checked:** 2026-12-04

<details><summary>Code verification details / 核验依据</summary>

- Detected 252 source files; examples: scripts/benchmarks/generate_report.py, scripts/benchmarks/measure_throughput.py, scripts/demos/body_impulse.py, scripts/demos/contact_sensor_decimation.py, scripts/demos/differential_ik.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Tao Huang, Ruofei Liu, Xuchen Tang, Xinyin Zhang, Junli Ren, Huayi Wang et al. (18 authors)
- **Published:** 2026-08
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Sim-to-Real
  - Robustness
  - Real Robot
  - Humanoid
  - Motion Planning
  - Locomotion

### Summary

Humanoid robots have recently demonstrated promising capabilities in real-world ball sports. However, achieving professional motion styles while maintaining strong task performance remains challenging.

---

## HODAgent: Towards On-Demand, Responsive Humanoids for Physical World Human Interaction

- **Paper:** [arXiv](https://arxiv.org/abs/2608.17584)
- **Code checked:** 2026-12-27

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Wang Warren Chen, Jiahao Zhang, Zhenjiang Li, Mingxu Wang, Lei Yi, Yuchen Kang et al. (9 authors)
- **Published:** 2026-08
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Humanoid
  - Benchmark
  - Simulation Benchmark

### Summary

We propose HODAgent, a System-2 embodied agent for humanoid robots in service settings, addressing situated intent, responsive execution, task revision, and outcome verification. Its semi-duplex architecture integrates an Env-Interactor, Planner, Executor, and hierarchical Memory to maintain coherent interaction, planning, and task state during service episodes.

---

## 🌟 FetchMan: Learning Visual Humanoid Loco-Manipulation Policies from Simulated Experiences

- **Paper:** [arXiv](https://arxiv.org/abs/2608.17027)
- **Project:** [Project page](https://orayyan.com/fetchman)
- **Repository:** [Code](https://github.com/omarrayyann/fetchman)
- **Code checked:** 2026-12-21

<details><summary>Code verification details / 核验依据</summary>

- Detected 51 source files; examples: benchmark/main.py, main.py, molmospaces/agents/grasp_planner.py, molmospaces/agents/nav.py, molmospaces/agents/policy.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Omar Rayyan, Zhi Li, Max Argus, Yuxin Jiang, Chang Yu, Chenfanfu Jiang et al. (7 authors)
- **Published:** 2026-08
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Sim-to-Real
  - Locomotion
  - Manipulation
  - Zero-Shot
  - Humanoid
  - Benchmark
  - Behavior Cloning

### Summary

Visual loco-manipulation policies that can generalize to novel scenes and objects have long been a goal of robotics research. However, today's data-hungry algorithms make collecting sufficient demonstrations a struggle for tabletop manipulation, and even more so for humanoids that must also walk and balance.

---

## HAF: Adapting Generalist VLAs to Humanoid Whole-Body Loco-manipulation via Hierarchical Action Flow and Spectral Latent RL

- **Paper:** [arXiv](https://arxiv.org/abs/2608.16837)
- **Project:** [Project page](https://grange007.github.io/HAF/)
- **Code checked:** 2026-12-08

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Langzhe Gu, Chengkai Hou, Meng Li, Xinhua Wang, Jiaming Liu, Xinyuan Lv et al. (17 authors)
- **Published:** 2026-08
- **Real Robot:** ✅
- **Tags:**
  - Reinforcement Learning
  - Locomotion
  - Manipulation
  - Safety
  - Humanoid
  - Vision-Language
  - Foundation Model
  - SAC

### Summary

Humanoid robots hold great promise as general-purpose agents in human-centered environments, yet generalist vision-language-action (VLA) foundation models are not readily applicable to humanoid whole-body loco-manipulation. The high dimensionality and interdependence of humanoid motions make it challenging for conventional single-stage VLA architectures to coordinate locomotion, waist posture, and dual-arm manipulation effectively.

---

## Throwing a Tight Spiral American Football by a Humanoid Robot

- **Paper:** [arXiv](https://arxiv.org/abs/2608.16642)
- **Code checked:** 2026-12-23

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Zaid Mahboob, Bowen Weng
- **Published:** 2026-08
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Whole-Body Control
  - Humanoid
  - Trajectory Optimization
  - Underactuated
  - Contact Dynamics
  - Loco-Manipulation and Whole-Body Control

### Summary

Accurate throwing of the American football requires precise regulation of release conditions, where coupled linear and angular momentum determine flight stability and targeting accuracy. While prior work on robotic object throwing has largely focused on generating dynamically feasible release velocities using open-gripper paradigms, explicit control of spin injection at detachment remains underexplored, particularly for aerodynamically anisotropic objects like the American football.

---

## 🌟 KILVO: Kinematic-Inertial-LiDAR-Visual Odometry with Robust Multimodal Adaptation for Humanoid Robots

- **Paper:** [arXiv](https://arxiv.org/abs/2608.05647)
- **Repository:** [Code](https://github.com/JixinGao/KILVO)
- **Code checked:** 2026-12-25

<details><summary>Code verification details / 核验依据</summary>

- Detected 29 source files; examples: include/IMU_Processing.h, include/LIVMapper.h, include/common_lib.h, include/feature.h, include/frame.h
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Jixin Gao, Fucheng Liu, Teng Zhang, Fusheng Zha
- **Published:** 2026-08
- **Real Robot:** ✅
- **Tags:**
  - State Estimation
  - Robustness
  - Humanoid
  - Gait
  - Dataset
  - Physics-Based Character Animation

### Summary

This article presents a kinematic-inertial-LiDAR-visual odometry for humanoid robots, called KILVO. Tailored to the platform features, requirements, and real-world complexity, it fully utilizes the sensors commonly equipped on humanoid robots, including joint encoders, IMU, LiDAR, and camera, within an asynchronous-sequential hybrid error-state iterated Kalman filter (ESIKF).

---

## Toward Geometry-Scalable Whole-Body Touch for Humanoids: A 3D-Printed Conformal EIT Skin

- **Paper:** [arXiv](https://arxiv.org/abs/2608.02080)
- **Code checked:** 2026-12-23

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Haofeng Chen, Carson Kohlbrenner, Jiri Kubik, Lukas Rustler, Alexander Dickhans, Karel Bartunek et al. (9 authors)
- **Published:** 2026-08
- **Real Robot:** ✅ — iCub
- **Tags:**
  - Humanoid
  - Tactile Sensing
  - Loco-Manipulation and Whole-Body Control

### Summary

Whole-body tactile sensing is a prerequisite for humanoids that operate in contact-rich human environments, but conventional taxel arrays scale poorly with surface area, wiring complexity, and robot-specific curvature. We present a conformal electrical impedance tomography tactile skin fabricated through a geometry-adaptable additive-manufacturing workflow.

---

## Light-Loco-Parkour: Versatile Perceptive Whole-Body Locomotion via Multi-Skill Distillation

- **Paper:** [arXiv](https://arxiv.org/abs/2608.02653)
- **Project:** [Project page](https://www.lightorigins.com/en/blog/lightparkour)
- **Code checked:** 2026-12-08

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Hongming Chen, Zhuoran Li, Hongxi Wang, Jiangpeng Hu, Ziliang Li, Peize Liu et al. (12 authors)
- **Published:** 2026-08
- **Real Robot:** ✅
- **Tags:**
  - Whole-Body Control
  - Locomotion
  - Zero-Shot
  - Humanoid
  - Distillation
  - Benchmark
  - Loco-Manipulation and Whole-Body Control
  - Simulation Benchmark

### Summary

Existing humanoid whole-body control systems still fall short of the way humans move through cluttered terrain: they either track expressive whole-body references without terrain generalization, or react to terrain online while leaving the arms, torso, and knees largely unused. We present \texttt{Light-Loco-Parkour} (LLP), an end-to-end perceptive whole-body locomotion system that closes this gap with a single deployable policy.

---

## 🌟 PAC-MAN: Perception-Aware CBF-RL for Whole-Body Safety in Humanoid Dodgeball

- **Paper:** [arXiv](https://arxiv.org/abs/2607.28623)
- **Project:** [Project page](https://lzyang2000.github.io/perceptive_cbf_rl/)
- **Repository:** [Code](https://github.com/lzyang2000/perceptive_cbf_rl)
- **Code checked:** 2026-12-21

<details><summary>Code verification details / 核验依据</summary>

- Detected 60 source files; examples: deploy/common/command.py, deploy/common/g1_deploy_constants.py, deploy/common/udp_sync.py, deploy/common/zed_depth_source.py, deploy/export_onnx.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Lizhi Yang, Junheng Li, Aaron D. Ames
- **Published:** 2026-07
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Zero-Shot
  - Safety
  - Humanoid
  - Benchmark
  - Loco-Manipulation and Whole-Body Control

### Summary

We present PAC-MAN, a perception-aware CBF-RL framework that couples control-barrier safety with deployment-realistic onboard sensing for whole-body humanoid dodgeball. The deployed policy sees the ball only as segmentation-masked depth from a head-mounted camera, while training-time CBF guidance represents clearance to every body link, and an adversarial motion prior regularizes the resulting evasive reflexes.

---

## Speech2Grasp: Data-Efficient Transfer of Text-Conditioned Grasp Detection to Speech in Humanoid Robots

- **Paper:** [arXiv](https://arxiv.org/abs/2607.26567)
- **Code checked:** 2026-12-23

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Hung Nguyen, Kim Nhat Minh Nguyen, Van Duc Vu, Van-Danh Le, Hoang Huy Le, Dinh Tuan Nguyen et al. (9 authors)
- **Published:** 2026-07
- **Real Robot:** ✅
- **Tags:**
  - Robustness
  - Humanoid
  - Vision-Language
  - Multi-Modal
  - Locomotion

### Summary

Humanoid robots increasingly require multi-modal understanding for natural interaction with humans. Despite the prominence of vision-language models, they generally assume textual rather than the more natural speech inputs.

---

## Closing the Lab-to-Store Gap: A Data-Efficient Post-Training and Experience-Driven Learning VLA Framework for Retail Humanoids

- **Paper:** [arXiv](https://arxiv.org/abs/2607.20345)
- **Code checked:** 2026-12-23

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Roger Sala Sisó, Tiago Silvério, Jakob Sand, Tran Nguyen Le
- **Published:** 2026-07
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Humanoid
  - Vision-Language
  - Foundation Model
  - Fine-tuning
  - Benchmark
  - Locomotion

### Summary

Closing the gap between benchmark performance and reliable real-world operation remains a central challenge for Vision-Language-Action (VLA) humanoid robots, which must handle execution errors, distribution shifts, and environmental variability. This paper presents DEED (Data-Efficient Post-Training and Experience-Driven Learning), a systems-level approach evaluated on a supermarket chip-restocking task using a Unitree G1-Edu humanoid robot and the GR00T N1.6 foundation model.

---

## Learning Diverse Humanoid Tasks via Synthetic Video Scenarios without Real World Data

- **Paper:** [arXiv](https://arxiv.org/abs/2607.21648)
- **Code checked:** 2026-12-23

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Yun-Hao Tsai, Cong-Thanh Vu, Yen-Chen Liu
- **Published:** 2026-07
- **Real Robot:** ✅
- **Tags:**
  - Humanoid
  - Locomotion

### Summary

The human-like morphology of humanoid robots grants them exceptional potential for agile and versatile motor capabilities, but it also introduces significant challenges in acquiring complex skills. Traditional Learning-from-Demonstrations methods are often constrained by the high cost of collecting real-world data, the difficulty of capturing motion-specific behaviors, and the limited diversity of demonstrations across individuals.

---

## Closing the Loop in Humanoid VLA: Persistent 3D Object Tokens for Verifiable Loco-Manipulation

- **Paper:** [arXiv](https://arxiv.org/abs/2607.18016)
- **Code checked:** 2026-12-24

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Peng Ren, Haoyang Ge, Jiang Zhao, Cong Huang, Yukun Shi, Pei Chi et al. (7 authors)
- **Published:** 2026-07
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Manipulation
  - Humanoid
  - Vision-Language
  - PPO
  - Loco-Manipulation and Whole-Body Control

### Summary

Vision-language-action policies are a promising foundation for general robot control, but long-horizon humanoid loco-manipulation requires the robot to treat task objects as persistent physical entities across movement, contact, occlusion, and recovery. We study this problem as object-state divergence: the object state used to condition a whole-body action can differ from the state used to decide whether the action achieved the intended physical relation.

---

## Handroid: Bridging Dexterous Hand and Humanoid

- **Paper:** [arXiv](https://arxiv.org/abs/2607.16187)
- **Project:** [Project page](https://handroid.org/)
- **Repository:** [Code](https://github.com/ruoguliii/handroid)
- **Code checked:** 2026-12-21

<details><summary>Code verification details / 核验依据</summary>

- No implementation files detected (documentation/assets only); review required

</details>

- **Authors:** Ruogu Li, Chenyang Ma, Sikai Li, Zhenyu Wei, Yunchao Yao, Haochen Shi et al. (9 authors)
- **Published:** 2026-07
- **Real Robot:** ✅ — Figure
- **Tags:**
  - Teleoperation
  - Locomotion
  - Manipulation
  - Humanoid
  - Gait
  - PPO

### Summary

Dexterous hands and humanoid robots are typically developed as distinct embodiments: the former enable contact-rich manipulation at the object scale, whereas the latter provide mobility and whole-body interaction in human-centered environments. We introduce \textbf{Handroid}, a desktop-scale dual-embodiment robot that integrates both capabilities within a single reconfigurable platform.

---

## RoboTacDex: A Dexterous Visual-Tactile-Action Dataset for Humanoid Manipulation

- **Paper:** [arXiv](https://arxiv.org/abs/2606.31836)
- **Code checked:** 2026-12-24

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Xinyi Wang, Donghan Li, Zi'Ang Chen, Chong Yu, Chen Xin, Peng Ye et al. (8 authors)
- **Published:** 2026-06
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Imitation Learning
  - Manipulation
  - Humanoid
  - Dataset
  - Multi-Modal
  - Simulation Benchmark

### Summary

In the field of robot learning, large-scale and diverse demonstration trajectories provide the fundamental basis for enhancing robotic manipulation ability. We introduce RoboTacDex, a large, multi-modal, and diverse dataset of dexterous manipulation behaviors performed with a humanoid robot.

---

## Reinforcement Learning-Based Control for an Inline Skating Humanoid Robot

- **Paper:** [arXiv](https://arxiv.org/abs/2606.31807)
- **Project:** [Project page](https://www.youtube.com/watch?v=-_APcOS7uFo)
- **Code checked:** 2026-12-24

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Ethan Marot, Thomas Bi, Clemens Schwarke, Victor Klemm, Marco Hutter, Raffaello D'Andrea
- **Published:** 2026-06
- **Real Robot:** ✅ — Booster
- **Tags:**
  - Reinforcement Learning
  - Imitation Learning
  - Locomotion
  - Zero-Shot
  - Humanoid
  - Gait
  - Walking
  - Underactuated

### Summary

As humanoid robots become increasingly dynamic, coupling them with reinforcement learning offers a promising approach to solving the complex, underactuated mechanics of passive inline skating. Equipping a humanoid robot with passive inline skating wheels presents an opportunity to combine the versatile agility of humanoids with the high-speed, energy-efficient locomotion strategies utilized by human skaters.

---

## ReactiveBFM: Reactive Closed-Loop Motion Planning Towards Universal Humanoid Whole-Body Control

- **Paper:** [arXiv](https://arxiv.org/abs/2606.30362)
- **Project:** [Project page](https://xiao-chen.tech/reactivebfm/)
- **Repository:** [Code](https://github.com/zjwzcx/ReactiveBFM)
- **Code checked:** 2026-12-22

<details><summary>Code verification details / 核验依据</summary>

- README: evaluation tools, to be released
- Detected 88 source files

</details>

- **Authors:** Xiao Chen, Weishuai Zeng, Xiaojie Niu, Zirui Wang, Jianan Li, Huayi Wang et al. (15 authors)
- **Published:** 2026-06
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Whole-Body Control
  - Zero-Shot
  - Humanoid
  - Foundation Model
  - Robust Control
  - Motion Planning
  - Benchmark
  - Loco-Manipulation and Whole-Body Control

### Summary

While current Behavior Foundation Models (BFMs) provide robust control priors for humanoids, they only execute pre-defined reference motions. As a result, they are vulnerable to environmental shifts and incapable of reactive whole-body coordination.

---

## Booster Lab: A Data-Centric Pipeline for Learning Deployable Humanoid Locomotion Policies

- **Paper:** [arXiv](https://arxiv.org/abs/2606.27813)
- **Code checked:** 2026-12-24

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Penghui Chen, Tinglong Zheng, Yufeng Zhang, Mingguo Zhao
- **Published:** 2026-06
- **Real Robot:** ✅ — Booster
- **Tags:**
  - Reinforcement Learning
  - Sim-to-Real
  - Locomotion
  - Human Demonstration
  - Real Robot
  - Humanoid

### Summary

Humanoid robot motion learning requires not only task-oriented control policies but also physically feasible and natural behaviors that can be transferred to real robots. However, robot-feasible motion data are often scarce: raw human demonstrations may be incompatible with the robot morphology, open-source clips vary in quality, and simulation-collected robot trajectories still require feasibility checking.

---

## A System for Fast, Resilient, and Adaptable Loco-Manipulation Behaviors on Humanoid Robots

- **Paper:** [arXiv](https://arxiv.org/abs/2606.26425)
- **Project:** [Project page](https://www.youtube.com/playlist?list=PLJK5CTyotYqsfgfnXb-09YNFeBose6uEY)
- **Code checked:** 2026-12-24

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Duncan William Calvert
- **Published:** 2026-06
- **Real Robot:** ✅ — Atlas
- **Tags:**
  - Whole-Body Control
  - Locomotion
  - Manipulation
  - Humanoid
  - Walking
  - PPO
  - GAN
  - Loco-Manipulation and Whole-Body Control

### Summary

Humanoid robots could take on physically demanding, hazardous, and repetitive work in spaces built for humans. However, a useful robot for these spaces must coordinate locomotion, whole body motion, perception, contact, and operator supervision.

---

## Learning Asynchronous Upper-body Task-space Trajectory Tracking Policy for Humanoid Robots

- **Paper:** [arXiv](https://arxiv.org/abs/2606.25706)
- **Code checked:** 2026-12-24

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Yumeng Liu, Dongqi Wang, Jiyu Yu, Yijun Fan, Rong Xiong, Yue Wang
- **Published:** 2026-06
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - MPC
  - Whole-Body Control
  - Humanoid
  - Distillation
  - Loco-Manipulation and Whole-Body Control
  - State Estimation

### Summary

High-level humanoid planners often output sparse task-space, low-rate trajectories, whereas whole-body controllers run at high frequency. This creates temporal asynchrony between the planning and execution, and structural incompleteness for full-body control.

---

## 🌟 TEXEDO : Test Time Scaling for Controller-aware Language-conditioned Humanoid Motion Generation

- **Paper:** [arXiv](https://arxiv.org/abs/2606.22998)
- **Project:** [Project page](https://jianuocao.github.io/TEXEDO/)
- **Repository:** [Code](https://github.com/JianuoCao/TEXEDO)
- **Code checked:** 2026-12-22

<details><summary>Code verification details / 核验依据</summary>

- Detected 57 source files; examples: generator/demo.py, generator/scripts/prepare_dataset.py, generator/texedo_generator/archs/fsq_arch.py, generator/texedo_generator/archs/language_model.py, generator/texedo_generator/archs/motion_tokenizer.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Jianuo Cao, Yuxin Chen, Yuzhen Song, Masayoshi Tomizuka, Chenran Li, Thomas Tian
- **Published:** 2026-06
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Humanoid
  - Language-Conditioned
  - Contact Dynamics
  - Dataset
  - Physics-Based Character Animation
  - Simulation Benchmark

### Summary

Text-conditioned motion generation is a promising interface for programming humanoid robots, yet current generators are often trained on human motion datasets retargeted to robot morphologies. Although such data provides rich semantic and kinematic priors, it fails to capture the nuances of whole-body tracking controllers, including balance, contact dynamics, actuation limits, and controller-specific failure modes.

---

## Mobile Pedipulation for Object Sliding via Hierarchical Control on a Wheeled Bipedal Robot

- **Paper:** [arXiv](https://arxiv.org/abs/2606.19233)
- **Code checked:** 2026-12-25

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Yue Qin, Yulun Zhuang, Zelin Shen, Yanran Ding
- **Published:** 2026-06
- **Real Robot:** ✅
- **Tags:**
  - MPC
  - Locomotion
  - Manipulation
  - Biped
  - Optimization-Based

### Summary

In this letter, we present a hierarchical control framework that enables wheeled bipedal robots to perform planar object sliding tasks with their wheeled legs. The proposed approach formulates a nonlinear model predictive controller (NMPC) based on a reduced-order three rigid bodies (TRB) dynamical model that explicitly accounts for the hip roll degree of freedom and multiple wheel-environment contact modes, which is essential for lateral stepping and pedipulation tasks.

---

## HALOMI: Learning Humanoid Loco-Manipulation with Active Perception from Human Demonstrations

- **Paper:** [arXiv](https://arxiv.org/abs/2606.18772)
- **Code checked:** 2026-12-25

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Zehui Zhao, Yuxuan Zhao, Gaojing Zhang, Chenxi Liu, Maolin Zheng, Wenzhao Lian
- **Published:** 2026-06
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Manipulation
  - Navigation
  - Human Demonstration
  - Humanoid
  - PPO
  - Loco-Manipulation and Whole-Body Control

### Summary

Human demonstrations, which can be collected at scale and naturally capture active hand-eye coordination, are a promising data source for learning humanoid loco-manipulation. However, directly transferring human demonstrations to humanoids requires a precise world-frame tracking controller, which is often brittle under Out-of-Distribution(OOD) targets, while human-to-humanoid gaps persist in both egocentric observation and action execution.

---

## EM-Fall: Embodied mmWave Sensing for Day-and-Night Fall Detection on Humanoid Robots

- **Paper:** [arXiv](https://arxiv.org/abs/2606.11109)
- **Code checked:** 2026-12-25

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Yanshuo Lu, Yuxuan Hu, Shenghai Yuan, Xinyu Zhou, Kuangji Zuo, Bofan Lyu et al. (8 authors)
- **Published:** 2026-06
- **Real Robot:** ✅
- **Tags:**
  - Safety
  - Humanoid
  - Dataset
  - Locomotion

### Summary

Falls are one of the leading causes of injury and hospitalization among elderly individuals, making reliable fall awareness an essential capability for safety monitoring in residential environments. However, existing fall detection systems often rely on wearable devices or fixed sensing installations, which may suffer from low user compliance, limited spatial coverage, or degraded performance under occlusion and poor lighting conditions.

---

## 🌟 RoboNaldo: Accurate, Stable and Powerful Humanoid Soccer Shooting via Motion-Guided Curriculum Reinforcement Learning

- **Paper:** [arXiv](https://arxiv.org/abs/2606.11092)
- **Project:** [Project page](https://opendrivelab.com/RoboNaldo/)
- **Repository:** [Code](https://github.com/opendrivelab/RoboNaldo)
- **Code checked:** 2026-12-22

<details><summary>Code verification details / 核验依据</summary>

- Detected 80 source files; examples: evaluate.py, runtime/IsaacLab-score-rl/source/isaaclab_rl/isaaclab_rl/rl_games/pbt/mutation.py, runtime/IsaacLab-score-rl/source/isaaclab_rl/isaaclab_rl/rl_games/pbt/pbt.py, runtime/IsaacLab-score-rl/source/isaaclab_rl/isaaclab_rl/rl_games/pbt/pbt_cfg.py, runtime/IsaacLab-score-rl/source/isaaclab_rl/isaaclab_rl/rl_games/pbt/pbt_utils.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Yichao Zhong, Yidan Lu, Yuhang Lu, Tianyang Tang, Haoguang Mai, Yixuan Pan et al. (12 authors)
- **Published:** 2026-06
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Locomotion
  - Humanoid

### Summary

Elite humanoid soccer shooting requires whole-body stability, high-impulse whole-body interactions, and accuracy to targets. Motion tracking-driven reinforcement learning (RL) provides stability in whole-body movement coordination, but a fixed reference makes it hard to adapt to varied ball positions and strike timings; in contrast, task reward-driven RL struggles to explore and discover valid kicks from scratch.

---

## MotionWAM: Towards Foundation World Action Models for Real-Time Humanoid Loco-Manipulation

- **Paper:** [arXiv](https://arxiv.org/abs/2606.09215)
- **Code checked:** 2026-12-25

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Jia Zheng, Teli Ma, Yudong Fan, Zifan Wang, Shuo Yang, Junwei Liang
- **Published:** 2026-06
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Locomotion
  - Manipulation
  - World Model
  - Humanoid
  - Vision-Language
  - Loco-Manipulation and Whole-Body Control

### Summary

World Action Models (WAMs) couple a video dynamics prior to the policy and have shown encouraging results on tabletop manipulation, but iterative denoising over high-dimensional video-action latents leaves them too slow for real-time humanoid loco-manipulation. The problem is compounded by the dominant hierarchical paradigm, in which a high-level manipulation policy controls only the upper body while a low-level controller tracks coarse base commands -- placing upper and lower body in inconsistent action spaces and reducing the legs to balance-preserving locomotion.

---

## SIMPLE: Simulation-Based Policy Learning and Evaluation for Humanoid Loco-manipulation

- **Paper:** [arXiv](https://arxiv.org/abs/2606.08278)
- **Code checked:** 2026-12-25

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Songlin Wei, Zhenhao Ni, Jie Liu, Zhenyu Zhao, Junjie Ye, Hongyi Jing et al. (12 authors)
- **Published:** 2026-06
- **Real Robot:** ✅
- **Tags:**
  - Teleoperation
  - Manipulation
  - Zero-Shot
  - MuJoCo
  - Humanoid
  - Vision-Language
  - Foundation Model
  - Motion Planning

### Summary

Humanoid foundation models are advancing faster than we can evaluate them. While real-world testing is expensive and difficult to reproduce, existing simulation benchmarks focus primarily on table-top or wheeled robots.

---

## Mind Your Steps: A General Learning Framework for Accurate Humanoid Foothold Tracking

- **Paper:** [arXiv](https://arxiv.org/abs/2606.08253)
- **Code checked:** 2026-12-25

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Alessandro Montenegro, Shihao Li, Puze Liu, Alberto Maria Metelli, Jan Peters
- **Published:** 2026-06
- **Real Robot:** ✅
- **Tags:**
  - Reinforcement Learning
  - Locomotion
  - Manipulation
  - Navigation
  - Robustness
  - Humanoid
  - Pose Estimation
  - PPO

### Summary

Enabling humanoid robots to operate in complex, dynamic environments remains a critical challenge, fundamentally limited by the ability to navigate robustly, safely, and accurately. While reinforcement learning with velocity-commanded policies has achieved remarkable robustness in humanoid locomotion, this approach lacks explicit control of the foothold placement, leading to unsafe behavior, such as stepping onto human feet, or imprecise navigation, hindering the following manipulation task.

---

## 🌟 HANDOFF: Humanoid Agentic Task-Space Whole-Body Control via Distilled Complementary Teachers

- **Paper:** [arXiv](https://arxiv.org/abs/2606.06493)
- **Project:** [Project page](https://lzyang2000.github.io/HANDOFF/)
- **Repository:** [Code](https://github.com/lzyang2000/HANDOFF)
- **Code checked:** 2026-12-22

<details><summary>Code verification details / 核验依据</summary>

- Detected 54 source files; examples: deploy/common/capture_point.py, deploy/common/cbf_filter.py, deploy/common/command.py, deploy/common/fall_recovery.py, deploy/common/gamepad_bridge.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Lizhi Yang, Junheng Li, Nehar Poddar, Yiling Hou, Gio Huh, Robert Griffin et al. (8 authors)
- **Published:** 2026-06
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Whole-Body Control
  - Locomotion
  - Manipulation
  - Safety
  - Humanoid
  - Task Planning
  - Fine-tuning
  - Distillation

### Summary

Humanoid loco-manipulation benefits from one controller to coordinate locomotion, arm movements, and fall recovery. These behaviors are difficult to learn together from scratch because they require different skills and objectives.

---

## 🌟 GRAIL: Generating Humanoid Loco-Manipulation from 3D Assets and Video Priors

- **Paper:** [arXiv](https://arxiv.org/abs/2606.05160)
- **Project:** [Project page](https://research.nvidia.com/labs/dair/grail/)
- **Repository:** [Code](https://github.com/NVlabs/GRAIL)
- **Code checked:** 2026-12-22

<details><summary>Code verification details / 核验依据</summary>

- Detected 1809 source files; examples: extensions/blender/build.py, extensions/blender/grail_g1_retargeting/runtime_adapter.py, extensions/blender/grail_hoi_refinement/_support.py, extensions/blender/grail_hoi_refinement/stage2.py, extensions/blender/grail_hoi_refinement/tests/blender_repair_smoke.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Tianyi Xie, Haotian Zhang, Jinhyung Park, Zi Wang, Bowen Wen, Jiefeng Li et al. (20 authors)
- **Published:** 2026-06
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Sim-to-Real
  - Teleoperation
  - Manipulation
  - Simulator
  - Humanoid
  - Foundation Model
  - Loco-Manipulation and Whole-Body Control
  - State Estimation

### Summary

Scaling humanoid loco-manipulation requires robot-compatible demonstrations across diverse objects, whole-body motions, and scene geometries, but teleoperation and motion capture are difficult to scale because each collection depends on physical setups, instrumented actors, and robot operation. We present GRAIL, a digital generation pipeline that remains fully virtual until deployment: it grounds video world models in 3D assets and simulator-ready scenes to synthesize interactions without rebuilding physical environments or teleoperating the robot.

---

## 🌟 Flash-WAM: Modality-Aware Distillation for World Action Models

- **Paper:** [arXiv](https://arxiv.org/abs/2606.05254)
- **Project:** [Project page](https://flashwam.github.io/)
- **Repository:** [Code](https://github.com/NU-World-Model-Embodied-AI/Flash-WAM)
- **Code checked:** 2026-12-22

<details><summary>Code verification details / 核验依据</summary>

- Detected 26 source files; examples: distillation/config.py, distillation/consistency.py, distillation/data.py, distillation/ema.py, distillation/patches.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Arman Akbari, Ci Zhang, Arash Akbari, Lin Zhao, Yixiao Chen, Weiwei Chen et al. (9 authors)
- **Published:** 2026-06
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Manipulation
  - Humanoid
  - Distillation
  - Benchmark
  - Diffusion
  - Simulation Benchmark

### Summary

World-action models (WAMs) jointly generate future video and robot actions through iterative diffusion, achieving strong performance on manipulation benchmarks but requiring tens of denoising steps, a cost that precludes real-time control. Step distillation has emerged as the natural remedy, but off-the-shelf methods break down in the joint video-action setting because video and action streams use different SNR-shifted noise schedules and reach training with substantially different marginal noise distributions, an asymmetry that single-modality distillation methods cannot accommodate.

---

## 🌟 M3imic: Learning a Versatile Whole-Body Controller for Multimodal Motion Mimicking

- **Paper:** [arXiv](https://arxiv.org/abs/2606.04829)
- **Repository:** [Code](https://github.com/Renforce-Dynamics/MultiModalWBC)
- **Code checked:** 2026-12-22

<details><summary>Code verification details / 核验依据</summary>

- Detected 35 source files; examples: .vscode/tools/setup_vscode.py, scripts/csv_to_npz.py, scripts/csv_to_video.py, scripts/data/auto_datasets_yaml.py, scripts/data/extend_datasets.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Zuxing Lu, Ziang Zheng, Yao Lyu, Jingyu Liu, Feihong Zhang, Song Lu et al. (10 authors)
- **Published:** 2026-06
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Whole-Body Control
  - Sim-to-Real
  - Locomotion
  - Manipulation
  - Simulator
  - Humanoid
  - Dataset

### Summary

Building a general-purpose whole-body controller is essential for enabling diverse motion capabilities in humanoid robots across a wide range of downstream tasks, including locomotion and loco-manipulation. Different tasks rely on distinct motion reference modalities: locomotion primarily depends on coordinated robot joint trajectories, whereas manipulation requires precise end-effector trajectory tracking.

---

## Human2Humanoid: Physics-Aware Cross-Morphology Motion Retargeting for Humanoid Robots

- **Paper:** [arXiv](https://arxiv.org/abs/2606.03476)
- **Project:** [Project page](https://huangtc233.github.io/human2humanoid_website/)
- **Code checked:** 2026-12-22

<details><summary>Code verification details / 核验依据</summary>

- Publication/project page: Code (Coming Soon

</details>

- **Authors:** Tianchen Huang, Feiyang Yuan, Junchi Gu, Shurui Fang, Xiaohu Zhang, Yu Wang et al. (8 authors)
- **Published:** 2026-06
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Imitation Learning
  - Teleoperation
  - Motion Retargeting
  - Humanoid
  - GAN

### Summary

Retargeting human motion to humanoid robots is critical for teleoperation, imitation learning and human-robot interaction. However, it remains challenging because of substantial morphological discrepancies between humans and robots, including differences in skeletal topology, limb proportions and degrees of freedom, as well as the scarcity of paired motion data.

---

## Global-Local Attention Decomposition for Terrain Encoding in Humanoid Perceptive Locomotion

- **Paper:** [arXiv](https://arxiv.org/abs/2606.00637)
- **Code checked:** 2026-12-26

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Shengcheng Fu, Yang Zhang, Zhanxiang Cao, Liyun Yan, Yizhi Chen, Yunpeng Yin et al. (7 authors)
- **Published:** 2026-05
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Sim-to-Real
  - Locomotion
  - Navigation
  - Zero-Shot
  - Humanoid

### Summary

Although reinforcement learning has significantly advanced humanoid locomotion, perceptive policies still struggle on sparse-foothold terrain and constrained environments. Success in these scenarios requires both broad terrain awareness and precise foothold selection, two perceptual roles that conventional encoders often entangle.

---

## Unified Walking, Running, and Recovery for Humanoids via State-Dependent Adversarial Motion Priors

- **Paper:** [arXiv](https://arxiv.org/abs/2605.18611)
- **Code checked:** 2026-12-26

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Yidan Lu, Yichao Zhong, Liu Zhao, Wanyue Li, Peng Lu
- **Published:** 2026-05
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Locomotion
  - Humanoid
  - Walking

### Summary

We propose a unified reinforcement learning framework that enables a single policy to perform walking, running, and fall recovery on the Unitree G1 humanoid robot, validated on physical hardware without any explicit mode-switching command at deployment. The framework extends Adversarial Motion Priors (AMP) by replacing the conventional global reference distribution with a state-dependent gate that routes each training transition to one of two discriminators: a dedicated recovery discriminator and a velocity-conditioned locomotion discriminator that jointly covers walking and running.

---

## PRIME: Physically-consistent Robotic Inertial and Motion Estimation for Legged and Humanoid Robots

- **Paper:** [arXiv](https://arxiv.org/abs/2605.17681)
- **Code checked:** 2026-12-26

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Jiarong Kang, Kunzhao Ren, Tao Pang, Xiaobin Xiong
- **Published:** 2026-05
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Locomotion
  - State Estimation
  - Real Robot
  - Humanoid
  - Proprioception
  - Foundation Model
  - Contact Dynamics
  - Friction

### Summary

Humanoid and legged robots interact with the environment through intermittent contacts, making accurate motion estimation fundamentally dependent on reasoning about contact dynamics. However, standard sensing pipelines-whether based on onboard proprioception with Extended Kalman Filters (EKFs) or external motion capture systems-recover only kinematics, while contact forces, contact timing, and inertial parameters remain unobserved.

---

## 🌟 HoloMotion-1 Technical Report

- **Paper:** [arXiv](https://arxiv.org/abs/2605.15336)
- **Project:** [Project page](https://horizonrobotics.github.io/robot_lab/holomotion/)
- **Repository:** [Code](https://github.com/HorizonRobotics/HoloMotion)
- **Code checked:** 2026-12-20

<details><summary>Code verification details / 核验依据</summary>

- Project page has insufficient readable content; may require JavaScript
- Detected 929 source files; examples: benchmarks/motionchallenge/convert_weights.py, benchmarks/motionchallenge/evaluate.py, benchmarks/motionchallenge/tensor_adapter.py, benchmarks/motionchallenge/validate_inference.py, holoboxing/__main__.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Maiyue Chen, Kaihui Wang, Bo Zhang, Xihan Ma, Zhiyuan Yang, Yi Ren et al. (10 authors)
- **Published:** 2026-05
- **Real Robot:** ✅
- **Tags:**
  - Transformer
  - Humanoid
  - Fine-tuning
  - Locomotion

### Summary

HoloMotion-1 combines video-derived and motion-capture training data with a mixture-of-experts Transformer for general humanoid motion tracking. The report evaluates unseen-motion generalization and direct deployment on a physical humanoid.

---

## Real-Time Whole-Body Teleoperation of a Humanoid Robot Using IMU-Based Motion Capture with Sim2Sim and Sim2Real Validation

- **Paper:** [arXiv](https://arxiv.org/abs/2605.12347)
- **Code checked:** 2026-12-26

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Hamza Ahmed Durrani, Suleman Khan
- **Published:** 2026-05
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Sim-to-Real
  - Teleoperation
  - MuJoCo
  - Humanoid
  - Walking
  - Human Motion Analysis and Synthesis
  - Loco-Manipulation and Whole-Body Control
  - State Estimation

### Summary

Stable, low-latency whole-body teleoperation of humanoid robots is an open research challenge, complicated by kinematic mismatches between human and robot morphologies, accumulated inertial sensor noise, non-trivial control latency, and persistent sim-to-real transfer gaps. This paper presents a complete real-time whole-body teleoperation system that maps human motion, recorded with a Virdyn IMU-based full-body motion capture suit, directly onto a Unitree G1 humanoid robot.

---

## Explicit Stair Geometry Conditioning for Robust Humanoid Locomotion

- **Paper:** [arXiv](https://arxiv.org/abs/2605.09944)
- **Code checked:** 2026-12-26

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Jianguo Zhang, Wentai Xu, Shusheng Ye, Yuxiang He, Weimin Qi, Qinbo Sun et al. (8 authors)
- **Published:** 2026-05
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Locomotion
  - Robustness
  - Humanoid
  - Gait
  - PPO

### Summary

Robust humanoid stair climbing remains challenging due to geometric discontinuities, sensitivity to step height variations, and perception uncertainty in real-world environments. Existing learning-based locomotion policies often rely on implicit terrain representations or blind proprioceptive feedback, limiting their ability to generalize across varying stair geometries and to anticipate required gait adjustments.

---

## A Rapid Deployment Pipeline for Autonomous Humanoid Grasping Based on Foundation Models

- **Paper:** [arXiv](https://arxiv.org/abs/2604.17258)
- **Code checked:** 2026-12-26

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Yifei Yan, Yankai Liao, Linqi Ye
- **Published:** 2026-04
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Zero-Shot
  - Real Robot
  - Humanoid
  - Inverse Kinematics
  - 3D Reconstruction
  - Foundation Model
  - Manipulation
  - Physics-Based Character Animation

### Summary

Deploying a humanoid robot to manipulate a new object has traditionally required one to two days of effort: data collection, manual annotation, 3D model acquisition, and model training. This paper presents an end-to-end rapid deployment pipeline that integrates three foundation-model components to shorten the onboarding cycle for a new object to approximately 30 minutes: (i) Roboflow-based automatic annotation to assist in training a YOLOv8 object detector; (ii) 3D reconstruction based on Meta SAM 3D, which eliminates the need for a dedicated laser scanner; and (iii) zero-shot 6-DoF pose tracking based on FoundationPose, using the SAM~3D-generated mesh directly as the template.

---

## Learning Whole-Body Humanoid Locomotion via Motion Generation and Motion Tracking

- **Paper:** [arXiv](https://arxiv.org/abs/2604.17335)
- **Code checked:** 2026-12-26

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Zewei Zhang, Kehan Wen, Michael Xu, Junzhe He, Chenhao Li, Takahiro Miki et al. (10 authors)
- **Published:** 2026-04
- **Real Robot:** ✅ — Unitree G1
- **Tags:**
  - Reinforcement Learning
  - Locomotion
  - Humanoid
  - PPO
  - Diffusion
  - Loco-Manipulation and Whole-Body Control
  - Physics-Based Character Animation

### Summary

Whole-body humanoid locomotion is challenging due to high-dimensional control, morphological instability, and the need for real-time adaptation to various terrains using onboard perception. Directly applying reinforcement learning (RL) with reward shaping to humanoid locomotion often leads to lower-body-dominated behaviors, whereas imitation-based RL can learn more coordinated whole-body skills but is typically limited to replaying reference motions without a mechanism to adapt them online from perception for terrain-aware locomotion.

---

## Omnidirectional Humanoid Locomotion on Stairs via Unsafe Stepping Penalty and Sparse LiDAR Elevation Mapping

- **Paper:** [arXiv](https://arxiv.org/abs/2603.07928)
- **Code checked:** 2026-12-26

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Yuzhi Jiang, Yujun Liang, Junhao Li, Han Ding, Lijun Zhu
- **Published:** 2026-03
- **Real Robot:** ✅
- **Tags:**
  - Sim-to-Real
  - Locomotion
  - Humanoid
  - Walking
  - Navigation

### Summary

Humanoid robots, characterized by numerous degrees of freedom and a high center of gravity, are inherently unstable. Safe omnidirectional locomotion on stairs requires both omnidirectional terrain perception and reliable foothold selection.

---
