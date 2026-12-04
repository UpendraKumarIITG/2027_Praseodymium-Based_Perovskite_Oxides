The dataset is imbalanced. Class~0 ($\varepsilon < 7$) contains 1,509 samples, while Class~1 ($\varepsilon \ge 7$) contains only 448. A model trained on such data tends to favor the majority class and learns the minority class poorly. We addressed this with random undersampling of the majority class~\cite{mohammed2020machine}.
We kept 475 Class~0 samples and all 448 Class~1 samples. This gave a balanced dataset of 923 samples. 
The undersampled dataset is divided into training, test, and validation sets in a 70:20:10 ratio, giving 647, 184, and 92 samples.
The training and test sets (831 samples) are pooled and used for repeated stratified 5-fold cross-validation with four repeats (20 folds in total).
The 92-sample validation set is not used in model selection or tuning.
The remaining 1,034 Class~0 samples are excluded due to undersampling,  further used as an independent set to check how well the model identifies unseen low-dielectric materials.
