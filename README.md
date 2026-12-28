<p align="center">
  <img src="assets/workbench.jpg" width="100%" alt="A pixel art workbench overlooking Seoul, with a neural network diagram, an AI board connected to a camera, and a systems terminal">
</p>

I’m **Hye-Young Wang**, an undergraduate studying AI at Hansung University in Seoul. I build small vision and language models and explore how they run on embedded devices.

## What I’m exploring

- **Deep learning architectures** · How looped Transformers reuse layers and how mixture-of-experts models route tokens.
- **On-device AI** · How quantization affects inference time and memory use on Jetson and Raspberry Pi.
- **Systems programming** · How Linux processes share camera frames and how CUDA kernels access memory.

## First-author papers

- [Explainable fine-grained feature enhancement framework for strawberry diagnostic decision making](https://doi.org/10.3389/fpls.2026.1941698)  
  *Frontiers in Plant Science* · 2026
- [MNFF: Multi-nonlinear feature fusion framework for edible insect quality classification](https://doi.org/10.1016/j.rineng.2026.110313)  
  *Results in Engineering* · 2026

## Selected projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/BDP-Galaxy/MultiModalHateSpeech"><img src="assets/multimodal-hate-speech.jpg" width="100%" alt="BDP Galaxy · Multimodal Hate Speech Detection"></a>
      <p><a href="https://github.com/BDP-Galaxy/MultiModalHateSpeech"><strong>Multimodal Hate Speech Detection</strong></a></p>
      Our BDP Galaxy team combined post text, images, and text extracted from images using cross-attention and a learned gate. We tested which words and image regions influenced the model’s predictions.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/BDP-Galaxy/MultiModalHateSpeech/blob/main/results/plots/resnet50_bert_proposed_pr_curve.png"><img src="assets/bdp-average-precision.svg" width="100%" alt="ResNet-50 and BERT achieved a micro-average AP of 0.612 across 45,101 out-of-fold predictions. Open the original precision–recall curves."></a>
      <p align="center"><a href="https://github.com/BDP-Galaxy/MultiModalHateSpeech/blob/main/notebooks/03_model_training.ipynb">Model</a> · <a href="https://github.com/BDP-Galaxy/MultiModalHateSpeech/blob/main/notebooks/06_xai_faithfulness.ipynb">Grad-CAM &amp; LIME</a> · <a href="https://github.com/BDP-Galaxy/MultiModalHateSpeech/blob/main/notebooks/07_make_plots.ipynb">Evaluation</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/DoMaBaem/Mini-Motif-VL"><img src="https://raw.githubusercontent.com/DoMaBaem/Mini-Motif-VL/main/docs/figures/mini-motif-vl-banner.jpg" width="100%" alt="Mini-Motif-VL project banner"></a>
      <p><a href="https://github.com/DoMaBaem/Mini-Motif-VL"><strong>Mini-Motif-VL</strong></a></p>
      This 180M-parameter Korean–English vision-language model was trained from scratch. It merges 196 image patches into 49 visual tokens.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/DoMaBaem/alkong-yakkong"><img src="https://raw.githubusercontent.com/DoMaBaem/alkong-yakkong/main/assets/alkong-yakkong-banner.jpg" width="100%" alt="Alkong Yakkong project banner"></a>
      <p><a href="https://github.com/DoMaBaem/alkong-yakkong"><strong>Alkong Yakkong</strong></a></p>
      We built a Korean dataset of 1,000 medication safety questions and tested when a model should explain, ask a follow-up question, or abstain.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/DoMaBaem/ai-wildlife-observer"><img src="https://raw.githubusercontent.com/DoMaBaem/ai-wildlife-observer/main/docs/images/observer.svg" width="100%" alt="AI Wildlife Observer project banner"></a>
      <p><a href="https://github.com/DoMaBaem/ai-wildlife-observer"><strong>AI Wildlife Observer</strong></a></p>
      A Raspberry Pi 4 tracks selected species with a pan–tilt camera, logs sightings, and answers questions about them in Korean.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/DoMaBaem/boodi-buddy"><img src="https://raw.githubusercontent.com/DoMaBaem/boodi-buddy/main/docs/assets/boodi-banner.png" width="100%" alt="Boodi Buddy project banner"></a>
      <p><a href="https://github.com/DoMaBaem/boodi-buddy"><strong>Boodi Buddy</strong></a></p>
      In this Tamagotchi-style game, players raise a Hansung University mascot. The mascot regains energy based on how long players walk on campus, as tracked by GPS. I built the Arduino firmware and web dashboard for our three-person team.
    </td>
  </tr>
</table>

## Languages and tools

<p>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/python/python-original.svg" alt="Python" title="Python" height="32">&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/c/c-original.svg" alt="C" title="C" height="32">&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/cplusplus/cplusplus-original.svg" alt="C++" title="C++" height="32">&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/java/java-original.svg" alt="Java" title="Java" height="32">&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/javascript/javascript-original.svg" alt="JavaScript" title="JavaScript" height="32">&emsp;&emsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/pytorch/pytorch-original.svg" alt="PyTorch" title="PyTorch" height="32">&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/opencv/opencv-original.svg" alt="OpenCV" title="OpenCV" height="32">&emsp;&emsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/linux/linux-original.svg" alt="Linux" title="Linux" height="32">&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/git/git-original.svg" alt="Git" title="Git" height="32">&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/raspberrypi/raspberrypi-original.svg" alt="Raspberry Pi" title="Raspberry Pi" height="32">&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/arduino/arduino-original.svg" alt="Arduino" title="Arduino" height="32">
</p>

## GitHub activity

[![363 commits across nine public project repositories from January 1 to December 28, 2026. Python is the primary language in five.](assets/activity.svg)](https://github.com/DoMaBaem?tab=repositories)

<sub>My commits on the default branches of public projects, including forks. Languages are counted by repository.</sub>
