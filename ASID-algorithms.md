ASID library is designed to deal with data scarcity problems in tabular ML tasks. These mainly include an insufficient number of available samples or lack of instances of a certain class.

# Small dataset problem
Small datasets prevail in real life, whereas statistical inference from limited data remains a challenging task. Insufficient sample size leads to poor performance of machine learning algorithms. ASID library exploits a synthetic dataset generation approach to deal with small dataset problem. Limited tabular data is usually modelled with more straightforward methods, which involve explicit density estimation. These methods include kernel density estimation, gaussian mixture models and copulas.

While fitting a generative model one of the main challenges is to find balance between the similarity of synthetic sample and generalization ability of the resulting model. For this reason, model overfitting should be thoroughly examined. One of the indicators that are able to detect this is Classifier Two-Sample Test (C2ST). It is based on a 1-Nearest Neighbor binary classifier, which is trained to discriminate between the initial and generated samples. After that it computes the leave-one-out (LOO) accuracy separately for the real and generated samples [1]. In addition to that, a Data-Copying Test was proposed in [2]. It calculates distances from training set to the test and generated ones using 1-Nearest Neighbor algorithm. After that it applies Mann-Whitney U Test to the obtained distance sets. The resulting statistic Zu gets negative value, if model is overfitted and generated sample is closer to train one than to test sample.

# References
1. Xu, Q., Huang, G., Yuan, Y., Guo, C., Sun, Y., Wu, F., & Weinberger, K. (2018) “An empirical study on evaluation metrics of generative 
adversarial networks” arXiv preprint arXiv:1806.07755.
2. Meehan C., Chaudhuri K., Dasgupta S. (2020) “A non-parametric test to detect data-copying in generative models” International 
Conference on Artificial Intelligence and Statistics.