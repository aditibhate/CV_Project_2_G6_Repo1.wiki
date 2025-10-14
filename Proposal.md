# Topic : TrashTalk
An AI waste detector app for low vision or blind people.

## Group 6 Members
Imran Aziz 

Saijyoti Gurulingappa Meti 

Akanksh Ramanagara Vijaykumar 

Aditi Bhate

# Section 1: Goal Statement
<p align="justify">
The goal of our project, TrashTalk: The AI That Talks About Trash, is to develop an AI-powered Android application that can automatically detect, identify, and classify waste items in real time using the phone’s live camera feed.  

The app is designed especially for blind and low-vision users, allowing them to point their phone toward any waste item and instantly hear what type of material it is — for example, plastic, metal, paper, glass, or organic.  

TrashTalk will also provide audio feedback describing whether an item is recyclable or non-recyclable, and offer creative “Best Out of Waste” ideas to encourage reusing materials instead of discarding them.  

The app will combine YOLOv8 for live object detection and VGG19 for detailed waste classification, using the TACO (Trash Annotations in Context) dataset for training. And will be using Gemini for suggesting creative ideas for recycling waste. </p> 

---

## Our Main Objective

- **Enable real-time waste detection and tracking** using the phone’s live camera feed.  
- **Provide audio feedback** through Text-to-Speech (TTS) for accessibility.  
- **Generate eco-friendly reuse ideas** for each recyclable waste item detected.  
- **Promote environmental awareness and support independent use** for visually impaired users. 

--- 

# Inputs

The **TrashTalk** app takes multiple types of inputs from both the user and the system components to enable accurate detection, classification, and audio output.


## a. Primary Input: Live Camera Feed
- When the user opens the **TrashTalk** app, the **live camera feed** starts automatically.  
- The app continuously captures frames in real time for object detection.  
- Each frame acts as an input to the **YOLOv8 detection model**, which runs locally on-device using **TensorFlow Lite (TFLite)**.  


## b. Manual Input (Optional)
- The user can tap a **“Scan”** button to trigger detection or rescan if needed.  
- **Voice input** or **gesture controls** can optionally trigger scanning for enhanced accessibility.  


## c. Detected Bounding Boxes (Intermediate Input)
- **YOLOv8** detects and provides **bounding boxes** (coordinates and confidence scores) around objects such as **plastic bottles, paper cups, cans, or glass jars**.  
- Each bounding box is treated as a **cropped sub-image input** for the next step — classification.  


## d. Classification Input (Cropped Image)
- The **cropped region** of the image (region of interest from YOLO) is passed to the **VGG19** model for **material classification** (e.g., plastic, glass, paper).  
- This helps refine the detected object type and confirm **recyclability**.  


## e. API Input (Best Out of Waste Ideas)
- After successful detection and classification, the app can optionally call the **Gemini API (Vertex AI)** to fetch **3–5 creative reuse ideas** for the detected material type.  
- These ideas are then delivered through **Text-to-Speech (TTS)** and displayed in **large text** for accessibility.  

<p align="center">
  <img src="https://github.com/user-attachments/assets/a7ae04c1-4abf-4505-8c61-1d30417eb9c3" 
       width="35%" 
       alt="Input Scan Screenshot"><br>
  <em>Figure 1: Live camera input scan interface of the TrashTalk app</em>
</p>



---

# Outputs

The **TrashTalk** system provides multiple outputs — **visual**, **audio**, **textual**, and **haptic** — designed for both **accessibility** and **user engagement**.


## a. Visual Output (On-Screen Detection)
- Bounding boxes with **labels** and **confidence scores** are displayed on top of the live camera feed.  
- Example detections:
  - “Paper – 0.93”  
  - “Plastic Bottle – 0.87”  
- The user can see the waste object outlined in real time as it is detected.


## b. Audio Output (Text-to-Speech)
- The app uses the Android **Text-to-Speech (TTS)** engine to **announce detection results aloud**.  
- Example outputs:
  - “Paper detected, recyclable.”  
  - “Plastic bottle detected, you can reuse it as a plant pot.”  
- If detection confidence is low, the app says:  
  - “Not sure — try scanning again.”


## c. Classification Output
- The **VGG19** classifier outputs the **waste category** and **confidence level**, confirming the type of material (e.g., paper, metal, glass).  
- The classification result is briefly displayed on-screen and also used for generating **“Best Out of Waste”** suggestions.


## d. Suggestion Output (Best Out of Waste Ideas)
- The app generates **1–3 spoken reuse ideas** for the detected waste item using **Gemini API–generated suggestions**.  
- Example outputs:
  - “Plastic bottle detected. You can make a bird feeder or a pen holder.”  
  - “Glass jar detected. You can reuse it as a candle holder.”  
- These ideas are also shown as **large, easy-to-read text** on the screen for low-vision users.


## e. Haptic Output (Vibration Feedback)
- The phone **vibrates briefly** to indicate:
  - Successful detection or scan completion.  
  - The app is ready for a new scan.  


## g. Optional Summary Output
- At the end of a scan session, users can **hear or view a summary** of all detected waste items and their suggested reuse ideas.  
- Example:
  > “You detected 3 items: plastic bottle, paper cup, and metal can.  
  > All recyclable. Reuse ideas shown on screen.”  

<p align="center">
  <img src="https://github.com/user-attachments/assets/2921fa3a-cefe-4f36-b55b-df652fc17795" 
       width="35%" 
       alt="TrashTalk Detection Result Screenshot"><br>
  <em>Figure 2: Detection results displayed on the TrashTalk live camera feed</em>
</p>

---

# Section 2: Development Platform and Target AVD and Device

* We will develop the <strong>TrashTalk</strong> application using <strong>Android Studio</strong> as the main development environment.

* The project will be built in <strong>Kotlin</strong> and <strong>Python</strong> (for model conversion), integrating <strong>TensorFlow Lite</strong> and <strong>OpenCV</strong> libraries for image processing and real-time object detection.

* We will target <strong>API Level 31 (Android 12)</strong> for compatibility with modern devices and features such as <strong>Text-to-Speech (TTS)</strong>, <strong>CameraX</strong>, and the <strong>TensorFlow Lite Interpreter</strong>.

* The application will be tested on a <strong>Google Pixel 6</strong> physical device to evaluate real-time performance, detection accuracy, and accessibility features.


***

# Section 3: Algorithms 

1. YOLOv8 - You Only Look Once
<p align="justify">
We will use the YOLOv8 (You Only Look Once) object detection algorithm to automatically detect and locate waste items such as plastic bottles, paper cups, cans, glass containers, and other trash captured through the phone’s camera. YOLOv8 is a fast and accurate real-time object detection model that works efficiently on mobile devices. It processes the entire image in a single pass, predicting bounding boxes and class labels for multiple objects at once. For example, if an image contains a plastic bottle and a paper cup, the model will display bounding boxes labeled “Plastic Bottle – 0.95” and “Paper Cup – 0.90,” showing their detection accuracy.</p>


<p align="center">
  <img src="https://github.com/user-attachments/assets/230cfca9-b461-47dd-9d60-e04520717060" 
       width="40%" 
       alt="TrashTalk Waste Detection Screenshot"><br>
  <em>Figure 3: Waste detection process in the TrashTalk app using YOLOv8</em>
</p>


<p align="justify">

To prepare the input for detection, the image captured by the user will be resized and normalized to help the model analyze it effectively. The YOLOv8 network has three main parts: the backbone, which extracts visual features from the image; the neck, which combines features from different layers; and the head, which predicts bounding boxes, confidence scores, and object labels. This single-shot detection structure makes YOLOv8 suitable for fast, real-time applications on Android.

For training, we will use the TACO (Trash Annotations in Context) dataset. TACO is an open-source dataset specifically designed for waste detection and classification tasks. It contains thousands of real-world images of litter and waste in various conditions, with pixel-level annotations and detailed categories such as plastic, paper, metal, glass, organic, textile, and e-waste. This dataset provides diverse lighting, backgrounds, and weather conditions, helping the model generalize better to real-life scenarios. Using TACO allows us to train the YOLOv8 model with a wide variety of waste types and environmental contexts without manually collecting and labeling data.
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/6f702296-f0d9-47e8-a921-a26389affa93" 
       width="45%" 
       alt="TACO Annotated Dataset Screenshot"><br>
  <em>Figure 4: Annotated images from the TACO (Trash Annotations in Context) dataset used for training the TrashTalk detection model.</em>
</p>


<p align="justify">

We will train the YOLOv8 model in Google Colab using the “nano” version (yolov8n.pt), which is optimized for mobile devices. The model will be trained for around 100 epochs with data augmentation techniques such as image flipping, rotation, and brightness adjustments to improve robustness. During training, YOLO learns to detect the position and class of each waste item, outputting bounding boxes with confidence scores and category labels.

When the trained model is deployed in the app, it will process each captured frame in real time and identify all visible waste items. The output will consist of bounding boxes, labels, and confidence scores for each detected object. Each final bounding box will then be used to crop the detected object, which will later be passed to the classification module.

The trained YOLOv8 model will be converted into a TensorFlow Lite (.tflite) format for integration into our Android app. The app will use the TensorFlow Lite Interpreter API to run detection directly on the mobile device, ensuring fast performance without needing an internet connection. The live camera preview will display bounding boxes and labels drawn using Android’s Canvas feature. For accessibility, the app will use the Text-to-Speech (TTS) engine to read out the detected item aloud, for example: “Plastic bottle detected, recyclable.”

We selected YOLOv8 because it provides high accuracy and real-time speed (around 20–30 frames per second) while being lightweight enough for mobile devices. It can detect multiple waste objects in a single frame and performs well under varied lighting or background conditions, which is essential for blind or low-vision users who may capture images in different environments. By using the TACO dataset, we ensure the model learns from real world waste scenarios, improving both accuracy and general usability. 
</p>


Reference Used - M. F. Shahriar, S. Jahan Shammi, M. S. Ahmed and M. Aminur Rahaman, "Computer Vision Based Waste Classification and Management System," 2024 IEEE International Conference on Computing, Applications and Systems (COMPAS), Cox's Bazar, Bangladesh, 2024, pp. 1-6, doi: 10.1109/COMPAS60761.2024.10797178.

2. VGG19 – Visual Geometry Group Network

<p align="justify"> In this project, the VGG19 network will be trained on a household waste classification dataset containing 12 categories, including paper, plastic, various types of glass, metal, biological waste, clothes, shoes, batteries, and general trash. The purpose of this module is to classify cropped images of waste items into these predefined categories, allowing the system to support more accurate sorting for recycling, composting, and disposal. The dataset provides a diverse collection of real-world images, enabling the VGG19 network to learn robust visual representations of objects under different lighting conditions, orientations, and backgrounds. This diversity ensures that the model generalizes well to practical environments where waste items may appear in varying shapes, positions, or lighting.
 </p> <p align="justify"> The VGG19 architecture, developed by the Visual Geometry Group at the University of Oxford, is a deep convolutional neural network known for its simplicity and uniform design. Unlike earlier models such as AlexNet or more complex ones like ResNet, VGG19 uses a straightforward approach — stacking multiple small 3×3 convolutional filters across its layers. This strategy enables the network to capture intricate hierarchical features, starting from simple edges and textures in early layers to complex object patterns in deeper layers. Max-pooling layers are inserted between groups of convolutional layers to gradually reduce spatial resolution while expanding the receptive field, allowing the network to learn spatial hierarchies efficiently. The final fully connected layers at the end of the architecture integrate the learned feature maps to make high-level classification decisions. </p> <p align="justify"> In the proposed waste detection pipeline, the YOLOv8 model will first detect and localize waste items within an image by generating bounding boxes for each object. These cropped regions will then be passed to the VGG19 network for fine-grained category classification. This two-stage pipeline takes advantage of both models — YOLOv8’s ability to rapidly identify object locations and VGG19’s capacity to extract detailed features for precise categorization. As a result, the system can process images containing multiple waste objects and accurately classify each one into its corresponding type, improving sorting efficiency and reliability compared to using YOLO alone.
 </p>  <p align="justify"> The VGG19 training process will use cropped images of waste detected by YOLO, resized and normalized to the network’s expected input size (typically 224×224 pixels). The model will be trained using a cross-entropy loss function, optimizing its final classification layer to predict one of the 12 waste categories for each input image. The implementation will use TensorFlow’s Keras application tf.keras.applications.VGG19 as the base model, with the last fully connected layer modified to output 12 category logits. During training, the early convolutional layers will learn general image features such as edges and textures, while deeper layers will learn object-specific visual patterns, allowing the network to distinguish between similar materials like glass and plastic. This hierarchical learning enables the VGG19 network to contribute high accuracy and detailed recognition to the overall waste classification system. </p> <p align="justify"> The trained VGG19 model will play a key role in the final waste recognition pipeline by providing category-level predictions for each detected waste item. Together with YOLOv8, it forms a robust two-stage system that enhances detection precision and classification performance. More information about using and customizing the VGG19 model in TensorFlow can be found in the official documentation: <a href="https://www.tensorflow.org/api_docs/python/tf/keras/applications/VGG19">https://www.tensorflow.org/api_docs/python/tf/keras/applications/VGG19</a>


# Section 4: GUI and FlowChart

[GUI](https://github.com/aditibhate/CV_Project_2_G6_Repo1/wiki/GUI)

[FlowChart](https://github.com/aditibhate/CV_Project_2_G6_Repo1/wiki/FlowChart)



