# Lab 03 Report: Transfer Learning for Image Classification

**Course:** CCSFEN1L Software Engineering  
**Laboratory Activity:** SL03 – Transfer Learning for Image Classification

## Task 1: Data loaders

**Question: How many images per class do you have, and is the dataset balanced?**

The CIFAR-10 fallback dataset contains three classes: airplane, bird, and ship. Each class has 300 training images and 100 validation images. This gives 900 training images and 300 validation images in total. The dataset is balanced because every class has the same number of images.

Augmentation is applied only to the training data to add variety through random crops and horizontal flips. Validation images are resized and cropped consistently so the model can be evaluated fairly.

## Task 2: A training loop

The training loop runs the model on the training and validation datasets. During training, it calculates the loss, updates the model's weights, and measures accuracy. During validation, it measures the model's performance without updating its weights.

## Task 3: Transfer learning versus training from scratch

Both ResNet-18 models were trained using the same dataset, learning rate, and 8 epochs.

### Results

| Metric | Transfer learning | From scratch |
|---|---:|---:|
| Macro F1 score | **0.890** | 0.621 |
| Final validation accuracy | **0.890** | 0.637 |
| Final validation loss | **0.30** | 0.81 |
| Training time | 185 seconds | **174 seconds** |

### Validation accuracy per epoch

| Epoch | Transfer learning | From scratch |
|---:|---:|---:|
| 1 | 0.800 | 0.477 |
| 2 | 0.793 | 0.573 |
| 3 | 0.860 | 0.510 |
| 4 | 0.863 | 0.510 |
| 5 | 0.840 | 0.590 |
| 6 | 0.830 | 0.573 |
| 7 | 0.880 | 0.610 |
| 8 | 0.890 | 0.637 |

**Question: What do the curves, the training times, and the macro F1 scores tell you? Why does the pretrained model need fewer epochs?**

Transfer learning performed better than training from scratch, achieving a macro F1 score of 0.890 compared to 0.621. The validation curves show that transfer learning maintained higher accuracy and lower validation loss throughout the 8 epochs. Its final validation accuracy was 0.890, while the model trained from scratch reached 0.637. However, transfer learning took 185 seconds, slightly longer than the 174 seconds for training from scratch. A pretrained model can need fewer epochs because it already has useful image features learned from ImageNet, so it does not need to learn everything from the beginning. Both models were trained for 8 epochs in this experiment, so the exact number of epochs saved was not measured.

### Transfer-learning classification report

| Class | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| Airplane | 0.857 | 0.900 | 0.878 | 100 |
| Bird | 0.926 | 0.880 | 0.903 | 100 |
| Ship | 0.890 | 0.890 | 0.890 | 100 |
| **Macro average** | **0.891** | **0.890** | **0.890** | **300** |
| Weighted average | 0.891 | 0.890 | 0.890 | 300 |

The bird class had the highest F1-score at 0.903, while airplane had the lowest at 0.878. Overall, the model performed fairly consistently across the three classes.

## Task 4: Error analysis

The transfer-learning model misclassified **33 out of 300 validation images**, which is approximately 11% of the validation set.

The displayed examples include:
- True airplane, predicted bird.
- True airplane, predicted ship.
- True airplane, predicted bird.
- True airplane, predicted ship.
- True airplane, predicted ship.
- True airplane, predicted ship.

**Question: For one misclassified image, propose a specific likely cause. How could you check it?**

The first image may have been misclassified because it is blurry and has low image quality, making the airplane's shape look similar to a bird. The model may have focused on its wings and overall shape instead of the actual object. To check this, I would inspect the original image more closely, compare it with other airplane and bird images, and verify if the original label is correct.

## Task 5: Save the model

The notebook includes code to save the fine-tuned ResNet-18 model:

`labs/lab03/resnet18_finetuned.pt`

The saved file contains the model's trained parameters and can be loaded for future testing. Lab 09 (Track A) will use this model.

**Submission check:** Run the save-model cell and confirm that the file exists at the path above. The code being present in the notebook alone does not confirm that the file was successfully saved.

## Thesis reflection

The activity asks the team to add an entry to `TOPIC_BANK.md` with an idea, problem, related work, data, compute needs, biggest risk, team interest, and feasibility.

**Suggested idea: Plant leaf disease image classification**

- **Idea:** Develop an image-classification system that identifies common plant leaf diseases from photos.
- **Problem it addresses:** Farmers and home growers may have difficulty identifying plant diseases early, especially when expert help is not easily available.
- **Closest existing work:** Add one or two actual research papers or reliable sources about plant-disease classification using CNNs or transfer learning. These sources still need to be selected by the team.
- **Data needed:** A public, labeled plant-disease image dataset. Add the dataset name, source link, image count, license, and how the team will access it before submission.
- **Compute needed:** Google Colab with a GPU for model training and evaluation.
- **Biggest risk:** The model may perform well on clean dataset images but poorly on real photos with different lighting, backgrounds, and image quality.
- **Team interest (suggested):** 4/5
- **Feasibility (suggested):** 4/5

## Short reflection

Transfer learning is useful because it allows a model to reuse features learned from a large dataset instead of learning everything from the beginning. This can improve performance when the available dataset is small. However, the model still needs proper testing because it can make mistakes, especially when images are unclear or classes look alike.
