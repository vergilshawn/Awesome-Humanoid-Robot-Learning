# Locomotion

**321 papers** in this category.

## Months

- [2026-12](/locomotion/2026-12) (38 papers)
- [2026-11](/locomotion/2026-11) (41 papers)
- [2026-10](/locomotion/2026-10) (48 papers)
- [2026-09](/locomotion/2026-09) (40 papers)
- [2026-08](/locomotion/2026-08) (12 papers)
- [2026-07](/locomotion/2026-07) (14 papers)
- [2026-06](/locomotion/2026-06) (23 papers)
- [2026-05](/locomotion/2026-05) (8 papers)
- [2026-04](/locomotion/2026-04) (3 papers)
- [2026-03](/locomotion/2026-03) (3 papers)
- [2026-02](/locomotion/2026-02) (10 papers)
- [2026-01](/locomotion/2026-01) (4 papers)
- [2025-12](/locomotion/2025-12) (10 papers)
- [2025-11](/locomotion/2025-11) (1 papers)
- [2025-10](/locomotion/2025-10) (7 papers)
- [2025-09](/locomotion/2025-09) (6 papers)
- [2025-08](/locomotion/2025-08) (7 papers)
- [2025-07](/locomotion/2025-07) (3 papers)
- [2025-06](/locomotion/2025-06) (5 papers)
- [2025-05](/locomotion/2025-05) (9 papers)
- [2025-04](/locomotion/2025-04) (5 papers)
- [2025-03](/locomotion/2025-03) (6 papers)
- [2025-02](/locomotion/2025-02) (4 papers)
- [2024-11](/locomotion/2024-11) (2 papers)
- [2024-10](/locomotion/2024-10) (2 papers)
- [2024-08](/locomotion/2024-08) (1 papers)
- [2024-06](/locomotion/2024-06) (1 papers)
- [2024-04](/locomotion/2024-04) (1 papers)
- [2024-02](/locomotion/2024-02) (2 papers)
- [2024-01](/locomotion/2024-01) (1 papers)
- [2023-09](/locomotion/2023-09) (1 papers)
- [2023-07](/locomotion/2023-07) (1 papers)
- [2023-03](/locomotion/2023-03) (1 papers)
- [2023-02](/locomotion/2023-02) (1 papers)

---

## Recent Papers

## ShadowMimic: Frozen Proprioceptive Dynamics for Humanoid Motion Tracking and Structured Hardware Adaptation

- **Paper:** [arXiv](https://arxiv.org/abs/2612.29589)
- **Code checked:** 2026-12-21

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Fangcheng Jin, Yuqi Wang, Xiaoze Yuan, Guodong Yang, Zhengtao Zhang, En Li et al. (11 authors)
- **Published:** 2026-12
- **Tags:**
  - World Model
  - Safety
  - Simulator
  - Humanoid
  - Friction
  - Locomotion

### Summary

World-model humanoid trackers can now train on a single GPU, yet their dynamics models rely on privileged simulator states and cannot be used onboard to diagnose latency, hardware wear, or unmodeled payloads. We present ShadowMimic, which pairs a proprioceptive whole-body motion tracker with a single frozen proprioceptive dynamics predictor reused across two timescales: online delay compensation and blind actuator identification from short onboard logs without motion capture, torque sensors, or simulator rollouts.

---

## URA: Universal Real-World Adaptation for Humanoid Motion Tracking in Minutes

- **Paper:** [arXiv](https://arxiv.org/abs/2612.29055)
- **Code checked:** 2026-12-21

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Haozhe Jia, Yufan Zhou, Chunlin Peng, Youcheng Fan, Yuan Zhang, Boyu Yue et al. (13 authors)
- **Published:** 2026-12
- **Tags:**
  - Transformer
  - World Model
  - Simulator
  - Humanoid
  - Locomotion

### Summary

Humanoid motion trackers trained in simulation can lose accuracy on real hardware due to dynamics mismatches. We present URA (Universal Real-World Adaptation), which improves existing trackers from minutes of real experience without repeated simulator tuning.

---

## 🌟 FreeStrike: Learning Humanoid Badminton with Compatible Task Objectives

- **Paper:** [arXiv](https://arxiv.org/abs/2612.26546)
- **Repository:** [Code](https://github.com/ailab-pku/BadmintonLab-Motion)
- **Code checked:** 2026-12-21

<details><summary>Code verification details / 核验依据</summary>

- Detected 19 source files; examples: scripts/list_envs.py, scripts/random_agent.py, scripts/rsl_rl/cli_args.py, scripts/rsl_rl/play.py, scripts/rsl_rl/train.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Bozhou Chen, Xingyun Wang, Rui Yang, Xingyang Gong, Yixin Zhu, Wenxin Li
- **Published:** 2026-12
- **Tags:**
  - Reinforcement Learning
  - Humanoid
  - Locomotion

### Summary

Humanoid badminton couples whole-body balance, precise racket--shuttle contact, and control of the outgoing shuttle. We present FreeStrike, a reinforcement learning system that trains whole-body policies to satisfy these objectives jointly.

---

## WorldEdit: Agents Edit the Weights, a Differentiable World Model Checks and Refines Them

- **Paper:** [arXiv](https://arxiv.org/abs/2612.21440)
- **Code checked:** 2026-12-21

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Jia Luo, Jiaqi Bai
- **Published:** 2026-12
- **Tags:**
  - World Model
  - Simulator
  - MuJoCo
  - Humanoid
  - Walking
  - Gradient-Based
  - PPO
  - Locomotion

### Summary

A control policy trained on one robot usually fails on a changed one. Two recent ideas repair such a policy from opposite ends: language-model agents that edit its weights, and gradient-based optimisation through a learned, differentiable world model.

---

## MTC 2.0: An Immersive Data Collection System for Humanoid Tasks in Cluttered Spaces

- **Paper:** [arXiv](https://arxiv.org/abs/2612.19352)
- **Code checked:** 2026-12-20

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Beichen Wang, Malek Swilam, Xuesu Xiao
- **Published:** 2026-12
- **Tags:**
  - Reinforcement Learning
  - Motion Retargeting
  - Locomotion
  - Human Demonstration
  - Humanoid
  - Collision

### Summary

For humanoid robots to be deployed in cluttered real-world environments, they must tightly coordinate their whole-body movements with hand-object interactions---for example, crawling on the floor to reach an object under a sofa. Learning to perform such tasks from humans requires demonstrations that pair accurate environment geometry with whole-body motions, including articulated hand movements.

---

## 3D Value Maps from Human Demonstrations for Learning Scene-Aware Humanoid Locomotion

- **Paper:** [arXiv](https://arxiv.org/abs/2612.19342)
- **Code checked:** 2026-12-20

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Beichen Wang, Chujiang Wu, Yuen-Hei Yeung, Tong Xu, Xuesu Xiao
- **Published:** 2026-12
- **Tags:**
  - Whole-Body Control
  - Motion Retargeting
  - Locomotion
  - Human Demonstration
  - Humanoid
  - Loco-Manipulation and Whole-Body Control

### Summary

Learning scene-aware humanoid locomotion from human demonstrations requires simultaneously preserving spatial relations and bridging morphological variations across diverse demonstrators and target humanoids. Existing methods, such as motion retargeting, attempt to transfer demonstrator intent by enforcing human-to-humanoid posture similarity, which often leads to geometric inconsistencies due to differences in body sizes and proportions.

---

## SHADOW: Steering Generalist Humanoid Control through Terrain and Contact Gradients

- **Paper:** [arXiv](https://arxiv.org/abs/2612.18505)
- **Code checked:** 2026-12-20

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Haitong He, Hairuo Wei, Xinrong Yang, Zikang Zhu, Yangsheng Ye, Qun Wang et al. (9 authors)
- **Published:** 2026-12
- **Tags:**
  - World Model
  - Humanoid
  - Gait
  - Push Recovery
  - PPO
  - Locomotion

### Summary

Imitating human motion helps humanoid robots learn diverse whole-body skills. Most reference motions are recorded on flat ground, but uneven terrain requires adjustments to foot placement and timing.

---

## Kin-$π$: Physics-Normalized Policies for Zero-Shot Humanoid Control

- **Paper:** [arXiv](https://arxiv.org/abs/2612.18220)
- **Code checked:** 2026-12-20

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Mohamed Adjel
- **Published:** 2026-12
- **Tags:**
  - Transformer
  - Zero-Shot
  - MuJoCo
  - Humanoid
  - Walking
  - Fine-tuning
  - Locomotion

### Summary

Zero-shot motion tracking across unseen humanoids typically relies on randomly generating thousands of synthetic robots on multi-GPU clusters. Much of this gap comes from ar- bitrary robot-file choices: physical units, floating-base placement, and joint-axis signs.

---

## HumarGen: Human-Like Arm Posture Generation for Long-Horizon Wrist Tracking in Humanoids

- **Paper:** [arXiv](https://arxiv.org/abs/2612.17873)
- **Code checked:** 2026-12-20

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Lequn Fu, Xiao Li, Jie Zhang, Yuhan Dou, Wei Yu, Shiqi Li
- **Published:** 2026-12
- **Tags:**
  - Humanoid
  - Locomotion

### Summary

A humanoid arm can reach the same wrist pose with different elbow postures. Over an uninterrupted stream of wrist commands, each posture determines which configurations the arm can reach on the next step.

---

## 🌟 CanonMimic: A Canonical Interface for Zero-Shot Motion Tracking on Unseen Humanoids

- **Paper:** [arXiv](https://arxiv.org/abs/2612.17317)
- **Project:** [Project page](https://canonmimic.github.io/)
- **Repository:** [Code](https://github.com/seerier/CanonMimic)
- **Code checked:** 2026-12-19

<details><summary>Code verification details / 核验依据</summary>

- Detected 122 source files; examples: src/canonmimic/body_generator/build.py, src/canonmimic/body_generator/draw.py, src/canonmimic/body_generator/ranges.py, src/canonmimic/components/actor.py, src/canonmimic/components/context.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Gaoxiang Zhao, Geng Chen, Lingjie Liu
- **Published:** 2026-12
- **Tags:**
  - World Model
  - Zero-Shot
  - Humanoid
  - Locomotion

### Summary

Whole-body motion tracking serves as a core foundation for humanoid motor skills and control. Yet as humanoid hardware diversifies rapidly, existing trackers still require per-robot training, motivating a single policy that generalizes across morphologies and transfers zero-shot to unseen humanoids.

---

## BriLL: Bridging the Perception Gap in LiDAR Height Maps for Humanoid Locomotion

- **Paper:** [arXiv](https://arxiv.org/abs/2612.16671)
- **Code checked:** 2026-12-19

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Yiwen Wang, Sicen Li, Xikun Liu, Ruiqi Yu, Linqiang Zheng, Chao Li et al. (8 authors)
- **Published:** 2026-12
- **Tags:**
  - Locomotion
  - Zero-Shot
  - Humanoid
  - Point Cloud
  - State Estimation

### Summary

Humanoid robots require reliable terrain perception when traversing complex terrains such as stairs, high platforms, and gaps. Light detection and ranging (LiDAR) height maps can provide structured terrain information, but point cloud noise, occlusion, and odometry drift cause real-world height maps to deviate from simulation inputs, degrading foot-placement accuracy and locomotion stability.

---

## TrackBack: Improving Humanoid Motion Executability via Closed-Loop Execution Feedback

- **Paper:** [arXiv](https://arxiv.org/abs/2612.16392)
- **Code checked:** 2026-12-19

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Tianyu Xiong, Yi Lu, Qingrui Zhao, Xiao-Xiao Long, Qiu Shen, Xun Cao
- **Published:** 2026-12
- **Tags:**
  - World Model
  - Zero-Shot
  - Humanoid
  - Benchmark
  - Locomotion

### Summary

Recovering physically executable humanoid motions from monocular video offers a scalable path toward robot skill acquisition. However, because reference estimation is decoupled from closed-loop control, even kinematically accurate video estimates frequently drift or lose balance during execution.

---

## Reflexshield: force-estimated action blending for compliant humanoid control

- **Paper:** [arXiv](https://arxiv.org/abs/2612.16264)
- **Code checked:** 2026-12-19

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Cunwang Liu, Zhixiang Liu
- **Published:** 2026-12
- **Tags:**
  - Locomotion
  - Safety
  - Humanoid
  - Fine-tuning
  - PPO

### Summary

Unexpected contact alters the control requirements while the task objective remains unchanged. Inspired by the human withdrawal reflex, we add a learned safety layer to a loco- motion policy while leaving the nominal policy frozen.

---

## LoNG: Learning Unified Humanoid Locomotion, Navigation, and Gaze

- **Paper:** [arXiv](https://arxiv.org/abs/2612.15247)
- **Code checked:** 2026-12-18

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Fan Yang, David Hoeller, Mitja Alge, Dylan Vogel, Julian Nubert, Nikita Rudin et al. (8 authors)
- **Published:** 2026-12
- **Tags:**
  - Locomotion
  - Navigation
  - Humanoid
  - Self-Supervised

### Summary

Humanoid navigation on rough terrain often uses perception, planning, and locomotion modules with fixed interfaces, or multi-stage teacher-student training. We present LoNG, which learns locomotion, navigation, and gaze in one policy and one training stage, without human motion references, a teacher policy, or pretrained modules.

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

## 🌟 SoLO: Single-lookahead Latent Humanoid cOntroller for Robust Trajectory Tracking

- **Paper:** [arXiv](https://arxiv.org/abs/2612.14127)
- **Project:** [Project page](https://yhc-1.github.io/SoLO/)
- **Repository:** [Code](https://github.com/yhc-1/SoLO)
- **Code checked:** 2026-12-18

<details><summary>Code verification details / 核验依据</summary>

- Detected 53 source files; examples: experiments/launch.py, experiments/methods.py, path_following/evaluate.py, path_following/generate_courses.py, path_following/score.py
- Completeness, dependencies, training assets and reproducibility have not been verified

</details>

- **Authors:** Yuhao Chen, Yifeng Xu
- **Published:** 2026-12
- **Tags:**
  - Robustness
  - Humanoid
  - Gait
  - Benchmark
  - Locomotion

### Summary

Recent advances in latent humanoid control have enabled high-level skills such as playing tennis and soccer, yet trajectory tracking, reproducing a target path at a commanded speed, remains underexplored for latent policies. Existing interfaces either command explicit speeds, which leave the path unspecified and yield jerky corrective motion, or prescribe dense windows of timed waypoints, which over-specify future motion and produce sliding gaits that break down in sharp, high-speed turns.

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

## Motion Atlas: Zero-Shot Humanoid Control via Execution-Aware Graph Search

- **Paper:** [arXiv](https://arxiv.org/abs/2612.12968)
- **Code checked:** 2026-12-17

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Gao Zhu, Weyl Lu, Weijie Lai, Yifan Xu, Yubei Chen
- **Published:** 2026-12
- **Tags:**
  - Locomotion
  - Zero-Shot
  - Robustness
  - Humanoid
  - Foundation Model
  - Distillation

### Summary

Motion Atlas enables zero-shot humanoid control by coupling a promptable controller with execution-aware search. The controller is trained end to end on one GPU without distillation.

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

## Scalable Simulation of Humanoid Walking on Sand with Learned Contact

- **Paper:** [arXiv](https://arxiv.org/abs/2612.12146)
- **Code checked:** 2026-12-16

<details><summary>Code verification details / 核验依据</summary>

- No repository link found in inspected publication/project content

</details>

- **Authors:** Mohammad Amin Nabian, Mohammadmehdi Ataei, Junnosuke Kamohara, Clemens Schwarke, Yunrong Guo, Yashraj Narang et al. (8 authors)
- **Published:** 2026-12
- **Tags:**
  - Zero-Shot
  - Simulator
  - Humanoid
  - Walking
  - Locomotion
  - State Estimation
  - Simulation Benchmark

### Summary

Training humanoid walking policies on sand requires predicting how yielding terrain changes foot contact forces. The material point method (MPM) resolves this interaction accurately, but simulating particles makes policy training expensive.

---
