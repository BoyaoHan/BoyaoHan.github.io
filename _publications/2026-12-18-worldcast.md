---
title: "WorldCast: Distributed Multiplayer World Models"
authors: "Ziyang Ye, Junchao Huang, Evelyn Zhang, Zhihao Xie, Ruicheng Zhang, Boyao Han, Litao Ban, Ziye Wang, Xinting Hu, Shaoshuai Shi, Zhuotao Tian, Li Jiang"
collection: publications
category: conferences
permalink: /publication/2027-worldcast
excerpt: 'WorldCast is a distributed multiplayer world model: each player runs a local video generator and state model, and clients exchange only player and scene states. Camera-aligned player state fields and shared scene state keep independently controlled views consistent in real time on Counter-Strike 2.'
date: 2026-12-18
year: 2027
display_order: 5
venue: 'International Conference on Learning Representations (ICLR), 2027'
paperurl: 'https://arxiv.org/abs/2610.12412'
media: '/images/publications/worldcast-teaser.jpg'
media_type: 'image'
media_alt: 'WorldCast: three clients on separate machines generate independently controlled, consistent views of a shared world'
citation: 'Ziyang Ye, Junchao Huang, Evelyn Zhang, Zhihao Xie, Ruicheng Zhang, Boyao Han, Litao Ban, Ziye Wang, Xinting Hu, Shaoshuai Shi, Zhuotao Tian, Li Jiang. (2027). &quot;WorldCast: Distributed Multiplayer World Models.&quot; <i>International Conference on Learning Representations (ICLR)</i>.'
---

## Abstract

Multiplayer world models must generate independently controlled views with consistent representations of both players and their shared environment. Most existing approaches coordinate multiple players through joint multi-view generation, whose cost grows with each additional player. We present **WorldCast**, a distributed multiplayer world model in which each player runs a local client comprising a video generator and a state model. Using recorded player positions and map geometry during training, the state model estimates the player's position from generated video and control inputs. Clients exchange player states and project them into camera-aligned player state fields that guide where and how other players are rendered. Shared scene state enables clients to reuse one another's generated observations to maintain consistent scene appearance across views. Experiments on Counter-Strike 2 demonstrate WorldCast's consistency, real-time performance, and distributed scalability. The camera-aligned player state field improves player rendering rates by over an order of magnitude over joint-generation methods, while shared scene state improves visual consistency over whole rounds. Each client runs in real time and exchanges only player and scene states, enabling scalable multiplayer generation without a centralized computational bottleneck. Image quality remains stable over hour-long rollouts.

## BibTeX

```bibtex
@inproceedings{ye2027worldcast,
  title     = {WorldCast: Distributed Multiplayer World Models},
  author    = {Ye, Ziyang and Huang, Junchao and Zhang, Evelyn and Xie, Zhihao and Zhang, Ruicheng and Han, Boyao and Ban, Litao and Wang, Ziye and Hu, Xinting and Shi, Shaoshuai and Tian, Zhuotao and Jiang, Li},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2027},
  eprint    = {2610.12412},
  archivePrefix = {arXiv},
  primaryClass = {cs.CV},
  url       = {https://arxiv.org/abs/2610.12412}
}
```
