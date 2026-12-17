---
title: "CORDIS-Track: Tracking-Aware Coordinated Resource Allocation for Distributed Cell-Free ISAC"
authors: ["M. Zafari", "R. Liu", "A. L. Swindlehurst"]
type: conference
status: accepted
venue: 60th Asilomar Conference on Signals, Systems, and Computers
venue_short: Asilomar 2026
date: 2026-10-27              # the lecture at the conference (the arXiv version, posted 2026-12-01, is the camera-ready one; the proceedings are not out yet)
arxiv: "2612.00601"
video: NFVwWlQP8Es
featured: false   # true shows it in Home's Selected publications
topics: [cell-free-isac, distributed-optimization]
bibtex: |
  @misc{zafari2026cordistrack,
    author        = {Zafari, Mehdi and Liu, Rang and Swindlehurst, A. Lee},
    title         = {{CORDIS}-Track: Tracking-Aware Coordinated Resource Allocation for Distributed Cell-Free {ISAC}},
    year          = {2026},
    eprint        = {2612.00601},
    archivePrefix = {arXiv},
    primaryClass  = {eess.SP},
    url           = {https://arxiv.org/abs/2612.00601}
  }
---
In cell-free integrated sensing and communication (ISAC) networks, distributed access points (APs) can track moving targets while serving users.
A high signal-to-clutter-plus-noise ratio (SCNR) in a single slot does not guarantee reliable tracking over time.
Missed detections can compound tracking uncertainty over successive slots, even when the sensing conditions in a slot are favorable.
We propose CORDIS-Track, a distributed framework that coordinates beamforming and power allocation using the predicted error covariance of each track.
In each slot, it weights each sensing link by the expected reduction in position uncertainty per unit of additional measurement information.
A consensus alternating direction method of multipliers (ADMM) algorithm coordinates the APs under per-user signal-to-interference-plus-noise ratio (SINR) requirements and per-AP power limits.
In simulations with 2 to 12 drones, CORDIS-Track reduces track failures by 58% to 64% relative to CORDIS-ADMM, our earlier method that weights all targets equally, and by 20% to 36% relative to a baseline that balances the SCNR across targets, with comparable coordination overhead and the SINR constraints met in at least 99.86% of the slots.
It also reduces the tracking error for frequently tracked targets and performs within 2.0 percentage points of a centralized solution on the same episodes.
