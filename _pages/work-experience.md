---
layout: archive
title: "Experience"
permalink: /work-experience/
author_profile: true
---

<style>
.experience-header {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: baseline;
    gap: 0 1em;
    margin-bottom: 0.5em;
}
.experience-date {
    font-style: italic;
    opacity: 0.75;
}
.page__content h4, .archive h4 {
    font-size: 1em;
    margin: 1.5em 0 0.5em;
    padding-left: 0.6em;
    border-left: 3px solid #52adc8;
}
</style>

## Research Experience

### Agentic AI for Autonomous Scientific Microscopy
<div class="experience-header">
<div><strong>ATHENA, NSF</strong></div>
<div class="experience-date">Oct 2026 – Present</div>
</div>

Electron-microscopy experiments depend on expert operators and scarce instrument time. I am part of a team working on AI agents that help run these experiments, built on an [open-source microscope control framework](https://github.com/pycroscopy/asyncroscopy).

- **Multi-agent system:** A LangGraph supervisor breaks a scientific goal into tasks and routes them to specialized agents, which work through each task by reasoning and calling tools.
- **Instrument control:** Agents operate the microscope through an MCP tool layer that discovers connected devices and exposes commands such as imaging, stage movement, and spectroscopy as typed tools, with restricted commands blocked.
- **Digital twins:** Physics-based simulated microscopes share one control interface with real instruments from different vendors, so agent workflows can be tested without instrument time.
- **Data and image analysis:** Images and spectra are saved to a shared data service, where agents can preview them and a segmentation service can analyze the images.

### Graduate Research Assistant
<div class="experience-header">
<div><strong>University of Tennessee, Knoxville</strong></div>
<div class="experience-date">Aug 2024 – Present</div>
</div>

#### Person Re-Identification

Recognizing the same person across cameras, days, and places is hard when people are partly hidden or change clothes.

- **Detection, tracking, and identification:** Develop a pipeline that finds people, follows them, and identifies them across cameras, days, and unseen sites.
- **Model development:** Research, train, and optimize models across the pipeline modules, with a focus on occlusion, clothing change, and sites not seen during training.

#### Causality and Counterexamples in Multimodal AI

A model can give the right answer about an event for the wrong reason. My dissertation focuses on causality and counterfactual reasoning in multimodal learning.

- **Shortcut learning:** Research whether multimodal systems infer the physical cause of an event or exploit shortcuts, and uncover shortcuts hidden in training and test data.
- **Causality of events:** Study how models reason about what caused an event and what would have happened otherwise.
- **Targeted counterexamples:** Show how targeted counterexamples address shortcut learning.

#### Trajectory Prediction and Traffic Simulation

- **Intention-aware prediction:** Developed MIAT, a transformer that predicts where vehicles will go by combining their motion history, their interactions with nearby vehicles, and the driver's intended maneuver. Published at IROS 2025. [[Paper]](https://arxiv.org/abs/2504.05059) [[Code]](https://github.com/cpraskoti/MIAT)
- **Results:** On real highway data (NGSIM), MIAT improved short-horizon predictions by up to 4.7% over other intention-aware methods. Tuning its intention awareness improved long-horizon predictions by 11.1%, with a modest drop in short-horizon performance.
- **Digital twins of road networks:** Implemented a platform that uses publicly available GIS data to build road networks in both 2D and 3D, including road elevation.
- **Traffic co-simulation:** The platform combines large-scale traffic flow with high-fidelity vehicle dynamics, so traffic policies can be tested in simulation.

#### Robotic Manipulation

- **Bimanual manipulation:** Worked on bimanual robot hands designed to grasp and sort surgical tools using vision-language-action models and imitation learning.
- **Simulation and training data:** Built a simulated surgical table with a robot arm and six instruments, used to teleoperate the arm and record images, robot states, and actions as training data. [[Code]](https://github.com/cpraskoti/scrubarm)

## Work Experience

### Graduate Teaching Assistant
<div class="experience-header">
<div><strong>Deep Learning Course, University of Tennessee</strong></div>
<div class="experience-date">Jan 2026 – May 2026</div>
</div>

- Teaching assistant for the Deep Learning course at the graduate and undergraduate level.

### Lead Machine Learning Engineer
<div class="experience-header">
<div><strong><a href="https://olivegroup.io/">Olive Group – Hiup Solutions</a></strong></div>
<div class="experience-date">Jul 2023 – Jul 2024</div>
</div>

- **Prompt-to-video generation:** Worked on a retrieval-augmented LLM pipeline that turns a prompt into a safety-training course video, for courses used by schools and industries in Europe.
- **Retrieval and asset compilation:** Used semantic similarity search over prompts, scripts, and media assets to find the right material, then streamlined text-to-speech and compiling the assets into the final video.
- **Document understanding:** Worked on OCR and information extraction for large book collections, using object detection and table recognition.
- **Technical leadership:** Led a team of 3 ML engineers through design reviews, experiments, code reviews, and deployment, working with full-stack, DevOps, and product teams on production releases.

### Machine Learning Engineer
<div class="experience-header">
<div><strong><a href="https://fusemachines.com/">Fusemachines</a></strong></div>
<div class="experience-date">Dec 2019 – Jul 2023</div>
</div>

- **Time-series forecasting:** Worked on a multivariate time-series pipeline to predict sales for a video-game publisher, covering 400+ SKUs across territories and platforms, from weeks to months ahead. It supported what-if analysis and promotion planning, and ran from feature engineering and model selection to backtesting and cloud deployment.
- **Conversational AI:** Worked on a conversational agent for a school-management platform that answers questions from a knowledge graph database, using intent classification and entity resolution. A beta version was used by 4 schools.
- **Biomedical discovery:** Worked with biopharma researchers to develop semi-supervised encoder–decoder models that find protein–disease associations in large biomedical datasets, for muscle-rejuvenation drug discovery.
- **Mentorship:** Mentored 8 ML apprentices in a 3-month program. Taught math foundations, Python, computer vision, NLP, and time series, and guided projects from design to deployment.

## Education

<div class="experience-header">
<div><strong>Ph.D., Computer Science</strong>, University of Tennessee, Knoxville</div>
<div class="experience-date">Aug 2024 – Present</div>
</div>
<div class="experience-header">
<div><strong>M.S., Computer Engineering (Data Science &amp; Analytics)</strong>, Tribhuvan University, Nepal</div>
<div class="experience-date">Jun 2022 – May 2024</div>
</div>
<div class="experience-header">
<div><strong>B.E., Electronics &amp; Communication Eng.</strong>, Tribhuvan University <em>(government merit scholarship)</em></div>
<div class="experience-date">Nov 2015 – Sep 2019</div>
</div>
