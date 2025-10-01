# WaveMamba-Net

Small Ship Target Detection in Large-Scale Remote Sensing Images Based on Wavelet Structure Enhancement and Mamba Sequence Modeling

## 📖 Introduction
WaveMamba-Net is a novel detection framework designed for **small ship target detection in large-swath remote sensing images**.  
It integrates **wavelet-domain enhancement** and **Mamba sequence modeling** to address challenges such as:
- Low spatial resolution
- Complex backgrounds
- Loss of contextual information
- Weak small target representations

## 🚀 Key Features
- **Dual-Branch Enhancement Fusion (DBEF):**
  - Main branch: Wavelet decomposition + Ship Information Degree (SID) guidance + Mamba for long-range dependency modeling.
  - Auxiliary branch: Cross-Directional Convolution (CDConv) to enhance local texture and edge features.
- **Multi-scale Reconstruction & Saliency Enhancement:**
  - Progressive upsampling with PixelShuffle + DBEF to restore small target structures.
- **Wavelet-Domain Loss:**
  - Stationary Wavelet Transform (SWT)-based loss to preserve edge details and high-frequency information.



## 📈 Results
<p align="center">
  <img src="detection.jpg" width="90%"/>
</p>


📭 Contact
If your have any comments or questions, feel free to contact chenyantong@dlmu.edu.cn.
