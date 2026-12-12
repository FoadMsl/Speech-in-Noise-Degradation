# Speech-in-Noise Degradation

### A Comparative Study of Speech Intelligibility Metrics and Automatic Speech Recognition Under Noisy Conditions

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![Platform](https://img.shields.io/badge/Platform-Google%20Colab-orange.svg)](https://colab.research.google.com/)

## Overview

How does background noise affect our ability to understand speech, and how accurately can automatic speech recognition (ASR) systems transcribe speech under noisy conditions?

This project investigates the degradation of speech intelligibility and automatic speech recognition performance in noisy environments. It presents a comparative and reproducible study of three evaluation approaches:

- **STOI (Short-Time Objective Intelligibility):** An objective measure designed to estimate speech intelligibility.
- **ESTOI (Extended Short-Time Objective Intelligibility):** An extended intelligibility metric designed to better account for certain complex distortions and modulations.
- **Whisper:** OpenAI's automatic speech recognition model, evaluated through its transcription performance under different noise conditions.

The experiments investigate how varying Signal-to-Noise Ratios (SNRs) and different noise types influence objective intelligibility scores and speech recognition accuracy.

The primary goal is to examine whether objective speech intelligibility metrics and modern ASR systems respond similarly to noise, and to understand the relationship between perceived intelligibility and machine transcription performance.

## Research Objectives

The main objectives of this project are:

1. Investigate the effect of different noise types on speech intelligibility.
2. Evaluate speech degradation across different Signal-to-Noise Ratio (SNR) levels.
3. Compare STOI and ESTOI scores under different noisy conditions.
4. Evaluate Whisper's speech recognition performance on noisy speech recordings.
5. Examine the relationship between objective intelligibility scores and ASR transcription accuracy.
6. Provide a reproducible experimental workflow for speech-in-noise analysis.

## Evaluation Metrics and Models

### 1. STOI

Short-Time Objective Intelligibility (STOI) is an objective metric used to estimate the intelligibility of degraded speech signals.

It produces a score between 0 and 1, where higher values generally indicate greater speech intelligibility.

### 2. ESTOI

Extended Short-Time Objective Intelligibility (ESTOI) is an extension of STOI that incorporates additional information about temporal and spectral dependencies.

It is particularly useful for investigating speech intelligibility under challenging noisy conditions.

### 3. Whisper

Whisper is an automatic speech recognition model developed by OpenAI.

Unlike STOI and ESTOI, which estimate speech intelligibility through signal-based comparisons, Whisper is evaluated based on its ability to recognize and transcribe speech.

This provides a complementary perspective on speech degradation by examining how noise affects an actual speech recognition system.

## Experimental Framework

The experimental framework investigates the impact of two major variables:

**1. Signal-to-Noise Ratio (SNR)**

SNR determines the relative strength of the speech signal compared to background noise.

Lower SNR values correspond to noisier conditions, while higher SNR values represent cleaner speech recordings.

**2. Noise Type**

Different background noise types can affect speech intelligibility in different ways. The project examines the influence of different noise conditions on both objective intelligibility measurements and ASR performance.

### Evaluation Workflow

The general experimental workflow is structured as follows:

1. Prepare the speech recordings.
2. Introduce background noise under different experimental conditions.
3. Generate noisy speech signals at different SNR levels.
4. Calculate STOI and ESTOI scores.
5. Process noisy speech recordings using Whisper.
6. Evaluate transcription performance against reference transcripts.
7. Compare the results across noise types and SNR levels.
8. Analyze and visualize the relationship between intelligibility scores and ASR performance.

## Repository Structure

```text
Speech-in-Noise-Degradation/
│
├── audio_examples/
│   └── Example audio recordings
│
├── data/
│   └── Experimental data
│
├── figures/
│   └── Generated plots and visualizations
│
├── results/
│   └── Experimental results
│
├── GPU_CUDA_Check.ipynb
│   └── GPU and CUDA environment verification
│
├── Speech_in_Noise_Colab_Notebook_Walkthrough.ipynb
│   └── Main experimental notebook and walkthrough
│
├── ProjectProposal_Speech-in-Noise-Degradation_FoadMoslem.pdf
│   └── Project proposal
│
├── Project_Speech-in-Noise-Degradation_FoadMoslem.pdf
│   └── Project report
│
├── LICENSE
│
└── README.md
```

## Getting Started

### Requirements

The experimental workflow is designed around Python and Jupyter/Google Colab notebooks.

Depending on the experimental configuration, the workflow uses tools and libraries for:

- Audio processing and manipulation
- Numerical computation
- Speech intelligibility evaluation
- Automatic speech recognition
- Data analysis and visualization
- GPU acceleration (where available)

### Running the Project

The recommended way to explore and reproduce the experiments is through Google Colab.

**Step 1. Clone the repository**

```bash
git clone https://github.com/FoadMsl/Speech-in-Noise-Degradation.git
cd Speech-in-Noise-Degradation
```

**Step 2. Open the main notebook**

Open `Speech_in_Noise_Colab_Notebook_Walkthrough.ipynb` using Jupyter Notebook or upload it to Google Colab.

**Step 3. Configure the environment**

Follow the notebook instructions to install the required dependencies and configure the execution environment.

**Step 4. Execute the experiments**

Run the notebook cells sequentially to follow the experimental workflow, evaluate speech under noisy conditions, and generate the corresponding results.

**Step 5. Explore the results**

Inspect the generated figures and experimental outputs in the `figures/` and `results/` directories.

## Results and Analysis

The project investigates the relationship between noise intensity, noise characteristics, speech intelligibility, and automatic speech recognition performance.

The main comparisons include:

- STOI versus SNR.
- ESTOI versus SNR.
- Whisper transcription accuracy versus SNR.
- The influence of different noise types on intelligibility.
- The relationship between objective intelligibility scores and ASR performance.

The generated visualizations and experimental outputs are available in the `figures/` and `results/` directories.

## Applications

This research is relevant to several areas of speech and audio engineering:

- Speech enhancement and noise reduction.
- Objective speech intelligibility assessment.
- Automatic speech recognition evaluation.
- Robust speech processing systems.
- Human-machine communication in noisy environments.
- Audio signal processing research.

## Documentation

Additional project documentation is available in the repository:

- **Project Proposal:** `ProjectProposal_Speech-in-Noise-Degradation_FoadMoslem.pdf`
- **Final Project Report:** `Project_Speech-in-Noise-Degradation_FoadMoslem.pdf`
- **Experimental Walkthrough:** `Speech_in_Noise_Colab_Notebook_Walkthrough.ipynb`

These resources provide further information about the research motivation, experimental methodology, implementation, and findings.

## Author

**Foad Moslem**

GitHub: [@FoadMsl](https://github.com/FoadMsl)

## License

This project is distributed under the MIT License. See the [LICENSE](LICENSE) file for more information.

## Acknowledgments

This project builds upon established research in objective speech intelligibility assessment and modern automatic speech recognition.

Relevant technologies include:

- STOI and ESTOI for objective speech intelligibility assessment.
- [OpenAI Whisper](https://github.com/openai/whisper) for automatic speech recognition.
- Python and Google Colab for experimental implementation and reproducibility.

---

*This project explores the relationship between speech intelligibility and automatic speech recognition performance under different noisy acoustic conditions.*
