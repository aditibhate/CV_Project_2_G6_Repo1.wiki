## Research Posting:1

1. Author and Title : 
   * Authors: Md Fahim Shahriar, Samira Jahan Shammi, Md Shammir Ahmed, and Muhammad Aminur Rahaman 
   * Title: Computer Vision-Based Waste Classification and Management System 
   * IEEE Explore - https://ieeexplore.ieee.org/document/10797178
* What the paper does:
This paper proposes a computer vision–based waste classification and management system that automatically identifies and sorts garbage into categories like plastic, paper, glass, metal, batteries, organic, cloth, and e-waste. The goal is to make waste segregation faster, smarter, and less dependent on humans, reducing environmental hazards from landfilling and burning. The authors improve the VGG19 deep learning model to achieve high accuracy in classifying waste, even with low-quality images, and suggest its use in intelligent recycling systems. 

* Synopsis: 
The paper presents a comprehensive approach to automated waste classification using deep learning. A dataset of approximately 16,830 images spanning eight waste categories was collected and preprocessed through steps such as grayscale conversion, normalization, noise reduction, and resizing to 224×224 pixels. Baseline CNN models, including VGG16, VGG19, and ResNet-50, were trained for comparison. Building upon these, the authors proposed an improved VGG19 model that incorporated dropout, batch normalization, ReLU activation, max pooling, and early stopping to minimize overfitting and enhance performance. This customized model achieved an impressive 97.75% accuracy, significantly outperforming the standard VGG19’s 87.40%. Finally, the system was designed to classify waste into recyclable and non-recyclable categories, providing a practical and intelligent solution for effective waste management.

* Use in Project:
For our project, we can adapt their improved VGG19-based classifier into a mobile app. Blind users could scan waste items using their phone camera, and the app would provide audio feedback about the type of waste. Since the model separates recyclable from non-recyclable materials, we can extend it to suggest creative reuse ideas for items like paper, plastic, or glass.


***

2. Author and Title :
   * Author: Lei Yu, Guangyao Pan, Mengning Li
   * Title: Garbage Detection Algorithm Based on Deep Learning
   * IEEE explore: https://ieeexplore.ieee.org/document/9586894

* What the Paper Does:
This paper presents an intelligent garbage detection algorithm aimed at improving both speed and accuracy in waste classification tasks. The authors constructed a dataset of common garbage categories such as plastic bottles, cartons, paper cups, cans, batteries, and masks. To overcome the problems of missing or incorrect annotations in datasets, they used YOLOv4 with a self-learning strategy that refines labels over time. They also integrated a fast Non-Maximum Suppression (NMS) method to speed up detection. The model achieved high performance, with a mean Average Precision (mAP) of 95.36% and a real-time detection speed of 25 milliseconds per image

* Synopsis of the Work:
The study highlights the challenge of growing urban waste and the need for automated classification for recycling. Traditional approaches, such as SVMs or R-CNN-based models, showed lower accuracy and slower speed. In contrast, the proposed method combines YOLOv4, dataset self-learning, and fast NMS to handle irregular shapes, multiple garbage items, and occlusions in real-world scenarios. Extensive experiments compared the approach with Faster R-CNN and YOLOv3, showing superior performance in both precision and detection time. The outcome suggests that deep learning can play a major role in efficient, scalable garbage sorting and detection

* Architecture and Algorithm Used:
The detection model is built on YOLOv4, which treats detection as a regression problem, allowing end-to-end prediction at high speed. The backbone included convolutional layers, Mish and Leaky ReLU activations, and DropBlock regularization. Input images were resized to 576×576 pixels for optimal trade-off between speed and detail. The self-learning strategy updated the dataset iteratively, reducing manual annotation errors and improving detection accuracy. The fast NMS algorithm further reduced latency by filtering boxes in parallel instead of sequentially, ensuring real-time responsiveness even with multiple objects in view

* How We Can Use It in Our Project:
For our mobile app designed to help users identify waste, this paper’s methods can be adapted even if we move to newer YOLO versions like YOLOv8. The detection model can identify items and provide audio feedback in real time, guiding the user to separate recyclables from non-recyclables. By using techniques like dataset self-learning, we can minimize the need for extensive manual labeling, while fast NMS ensures low-latency detection suitable for mobile environments. Augmentations such as low-light and occlusion handling can make the app practical in everyday conditions. This enables our project to deliver accurate, accessible, and fast waste classification for blind users.

* Summary of What Can Be Kept from the Paper:
Even if we upgrade to YOLOv8 or beyond, several core ideas from this paper remain valuable. The self-learning strategy can continually improve dataset quality and reduce labeling effort. Data augmentation (noise, brightness shifts, rotations) helps models generalize to real-world conditions. Balanced input image sizing ensures speed and accuracy trade-offs, while fast or optimized NMS keeps predictions responsive. Lastly, an emphasis on small object detection ensures that items like caps, batteries, or wrappers are not missed. These transferable strategies can strengthen any YOLO-based waste detection system, making them highly applicable to your “waste sorter for the blind” project.

***

3. Author and Title
- **Authors:** Sanjana Patel G. M., Suraj K. C.  
- **Title:** A Novel CNN-Based Approach for Intelligent Garbage Detection and Localization  
- **URL:** [IEEE Xplore – A Novel CNN-Based Approach for Intelligent Garbage Detection and Localization](https://ieeexplore.ieee.org/document/10074536)

Synopsis :
This paper focuses on solving the waste management problem by building a **computer vision system** that can detect and localize garbage using **CCTV cameras**.  
Instead of relying on manual monitoring or costly sensors, the authors propose an **end-to-end deep learning solution** that works with existing CCTV footage.  

Key Details:
- **Model Used:** VGG-16 (trained on COCO subset + CCTV footage)  
- **Goal:** Classify images and estimate garbage levels in different areas  
- **Preprocessing Steps:**  
  - Adaptive thresholding  
  - Gaussian blur  
  - Resizing images to 224×224 pixels  
- **Model Adjustments:**  
  - Fine-tuning last 3 layers  
  - Dropout regularization (0.75) to prevent overfitting  
- **Performance:** Achieved ~97.8% mean average precision (mAP)  
- **Deployment:** Predictions stored in an SQLite database, linked to an Android mobile app  

Use in Project:
This paper demonstrates how **VGG-16 can be adapted** for real-world garbage detection.  

Relevant to My Project:
- **Preprocessing:** Techniques like Gaussian blur and adaptive thresholding are useful since blind users’ phone cameras often capture **noisy or low-quality images**.  
- **Deployment Insight:** The integration with an **Android mobile app** provides a model for creating a **user-friendly interface**.  

Adaptation for Accessibility:
- Instead of alerting city workers, the app would:  
  - **Classify waste items** through a phone camera  
  - Provide **audio/haptic feedback** for blind or visually impaired users  
- Waste can be grouped into **recyclable** and **non-recyclable** categories.  

Citation:
Patel, S. G. M., & Suraj, K. C. *A Novel CNN-Based Approach for Intelligent Garbage Detection and Localization*. IEEE Xplore.

***

4.Author and Title of Paper:
Jenil Kanani. “Image Recognition for Garbage Classification Based on Pixel Distribution Learning.” Department of Computing Science, University of Alberta, July 16, 2024.

URL: https://arxiv.org/pdf/2409.03913

Synopsis:
This paper addresses the pressing issue of waste management by exploring computer vision techniques for automated garbage classification. Traditional manual sorting is accurate but inefficient and labor-intensive, so the author investigates how AI can improve the process. Historically, models like Support Vector Machines (SVMs) and convolutional neural networks (CNNs) have been used for this purpose. While CNNs show strong performance, they come with high computational costs and are sensitive to image variations such as color shifts and distortions. To overcome these limitations, the study proposes leveraging pixel distribution learning, a technique previously successful in background subtraction tasks.

The research uses the Kaggle Garbage Classification dataset, consisting of images across six categories: cardboard, glass, paper, metal, trash, and plastic. The CNN architecture follows a VGGNet-inspired design, and three main experiments are conducted: training with original images, training with augmented images, and training with shuffled image patches (both 4×4 and 32×32 sizes). Results show that data augmentation improves generalization, but the most interesting finding is that small patch shuffling (4×4) enhances classification accuracy (up to 82.4%), while large patch shuffling (32×32) harms performance. This suggests that models trained with small-scale disruptions learn pixel distribution patterns more effectively, preserving key spatial information while still improving robustness.

Use:
For Project 2, this research provides a valuable methodological insight: preprocessing strategies such as small-scale patch shuffling and data augmentation can significantly boost model generalization. If our project involves image classification tasks—whether in robotics, environmental monitoring, or automated sorting systems—we could adopt similar approaches to reduce overfitting and make our models more robust against visual distortions.

Additionally, the paper highlights how pixel distribution learning can reduce reliance on computationally expensive CNN architectures. This is especially useful if our project requires deploying models on resource-limited hardware, such as embedded systems or mobile robots. By incorporating these insights, we could design an efficient and resilient classification pipeline that balances accuracy with practical deployment constraints.


