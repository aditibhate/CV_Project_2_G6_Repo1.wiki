### 1. Input Pre-processing

* To ensure consistent and accurate predictions, all input images captured by the user undergo the following steps:

* Resizing – Images are scaled to match YOLOv8’s expected input dimensions.

* Normalization – Pixel values are normalized to stabilize training and improve gradient flow.

* Batching & Augmentation (during training) – Random augmentations help the model generalize to diverse real-world environments.

These preprocessing steps ensure that the detector performs efficiently on mobile devices such as Android phones.

***


### 2. YOLOv8 Architecture 

* YOLOv8 is a type of object detector that can find and classify objects in one go.
In our case, those objects are different types of waste (plastic, paper, metal, etc.) in an image taken from an Android phone.

* We can think of YOLOv8 as three main parts:

> A _Backbone_ that looks at the image and learns what is in it

> A _Neck_ that combines information from different levels of detail

> A _Head_ that decides where the trash is and what type it is

#### 2.1 Backbone – What the Model “Sees” in the Image

* The backbone is like the “eyes” of the model.

* It takes the input image (e.g., a photo of a street or trash bin from the app).

* It gradually turns this image into a set of useful features: edges, shapes, textures, and patterns.

* As the image goes deeper into the backbone:

* The image becomes smaller (lower resolution).

* The feature information becomes richer (more channels).

In simple terms:

> For small objects like bottle caps, the backbone learns to notice tiny details.

> For medium objects like wrappers or soda cans, it learns shapes and patterns.

> For large objects like cardboard boxes or bags, it focuses on bigger regions in the image.

All of this helps the model understand “what kind of trash is where in the image.”

#### 2.2 Neck – Combining Different Levels of Detail

* The neck is the part that mixes information from different scales.

* Some layers know a lot about fine details (good for small trash).

* Other layers know more about the big picture (good for larger trash items).

* The neck combines these different layers so the model can:

> Detect small waste items, like a crushed can on the ground.

> Detect medium-sized waste items, such as a paper cup.

> Detect large waste items, such as a large cardboard box or a plastic bag.

In the context of our project, this means the app can work in messy real-life scenes, where trash can be small, far away, or partially hidden.

#### 2.3 Head – Making the Final Predictions

* The head is where YOLOv8 makes its final decisions.

* For each possible object in the image, the head predicts:

> Where the object is → a bounding box (x, y, width, height)

> How sure it is that there is an object there → objectness score

> What type of waste it is → class label (plastic, paper, metal, etc.)

* YOLOv8 uses an anchor-free approach, which simply means:

> It doesn’t rely on predefined “box shapes” or sizes.

> It directly predicts the boxes based on the features.

> This makes training simpler and often works better for irregular shapes, like crumpled paper, crushed cans, or torn plastic.

For our project, this is very useful because trash doesn’t have a fixed shape or size.


***


### 3. Dataset: MultiTrash (Roboflow Universe)

* Dataset URL: https://universe.roboflow.com/myroboflow/multitrash

<p align="justify"> The MultiTrash dataset is a comprehensive waste detection dataset consisting of real-world images captured in diverse environments. It is specifically designed for machine learning models that must identify different types of trash under varying conditions. Because the dataset includes a wide variety of scenes—ranging from clean, well-lit areas to cluttered, low-light environments—it helps our YOLOv8 model learn to detect waste reliably in real-life Android application scenarios. This richness and diversity make MultiTrash an excellent resource for building a robust and generalizable waste detection system. </p>

#### 3.1 Dataset Composition
<p align="justify"> The MultiTrash dataset contains waste images collected from different real-world settings, ensuring that the model experiences a wide spectrum of visual contexts. The images come from both indoor and outdoor environments, featuring backgrounds such as pavements, grass, soil, and trash bins. Additionally, the dataset covers varied lighting conditions, from bright daytime illumination to evening and low-light scenes. It also includes clean, easily visible objects as well as partially occluded or overlapping waste items, which helps the model learn to detect trash even when it is not fully exposed or clearly separated from the background. </p>

* Key characteristics include:

> Real-world street-level waste images

> Indoor and outdoor settings

> Various backgrounds (grass, pavement, soil, cluttered bins)

> Day and night lighting conditions

> Clean, occluded, or overlapping trash objects

####  3.2 Categories of Waste
<p align="justify"> The dataset includes several categories of waste that represent the most common recyclable and non-recyclable materials found in the environment. These categories enable the model to recognize not just the presence of waste but also the type of waste detected. This is particularly important for applications such as recycling automation, smart waste bins, and environmental monitoring, where identifying the correct waste type is essential. </p>

* Common categories include:

> Plastic (bottles, bags, containers)

> Paper and cardboard

> Glass

> Metal cans

> Organic waste

> Textile materials

> General/mixed trash

#### 3.3 Why MultiTrash?
<p align="justify"> MultiTrash offers several advantages that make it ideal for our waste detection project. Since the dataset already includes high-quality bounding box annotations, it eliminates the need for manual labeling, significantly reducing development time. Its variety of scenes and object types ensures that the YOLOv8 model is exposed to many real-world situations, allowing it to generalize well across different environments. This leads to a more reliable and accurate waste detection system suitable for use in Android applications, recycling systems, and environmental sustainability tools. </p>


***


### 4.YOLO Fine-Tuning for Waste Detection

<p align="justify"> Fine-tuning YOLO involves training a pre-trained YOLOv8 model on a new, domain-specific dataset—in this case, the MultiTrash dataset—to adapt the model to a specific waste detection task. Instead of training from scratch, which requires large datasets and extensive computational resources, fine-tuning leverages the rich visual knowledge already learned from YOLOv8’s pretrained weights. This approach significantly speeds up training, improves performance, and makes the model more robust when dealing with the unique shapes, textures, and variations found in real-world trash images. </p>

#### 4.1 Why Fine-Tune YOLO Instead of Training From Scratch?

<p align="justify"> YOLOv8 models are pre-trained on large datasets such as COCO, which contain millions of diverse images. These models already understand general visual patterns—edges, shapes, textures, objects, and real-world contexts. When fine-tuning, the model retains this general visual knowledge but learns how to detect and classify waste items specifically. </p>

* Benefits of Fine-Tuning:

> Faster training compared to training from scratch

> Requires fewer dataset images

> Produces higher accuracy with limited data

> Allows model to adapt to specialized waste categories

> Reduces risk of overfitting on small datasets

<p align="justify"> This makes fine-tuning ideal for tasks like environmental waste detection, where datasets may be smaller and object appearances vary greatly. </p>

#### 4.2 What Happens During Fine-Tuning?

<p align="justify"> During fine-tuning, YOLOv8 updates only a portion of its internal weights to learn the features associated with waste objects. The early layers of the model already recognize basic visual features (lines, textures, shapes), so these are usually kept unchanged. The later layers—responsible for detecting and classifying objects—are gradually adapted to recognize specific waste categories such as plastic bottles, cans, cardboard, or glass. </p>

* Key Adaptations During Fine-Tuning:

> The model learns new patterns for identifying trash items in cluttered environments

> Bounding box prediction improves for irregularly shaped objects

> Classification layers learn multi-class waste categories

> Objectness confidence becomes more sensitive to waste items and less to background clutter

<p align="justify"> In simple terms, fine-tuning teaches YOLO how trash looks, where trash commonly appears, and how to distinguish between different waste materials. </p>

#### 4.3 Freezing and Unfreezing Layers

<p align="justify"> Fine-tuning often involves “freezing” certain layers of the model so that the training process only updates the parts that matter most for your task. For example, the backbone may be frozen while the neck and head are trained more aggressively. After initial training, the frozen layers can be “unfrozen” to further improve performance. </p>

* Common Fine-Tuning Approach:

> Freeze backbone (train only detection head)

> Train for several epochs to learn waste categories

> Unfreeze all layers

> Train again with a lower learning rate to refine entire model

<p align="justify"> This two-stage process speeds up training and reduces overfitting while still allowing the entire network to adapt to the waste detection dataset. </p>

4.4 Hyperparameter Adjustments During Fine-Tuning

<p align="justify"> Fine-tuning typically uses modified hyperparameters that help the model adjust smoothly to the new task. Lower learning rates prevent overwriting the pretrained knowledge too quickly, while techniques such as data augmentation and cosine learning rate decay ensure gradual, stable learning. </p>

* Typical Fine-Tuning Hyperparameters:

> Learning rate: lower than default (e.g., 0.001 → 0.0001)

> Epochs: 50–150 depending on dataset size

> Batch size: 8–32

> Strong data augmentation to increase dataset variability

> Early stopping to prevent overfitting

> Mixed precision (FP16) for faster training

#### 4.5 Fine-Tuning in the Context of Our Waste Detection Project

<p align="justify"> For our waste detection model, fine-tuning allowed YOLOv8 to learn the unique characteristics of different waste types using the MultiTrash dataset. Since trash items do not have consistent shapes or sizes, fine-tuning helped the model become more adaptable to irregular forms such as crumpled cans, folded cardboard, torn paper, or transparent plastic bags. The model also learned how waste commonly appears in cluttered or outdoor scenes, improving detection accuracy across diverse environmental conditions. </p>

* Fine-Tuning Benefits for Our Project:

> Improved detection of small items (e.g., bottle caps, cigarette butts)

> Better classification of complex waste materials

> Higher accuracy when objects are partially hidden or overlapped

> Strong generalization from limited dataset size

> Robust performance in real-time Android deployment

#### 4.6 Final Outcomes of Fine-Tuning
<p align="justify"> Fine-tuning led to significantly improved detection quality on the MultiTrash dataset. The model demonstrated high mAP scores, low loss values, and stable training behavior. More importantly, it performed consistently across various real-world scenarios, making it reliable for practical use in mobile waste detection applications. The fine-tuned YOLOv8 model is therefore well-optimized for detecting, localizing, and classifying waste items directly on Android devices in real time. </p>

<img width="1470" height="952" alt="Screenshot 2025-11-26 at 20 51 54" src="https://github.com/user-attachments/assets/2301925f-3cfa-4a48-84e7-87ce3472b482" />

