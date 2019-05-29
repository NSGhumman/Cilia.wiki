# Problem
Cilia are microscopic hair like structure that protrude form cell bodies. This project aims to implement methods to segment cilia pixels from a cell body video (a series of images). Presently, this project implements just one method - a statistical approach to distinguish cilia pixels from the static background. To get a feel for the problem, it would be adviseable to explore the project dataset that's in the `files/` directory. Full problem definition can be accessed (here)[https://github.com/dsp-uga/sp19/blob/master/projects/p2/project2.pdf].

# Solution
## Variance Thresholding
This solution itself is again well described in the problem definition. The idea of observing pixel variance for the purpose of segmentation was indeed sound as can be observed in the following sample figure that plots variance heat-map alongside the ground truth mask: 
<img align="center" src="https://i.ibb.co/svLpBDZ/4aaac861e9b8f93669df8aa8bec8c0668675c108c6357c66c0b9b872ea6e165a.png" alt="Variance Heat Map vs Ground-truth Mask">

Cilia pixels exhibit high variance in their greyscale values as compared with background or cell pixels which are relatively static. This could be used as a means for classification by picking some subset of pixels from the image based on their variance. The mean pixel variance was found to be a good threshold for segmenting cilia pixels from noise. Observe the following sample plot: 
<img align="center" src="https://i.ibb.co/4mPYQ4g/3cacc8c4b2c2a4bc855351483da5d0e872224ccdd0dfc5d6fe63a95f28547401.png" alt="Pixel variance and the mean line">

The mean line does a reasonable job of segmentation. This was the principle behind the algorithm. The accuracy yielded on the testing dataset was ~23.5%.
