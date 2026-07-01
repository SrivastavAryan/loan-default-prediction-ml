The Logistic Regression model slightly performed better than the MLP in accuracy, achieving about 84.5% compared to the MLP's 84.0%, with a small gain of about 0.5%. Both models achieved high recall for the majority non-default class, but default-class recall remained low due to class imbalance.

However, both struggled with low specificity, making it hard to correctly identify actual defaulters due to class imbalance. The MLP didn't perform significantly better than Logistic Regression since the dataset is mostly structured and linearly separable.

In such cases, 'simpler' models can do well. The MLP also had just one hidden layer with a fixed number of neurons, which might have limited its ability to detect complex patterns.

From a computing point of view, Logistic Regression was much faster and more stable whereas, the MLP needed more 'tuning' of the learning rate and epochs and required more computing power. Challenge faced by me was dealing with class imbalance and ensuring a stable convergence.

I can conclude that, Logistic Regression served as a strong baseline, while MLP showed similar performance but did not exceed it.