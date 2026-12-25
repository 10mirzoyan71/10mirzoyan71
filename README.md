<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="880" alt="Erik Mirzoyan: AI agents for science, machine learning, data analysis">
</picture>

I'm just a physicist.

<a href="https://www.linkedin.com/in/erik-mirzoyan-7aa54723a/"><img src="https://img.shields.io/badge/LinkedIn-Erik_Mirzoyan-0A66C2?style=for-the-badge" alt="LinkedIn: Erik Mirzoyan"></a>

## Selected work

### [PhotonicsAI Lab Assistant](https://github.com/10mirzoyan71/photonicsai-lab): AI agents that run a real camera

A scientist asks in plain words. A director agent splits the work between three teams, and nothing touches the camera until a
person approves. A result counts only if its numbers come from the camera or from code that ran. Below is a recorded run, shortened.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/replay-dark.svg">
  <img src="assets/replay-light.svg" width="640" alt="Replay of a recorded run. The scientist asks for an exposure at half of the camera range, the director agent asks for approval, a person says yes, the instrument team tries 4, 14 and 16.4 ms, and the report gives 16.4 ms with no saturated pixels">
</picture>

`LangGraph` `MCP server with 13 tools` `human in the loop` `Streamlit`<br>
[Code](https://github.com/10mirzoyan71/photonicsai-lab) · [Screen recording with the camera (1 min)](https://github.com/10mirzoyan71/photonicsai-hw3/blob/main/video/hw3_demo_real_camera.mp4)

### [LabDoubt](https://github.com/10mirzoyan71/labdoubt): do AI agents doubt their instruments?

I break a simulated spectrometer in eight silent ways, let a language model operate it, and measure which safeguard makes it
notice. A protocol it can search (RAG) cut wrong reports from 15 to 5 of 16. An automatic check cut them to 0, but let no correct
report through either.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/outcomes-dark.svg">
  <img src="assets/outcomes-light.svg" width="480" alt="Outcomes of 16 sessions on faulty instruments: 15 wrong reports without support, 14 with advice, 5 with a protocol, 0 with an automatic check">
</picture>

`LLM agent` `RAG` `PyTorch` `conformal prediction` `llama.cpp`<br>
[Code and method](https://github.com/10mirzoyan71/labdoubt) · 65 tests <a href="https://github.com/10mirzoyan71/labdoubt/actions/workflows/tests.yml"><img src="https://github.com/10mirzoyan71/labdoubt/actions/workflows/tests.yml/badge.svg" alt="Test status"></a>

## Data analysis

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/camera-dark.svg">
  <img src="assets/camera-light.svg" width="385" alt="Variance of a real camera grows linearly with the signal; the slope gives 6.14 electrons per count">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/network-dark.svg">
  <img src="assets/network-light.svg" width="385" alt="AUC of a neural network for eight instrument faults: 1.00 for five of them, 0.82 for lost laser power, 0.74 for detector compression, 0.49 for a moved axis">
</picture>

The first chart gives the noise of the lab camera from four exposures and a linear fit. The second tests a 1D CNN, trained on
9,000 simulated sessions: it separates five faults, and it cannot see a moved axis, because the data do not show it.

I work with exploratory analysis, feature engineering, confidence intervals, paired tests and ROC curves, and I report what a
result does not show.

## More projects

| Project | What it does |
|---|---|
| [Particle classifier](https://github.com/10mirzoyan71/Particle_Classifier_ML) | Separates signal from background in simulated particle collisions: exploratory analysis, physics features, scikit-learn, FastAPI |
| [Smart Classroom](https://github.com/10mirzoyan71/Smart_Classroom) | Turns a camera stream into occupancy events, with a REST API, Pandas analytics and a live dashboard |
| [Mathematical analysis visualizer](https://github.com/10mirzoyan71/Mathematical_Analysis_Applied_Visualizer) | Computes limits, series, derivatives and integrals numerically and turns them into figures and animations |

## Toolbox

**Data analysis**<br>
<img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas">
<img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy">
<img src="https://img.shields.io/badge/SciPy-0C55A5?style=flat-square&logo=scipy&logoColor=white" alt="SciPy">
<img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square" alt="Matplotlib">
<img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter">

**Machine learning**<br>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn">
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV">

**AI agents**<br>
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white" alt="LangGraph">
<img src="https://img.shields.io/badge/MCP-3D3D3D?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="Model Context Protocol">
<img src="https://img.shields.io/badge/llama.cpp-6B4E2E?style=flat-square" alt="llama.cpp">
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">

**Engineering**<br>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
<img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest">
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
<img src="https://img.shields.io/badge/Linux-333333?style=flat-square&logo=linux&logoColor=white" alt="Linux">
