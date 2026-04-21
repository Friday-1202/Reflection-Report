# AAE5303 Reflection Report

Student Name: [FAN Shiyu]  
Student ID: [25126018G]  
Group Number: [XIONG Haoran, WANG Xiaohan]  
Date: [2026/4/21]  

---

## 1. AI Usage Experience

During the AAE5303 project, I extensively used AI tools such as ChatGPT and Cursor to assist with the 3D reconstruction pipeline implementation. My project focused on reconstructing a 3D scene from the AMtown02 dataset using COLMAP and OpenSplat.

AI was mainly used for the following tasks:
- Understanding the overall pipeline (image → COLMAP → Gaussian Splatting)
- Writing command-line scripts for COLMAP (feature extraction, matching, mapping)
- Debugging errors during reconstruction
- Generating README documentation and GitHub formatting
- Explaining visualization tools such as MeshLab and SuperSplat

I used AI almost daily during the project, especially when encountering errors or when I needed to understand unfamiliar tools. The most useful features were:
- Chat-based explanations for understanding algorithms
- Step-by-step command generation
- Debugging suggestions when errors occurred

For example, when running COLMAP, I relied on AI to understand the meaning of parameters such as sequential matching and mapper settings. Without AI, it would have taken significantly more time to search documentation manually.

---

## 2. Understanding AI Limitations

One major issue occurred during the OpenSplat training phase on Google Colab.

Issue:
The training process was unexpectedly killed around iteration ~4500.

AI initially suggested that the issue was caused by insufficient iterations, which was incorrect.

Reason:
- GPU / RAM memory limit exceeded
- Colab session timeout
- Too many Gaussian points generated during training

This was a limitation of AI because it made a generic assumption without considering the actual runtime constraints of Colab.

Detection:
I identified the issue by:
- Observing that the process stopped suddenly without completing
- Checking Colab logs which indicated memory-related termination
- Noticing that earlier saved checkpoints (e.g., 4000 iterations) still existed

Fix:
- Reduced the total number of iterations (e.g., from 7000 to 4500)
- Enabled intermediate saving using:
  --save-every 1000
- Reduced image resolution using downscale factor

This experience showed that AI may provide plausible but incorrect explanations, and real debugging requires checking logs and system constraints.

---

## 3. Engineering Validation

To ensure that the reconstruction pipeline was correct, I performed several validation steps.

First, I verified the COLMAP outputs:
- cameras.bin → camera intrinsics
- images.bin → camera poses
- points3D.bin → sparse 3D points

I confirmed correctness by visualizing the sparse point cloud and checking whether the scene structure (roads and buildings) was reasonable.

Second, I validated the OpenSplat results:
- Compared outputs at different iterations (1000, 2000, 4000)
- Observed improvement in detail and density
- Ensured the scene geometry remained consistent

Third, I verified visualization results using SuperSplat:
- Checked if RGB colors were preserved
- Ensured no major distortions in the reconstructed scene
- Removed UI overlays (axes, grid) for clean visualization

These steps ensured that the pipeline was not only running but producing meaningful results.

---

## 4. Problem-Solving Process

One of the main challenges in this project was visualization quality and incorrect display results.

Issue:
When visualizing the final output in SuperSplat, the scene contained unwanted elements such as XYZ axes and UI overlays.

Initial AI suggestion:
AI suggested that this might be caused by rendering issues or incorrect file format, which was not accurate.

My approach:
- Investigated SuperSplat interface manually
- Identified that the axes and overlays were part of the visualization UI
- Explored settings such as "Display Options" and "Render Settings"

Solution:
- Disabled axes/grid display
- Turned off debug overlays
- Exported a clean rendered image/video

This process showed that:
- AI is helpful for general direction
- But real problem-solving often requires manual exploration and understanding tools

---

## 5. Learning Growth

Throughout this project, my technical skills improved significantly.

Key improvements:
- Understanding of 3D reconstruction pipeline (SfM → Gaussian Splatting)
- Ability to use COLMAP for camera pose estimation
- Experience with OpenSplat training and parameter tuning
- Familiarity with 3D visualization tools (MeshLab, SuperSplat)

At the beginning, I did not understand how images could be converted into a 3D model. The process seemed very complex and abstract.

By the end of the project, I was able to:
- Run a complete pipeline from raw images to 3D output
- Debug common errors in reconstruction
- Explain how camera poses and 3D points are generated

This significantly increased my confidence in working with computer vision systems.

---

## 6. Critical Reflection

AI played an important but mixed role in my learning process.

Positive aspects:
- Accelerated learning of new tools
- Reduced time spent on searching documentation
- Helped generate commands and explanations quickly

Negative aspects:
- Sometimes provided incorrect or oversimplified answers
- Risk of relying too much without understanding
- Required manual verification in many cases

For example, during debugging, AI often gave general suggestions, but the real solution required checking logs and experimenting.

If I were to do this project again:
- I would rely less on blindly copying AI-generated commands
- I would spend more time understanding each parameter
- I would verify AI outputs more carefully before using them

Overall, AI is a powerful assistant, but it cannot replace critical thinking and engineering judgment.

---

## 7. Evidence (Optional)

### Example Command (Used in OpenSplat)

```bash
python train.py \
  --data_path ./sparse \
  --image_path ./images \
  --num-iters 4500 \
  --save-every 1000 \
  --downscale-factor 2
