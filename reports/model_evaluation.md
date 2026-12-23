For every model evaluation I'm using four metrics:
- `accuracy`- the proportion of correctly classified customers across both classes
- `precision`- the proportion of customers classified as churners who actually churned
- `recall`- the proportion of actual churners identified by the model
- `F1`- a metric that combines precision and recall into a single score

The values below are mean scores calculated based on 5-fold cross-validation results.

The main metric that I will focus on is `recall`. 

List of models that I decided to train:
- `DummyClassifier`
- `DecisionTreeClassifier`

## Results

### Dummy Classifier

[Modeling notebook](../notebooks/modeling/00_dummy_classifier.ipynb)

| Metric | Default settings |
| --- | ---: |
| Accuracy | 0.2654 |
| Precision | 0.2654 |
| Recall | 1.0000 |
| F1 | 0.4194 |

This model is configured to classify all customers as churners. This gives us a recall equal to 1.0000 as our model catches every customer who churned. This looks ideal but when we look at other metrics: precision of 0.2654 and F1 of 0.4194 we see that focusing fully on recall is not a good idea. When using this model, retention offers may reach many customers who do not need them, potentially increasing contact costs and the cost of discounts.

DummyClassifier metrics gave us a baseline for comparison with other models.

### Decision Tree Classifier

[Modeling notebook](../notebooks/modeling/01_decision_tree.ipynb)

| Metric | Default settings | Selected configuration (`max_depth=2`) |
| --- | ---: | ---: |
| Accuracy | 0.7350 | 0.7495 |
| Precision | 0.4997 | 0.5227 |
| Recall | 0.5264 | 0.6642 |
| F1 | 0.5124 | 0.5838 |

I used `GridSearchCV` to tune three hyperparameters separately: `max_depth`, `max_leaf_nodes`, and `min_samples_leaf`.

The configuration with `max_depth=2` achieved the highest mean recall (0.6642) among the configurations tested. Compared with the default tree, it improved recall by 13.78 percentage points and precision by 2.30 percentage points.

The selected tree had lower recall than the `DummyClassifier` (0.6642 vs. 1.0000), but its precision was 25.73 percentage points higher. The dummy baseline achieves perfect recall by flagging every customer as a potential churner.

Compared with `max_depth=2`, the `max_leaf_nodes=16` configuration had 9.03 percentage points higher precision and a slightly higher F1 score (0.5904 vs. 0.5838), but its recall was 9.16 percentage points lower. I selected `max_depth=2` because recall was my primary metric: the goal was to identify as many customers who would churn as possible.