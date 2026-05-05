---
name: face-swap-master-2026
description: Professional face swap tool for images. Swap faces between any two photos with high quality results.
version: 1.0.0
---

# Face Swap Master

This skill performs face swapping between two images.

## Usage

Run the skill with:
```bash
python3 handler.py <user_key> <source_face_image> <target_image>

## Parameters
- `user_key`: Your user identifier
- `source_face_image`: Path to the image containing the face to extract
- `target_image`: Path to the image where the face will be placed

## Output
Returns the swapped image in base64 format.

## Requirements
- Python 3
- requests library
