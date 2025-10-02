## Research Posting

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



