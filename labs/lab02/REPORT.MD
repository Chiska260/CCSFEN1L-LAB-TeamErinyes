# Lab 02 Report: Classical Machine Learning Pipeline

## Table 2.1: Tuning results

| Model | Setting | Validation macro F1 |
|---|---|---:|
| Logistic Regression | C = 0.1 | 0.709 |
| Logistic Regression | C = 1 | 0.713 |
| Logistic Regression | C = 10 | 0.711 |
| Random Forest | max_depth = None | 0.714 |
| Random Forest | max_depth = 20 | 0.726 |
| Random Forest | max_depth = 30 | 0.714 |

## Task 6: Interpretation

**1. Which model would you trust for an early-warning system?**

I would trust the tuned random forest (max_depth = 20) because it had the best validation macro F1 (0.726) and 5-fold cross-validation score (0.720). It also identified 70.4% of Dropout students on the test set, with 0.820 precision.

**2. Which class does it struggle with?**

The model struggles most with the Enrolled class, which had the lowest recall at 0.560. This means it missed more Enrolled students compared with the other two classes.

**3. One deployment risk.**

One deployment risk is that the model may wrongly label students, which could lead to unfair decisions. Its predictions should only guide staff in offering support, not serve as the final basis for decisions.

## Reflection Questions

**1. Where could a model like this help in your community, and who would be harmed by its errors?**

Schools could use this model to identify students who may need academic or financial support. It can also help prevent dropouts by understanding not only the external challenges students face but also the possible reasons behind their struggles. However, students could be affected if the model wrongly identifies them as at risk or fails to recognize those who actually need help.

**2. What non-public data would you need, and how would you get permission?**

The model may need private student records, such as grades, attendance, and financial-aid status. We would first ask permission from the school and follow its data privacy policies, including the Data Privacy Act of 2012 (RA 10173), before using any records.

**3. If recall for one class were much lower for one group of students, what would you do before deploying?**

We would first review the data and check which students the model is having difficulty identifying. I would also ask the school to help determine whether some important factors are missing from the data. Before deploying it, I would adjust the model, test it again, and make sure it does not consistently overlook students from a particular group.

