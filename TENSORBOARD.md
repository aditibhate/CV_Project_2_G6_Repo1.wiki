## Training and Validation Losses on TensorBoard

### 1. Learning Rate Over Time

<p align="justify"> These images show how quickly the model is learning during the 50 training epochs. The learning rate starts high (around 3–4), which helps the model learn big, general patterns quickly. Over time, the learning rate slows down until it reaches almost zero. This is like driving a car fast at the beginning of a trip, then slowing down carefully as you reach your destination to park accurately. Slowing the learning rate helps the model fine-tune its knowledge and avoid making big mistakes near the end of training. </p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/89349128-698a-4060-a5c2-fc40cd30c52e" height="500"/>
  <img src="https://github.com/user-attachments/assets/332fe282-bddc-4f00-afd2-4ad89974bd35" height="500"/>
</p>

<p align="center">
  <img height="500" alt="Screenshot 2025-11-29 at 20 07 12" src="https://github.com/user-attachments/assets/c83a75bc-9304-473f-8ebc-1d61a951094e" />
  <br>
  <span><b>Learning Rate Over Time</b></span>
</p>


***


### 2. Box Loss (train/box_loss)

<p align="justify"> These graphs show how well the model learns to draw bounding boxes around waste items. The loss drops from about 1.25 to 0.78, meaning the boxes become much more accurate over time. A lower number means the box fits better around objects like bottles, cans, or wrappers. The smooth downward curve shows steady improvement. </p>

<p align="center">
<img height="500" alt="Screenshot 2025-11-29 at 20 07 20" src="https://github.com/user-attachments/assets/84de477e-befb-4b78-bb95-c96ffc4935f0" />
<img height="500" alt="Screenshot 2025-11-29 at 20 07 33" src="https://github.com/user-attachments/assets/0e88e15b-d9c5-4b95-9011-8fff381bd3b2" />
<br>
 <span><b>Box Loss</b></span>


</p>


***


### 3. Classification Loss (train/cls_loss)

<p align="justify"> This shows how well the model learns to identify the type of waste (plastic, paper, metal, etc.). The loss drops sharply from around 2.2 to 0.62—meaning the model becomes much better at telling categories apart. The big drop early in training shows that the model quickly learns to recognize different waste types. </p>

<p align="center">
<img height="500" alt="Screenshot 2025-11-29 at 20 07 33" src="https://github.com/user-attachments/assets/c300eb84-87e5-4b7f-aa6e-f29d1ff65e10" />
<img height="500" alt="Screenshot 2025-11-29 at 20 07 39" src="https://github.com/user-attachments/assets/9e6f7ae5-ffe8-400a-bb2b-31179ba5c05b" />
<br>
<span><b>Classification Loss</b></span>
</p>

***


### 4. DFL Loss (train/dfl_loss)
<p align="justify"> This loss tells us how precisely the model draws the edges of the bounding boxes. The decrease from 1.4 to about 1.05 shows the model is improving at creating tighter, cleaner box outlines. It’s the difference between a rough outline and a very neat, accurate one. </p>

<p align="center">
<img height="500" alt="Screenshot 2025-11-29 at 20 07 50" src="https://github.com/user-attachments/assets/5161db7a-a29a-4d21-8c2a-e389cffd8b66" />
<br>
<span><b>DFL Loss</b></span>
</p>

***


### 5. Validation Losses
<p align="justify"> These graphs show the same three losses (box, classification, DFL), but measured on images the model has *never seen before*. This tests how well the model handles new, real-world data. The validation losses also go down over time, which is a good sign. It means the model is learning general patterns—not just memorizing the training images. Some ups and downs are normal because real-world images are more varied. </p>

<p align="center">
<img height="500" alt="Screenshot 2025-11-29 at 20 07 56" src="https://github.com/user-attachments/assets/1028b194-f402-4689-977e-41fcc2a310c0" />
<img height="500" alt="Screenshot 2025-11-29 at 20 08 04" src="https://github.com/user-attachments/assets/0d6eb95d-ceac-490c-aaa4-0d451bdb7a5c" />
<br>
<span><b>Validation Losses</b></span>
</p>

* Overall
<p align="justify"> The model is improving in all areas: finding waste objects, identifying the type of waste, and drawing accurate boxes around them. Since both training and validation losses decrease together, our model is not overfitting. This means it should perform well on new waste images, making it reliable for real-world waste detection tasks. </p>

***

## Performance Evaluation

<p align="justify"> This section explains how well the waste detection model performs by looking at its training progress, accuracy scores, and confusion matrix results. We review how the model improved over 50 training rounds, how accurately it identifies nine types of waste, and what kinds of mistakes it still makes. These charts and graphs help us understand the model’s strengths and where it needs improvement, showing how well it can detect and classify waste in real-life situations. </p>


***

### 1. Training Results - Loss and Metrics Over Time

<p align="justify"> This section explains how the model improved during training. Over 50 training rounds (epochs), the different loss values went down, meaning the model became better at drawing boxes around waste, identifying the correct waste type, and making precise predictions. At the same time, the accuracy metrics—such as precision, recall, and mAP—kept increasing. Together, these trends show that the model was learning correctly and becoming more accurate over time. </p>

***

### 1.1  Loss Values – What the Model Learned

These losses tell us how wrong the model was at the beginning and how much it improved.

* box_loss – Finding the location of trash

<p align="justify"> This loss measures how well the model draws boxes around waste objects. It started high (~1.25) and went down to ~0.78, which means the model became much better at placing accurate bounding boxes around items like cans, bottles, paper, and plastic bags. </p>

* cls_loss – Recognizing the waste category

<p align="justify"> This loss tells us how well the model identifies the type of waste. It dropped from ~2.7 to ~0.75, showing that the model learned to correctly classify items as paper, plastic, metal, glass, etc. in a reliable way. </p>

* dfl_loss – Making the box outlines more precise
<p align="justify"> This loss helps the model improve the shape and edges of bounding boxes. The steady decrease shows the model is learning to draw cleaner, more accurate box shapes around objects. </p>

***

### 1.2 Performance Metrics – How Good the Model Actually Became

These values show overall detection quality.

* Precision (~0.75)

<p align="justify"> This means that when the model detects something as trash, it is correct about 75% of the time. Fewer false alarms—good for real-world use. </p>

* Recall (~0.64)

<p align="justify"> Recall tells us how many waste items the model successfully finds out of all the waste present. A recall of 0.64 means the model found about 64% of all trash in the images. This is solid for a first training run. </p>

* mAP@50 (~0.68)

<p align="justify"> This is the main accuracy score for object detection. A value of ~0.68 means the model is performing well at detecting objects with decent overlap between prediction and ground truth. </p>

* mAP@50–95 (~0.50)

<p align="justify"> This is a tougher metric that tests the model at many difficulty levels. Scoring ~0.50 here shows your model is learning strong, consistent detection even under stricter evaluation conditions. </p>

<p align="center">
  <img width="651" height="349" alt="Screenshot 2025-11-29 at 20 09 45"
       src="https://github.com/user-attachments/assets/a03df70c-152d-41d2-a391-7f8a11068975" />
</p>


***


### 2. Confusion Matrix (RAW COUNTS)

<p align="justify"> The confusion matrix shows how well the model correctly identifies different types of waste and where it makes mistakes. Each number represents how many items were detected correctly or incorrectly during testing. This helps us understand which waste categories the model is good at recognizing and which ones it struggles with. </p>

#### 2.1 What the Model Detects Well

<p align="justify"> The model does a good job detecting common waste categories, especially those with many training examples: </p>

> Plastic: 658 correct detections

> Paper: 459 correct detections

> Wrapper: 363 correct detections

<p align="justify"> Since these categories have a lot of images in the dataset, the model learned them well. </p>

#### 2.2 Categories That Are Hard for the Model

<p align="justify"> The “Other” category has very few examples (only 9 correct detections). Because the model did not see enough samples during training, it cannot learn this category well. This explains the low accuracy for rare objects. </p>

#### 2.3 Where the Model Makes Mistakes

<p align="justify"> The biggest problem shown in the confusion matrix is that many waste items are misclassified as *background*. This means the model saw the object but failed to detect it as trash. </p>

* Major Background Misclassifications

> Plastic → Background: 324 times

> Paper → Background: 325 times

> Biowaste → Background: 216 times

> Wrapper → Background: 181 times

<p align="justify"> This indicates that the model sometimes struggles to notice trash when the background is busy, cluttered, or when waste items blend in with their surroundings. </p>

#### 2.4 What This Means for Real-World Use

<p align="justify"> In practical environments—like streets, parks, or waste sorting facilities—trash often appears in messy or complex scenes. Since the model misses many items by confusing them with the background, it may fail to detect waste that is partially hidden, dirty, or similar in color to the surrounding environment. </p> <p align="justify"> To improve performance, the model needs more training on challenging and diverse scenes, especially those where waste items do not stand out clearly. </p>

<p align="center">
<img width="620" height="483" alt="Screenshot 2025-11-29 at 20 11 14" src="https://github.com/user-attachments/assets/2d356e14-72be-4f20-b014-2b8b731cfc69" />
</p>


***

### 3 Normalized Confusion Matrix

<p align="justify"> The normalized confusion matrix shows how well the model identifies each waste category by displaying the percentage of correct predictions. It also shows which categories the model confuses with others. This helps us understand which types of waste the model recognizes well and which ones need more improvement. </p>

#### 3.1 Categories the Model Handles Well

<p align="justify"> Some waste categories are detected accurately most of the time. These appear as dark blue diagonal cells in the matrix. </p>

> Metal — 83% correct

> Glass — 81% correct

> Styrofoam — 83% correct

> Plastic — 75% correct

<p align="justify"> These categories have clear shapes or textures, making them easier for the model to recognize. </p>

#### 3.2 Categories the Model Struggles With

<p align="justify"> Some categories are harder for the model because their appearance varies a lot or they blend into the background. </p>

Wrapper (68% accuracy)

* Often confused with background (18%)

Biowaste (61% accuracy)

* 17% of samples misclassified as background

Paper (64% accuracy)

* Frequently confused with background (26%)

* Also confused with plastic (26%)

<p align="justify"> This shows the model has trouble recognizing items like wrappers, paper, or biowaste—especially when they do not stand out clearly in the image. </p>

#### 3.3 Background Misclassification Issues

<p align="justify"> The bottom row shows that the model often mistakes background areas for actual waste. This means the model sometimes detects trash where none exists, especially in cluttered or complex scenes like grass, dirt, pavement, or messy bins. </p> <p align="justify"> Improving background understanding and adding more diverse training images can help reduce false detections. </p>

<p align="center">
<img width="599" height="482" alt="Screenshot 2025-11-29 at 20 10 37" src="https://github.com/user-attachments/assets/23f0521d-ecf4-4017-a471-d7421a920c3e" />
</p>


***

### 4. Training Metrics Summary

<p align="justify"> This section summarizes how our model performed during training by highlighting its best accuracy scores and showing how key metrics changed over time. These results help us understand how well our waste detection model learned to identify and classify different waste materials. </p>

#### 4.1 Best Performance Reached During Training

<p align="justify"> Across 50 training epochs, our model achieved its highest performance toward the end of training: </p>

> mAP@0.5: 0.6837 (at epoch 47)

> mAP@0.5–0.95: 0.5053 (at epoch 48)

> Best Precision: 0.7542

>Best Recall: 0.6359

<p align="justify"> These values indicate that our model detects waste with good accuracy, showing strong precision but moderate recall. </p>

#### 4.2 What the Four Plots Show

* Training Losses

<p align="justify"> Both the box loss and classification loss steadily decrease over time, showing that our model becomes better at locating waste items and correctly identifying their categories. </p>

* Mean Average Precision (mAP)

<p align="justify"> Both mAP metrics improve throughout training. mAP@0.5 eventually reaches around **0.68**, indicating that our model is learning to detect waste accurately. </p>

* Precision & Recall

<p align="justify"> Precision increases to about **0.73**, meaning most of the items our model detects are correct. Recall stays around **0.64**, meaning our model successfully finds many—but not all—waste items present in an image. </p>

* Overall Loss Trends

<p align="justify"> The Distribution Focal Loss (DFL) shows the largest improvement, indicating better box shaping and boundary alignment over training time. </p>

#### 4.3 What This Means for Our Waste Detection Project
<p align="justify"> Overall, our model performs well, especially when identifying waste categories such as **metal, glass, and styrofoam**, which are visually distinct and easier to detect. </p> <p align="justify"> However, we still see room for improvement in the following areas: </p>

> Recall remains moderate, meaning our model occasionally misses waste items.

> Our model struggles with paper, wrappers, and biowaste, likely because these items blend more easily into complex backgrounds.

> A significant portion of errors comes from misclassifying waste as background, especially in cluttered or low-contrast scenes.

</p> <p align="justify"> To address these challenges, we may need to introduce more diverse training images, balance underrepresented waste categories, and apply stronger data augmentation techniques. These steps should help our model detect a higher proportion of waste items and perform more reliably in real-world conditions. </p>

<p align="center">
<img width="677" height="574" alt="Screenshot 2025-11-29 at 20 12 09" src="https://github.com/user-attachments/assets/b5cb1f30-5894-4b33-84e0-0b30cb2dd8eb" />
</p>
