# Lab 03 Report: Transfer Learning for Image Classification

**Course:** CCSFEN1L Software Engineering  
**Laboratory Activity:** SL03 – Transfer Learning for Image Classification  
**Dataset:** CIFAR-10 fallback (airplane, bird, ship)  
**Notebook:** `labs/lab03/`

## Task 1: Data loaders

**Question: How many images per class do you have, and is the dataset balanced?**

We have three classes: airplane, bird, and ship. Each class has 300 training images and 100 validation images, so that is 900 training and 300 validation images in total. The dataset is balanced because every class has the same number of images, so no single class can dominate the accuracy.

Augmentation (random crops and flips) is only applied to the training images. The validation images are resized and center-cropped the same way every time, so the evaluation is fair.

One thing to note is that CIFAR-10 images are only 32×32 pixels and get stretched to 224×224 for ResNet-18, so all of them look blurry. This is different from the plant-disease photos in the lab instructions.

## Task 2: A training loop

`run_epoch` goes through the dataloader once. When we give it an optimizer, it runs in training mode: it computes the cross-entropy loss, backpropagates, and updates the weights. Without an optimizer, it runs in evaluation mode with gradients turned off and only measures the loss and accuracy. `train` repeats this for every epoch, and only updates the parameters that have `requires_grad=True`.

## Task 3: Transfer learning versus training from scratch

Both ResNet-18 models used the same data, the same learning rate (1e-3), and the same 8 epochs. For transfer learning, we froze everything except the last block (`layer4`) and a new classifier head. The scratch model started from random weights and trained all layers.

### Results

| Metric | Transfer learning | From scratch |
|---|---:|---:|
| Macro F1 score | **0.855** | 0.564 |
| Final validation accuracy | **0.857** | 0.583 |
| Best validation accuracy | **0.903** (epoch 6) | 0.583 |
| Training time | **4533 seconds** | 8507 seconds |

### Validation curves

![Validation accuracy and loss per epoch for both models](images/curves.png)

*Figure 1. Validation accuracy (left) and validation loss (right) per epoch for the transfer-learning model and the model trained from scratch.*

### Validation accuracy per epoch

| Epoch | Transfer learning | From scratch |
|---:|---:|---:|
| 1 | 0.810 | 0.380 |
| 2 | 0.883 | 0.523 |
| 3 | 0.887 | 0.540 |
| 4 | 0.863 | 0.540 |
| 5 | 0.847 | 0.533 |
| 6 | 0.903 | 0.577 |
| 7 | 0.873 | 0.583 |
| 8 | 0.857 | 0.583 |

### Transfer-learning classification report

| Class | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| Airplane | 0.884 | 0.760 | 0.817 | 100 |
| Bird | 0.876 | 0.850 | 0.863 | 100 |
| Ship | 0.821 | 0.960 | 0.885 | 100 |
| **Macro average** | **0.860** | **0.857** | **0.855** | **300** |
| Weighted average | 0.860 | 0.857 | 0.855 | 300 |

**Question: What do the curves, the training times, and the macro F1 scores tell you? Why does the pretrained model need fewer epochs?**

The pretrained model did much better than the one trained from scratch. Its macro F1 was 0.855 compared to 0.564, and its final validation accuracy was 0.857 compared to 0.583. In Figure 1, the transfer-learning model stays above the scratch model in accuracy and below it in loss for all 8 epochs. It already had 0.810 accuracy after the first epoch, which is far higher than what the scratch model reached after all 8 epochs (0.583). The scratch model's loss also started very high (almost 4) and stayed around 0.8 to 1.0.

The pretrained model needs fewer epochs because it was already trained on ImageNet, so its early layers already know general things like edges, textures, and shapes. Only the last block and the new classifier had to adjust to our 3 classes. The scratch model has to learn everything from only 900 images, which is not enough to learn good features.

Transfer learning was also faster: 4533 seconds against 8507 seconds, about half the time. We only trained `layer4` and the classifier, so there was less to update on each step. The scratch model had to compute and update every layer.

**Limitations.** We trained each model only once, and the validation set has only 300 images. The transfer-learning accuracy also moves around a bit between epochs (0.903 at epoch 6, then 0.857 at epoch 8), so the exact numbers should be treated as estimates and not exact results.

## Task 4: Error analysis

The transfer-learning model got **43 of 300 validation images wrong** (about 14%).

### Misclassified examples

![Misclassified validation images with true and predicted labels](images/misclassified.png)

*Figure 2. The first six misclassified validation images, with true and predicted labels.*

All six images shown are airplanes. This is because the validation files are sorted by class, so the first six errors all come from the airplane folder. It does not mean the other classes have no errors. Still, airplane does have the lowest recall (0.760, so 24 of 100 airplanes were missed), and ship has the lowest precision (0.821), which means many images from other classes, including airplanes, were predicted as ship.

**Question: For one of them, propose a specific likely cause. How could you check it?**

We looked at the second image, an airplane predicted as bird. The plane is photographed from below against a plain blue sky, and its wings are spread out like a bird in flight. Our guess is a **background shortcut**: bird photos often show birds flying in the sky, so the model may be using the sky and the wing shape instead of the plane itself.

This is only a hypothesis. We could check it in three ways:

1. **Grad-CAM.** Check where the model is looking. If it focuses on the sky and wing outline instead of the plane's body, the shortcut idea is supported.
2. **Softmax probabilities.** See how close "bird" and "airplane" were for this image. A very confident wrong answer points to a learned shortcut, while a close split points to an unclear image.
3. **Similar images.** Look at other airplane images with a blue sky background and see if they are also misclassified.

Another pattern is that some dark airplane images on pale, hazy backgrounds were predicted as ship. This matches the low airplane recall and the lower ship precision. Blur alone is not a strong explanation, because every CIFAR image is blurry, including the ones the model classified correctly.

## Task 5: Save the model

The fine-tuned model was saved with:

`torch.save(tl.state_dict(), "resnet18_finetuned.pt")`

The notebook printed "Model saved successfully!". Please add a screenshot of the saved file here:

![Saved model file in the lab03 folder](images/saved_model.png)

*Figure 3. Screenshot of the saved model file and its size.*

The file only contains the weights (`state_dict`). To use it in Lab 09 (Track A), rebuild ResNet-18 with the last layer replaced by `nn.Linear(512, 3)`, then load the weights. The class order is `airplane, bird, ship` (alphabetical, from `ImageFolder`), and input images must use the same ImageNet normalization.

## Thesis reflection

To be completed in `TOPIC_BANK.md`.

## Short reflection

Transfer learning is useful because it reuses what a model already learned from a large dataset, which helps a lot when we only have a small one. In our run it gave much better results in about half the time. But the model still makes mistakes on unclear images and on classes that look alike, and one validation run on 300 images is only a rough estimate.
