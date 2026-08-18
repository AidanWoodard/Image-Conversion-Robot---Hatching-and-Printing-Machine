# Image-to-Lines Algorithm

Google site: ***https://sites.google.com/view/linear-printer-robot/home***

## **Purpose**

This `Python3` project converts any image to G-Code commands sent to a Lulzbot 3D printer gantry. The gantry then draws out horizontal lines to represent the light levels on the image grayscale on multiple sticky notes in succession. When reassembled, the sticky notes recreate the original image.

### **Algorithm**

This algorithm takes any `.png` image and
1) Resizes, crops, and removes color with `Python3` `Pillow` image-handling library
2) Defines light level from range of **1-6** to represent "density" of the light
3) Categorizes light into binary *on* or *off* state **depending on the state of the pixels directly above**
4) Converts all *on* and *off* pixel coordinates into linear motion with starting and ending coordinates
5) Translates linear motion into G-Code for Lulzbot 3D printer gantry hardware

Additionally, the G-Code is split amongst the sticky notes in a specific printing order allowing for up to 4 notes to be printed simultaneously. The operator can redo or continue prints with the `Pygame`-based UI window and preview.

## **How to Read this Code**

 - **Image_Generator.py:** formats image with link in Univ_Settings.py and converts to grayscale
 - **Hatch_Algorithm.py:** this is the most important function. Converts the grayscale image into a matrix of lists representing print lines (hatching)
 - **Unit_Reorderer.py:** helper function for Main.py that reorders the lists of lines in the matrix to be printed onto sticky notes
 - **GCode_Controller.py:** this manages the printer. It converts the matrix to G-code and sends commands when Main.py takes user input

## **Getting Started**

Clone the repo:

```
git init .
git clone https://github.com/AidanWoodard/Image-to-Lines-Drawing-Algorithm.git
```

Install `Pillow`:

```
pip install pillow
```

Run:

```
python3 Main.py
```

## **Contribution Guidelines**

This project is no longer maintained and was a post-high school personal project. All code is available here for download as a lightweight project free to use.

### **Known Issues/Roadmap**

Some issues with the algorithm include
- Spotting in dark areas of near-black light levels hovering between **5** and **6.**
- Wave pattern anomaly beneath organic shapes of high light levels

Further improvements could be made particularly with the `Pygame` UI which is barebones and serves mainly to provide a printing preview.
