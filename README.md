# Neural Style Transfer (TensorFlow Hub)

## Overview
This project performs neural style transfer using TensorFlow Hub's arbitrary image stylization model. It combines the content of one image with the artistic style of another image.

## Features
- Uses Google’s pre-trained Magenta style transfer model.
- Allows image upload in Google Colab.
- Optional mode for loading images via URLs.
- Displays content, style, and output images.
- Saves and downloads the final stylized result.

## Model Used
TensorFlow Hub model:
https://tfhub.dev/google/magenta/arbitrary-image-stylization-v1-256/2

## How It Works
1. The user uploads (or loads via URL) a content image and a style image.
2. Images are resized, normalized, and converted to tensors.
3. The TF-Hub model generates a stylized output.
4. The result is displayed and saved as a JPEG image.

## Requirements
The following packages are installed automatically in Colab:
- tensorflow
- tensorflow-hub
- pillow
- matplotlib

## How to Use
1. Upload the notebook to Google Colab.
2. Run all cells.
3. Upload two images when prompted:
   - First: content image
   - Second: style image
4. The script displays the final stylized output.
5. The result is saved as: /content/stylized-result.jpg

## Optional
You may switch to URL image loading by changing:

use_upload = False
