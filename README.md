# Intention-Aware Impedance Tracking Control of Lower-Limb Exoskeletons Using Asynchronous Bayesian Fusion

**2026 IEEE International Conference on Robotics and Biomimetics (ROBIO)** · Tengchong, China · Accepted · Poster 18-6

**Huanbo Xu**, Rui Luo, Zhinan Peng, Lufeng Chen, Hong Cheng, Chaobin Zou, Minghao Liao, Peng Jiang

[Author manuscript](https://gem-dot.github.io/assets/robio-manuscript.pdf) · [Conference program](https://www.robio2026.org/ROBIO2026-Program.pdf#page=33) · [Figures](https://gem-dot.github.io/robio.html) · [BibTeX](citation.bib)

[Exoskeleton simulation and controller evaluation](https://github.com/gem-dot/Bilateral-Exoskeleton-Control) · Estimating intent from delayed signals

## What if the foot lands after the muscle signal arrives?

Across 60 randomized simulations, fusing muscle activity and plantar pressure reduced tracking RMSE by **12.16%** relative to sEMG alone and **6.07%** relative to pressure alone.

![Reference and simulated hip and knee angles during one trial](figures/results.png)

## How the controller works

Plantar pressure arrives after muscle activation in the simulated sensor stream. Matching each pressure observation to an earlier activation state lets the controller use both signals without treating them as simultaneous.

1. Update a Bayesian estimate of movement intent as new observations arrive.
2. Pair delayed pressure with the history of surface electromyography (sEMG) and schedule impedance from the fused estimate.
3. Apply an adaptive dynamic programming (ADP) correction to the tracking controller.

| Sensing condition | Brier score ↓ | Event accuracy ↑ | Tracking RMSE ↓ |
| --- | ---: | ---: | ---: |
| sEMG + ADP | 0.1252 | 60.7% | 2.633° |
| Pressure + ADP | 0.1358 | 20.0% | 2.463° |
| **Bayesian fusion + ADP** | **0.1139** | **80.7%** | **2.313°** |

Table II compares complete controllers on synthetic trials. A separate timing experiment paired 98.64% of observations with the correct source event using history, versus 84.15% using the current time. The plot shows one representative trajectory.

[![ROBIO control architecture](figures/controller.png)](figures/controller.png)

## Citation

```bibtex
@unpublished{Xu2026ROBIO,
  author = {Xu, Huanbo and Luo, Rui and Peng, Zhinan and Chen, Lufeng and Cheng, Hong and Zou, Chaobin and Liao, Minghao and Jiang, Peng},
  title = {{Intention-Aware Impedance Tracking Control of Lower-Limb Exoskeletons Using Asynchronous Bayesian Fusion}},
  year = {2026},
  note = {Accepted for 2026 IEEE International Conference on Robotics and Biomimetics (ROBIO)},
  url = {https://gem-dot.github.io/robio.html}
}
```

© 2026 IEEE. The [author manuscript](https://gem-dot.github.io/assets/robio-manuscript.pdf) on my personal website includes the publication notice. [Research portfolio](https://github.com/gem-dot#academic-research)
