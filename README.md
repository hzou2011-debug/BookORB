========================================================================
Book OCR & Highlighter - Batch Visual Processor
========================================================================

1. PROJECT OVERVIEW
-------------------
This Python-based utility automates the extraction of library call 
numbers from shelf images. It is designed to process an entire folder 
of images and provide immediate visual confirmation by displaying 
all processed results on the computer screen.

The software identifies white rectangular labels, applies high-intensity 
yellow highlights, and extracts text using OCR.


2. FUNCTIONAL REQUIREMENTS
--------------------------
* BATCH ITERATION:
  The script scans the '..\Images' directory and automatically 
  processes every .jpg file found.

* HIGH-EFFORT LABEL DETECTION:
  *** ATTENTION: MAXIMUM PRIORITY ON AREA SEGMENTATION ***
  The algorithm must prioritize detecting the physical boundaries of 
  book labels. It should use multi-stage thresholding to ensure 
  labels are not missed due to glare, shadows, or spine curvature.

* SELECTIVE HIGHLIGHTING:
  Draws distinct yellow bounding boxes specifically around the 
  detected label coordinates to verify detection accuracy.

* MULTI-WINDOW VISUAL FEEDBACK:
  Instead of closing each image, the script is configured to:
  - Process each picture separately.
  - Keep the annotated results open on the screen.
  - Arrange or stack windows so the user can see the results 
    of the entire batch simultaneously for final verification.


3. TECHNICAL STACK
------------------
* Language: Python 3.x
* Core Libraries:
    - opencv-python (cv2): For contour detection and "imshow" windows.
    - EasyOCR: For alphanumeric text extraction.
    - numpy: For image array processing.
    - screeninfo (optional): To calculate screen real estate for 
      tiling multiple windows.


4. FOLDER STRUCTURE
-------------------
BookLabelOCR/
│
├── Images/           # Source (.jpg files)
├── Output/           # Saved copies of highlighted images
├── main.py           # Logic for batch loop and window management
├── utils/            # High-effort detection algorithms
└── README.txt        # This file


5. VISUAL DISPLAY LOGIC
-----------------------
To prevent the screen from becoming cluttered, the script implements 
one of the following:
1. Tiled Windows: Resizes each result to a thumbnail and tiles them 
   across the desktop.
2. Matplotlib Grid: Collects all processed images into a single 
   large subplot gallery displayed at the end of the run.


6. USAGE
--------
1. Load .jpg files into /Images/.
2. Run 'python main.py'.
3. Observe the automated detection. 
4. Review the final screen state where all detected labels across 
   all images are visible simultaneously.

========================================================================