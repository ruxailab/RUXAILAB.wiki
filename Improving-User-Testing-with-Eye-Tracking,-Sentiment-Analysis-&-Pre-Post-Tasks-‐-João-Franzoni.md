# <img align="center" width="60px" src="https://en.opensuse.org/images/9/91/Gsocsun.png"> GSoC 2025 - Final Work Report: Improving User Testing with Eye Tracking, Sentiment Analysis & Pre/Post Tasks

## Contributor Info

<div container>
<table>
<tr>
<td width="600px">
• **Name:** João Franzoni <br />
• **Organization:** <a href="https://github.com/ruxailab" target="_blank">RUXAILAB</a><br />
• **Email:** <a href="mailto:joaofranzoni@example.com" target="_blank">joaofranzoni@example.com</a><br />
• **GitHub:** <a href="https://github.com/joaofranzoni" target="_blank">joaofranzoni</a><br />
• **Country:** Brazil
</td>
<td>
<a href="https://github.com/joaofranzoni"><img src="https://github.com/joaofranzoni.png" height="250px" width="250px;" alt="João Franzoni"/></a>
</td>
</tr>
</table>
</div>

## Mentors' Info

- **Mentor:** [Marc Gonzalez Capdevila](https://github.com/marcgc21)  
- **Mentor:** Julio Manoel

## Project Details

### Project Title
Improving User Testing with Eye Tracking, Sentiment Analysis & Pre/Post Tasks

### GSoC Project Page
- [GSoC 2025 with RUXAILAB](https://summerofcode.withgoogle.com/programs/2025/projects/gZbjuWuX)

### Project Summary
This project enhanced RUXAILAB, an open-source platform for usability evaluation, by integrating three major components:

1. **Eye Tracking** – Affordable, webcam-based gaze tracking for real-time attention visualization (heatmaps, gaze paths).  
2. **Sentiment Analysis** – Multimodal detection using facial expression recognition and NLP to infer user emotions during tests.  
3. **Pre/Post-Test Tasks** – Configurable forms for evaluating usability (SUS, NASA-TLX) and cognitive load, before and after experiments.

These integrations allow richer, data-driven usability testing with combined qualitative and quantitative insights. The system was built using a modular, API-first, and user-centered approach, including support for real-time analytics and integration with RUXAILAB workflows.

### Project Technologies
- **Programming:** Python, JavaScript  
- **Frameworks:** Flask, Vue.js, Vuetify  
- **Machine Learning:** PyTorch  
- **Deployment & DevOps:** Docker, Firebase  
- **Topics:** Machine Learning, Eye Tracking, Sentiment Analysis, UX Research, HCI, Usability Testing  

---

## Work Summary

### 1. Eye Tracking Module
Developed a full eye-tracking system with:

- Real-time iris detection and gaze estimation  
- Heatmaps and gaze path overlays on test interfaces  
- Calibration interface as standalone and integrated with RUXAILAB  
- Streaming gaze data to analytics dashboards  
- **Key PRs:**
  - [Eye Tracking Module - Full Capture, Calibration & Real-Time Visualization Integration #951](https://github.com/ruxailab/RUXAILAB/pull/951)  
  - [Eye-Tracking Calibration Interface – Standalone & RUXAILAB Integration #82](https://github.com/ruxailab/web-eye-tracker-front/pull/82)  
  - [Update and Simplification of Gaze Tracking Prediction Pipeline #41](https://github.com/ruxailab/eye-tracker-api/pull/41)

---

### 2. Sentiment Analysis Integration
- Facial sentiment detection using ML models deployed via API  
- Integrated with RUXAILAB to capture user emotions in real-time during tasks  
- Optimized pipelines to reduce latency and improve accuracy  
- **Key PRs:**
  - [Facial Sentiment Analysis Integration and Visualization #1007](https://github.com/ruxailab/RUXAILAB/pull/1007)  
  - [Facial Sentiment Optimization and RuxaiLab Integration #1](https://github.com/ruxailab/facial-sentiment-analysis-api/pull/1)  
  - [Fix Audio Sentiment Analysis to the new structure of tests and enhance UX #1005](https://github.com/ruxailab/RUXAILAB/pull/1005)

---

### 3. Pre/Post-Test Task Forms
- Implemented customizable forms for SUS, NASA-TLX, and cognitive load assessment  
- Enabled integration with session analytics and results export  
- Supported real-time collection and visualization of user responses  

---

### 4. Docker & Backend Improvements
- Standardized API endpoints for batch predictions and gaze tracking  
- Simplified deployment via Docker for reproducibility  
- Optimized data pipelines for eye tracking and sentiment analysis  

---

### 5. Contributions & Commits
- **Total PRs submitted:** 6 major PRs for core functionalities  
- **Commits on main RUXAILAB repository:** +866 commits  
- **Notable Work:** End-to-end integration of new modules, API-first architecture, and real-time analytics

---

## Pull Requests Summary

| PR Title | Repository | Link |
|----------|-----------|------|
| Facial Sentiment Analysis Integration and Visualization | RUXAILAB | [#1007](https://github.com/ruxailab/RUXAILAB/pull/1007) |
| Fix Audio Sentiment Analysis & Enhance UX | RUXAILAB | [#1005](https://github.com/ruxailab/RUXAILAB/pull/1005) |
| Eye Tracking Module - Full Capture, Calibration & Real-Time Visualization Integration | RUXAILAB | [#951](https://github.com/ruxailab/RUXAILAB/pull/951) |
| Eye-Tracking Calibration Interface – Standalone & RUXAILAB Integration | Web Eye Tracker Front | [#82](https://github.com/ruxailab/web-eye-tracker-front/pull/82) |
| Update and Simplification of Gaze Tracking Prediction Pipeline | Eye Tracker API | [#41](https://github.com/ruxailab/eye-tracker-api/pull/41) |
| Facial Sentiment Optimization and RuxaiLab Integration | Facial Sentiment Analysis API | [#1](https://github.com/ruxailab/facial-sentiment-analysis-api/pull/1) |

---

## Results & Achievements
- Complete integration of eye tracking and sentiment analysis into RUXAILAB  
- Real-time visualization of gaze and emotional metrics  
- Modular and scalable architecture enabling future feature additions  
- Extensive documentation for API usage, deployment, and calibration  
- Open-source contributions with +866 commits to RUXAILAB  

---

## Future Work
- Additional metrics for cognitive load  
- Enhanced AI models for sentiment analysis and gaze prediction  
- Automated analysis dashboards for post-test evaluation  
- Community-driven extensions for other usability tests  

---

## Conclusion
My GSoC 2025 project successfully enhanced RUXAILAB with eye tracking, sentiment analysis, and pre/post-test tasks, bridging qualitative and quantitative usability testing. The contributions made the platform more robust, data-driven, and community-ready for real-world UX research.  

I am grateful to my mentors, Marc Gonzalez Capdevila and Julio Manoel, and the RUXAILAB community for guidance and support. This experience strengthened my skills in machine learning, web development, UX research, and open-source collaboration.
