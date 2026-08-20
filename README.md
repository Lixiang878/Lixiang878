# Hi, I'm Lixiang (李想)

**MSc @ Dalian Maritime University (2027)** · CFD + deep learning for flow-field prediction

I build small, inspectable tools at the intersection of physics and machine learning. Every project here runs offline with zero or one core dependency -- because a reviewer should be able to `pip install -e . && pytest` and see for themselves.

---

## Research

**Surrogate modelling of flow in rough rock fractures** (first-author paper under review)
- 616 OpenFOAM LES cases -> FNO + U-Net + AWF adaptive-fusion model
- RMSE 0.0045, Ux R² 0.9983, Uy R² 0.9970, 10.4x faster than CFD
- Funded by NSFC Youth Project 42407219

**NTDR: point-cloud dimensionality reduction for joint-trace extraction** (4th author, *Rock and Soil Mechanics* 2026, EI/CSCD)
- SVD-based projection + RGB rasterisation + Canny + DBSCAN
- 91% time saving vs manual, 90% overlap with ground truth

---

## Projects

| project | what it does | stack |
|---------|-------------|-------|
| [Fracture-Flow-Bench](https://github.com/Lixiang878/Fracture-Flow-Bench) | JRC-calibrated aperture synthesis + Reynolds lubrication solver + cubic-law deviation analysis (the validation target sitting upstream of my FNO surrogate) | numpy |
| [AeroForge-Agent](https://github.com/Lixiang878/AeroForge-Agent) | Offline-first CFD multi-agent workflow: natural-language task -> parametric geometry -> mesh -> OpenFOAM case setup -> solve/monitor -> report (dry-run mode without OpenFOAM) | pydantic, asyncio |
| [SmartPort-MultiAgent](https://github.com/Lixiang878/smartport-multiagent) | Multi-agent container-terminal scheduling: berth / quay-crane / yard agents over an asyncio message bus + blackboard; FCFS vs NSGA-II vs MIP (GA cuts in-port time ~28% on a 40-vessel case) | pydantic, numpy, matplotlib |
| [Berth-Scheduler](https://github.com/Lixiang878/Berth-Scheduler) | Berth allocation + quay-crane scheduling: MIP exact, adaptive GA, FCFS baseline. GA cuts in-port time ~50% vs greedy | numpy, scipy |
| [SFT-Data-Auditor](https://github.com/Lixiang878/SFT-Data-Auditor) | Pluggable rule engine that audits LLM SFT training data and attributes each Bad Case to the rule that caught it | stdlib |
| [FNO-Flow-Prediction](https://github.com/Lixiang878/FNO-Flow-Prediction) | FNO vs UNet for parametric PDEs (1D Burgers): resolution-invariance, zero-dep core | numpy (+optional torch) |
| [LLM-Eval-Harness](https://github.com/Lixiang878/LLM-Eval-Harness) | Lightweight LLM evaluation: multi-model comparison, LLM-as-Judge, Bad Case attribution | stdlib |
| [AIGC-TestData-Synth](https://github.com/Lixiang878/AIGC-TestData-Synth) | Spec-driven test-data synthesis with dedup (1-Gini evenness) and quality filtering | stdlib |
| [Driving-Multimodal-Pipeline](https://github.com/Lixiang878/Driving-Multimodal-Pipeline) | Multimodal driving-load evaluation: AHP (geometric mean + CR test) + fuzzy synthesis | numpy |
| [LLM-TestCase-Gen](https://github.com/Lixiang878/LLM-TestCase-Gen) | LLM-powered unit-test generator that *executes* every case against the target function | stdlib |
| [AI-Memory-Hub](https://github.com/Lixiang878/AI-Memory-Hub) | Multi-platform AI memory sync + job tracking + knowledge-base maintenance | stdlib |

---

## Tools & stack

`Python` `PyTorch` `OpenFOAM` `FNO` `U-Net` `numpy` `scipy` `matplotlib` `Linux` `Git`

---

> "Small, inspectable, runs offline." -- the constraint I design under.
