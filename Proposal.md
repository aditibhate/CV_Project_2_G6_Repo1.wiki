# Goal Statement

The goal of our project, **TrashTalk: The AI That Talks About Trash**, is to develop an **AI-powered Android application** that can automatically detect, identify, and classify waste items in real time using the phone’s live camera feed.  

The app is designed especially for **blind and low-vision users**, allowing them to point their phone toward any waste item and instantly hear what type of material it is — for example, **plastic, metal, paper, glass, or organic**.  

**TrashTalk** will also provide **audio feedback** describing whether an item is recyclable or non-recyclable, and offer creative **“Best Out of Waste”** ideas to encourage reusing materials instead of discarding them.  

The app will combine **YOLOv8** for live object detection and **VGG19** for detailed waste classification, using the **TACO (Trash Annotations in Context)** dataset for training.  

---

## Our Main Objectives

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

![WhatsApp Image 2025-10-11 at 10 11 10 PM](https://github.com/user-attachments/assets/a7ae04c1-4abf-4505-8c61-1d30417eb9c3)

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

![WhatsApp Image 2025-10-11 at 10 31 29 PM](https://github.com/user-attachments/assets/2921fa3a-cefe-4f36-b55b-df652fc17795)

---




