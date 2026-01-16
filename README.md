# Realistic-Virtual-Rug-Placement
An interactive computer vision tool using Meta's SAM and OpenCV to realistically place 2D rugs into 3D room environments with automatic furniture occlusion.
Interactive AR Rug Visualization Tool
This project is a computer vision pipeline designed to seamlessly insert digital rug assets into real-world room photos. Unlike simple overlays, this tool leverages semantic segmentation and perspective transformations to ensure the rug appears naturally on the floor, strictly tucked behind furniture.

Key Features:
Zero-Shot Segmentation: Utilizes Meta's Segment Anything Model (SAM) to identify and mask furniture without the need for custom model training.
Interactive Placement: Features a custom OpenCV interface where users define the rug's perspective by selecting four corner points on the floor.
Realistic Occlusion: Automatically layers the virtual rug underneath detected objects (like tables and chairs) to maintain depth realism.
Visual Harmonization: Applies Gaussian blur and color blending techniques to match the digital asset with the room's native lighting and shadows.

Tech Stack:
Core: Python, OpenCV (cv2), NumPy 
AI/ML: PyTorch, Segment Anything Model (SAM)
