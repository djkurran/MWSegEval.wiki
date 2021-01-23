# MWSegEval –An image analysis toolbox for microwave breast images

***

## Abstract
MWSegEval is an image analysis toolbox that provides methods to automatically segment images into regions of interest corresponding to various tissue types. The segmentation leads to the decomposition of the breast interior into disjoint tissue masks An effective array of region and distance-based metrics are applied to compare masks extracted from reconstructed images and ground truth models. The quantitative results reveal the accuracy with which the geometric and dielectric properties are reconstructed, and are supplemented with qualitative information. Consequently, the toolbox provides a framework that effectively furnishes quantitative and qualitative assessment of regions that contain a specific tissue. The resulting information facilitates comparisons that provide valuable insight into complex issues that impact image quality. This document describes how to apply the toolbox methods to microwave breast medical images.

# Table of Contents
***

[1. Software requirements](https://github.com/djkurran/MWSegEval/wiki/1.-Software-requirements)

[1.1 Installation](https://github.com/djkurran/MWSegEval/wiki/1.-Software-requirements)

[1.2 Accessing MWSegEval toolbox through a Graphical User Interface (GUI)](https://github.com/djkurran/MWSegEval/wiki/1.-Software-requirements)

[2. Workflow](https://github.com/djkurran/MWSegEval/wiki/2.-Workflow)

[2.1 Input forward and reconstruction models for processing](https://github.com/djkurran/MWSegEval/wiki/2.1-Workflow-input-models)

[A. Rectangular mesh elements (Matlab)](https://github.com/djkurran/MWSegEval/wiki/2.1-Workflow-input-models)

[B. Triangular mesh elements](https://github.com/djkurran/MWSegEval/wiki/2.1-Workflow-input-models)

[2.2 Segment forward and reconstructed models into tissue masks](https://github.com/djkurran/MWSegEval/wiki/2.2-Workflow-Segment-models)

[A. Thresholding technique](https://github.com/djkurran/MWSegEval/wiki/2.2-Workflow-Segment-models)

[B. Automatic technique](https://github.com/djkurran/MWSegEval/wiki/2.2-Workflow-Segment-models)

[C. Comments on automatic segmentation technique](https://github.com/djkurran/MWSegEval/wiki/2.2-Workflow-Segment-models)

[D. Tissue artefact filtering](https://github.com/djkurran/MWSegEval/wiki/2.2-Workflow-Segment-models)

[2.3 Analyze tissue interfaces](https://github.com/djkurran/MWSegEval/wiki/2.3–2.6-Workflow-Analyze-models)

[2.4 Analyze geometric properties](https://github.com/djkurran/MWSegEval/wiki/2.3–2.6-Workflow-Analyze-models)

[2.5 Analyze dielectric properties](https://github.com/djkurran/MWSegEval/wiki/2.3–2.6-Workflow-Analyze-models)

[2.6 Output csv file of metric values of each tissue type](https://github.com/djkurran/MWSegEval/wiki/2.3–2.6-Workflow-Analyze-models)

[3. Video demonstrations](https://github.com/djkurran/MWSegEval/wiki/3.-Video-demonstrations)

[References](https://github.com/djkurran/MWSegEval/wiki/References)

[A.1. Appendix List of metrics applied to each tissue type](https://github.com/djkurran/MWSegEval/wiki/A.1.-Appendix-List-of-metrics)

[A.2. Appendix Detailed description of metrics](https://github.com/djkurran/MWSegEval/wiki/A.2.-Appendix-Description-of-metrics)

[A.3. Appendix Review of Microwave breast imaging](https://github.com/djkurran/MWSegEval/wiki/A.3.-Appendix-Review-of-microwave-breast-imaging)
