# Building Footprints from Satellite Images

GeoFootprintNet and Baseline Comparison  
CIS 481, Fall 2026, Srijita Das  
Kairos VanDeCar

## 1\. Problem and Objectives

Building-footprint maps are tedious to draw and costly to keep current for mapping services. Roofs can be confused with roads, trees, shadows, and changes in lighting. I built GeoFootprintNet to identify buildings in SpaceNet 2’s Las Vegas RGB imagery and give mapping staff a first draft to review, or perhaps a method to determine statistics on larger urban areas. Our goal was high accuracy with few missed buildings. I hypothesized that our custom architecture would significantly outperform a small FCN, and used U-Net as a stronger comparison. I measured pixel masks with mean-tile and pooled IoU, and individual footprints with one-to-one precision, recall, and F1 at IoU thresholds of 0.50 and 0.75. Results support the hypothesis against FCN. Against U-Net, raw-mask improvement was not significant and gains on shared filtered-footprint metrics were small but significant on this test split.

## 2\. Background and Related Work

### 2.1 Dataset

SpaceNet 2 provides high-resolution satellite images paired with building-footprint polygons. This project uses pan-sharpened RGB tiles from Las Vegas. The official dataset page lists a CC BY-SA 4.0 license \[1\], and the challenge paper describes the dataset \[2\].

### 2.2 Baselines and Related Methods

U-Net is an encoder-decoder segmentation model with skip connections \[4\]. FCN is a fully convolutional approach, with our simple FCN being a smaller, single-path baseline without dense layers \[3\]. Objects as Points and Panoptic-DeepLab predict centers and offsets to form instances \[5, 6\]. These methods motivated GeoFootprintNet’s extra heads. The decoder used within this project was an implementation of this approach inspired directly by those two papers.

## 3\. Methodology and Design

### 3.1 Data and Labels

Each tile is a 650 × 650 RGB pan-sharpened GeoTIFF, normalized to three channels. The paired GeoJSON stores building-footprint polygons. I rasterize those polygons into building masks and derive center heatmaps and pixel-to-center offsets for GeoFootprintNet. I split the labeled Las Vegas training archive 70/15/15. The final test set has 579 tiles from this archive since there is no publicly available separate test archive.

### 3.2 GeoFootprintNet Architecture

GeoFootprintNet has two paths. The detail path keeps high-resolution roof features, with skip connections to the decoder. The context path downsamples to 82 × 82 and applies dilated convolutions to expand the view without further downsampling. The paths fuse at quarter resolution, and a shared decoder returns to 650 × 650\. Three heads output building probability, center likelihood, and a two-value offset vector at each pixel. Table 1 lists stage depths and sizes.

*Figure 3.2.1. GeoFootprintNet stages, channel depths, and image sizes.*

| Stage | Depth | HxW |
| :---- | :---- | :---- |
| RGB Input | 3 | 650x650 |
| Detail Path Full | 32 | 650x650 |
| Detail Path Half | 64 | 325x325 |
| Detail Path Quarter | 128 | 163x163 |
| Context Path Half | 32 | 325x325 |
| Context Path Quarter | 64 | 163x163 |
| Context Path Eighth | 128 | 82x82 |
| Dilated Context Output | 128 | 82x82 |
| Fused Quarter-Resolution Features | 128 | 163x163 |
| Decoder Half | 64 | 325x325 |
| Decoder Full | 32 | 650x650 |
| Building-Mask Head | 1 | 650x650 |
| Center-Heatmap Head | 1 | 650x650 |
| Center-offset Head | 2 | 650x650 |

### 3.3 Skip Connections and Design Choices

The detail-path features at Detail-half (64 channels, 325 × 325\) concatenate with the half-resolution decoder. Detail-full features (32 channels, 650 × 650\) concatenate with the full-resolution decoder. These skips restore roof edges and small-building details lost during downsampling. Dilated convolutions widen context at 82 × 82 without another downsampling step and fusion combines context with local detail. We chose the two paths to balance boundary detail with wider scene information. Polygon labels provide the center and offset targets, following ideas from Objects as Points and Panoptic-DeepLab \[5, 6\].  
For the shared decoder comparison, all three masks used thresholded 4-connected regions. Validation tuning was used and selected a 0.50 threshold and 256-pixel minimum area. In the full-output comparison, GeoFootprintNet used its center-and-offset votes, while U-Net and FCN used mask regions. The vote decoder performed worst. Area filtering was more reliable and my custom shape-and-confidence filter was designed to screen road-like false positives but changed pooled F1 only slightly: 0.8286 to 0.8288 at IoU 0.50 and 0.7151 to 0.7153 at 0.75.

## 4\. Implementation and Work Completed

I built the pipeline to load and normalize RGB tiles, rasterize polygons, derive GeoFootprintNet’s center and offset targets, train the models, and save histories and comparisons. All three models trained for 30 epochs with batch size 8, AdamW (learning rate 3 × 10⁻⁴, weight decay 10⁻⁴), and ReduceLROnPlateau on validation mask loss (factor 0.5, patience 2). Training used random 90-degree rotations and horizontal and vertical flips, applied to images and labels to artificially expand the dataset. The filter settings were selected on validation data from a predetermined list of options. The main obstacle was instance grouping, with inferred center and offset votes often splitting roofs or misplacing pixels. The area filter performed better, and the shape-and-confidence filter added almost no gain.

## 5\. Results and Evaluation

### 5.1 Evaluation setup

The three models were evaluated on the same 579 test tiles. Raw-mask IoU scores pixel predictions before decoding. Footprint IoU and F1 score the shared filtered regions; F1 uses one-to-one matching at IoU 0.50 and 0.75. Decoder settings were selected on validation data, not the test split.

### 5.2 Test-set results

GeoFootprintNet led the small FCN by a clear margin and U-Net by a small margin on the absolute scores. Figure 1 shows all six measures. Table 2 reports paired differences and confidence intervals.  
*Figure 5.2.1. Mean-tile and pooled mask/footprint IoU and pooled footprint F1 for GeoFootprintNet, U-Net, and FCN.*  
![][/CIS481_Final_Project_Artifacts/figures/final_full_vegas_three_model_test_metrics.png]  
Table 2 gives GeoFootprintNet minus each baseline in percentage points. The intervals are paired tile-bootstrap 95% confidence intervals.

*Figure 5.2.2. GeoFootprintNet’s differences from each baseline, in percentage points.*

| Metric | Δ FCN (pp) | 95% CI (FCN) | Δ U-Net (pp) | 95% CI (U-Net) |
| :---- | :---- | :---- | :---- | :---- |
| Mean raw mask | \+8.29 | \+6.97 to \+9.70 | \+0.47 | \-0.22 to \+1.15 |
| Pooled footprint IoU | \+5.97 | \+5.47 to \+6.51 | \+0.97 | \+0.65 to \+1.31 |
| Pooled F1 @ 0.50 | \+5.77 | \+5.13 to \+6.42 | \+0.91 | \+0.46 to \+1.35 |
| Pooled F1 @ 0.75 | \+14.35 | \+13.56 to \+15.16 | \+1.13 | \+0.54 to \+1.72 |

Against FCN, all four confidence intervals are above zero. Against U-Net, intervals for pooled footprint IoU and both F1 measures are above zero, but the raw-mask interval includes zero. Holm-corrected paired tile-swap tests found the three footprint differences significant (adjusted p \< 0.001); raw-mask IoU was not significant (adjusted p \= 0.187). This shows that we are able to healthily reject our null hypothesis and accept our hypothesis.

*Figure 5.2.3. Example output tile across decoders.*  
![][/CIS481_Final_Project_Artifacts/figures/decoder_eval_final_full_vegas_v3_geobuilding_mask_overlays.png]  
Visible above in Figure 5.2.3, you can see an example output for our decoder options. In the first image, the red is the center offset vote decoder, in the second, the blue is the area filter decoder. Finally, in the third image, the orange is the shape and confidence filter.

## 6\. Discussion and Conclusion

### 6.1 Conclusion

Our model outperformed FCN in this experiment. Compared with U-Net, it achieved similar raw-mask quality and small, statistically significant gains on shared filtered-footprint metrics. The center-and-offset vote decoder did not help and area filtering was more reliable. The evidence supports our full architecture over FCN but does not show which design choice caused the gain.

### 6.2 Limitations and Next Steps

Of the limitations to this implementation, dataset, and context, most of note is the underperforming of the center and offset vote decoder. The shortcomings of this implementation are most likely caused by the parameters used for inferring the center and offset values from the dataset. To improve this, I would do further validation of the ground truths produced before training. All models involved were also only trained for roughly 30 Epochs, so there is potential for future gains, although I personally believe them to be minimal. This study uses one city and a random tile split. Neighboring tiles may share patterns, and we viewed test predictions during earlier revisions. This means realistically training a model on all the city datasets proposed from the dataset challenge could realistically strengthen our model, even for features the city datasets might not share. False positives remain on roads and shadows, and some boundaries are imperfect. Next, I would test an unseen area, repeat training with multiple seeds, and evaluate improved center and offset targets on a fresh test set.

## 7\. AI Content Disclosure

Throughout this project, LLMs were sparingly used, and when used, only as a form of search aggregation and guidance. I try to avoid using LLMs in my education as much as possible, as I believe it impedes my learning. Generative models are only used for guidance in terms of implementation for some tricky issues. Occasionally, they were also used to review my code for large errors that could stop an overnight training run (of which there were many). The project idea, goal, methodology, or results were not generated in part or primarily by any LLM. When LLM’s were used as a search aggregator and guidance tool, Gemini was used with a free plan either through google search or the Gemini website.

## References

\[1\] SpaceNet Partners. [SpaceNet 2: Building Detection v2](https://spacenet.ai/spacenet-buildings-dataset-v2/). Official dataset page and license.  
\[2\] Van Etten, A., Lindenbaum, D., and Bacastow, T. M. [SpaceNet: A Remote Sensing Dataset and Challenge Series](https://arxiv.org/abs/1802.06601). 2018\.  
\[3\] Long, J., Shelhamer, E., and Darrell, T. [Fully Convolutional Networks for Semantic Segmentation](https://arxiv.org/abs/1411.4038). CVPR, 2015\.  
\[4\] Ronneberger, O., Fischer, P., and Brox, T. [U-Net: Convolutional Networks for Biomedical Image Segmentation](https://arxiv.org/abs/1505.04597). 2015\.  
\[5\] Zhou, X., Wang, D., and Krähenbühl, P. [Objects as Points](https://arxiv.org/abs/1904.07850). 2019\.  
\[6\] Cheng, B. et al. [Panoptic-DeepLab: A Simple, Strong, and Fast Baseline for Bottom-Up Panoptic Segmentation](https://openaccess.thecvf.com/content_CVPR_2020/papers/Cheng_Panoptic-DeepLab_A_Simple_Strong_and_Fast_Baseline_for_Bottom-Up_Panoptic_CVPR_2020_paper.pdf). CVPR, 2020\.  