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

### Graduate Research Assistant
<div class="experience-header">
<div><strong>Agentic AI for Autonomous Scientific Microscopy (ATHENA, NSF)</strong></div>
<div class="experience-date">Oct 2026 – Present</div>
</div>

Electron-microscopy experiments depend on expert operators and scarce instrument time. I'm working on AI agents that help run these experiments, built on an [open-source microscope control framework](https://github.com/pycroscopy/asyncroscopy).

- **Multi-agent system:** Contribute to a system in which a LangGraph supervisor breaks a scientific goal into tasks for specialized agents, which work through each task by reasoning and calling tools.
- **Instrument control:** Contribute to an MCP tool layer through which agents discover connected devices and run imaging, stage movement, and spectroscopy as typed tools, with restricted commands blocked.
- **Digital twins:** Contribute to physics-based simulated microscopes that share one control interface with real instruments from different vendors, so agent workflows and image analysis can be tested without instrument time.
- **Data and image analysis:** Images and spectra are saved to a shared data service, where agents can preview them and a segmentation service can analyze the images.

### Graduate Research Assistant
<div class="experience-header">
<div><strong>University of Tennessee, Knoxville</strong></div>
<div class="experience-date">Aug 2024 – Present</div>
</div>

#### Person Re-Identification (IARPA, VLINCS)

Recognizing the same person across cameras, days, and places is hard when people are partly hidden or change clothes.

- **Long-term recognition:** Develop a pipeline that recognizes the same person across cameras, days, and unseen sites despite occlusion and clothing change.
- **Model development:** Train and optimize models for detection, tracking, and matching.

#### Causality and Counterexamples in Multimodal AI

A model can give the right answer about an event for the wrong reason. My Ph.D. research focuses on causality and counterfactual reasoning in multimodal models.

- **Shortcut learning:** Study whether multimodal models reason about cause and effect or rely on shortcuts, including shortcuts hidden in training and test data.
- **Causality of events:** Examine how models reason about what caused an event and what would have happened otherwise.
- **Targeted counterexamples:** Explore how targeted counterexamples can make that reasoning more reliable.

#### Machine Learning for Intelligent Transportation

- **Trajectory prediction:** Research trajectory prediction in mixed traffic, where autonomous and human-driven vehicles share the road. Developed MIAT, a transformer that combines a vehicle's motion history, its interactions with nearby vehicles, and the driver's intended maneuver. Published at IROS 2025. [[Paper]](https://arxiv.org/abs/2504.05059) [[Code]](https://github.com/cpraskoti/MIAT)
- **Digital twins of road networks:** Built a platform that turns publicly available GIS data into digital twins of road networks in both 2D and 3D, including road elevation.
- **Traffic co-simulation:** The platform combines large-scale traffic flow with high-fidelity vehicle dynamics, for machine learning and for testing traffic policies in simulation.

#### Embodied AI for Medical Robotics

- **Bimanual manipulation:** Worked on bimanual robot hands designed to grasp and sort surgical tools using vision-language-action models and imitation learning.
- **Digital twin and training data:** Built a simulated surgical table with a robot arm and six instruments, used to teleoperate the arm and record images, robot states, and actions as training data.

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

- **Prompt-to-video generation:** Developed a retrieval-augmented LLM pipeline that turns prompts into safety-training videos for schools and industries in Europe.
- **Retrieval and asset compilation:** Used semantic similarity search over prompts, scripts, and media assets to find the right material, and automated text-to-speech and assembly of the final video.
- **Document understanding:** Worked on OCR and information extraction for large book collections, using object detection and table recognition.
- **Leadership and collaboration:** Led ML work from design to deployment through cross-functional collaboration with diverse full-stack, product, and management teams, and helped recruit and interview new engineers.

### Machine Learning Engineer
<div class="experience-header">
<div><strong><a href="https://fusemachines.com/">Fusemachines</a></strong></div>
<div class="experience-date">Dec 2019 – Jul 2023</div>
</div>

- **Time-series forecasting:** Developed multivariate sales-forecasting pipelines for 400+ video-game SKUs across territories and platforms at week-to-month horizons. The work ran from feature engineering and model selection to backtesting and cloud deployment, and supported what-if analysis for promotion planning.
- **Biomedical discovery:** Developed semi-supervised encoder–decoder models on large-scale labeled and unlabeled biomedical data for biopharma researchers to find protein–disease associations for muscle-rejuvenation drug discovery.
- **Conversational AI:** Developed a school-management Q&A agent combining intent classification, entity resolution, and retrieval over a knowledge layer of graph and relational data. Delivered a beta release used by 4 schools.
- **Mentorship:** Mentored 8 ML apprentices in a 3-month program covering math foundations, Python, computer vision, NLP, and time-series modeling, and guided hands-on projects from design to deployment.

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
