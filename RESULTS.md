## Model Detection Results

<p align="justify"> This section shows the trained model's performance on real-world waste images, demonstrating its ability to detect and classify various waste materials with confidence scores.

The following images present the waste detection model's inference results on test images. Each detection includes:</p>

> Bounding box: Colored rectangle around the detected object

> Class label: The predicted waste category (plastic, paper, metal, glass, etc.)

> Confidence score: A numerical value (0-1) indicating the model's certainty in its prediction


### Detection Examples
<p align="center">
<img height="500" alt="Screenshot 2025-11-29 at 19 36 47" src="https://github.com/user-attachments/assets/fc6e6ff2-6c31-4ba9-91b0-bb36425a5980" />
<br>
<span><b>Figure 1: Mixed Waste in Basket</b></span>
</p>

* Detections: Multiple items including plastic containers (0.72, 0.65 confidence) and several paper items (0.77, 0.61, 0.79 confidence) in a waste basket.

* Analysis: The model identifies multiple overlapping objects in a cluttered scene with moderate to high confidence scores.

***

<p align="center">
<img height="500" alt="Screenshot 2025-11-29 at 19 36 58" src="https://github.com/user-attachments/assets/ca42cafe-7ee7-4148-94fb-a71daebe5fec" />
<br>
<span><b>Figure 2: Complex Multi-Category Scene</b></span>
</p>

* Detections: Large plastic bag (0.88), paper materials (0.94, 0.95), metal cans (0.92, 0.94), and wrapper (0.86) in a cardboard box.

* Analysis: The model detects various waste categories with confidence scores ranging from 0.86 to 0.95, showing its ability to distinguish between different materials packed together.

***

<p align="center">
<img height="500" alt="Screenshot 2025-11-29 at 19 37 06" src="https://github.com/user-attachments/assets/f83a1c2b-0c32-458b-bf94-f90e7ebe1d43" />
<br>
<span><b>Figure 3: Metal Cans Detection</b></span>
</p>


* Detections: Multiple aluminum/metal beverage cans with confidence scores of 0.92-0.95.

* Analysis: Metal detection shows consistent performance with confidence scores above 0.90, aligning with the 83% accuracy observed in the confusion matrix.

***

<p align="center">
<img height="500" alt="Screenshot 2025-11-29 at 19 37 12" src="https://github.com/user-attachments/assets/fa3aa375-61c6-4421-97fe-9917de5ee64a" />
<br>
<span><b>Figure 4: Single Metal Can (Close-up)</b></span>
</p>

* Detection: A Single metal CAN detected with 0.94 confidence.

* Analysis: The model maintains high confidence on isolated objects in close-up views.

***
<p align="center">
<img height="500" alt="Screenshot 2025-11-29 at 19 58 57" src="https://github.com/user-attachments/assets/5c5f5819-ebed-4fc3-937a-35d0309f711c" />
<br>
<span><b>Figure 5: Paper Waste Detection</b></span>
</p>

* Detections: Multiple crumpled paper items with confidence scores ranging from 0.26 to 0.84.

* Analysis: Variable confidence scores indicate difficulty detecting deformed or crumpled paper materials. More visible pieces receive higher scores (0.80-0.84), while heavily crumpled items show lower confidence.

***


<p align="center">
<img height="500" alt="Screenshot 2025-11-29 at 19 59 05" src="https://github.com/user-attachments/assets/c5fb18a6-1b32-458a-a549-ef0cde449e04" />
<br>
<span><b>Figure 6: Multi-Material Waste Bag</b></span>
</p>

* Detections: Plastic items (0.91, 0.80, 0.92), paper (0.83, 0.67), and wrapper (0.86, 0.39) in a black garbage bag.

* Analysis: The model handles multiple waste types bundled together, though confidence varies depending on item visibility and position.

***


<p align="center">
<img height="500" alt="Screenshot 2025-11-29 at 19 59 13" src="https://github.com/user-attachments/assets/e4468fc1-3a90-443f-8b36-8da6d388bb7a" />
<br>
<span><b>Figure 7: Ground Litter Detection</b></span>
</p>

* Detection: Single plastic item detected on gravel surface with 0.78 confidence.

* Analysis: The model detects waste on textured backgrounds like gravel surfaces with moderate confidence.

***

<p align="center">
<img height="500" alt="Screenshot 2025-11-29 at 19 59 21" src="https://github.com/user-attachments/assets/15cab5ff-48f0-44f1-bb3e-b30354876978" />
<br>
<span><b>Figure 8: Paper Products in Container</b></span>
</p>

* Detections: Plastic container (0.90) and paper items (0.36, 0.85).

* Analysis: The model shows higher confidence on plastic containers compared to paper materials, with paper detection varying based on visibility.

***

<p align="center">
<img height="500" alt="Screenshot 2025-11-29 at 19 59 59" src="https://github.com/user-attachments/assets/d6569e3d-2e2f-4e3a-89dd-9d0379e0bc32" />
<br>
<span><b>Figure 9: Styrofoam Detection</b></span>
</p>

* Detections: Multiple styrofoam pieces with confidence ranging from 0.47 to 0.93.

* Analysis: Styrofoam detection shows consistent performance with most detections above 0.80 confidence, matching the 83% accuracy from training metrics.

***

<p align="center">
<img height="500" alt="Screenshot 2025-11-29 at 20 00 06" src="https://github.com/user-attachments/assets/9624f320-23b6-4701-a873-e05901cd906b" />
<br>
<span><b>Figure 10: Glass Bottle Detection</b></span>
</p>

* Detection: Brown glass bottle with 0.93 confidence.

* Analysis: Glass detection achieves high confidence, consistent with the 81% accuracy observed during training.

***

<p align="center">
<img height="500" alt="Screenshot 2025-11-29 at 20 00 15" src="https://github.com/user-attachments/assets/6db22fe0-5dbb-47f5-b726-63c18a408189" />
<br>
<span><b>Figure 11: Metal Food Can</b></span>
</p>

* Detection: Metal food can with 0.93 confidence.

* Analysis: The model detects different types of metal containers with similar high confidence levels.

***

<p align="center">
<img height="500" alt="Screenshot 2025-11-29 at 20 00 24" src="https://github.com/user-attachments/assets/154945c0-f6ff-416b-aecf-627eb430f796" />
<br>
<span><b>Figure 12: Outdoor Scattered Waste</b></span>
</p>

* Detections: Multiple items including plastic (0.44-0.75), paper (0.26-0.89), and wrapper (0.39-0.84) scattered on the ground.

* Analysis: This scene shows lower and more variable confidence scores due to cluttered background, overlapping objects, and outdoor lighting conditions.

***

<p align="center">
<img height="500" alt="Screenshot 2025-11-29 at 20 00 32" src="https://github.com/user-attachments/assets/54dc86c5-3526-437c-9e86-52f3da0b2a3e" />
<br>
<span><b>Figure 13: Glass Bottle on Sand</b></span>
</p>

* Detection: Glass bottle with 0.92 confidence.

* Analysis: The model detects glass on sandy backgrounds with high confidence.
