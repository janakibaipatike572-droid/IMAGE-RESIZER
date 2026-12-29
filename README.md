# Python Image Resizer

## Description

A command-line image resizing application built using Python
and Pillow. It allows users to resize images while maintaining
their original aspect ratio.

## Features

- Resize images to custom maximum dimensions
- Preserve the original aspect ratio
- Support common image formats such as JPG and PNG
- Save resized images separately
- Prevent accidental overwriting of existing output
- Validate dimensions and handle file errors

## Technologies Used

- Python 3
- Pillow
- pathlib

## Project Structure

```text
python-image-resizer/
├── main.py
├── requirements.txt
├── README.md
└── .gitignore
```

## Installation

1. Download or clone the repository.
2. Install Python 3.
3. Open the project folder.
4. Install dependencies.

```bash
python -m pip install -r requirements.txt
```

## Run the Program

```bash
python main.py
```

## How to Use

1. Enter the path of an image.
2. Enter the maximum width in pixels.
3. Enter the maximum height in pixels.
4. Find the resized image in the original image folder.

The image is fitted within the requested dimensions without
enlarging it. The original image is preserved.

## Example Output

```text
=== Python Image Resizer ===
Enter image path: photo.jpg
Enter maximum width: 800
Enter maximum height: 600
Image resized successfully!
New size: (800, 533)
Saved as: photo_resized.jpg
```

The resulting dimensions depend on the original image size.

## Future Improvements

- Batch image resizing
- Image format conversion
- Graphical user interface
- Image compression controls
- Custom output folder

## Author

Your Name
