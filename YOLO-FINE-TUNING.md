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


### 4. Training Methodology

<p align="justify"> Training the YOLOv8 model for waste detection involves optimizing several interconnected components to ensure accurate bounding box placement, correct waste classification, and reliable detection in diverse real-world environments. The training process focuses on minimizing multiple loss functions, tuning critical hyperparameters, and applying strategies that help the model generalize well while avoiding overfitting. These methods collectively improve the model’s ability to detect different types of waste, even in challenging backgrounds or lighting conditions. </p>

#### 4.1 Loss Components

<p align="justify"> YOLOv8 uses a combination of loss functions to evaluate how well the model learns during training. Each component focuses on a different part of the detection task. The final training loss is a weighted sum of all three components described below: </p>

• Bounding Box Loss (CIoU/DIoU)
<p align="justify"> This loss measures how accurately the predicted bounding boxes match the ground-truth boxes. It considers not only the overlap between boxes but also the distance between their centers and their aspect ratios. This helps the model tightly and correctly enclose waste items such as bottles, cans, or cardboard pieces. </p>
• Objectness Loss
<p align="justify"> Objectness loss determines whether a region of the image actually contains an object or just background. By reducing this loss during training, the model becomes better at ignoring irrelevant areas (e.g., ground, leaves, shadows) and focusing only on real waste items. </p>
• Classification Loss (Binary Cross-Entropy)
<p align="justify"> Once an object is found, the model must identify which type of waste it is. Classification loss measures how accurately the model labels each detected object into categories such as plastic, paper, metal, or glass. Lower classification loss means better recognition of different waste materials. </p>

#### 4.2 Training Strategy
<p align="justify"> YOLOv8 training is designed to be efficient and adaptable to various hardware setups. Several optimization techniques and hyperparameters help the model converge faster and perform better across multiple waste categories. Below are the main strategies used in our training pipeline: </p>
• Batch Size (8–32)
<p align="justify"> The batch size defines how many images are processed in each training step. Larger batch sizes improve stability but require more GPU memory, while smaller sizes work better on limited hardware such as Colab GPUs. </p>
• Learning Rate Scheduling (Warmup + Cosine Decay)
<p align="justify"> The training begins with a warmup period where the learning rate slowly increases to prevent sudden gradient spikes. After warmup, a cosine decay schedule gradually lowers the learning rate to help the model fine-tune its weights smoothly. </p>
• Optimizer (AdamW or SGD)
<p align="justify"> AdamW provides faster convergence and works well with complex datasets, while SGD offers strong generalization. Either optimizer can be used depending on the hardware and desired training behavior. </p>
• Early Stopping
<p align="justify"> Training automatically stops when performance stops improving, preventing overfitting and saving unnecessary training time. </p>
• Mixed-Precision Training (FP16)
<p align="justify"> Using half-precision speeds up training and reduces memory usage without sacrificing model accuracy. This is especially useful on GPUs with limited VRAM. </p>