# Hi, I'm Mohamed Amine Macherki

Telecommunications engineer (ENET'Com Sfax, 2023) moving into **biomedical engineering**. I work on signal processing, image analysis and machine learning for health: biosignals such as ECG, PPG, breathing and voice, medical images, and honest evaluation of medical models.

Based in Tunis, Tunisia. **Open to master's and PhD positions, and research roles, in biomedical engineering.**

[![Medium](https://img.shields.io/badge/Medium-articles-black?logo=medium)](https://medium.com/@mohamedamine.macherki) [![LinkedIn](https://img.shields.io/badge/LinkedIn-profile-0A66C2?logo=linkedin)](https://www.linkedin.com/in/mohamed-amine-macherki-b62a65200/) [![Email](https://img.shields.io/badge/Email-IEEE-00629B)](mailto:mohamedamine.macherki@ieee.org)

<table>
<tr>
<td width="33%"><a href="https://github.com/MohamedAmineMacherki/retina-vessel-analysis"><img src="https://raw.githubusercontent.com/MohamedAmineMacherki/retina-vessel-analysis/main/figures/retina_1_vessels.png" alt="Retinal vessel segmentation"></a></td>
<td width="33%"><a href="https://github.com/MohamedAmineMacherki/ecg-12lead-infarction"><img src="https://raw.githubusercontent.com/MohamedAmineMacherki/ecg-12lead-infarction/main/figures/ecg12_1_median_beats.png" alt="12-lead ECG median beats after a myocardial infarction"></a></td>
<td width="33%"><a href="https://github.com/MohamedAmineMacherki/hrv-breathing-four-subjects"><img src="https://raw.githubusercontent.com/MohamedAmineMacherki/hrv-breathing-four-subjects/main/figures/hrv_2_spectra_breathing.png" alt="Heart rate variability spectra and breathing frequency"></a></td>
</tr>
<tr>
<td align="center">Retinal vessels</td>
<td align="center">12-lead ECG after a heart attack</td>
<td align="center">HRV and breathing</td>
</tr>
</table>

## Main projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/MohamedAmineMacherki/biosignal-toolkit"><b>biosignal-toolkit</b></a><br>
A Python library for ECG, PPG and heart rate variability: a full Pan–Tompkins QRS detector written from the 1985 paper, signal quality indices, HRV (time, frequency, entropy, DFA), pulse arrival time and ECG-derived respiration. 47 unit tests, run by GitHub Actions on every push. An ablation study shows which rules of the algorithm matter in noise.<br><br>
<a href="https://github.com/MohamedAmineMacherki/biosignal-toolkit"><img src="https://raw.githubusercontent.com/MohamedAmineMacherki/biosignal-toolkit/main/figures/toolkit_2_ablation.png" alt="Pan-Tompkins ablation under noise"></a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/MohamedAmineMacherki/cardiovascular-simulator"><b>cardiovascular-simulator</b></a><br>
A closed-loop model of the heart and circulation: time-varying elastance chambers, valves, systemic and pulmonary Windkessels. It reproduces Frank–Starling and the heart-rate limit, simulates heart failure, hypertension and aortic stenosis, and recovers contractility from a virtual vena cava occlusion. 19 physics and physiology tests.<br><br>
<a href="https://github.com/MohamedAmineMacherki/cardiovascular-simulator"><img src="https://raw.githubusercontent.com/MohamedAmineMacherki/cardiovascular-simulator/main/figures/sim_2_pv_loops.png" alt="Pressure-volume loops of five simulated hearts"></a>
</td>
</tr>
</table>

## Biomedical projects

Every project uses public data, runs with one command, and reports its limitations.

**Biosignals**

| Project | What it shows |
| --- | --- |
| [ecg-filtering-experiments](https://github.com/MohamedAmineMacherki/ecg-filtering-experiments) | Three ECG filters on a real recording, and how a strong high-pass distorts the ST segment |
| [ecg-qrs-detector](https://github.com/MohamedAmineMacherki/ecg-qrs-detector) | A Pan–Tompkins style QRS detector scored on 2,273 annotated beats and stress-tested with noise |
| [ecg-12lead-infarction](https://github.com/MohamedAmineMacherki/ecg-12lead-infarction) | ST levels, Q waves, T waves and the vectorcardiogram of a 12-lead ECG two days after a heart attack |
| [ecg-ppg-wearable-vitals](https://github.com/MohamedAmineMacherki/ecg-ppg-wearable-vitals) | Pulse (PPG) vs ECG heart rate, beat by beat, and how well breathing can be read from the ECG |
| [hrv-breathing-four-subjects](https://github.com/MohamedAmineMacherki/hrv-breathing-four-subjects) | Heart rate variability in four people at rest, and why slow breathing inflates the LF/HF ratio |
| [driver-stress-physiology](https://github.com/MohamedAmineMacherki/driver-stress-physiology) | Skin conductance, heart rate and breathing during real-world driving vs rest |

**Medical imaging**

| Project | What it shows |
| --- | --- |
| [retina-vessel-analysis](https://github.com/MohamedAmineMacherki/retina-vessel-analysis) | Retinal vessel segmentation, calibre and tortuosity, and microaneurysm detection in a diabetic retina |

**Evaluating medical models**

| Project | What it shows |
| --- | --- |
| [parkinsons-voice-subject-split](https://github.com/MohamedAmineMacherki/parkinsons-voice-subject-split) | How a random train/test split inflates Parkinson's voice classification by up to 30 points |
| [breast-cancer-screening-threshold](https://github.com/MohamedAmineMacherki/breast-cancer-screening-threshold) | Choosing a decision threshold that misses fewer cancers, and checking it on held-out data |

## Background

- Software and AI engineering: Java, Kotlin, Spring Boot, Angular, Python
- Speech recognition for low-resource dialects (Tunisian Derja) and small language models that run offline
- VR medical training platform (SOFLEARN), built with a medical university

## Skills

Python · NumPy · SciPy · pandas · scikit-learn · scikit-image · NeuroKit2 · WFDB (PhysioNet) · Matplotlib · pytest · GitHub Actions · signal processing · image processing · physiological modelling (ODEs) · Java · Kotlin · Spring Boot · Angular · Git

## Writing

Articles on biomedical signals and health AI: [medium.com/@mohamedamine.macherki](https://medium.com/@mohamedamine.macherki)

## Languages

Arabic (native) · French · English · German (telc B2)

## Contact

- Email: [mohamedamine.macherki@ieee.org](mailto:mohamedamine.macherki@ieee.org)
- LinkedIn: [Mohamed Amine Macherki](https://www.linkedin.com/in/mohamed-amine-macherki-b62a65200/)
- Medium: [@mohamedamine.macherki](https://medium.com/@mohamedamine.macherki)
