# Appendix A.2 - Description of metrics

***

![](https://github.com/djkurran/MWSegEval/blob/main/figures/figureA.2.1.png)

Figure A.2.1. Regions of the reconstructed and reference masks used to form performance metrics. Regions that denote True positive (TP), False Postive (FP), False negative (FN), and True Negative (TN) are shown. The region of interest is the region contained in the box that bounds the union of the reconstructed and reference masks.

![](https://github.com/djkurran/MWSegEval/blob/main/figures/figureA.2.2.png)

Figure A.2.2. Illustration of the artifact rejection ratio and the ratio of reference tissue detected measures. (a) Reference mask (red) and reconstructed mask (black) intersect forming region of intersection (dark red). (b) Pixels outside region of intersection and reference region used to calculate artifact rejection ratio. (c) Region of intersection used to calculate true positive ratio.

# 1. Analysis of geometric properties of reconstructed tissue masks

***

The reference and reconstructed masks contain geometric property information. Therefore, metrics are applied to these regions to evaluate the accuracy with which the geometric properties of the underlying structures are reconstructed. When applying the metrics, the masks are evaluated within a region of interest defined as the box that bounds the union between the reference and reconstructed masks and is shown in figure A.2.1. Each contour and associated region is compared with nearest reference contour and region.

The accuracy of the geometric properties of the underlying structures of the reconstructed regions is measured with the similarity between the reference and reconstructed masks using the normalized cross-correlation function given by,
![](https://github.com/djkurran/MWSegEval/blob/main/figures/equationA.2.1.png)
where the two 2D masks to be compared are vectorized. The *xcorrGeo* value varies from 0 (no similarity) to 1 (perfect similarity). Distortion of the structure and the presence of artifacts decrease the value of the metric.

The goodness of fit between the reference and reconstructed masks is evaluated with the normalized root mean square error (NRMSE) cost function and is evaluated with,
![](https://github.com/djkurran/MWSegEval/blob/main/figures/equationA.2.2.png)
The NRMSE costs vary from –infinity (bad fit) to 1 (perfect fit).

The Jaccard similarity coefficient is defined as the size of the intersection (i.e., portion of the reconstructed region that is in agreement with the reference region) divided by the size of the union (portions that are in both the reconstructed or reference region) of the regions (figure A.2.1), and is evaluated with,
![](https://github.com/djkurran/MWSegEval/blob/main/figures/equationA.2.3.png)

The Dice similarity coefficient is defined as the size of the intersection divided by the average size of the reconstructed and reference regions, and is given by,
![](https://github.com/djkurran/MWSegEval/blob/main/figures/equationA.2.4.png)
The Dice and Jaccard coefficients are referred to as ‘overlap metrics’ and are similar except that the Dice measure gives twice the weight to agreements. The metrics are reviewed in (V. Thada and V. Jaglan, IJIET, 2013) and suggest that neither metric is superior to the other.

The ratio of detection (RD) metric measures the proportion of the reference mask that has been correctly reconstructed (see figure A.2.2), and is defined as:
![](https://github.com/djkurran/MWSegEval/blob/main/figures/equationA.2.5.png)
where |∙| is the cardinality of non-zero pixels within a mask. The measure implies sensitivity of the reconstruction algorithm to the reference tissue. Values close to zero imply that the algorithm is insensitive to the reference tissue, as a very small proportion of the reference tissue is reconstructed correctly within the reference region. Conversely, values close to 1 imply that the reconstruction algorithm is sensitive to the reference tissue, as most of the reference tissue is correctly reconstructed within the reference region.

The artifact rejection ratio (AR) metric measures the proportion of tissue incorrectly reconstructed as reference tissue outside the reference region and is given by,
![](https://github.com/djkurran/MWSegEval/blob/main/figures/equationA.2.6.png)
where |𝐫𝐞𝐟_𝐦𝐚𝐬𝐤∩𝐫𝐞𝐜_𝐦𝐚𝐬𝐤| is the cardinality of non-zero pixels that are in both the reference and reconstructed masks. The measure implies the specificity of the reconstruction algorithm to the reference tissue. For example, there may be artifacts in the fat and glandular regions of the reconstructed image having the same dielectric properties as malignant tissue that decrease the value of the AR. Hence, small or negative values of AR indicate that a large proportion of tissue has been incorrectly reconstructed as malignant tissue outside the tumor region. Conversely, values close to 1 imply that only a small proportion of the malignant tissue is reconstructed outside the tumor region. That is, there are very few artifacts in the fat and glandular regions incorrectly reconstructed as malignant tissue.

The specificity of the reconstruction algorithm is measured directly with,
![](https://github.com/djkurran/MWSegEval/blob/main/figures/equationA.2.7.png)
where the true negative pixels (TN) are all pixels in the region of interest that are not in the reference or reconstructed masks (figure A.2.1). For the fat region, the region of interest is the breast interior (i.e., inside the skin-fat interface). For the glandular, and malignant tissue, the region of interest is a box that bounds both the reference and reconstructed tumor masks (figure A.2.1). This measure is dependent on the size of the region of interest. This means that the larger the region of interest, the closer the value of the measure is to 1. Hence, large values due to a large region of interest relative the reconstructed and reference masks may not be reflective of the presence of artifacts that degrade image quality.

The precision of the reconstruction algorithm is measured with,
![](https://github.com/djkurran/MWSegEval/blob/main/figures/equationA.2.8.png)
and is the proportion of the reconstructed mask that has been correctly reconstructed as the reference tissue.

A radiologist may use the microwave/acoustic imaging tool for radiation planning. For this scenario, the shape fidelity of the outline of the tumor reconstructed by the microwave imaging technique to the true lesion is important. The ‘overlap ratio’ metrics are relatively insensitive to under or over estimation of the tumor region (V. Thada and V. Jaglan, IJIET, 2013), so they may not be appropriate for evaluating the effectiveness of the modality for shape fidelity. For this application, the Hausdorff metric may be more useful. For example, it is particularly sensitive to the ‘panhandle problem’ as described in (D. Huttenlocher, et. al. IEEE Trans. Pattern Anal. Mach. Intell, 1993). The ‘panhandle problem’ refers to the scenario where the reconstructed region deviates from the reference region over some local region (e.g., along the margins of a tumor) that doesn't take up much area, but results in a large shape difference. The Hausdorff metric is also sensitive to cases where there are sub-regions within the reconstructed region are disconnected but are incorrectly identified as part of the reference region (D. Huttenlocher, et. al. IEEE Trans. Pattern Anal. Mach. Intell, 1993).

![](https://github.com/djkurran/hello_world/blob/master/figures/figureA.2.3.png)
Figure A.2.3. Computing Hausdorff forward distance. Edge point a1 on the reconstructed mask interface is selected. The distance between this point and all points *(b1, b2, …, bN)* extracted from the interface of the reference mask are computed and the minimum all these distances is selected. This process is repeated for all points on the reconstructed interface. The maximum of these distances is the Hausdorff forward distance.

Points extracted from the interfaces (or edges) of the reconstructed and reference masks are denoted as **rec** = *{a1, a2, …, aNa}* and **ref** = *{b1, b2, …,bNb}*, respectively. The extracted edge points spatially characterize the shape of the reconstructed and reference masks. Accordingly, the Hausdorff distance provides a method to evaluate how closely the shape of the reconstructed mask matches the shape of the reference mask. It is assumed that the distance between the points in **ref** and **rec** is defined by the Euclidean distance (or the *L<sub>2</sub>* norm) given by,
![](https://github.com/djkurran/hello_world/blob/master/figures/equationA.2.9.png)

This measure is then used to evaluate the distance between a point 𝑎∈*𝐫𝐞𝐜* and a set of points along the contour of the reference region, and is defined by,
![](https://github.com/djkurran/hello_world/blob/master/figures/equationA.2.10.png)

The metric expressed by (A.2.10) is illustrated in figure A.2.3. This process is repeated for all edge points of the reconstructed mask, and the maximum distance (or mismatch) is selected. This is the Hausdorff forward distance, and is expressed as,
![](https://github.com/djkurran/hello_world/blob/master/figures/equationA.2.11.png)
The Hausdorff forward distance identifies the point on the reconstructed interface that is furthest from any point on the reference interface and measures the distance from a nearest neighbour on the reference interface using the Euclidean distance. That is, (A.2.11) ranks each point on the reconstructed contour based on the distance to the nearest point on the reference contour and used the largest ranked point as the distance. This point can be interpreted as the most mismatched point. Hence, all other points on the interface of the reconstructed mask, must be within this distance.

Similarly, the Hausdorff reverse distance is evaluated by applying the same procedure for each of the edge points of the reference mask. That is, 
![](https://github.com/djkurran/hello_world/blob/master/figures/equationA.2.12.png)

The Hausdorff distance combines the forward and reverse distances and is computed with,
![](https://github.com/djkurran/hello_world/blob/master/figures/equationA.2.13.png)
The Hausdorff distance measures the degree of mismatch between the two sets by measuring the distance of the point on the reconstructed interface that is furthest from any point on the reference interface and visa versa. 

In practice, taking the maximum of all the distances may provide a misleading indication of the mismatch between the shapes of the reconstructed and reference masks. For example, a segmentation error may manifest as an outlier which can significantly impact the Hausdorff distance. A possible remedy to mitigate the negative impacts on the accuracy of this measure due to the presence of outliers, it to implement a variant of the Hausdorff distance referred to as the average Hausdorff distance. For this variant, the average forward Hausdorff distance is given by,
![](https://github.com/djkurran/hello_world/blob/master/figures/equationA.2.14.png)
and the average reverse Hausdorff distance is computed with,
![](https://github.com/djkurran/hello_world/blob/master/figures/equationA.2.15.png)

The average Hausdorff distance proposed by (M. P. Dubuisson, and A. K. Jain, A modified Hausdorff distance for object matching. ICPR94, pp. A:566-568, Jerusalem, Israel, 1994) is evaluated with (A.2.14) and (A.2.15) and is expressed with,
![](https://github.com/djkurran/hello_world/blob/master/figures/equationA.2.16.png)

As a pre-processing step suggested by (M. D. Shapiro and M. B. Blaschko, “On hausdorff distance measures,” Technical Report No. UM‐CS‐2004‐071 (Department of Computer Science, University of Massachusetts Amherst, Amherst, MA, 2004)), prior to computing (13) or (16), the reference and reconstructed edge points are translated such that the centre of the region enclosed by the respective closed contour formed by the points is at the origin. This translation is illustrated in figure A.2.4.

![](https://github.com/djkurran/MWSegEval/blob/main/figures/figureA.2.3.png)
Figure A.2.3. Pre-processing edge points before computing average Hausdorff and Hausdorff distances. The edge points of the reconstructed and reference regions (red and black, respectively) shown on left, are translated such that the centre of the region enclosed by the respective closed contour formed by the points is at the origin (right).

![](https://github.com/djkurran/MWSegEval/blob/main/figures/figureA.2.4.png)
Figure A.2.4. Preparation of regions for image analysis. Thresholding technique segments forward and reconstructed models into regions represented as binary images. Segmented region mask of glandular region is applied to forward and reconstructed images to extract reference and reconstructed tissues.

# 2. Analysis of dielectric properties of reconstructed tissue masks

***

The reference masks are applied to the forward model complex permittivity map to extract the region of the map that corresponds to the tissue group represented by the mask (e.g., glandular region). These segmented property values are referred to as the reference tissue, *ref<sub>tissue</sub>*, of the regions as shown in figure A.2.4. Likewise, the reconstructed masks are applied to the reconstructed images. These segmented property values are referred to as the reconstructed tissue, *rec<sub>tissue</sub>*, of the region.

The reference and reconstructed tissues contain both geometric and dielectric property information. Therefore, the metrics that are applied to these regions evaluate the accuracy with which both the geometric and dielectric properties of these underlying structures are reconstructed. This aspect of accuracy is measured with the similarity between the reference and reconstructed tissue profiles using the normalized cross-correlation function given by (A.2.1) except *ref<sub>mask</sub>* and *rec<sub>mask</sub>*, are replaced with *ref<sub>tissue</sub>* and *rec<sub>tissue</sub>*. Distortion of the structure and the presence of artifacts are sensed by the metric. Furthermore, the metric measures how accurately the electric properties are reconstructed within the structure. 

Similarly, the goodness of fit between the reference and reconstructed tissues is evaluated with the normalized root mean square error (NRMSE) cost function given by (A.2.2), except *ref<sub>mask</sub>* and *rec<sub>mask</sub>*, are replaced with *ref<sub>tissue</sub>* and *rec<sub>mask</sub>*. The NRMSE costs vary from –infinity (bad fit) to 1 (perfect fit). Individual sub-regions formed from isolated groups of reconstructed tissue that are bound by contours extracted in the *‘Segment forward and reconstructed models into tissue masks’* task are also evaluated. Each contour and associated region is compared with nearest reference contour and region. 



