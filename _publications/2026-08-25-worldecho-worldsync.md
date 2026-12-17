---
title: "Do Robotic World Models Really Follow Actions? Diagnosing and Aligning Action-Conditioned Generation for Policy Learning"
collection: publications
category: conferences
selected_order: 1
project_id: worldecho-worldsync
project_name: WorldEcho / WorldSync
image: /assets/research/worldecho-overview.png
image_width: 3200
image_height: 1673
permalink: /publication/2026-worldecho-worldsync/
authors: "Sixiang Chen, Jiaming Liu, Jixian Wu, Yichen Guo, Tinghao Wang, Siyuan Qian, Hao Chen, Jiajun Cao, Jian Tang, Shanghang Zhang"
date: 2026-08-25
year: 2027
venue: "ICLR"
status: "accepted"
arxiv_id: "2608.24885"
doi: "10.48550/arXiv.2608.24885"
paperurl: "https://arxiv.org/abs/2608.24885"
projecturl: "https://siriyep.github.io/worldecho-worldsync-project-page/"
huggingfaceurl: "https://huggingface.co/datasets/YICHEN013/WorldEcho"
huggingfacestatus: "Private dataset"
huggingfacenote: "Dataset access is currently restricted; data upload is pending."
review:
  venue: "ICLR 2027"
  scores: "4/4/3"
  rank: "1%"
excerpt: "WorldEcho diagnoses action following beyond expert demonstrations; WorldSync improves action-conditioned generation for more reliable policy learning."
---

WorldEcho evaluates whether action-conditioned robotic world models follow expert and off-expert actions. It combines visual integrity checks with SE(3) end-effector trajectory alignment, distinguishing visually plausible action mismatches from invalid generated rollouts.

WorldSync improves action following through broader action coverage, an Action-Forcing Expert that grounds intermediate video representations in robot dynamics, and intervention-effect supervision. Experiments on RoboTwin and real-robot tasks show improvements in action following and downstream policy learning.

This entry describes the arXiv preprint released on August 25, 2026.
