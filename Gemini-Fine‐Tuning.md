# Gemini Fine-Tuning for Recycling Suggestions

## 1. Overview

As part of our waste detection system, we fine-tuned **Google Gemini** to perform a specialized task:  
**Given an image of a trash item and its classification label, Gemini generates three actionable recycling or reuse suggestions.**

Unlike YOLOv8—which detects and identifies trash items—Gemini focuses on producing **contextual, sustainability-focused guidance** in natural language. This allows the app to not only detect waste, but also educate users on how to handle it responsibly.

---

## 2. Purpose of Gemini Fine-Tuning

YOLOv8 answers the question:  
➡️ *“What object is in the image?”*

Gemini answers the next question:  
➡️ *“What can I do with this object to recycle or reuse it?”*

This transforms the system from purely analytical to environmentally actionable, providing value directly to end users.

---

## 3. Training Data Structure

Each training example included:

- **Image:** A picture of a waste item (bottle, can, cardboard, etc.)
- **Label:** The detected object category from YOLOv8 (e.g., “plastic bottle”)
- **Response:** Three specific recycling or reuse instructions

### Example Training Record

**Input Prompt:**  
“Here is an image of trash. The object is labeled: **plastic bottle**.  
Give 3 ways to recycle or reuse this item.”

**Expected Output:**  
1. Rinse the bottle and place it in your local plastic recycling bin.  
2. Remove the cap and recycle it separately if your facility requires it.  
3. Reuse the bottle for watering plants or crafting before recycling.

By training on many examples like this, Gemini learned to consistently produce structured, actionable tips.

---

## 4. Fine-Tuning Method

### 4.1 Data Preparation  
- Images were resized and formatted for multimodal input.  
- Prompts and responses followed a consistent structure.  
- Each item included exactly three tips to reinforce pattern reliability.

### 4.2 Instruction Format  
Every training sample followed this template:
User Input:
"Here is an image of trash. The item is labeled: <waste_type>.
Please give 3 ways to recycle or reuse this object."

This helped Gemini learn the style, tone, and structure expected during inference.

### 4.3 Training Settings  
- Moderate learning rate to preserve Gemini’s general reasoning abilities  
- Multiple epochs to ensure stable convergence  
- Validation on held-out examples to check clarity and accuracy  
- Emphasis on concise, safe, environmentally sound instructions

---

## 5. Behavior After Fine-Tuning

Once fine-tuning completed, Gemini began generating consistent and relevant recycling suggestions for any trash image + label pair.

### Example

**Input:**  
Image of an aluminum soda can  
Label: **metal can**

**Gemini Output:**  
1. Rinse the can and place it in a designated aluminum recycling bin.  
2. Crush the can to save space in your recycling container.  
3. Reuse it for small crafts or storage before recycling.

The suggestions are:

- Object-specific  
- Environmentally responsible  
- Always structured in exactly 3 steps  

---

## 6. Integration Into the App

Our full system works as follows:

1. **YOLOv8 detects** the object and produces a label.  
2. The **label + image** are sent to the fine-tuned Gemini model.  
3. Gemini generates **three tailored recycling tips**.  
4. The Android app displays those suggestions to the user.

This creates a seamless pipeline from **visual detection → meaningful environmental action**.

---

## 7. Benefits of Gemini Fine-Tuning

- Provides personalized, helpful recycling guidance  
- Enhances user engagement and sustainability awareness  
- Works with diverse waste categories  
- Easily integrates with computer vision models  
- Produces clean, structured responses every time  
- Adds educational value beyond simple classification  

---

## 8. Summary

Through fine-tuning Gemini, we extended our waste detection system beyond identification. Now, after YOLOv8 determines what trash is in an image, Gemini provides **three clear, practical recycling or reuse tips** customized to the object. This transforms the app into a tool that not only recognizes waste, but also promotes environmental responsibility in everyday life.