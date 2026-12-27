<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/banner-light.svg" />
  <img alt="LICENSE PLATE OCR — Neo-Pharaonic Cyber-Cartouche" src="./.github/assets/banner-dark.svg" width="100%" />
</picture>

<br />

![Python](https://img.shields.io/badge/Python-Computer%20Vision-0d1017?style=for-the-badge&labelColor=d4a843&logoColor=0d1017&logo=python)
![OpenCV](https://img.shields.io/badge/OpenCV-Plate%20OCR-0d1017?style=for-the-badge&labelColor=d4a843&logoColor=0d1017&logo=opencv)
[![Portfolio](https://img.shields.io/badge/Portfolio-bassel1000.github.io-0d1017?style=for-the-badge&labelColor=d4a843&logoColor=0d1017&logo=google-chrome)](https://bassel1000.github.io/)

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/plaque-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/plaque-light.svg" />
  <img alt="Computer vision pipeline combining vehicle plate localization and optical character recognition for automated plate reading." src="./.github/assets/plaque-dark.svg" width="100%" />
</picture>

<p>
  <a href="#overview"><b>I · Overview</b></a> ·
  <a href="#motivation"><b>II · Motivation</b></a> ·
  <a href="#methodology"><b>III · Methodology</b></a> ·
  <a href="#requirements"><b>IV · Requirements</b></a> ·
  <a href="#installation"><b>V · Installation</b></a> ·
  <a href="#usage"><b>VI · Usage</b></a> ·
  <a href="#limitations-and-future-i"><b>VII · Limitations</b></a>
</p>

</div>

<br />

<a id="overview"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/sec-overview-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/sec-overview-light.svg" />
  <img alt="I · Overview" src="./.github/assets/sec-overview-dark.svg" width="100%" />
</picture>

This project aims to detect and recognize license plates from images using image processing techniques and Optical Character Recognition (OCR).

<br />

<a id="motivation"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/sec-motivation-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/sec-motivation-light.svg" />
  <img alt="II · Motivation" src="./.github/assets/sec-motivation-dark.svg" width="100%" />
</picture>

License plate recognition has numerous applications, including automated toll collection, traffic monitoring, parking management, and law enforcement. By automating the process of reading license plates, this project seeks to improve efficiency and accuracy in various scenarios.

<br />

<a id="methodology"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/sec-methodology-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/sec-methodology-light.svg" />
  <img alt="III · Methodology" src="./.github/assets/sec-methodology-dark.svg" width="100%" />
</picture>

1. **Image Preprocessing**: The input image is preprocessed to enhance features and reduce noise. This includes converting the image to grayscale, applying Gaussian blur to smooth edges, and detecting edges using the Canny edge detection algorithm.

2. **License Plate Detection**: After preprocessing, contours are identified in the image using the `cv2.findContours` function. The contours are then sorted based on their area in descending order. The contour with the largest area is considered as the potential license plate region.

3. **Text Recognition**: The identified license plate region is extracted from the original image. This region is then passed through an OCR engine, specifically the `easyocr` library, to read the text present on the license plate.

4. **Display Results**: The detected license plate region is outlined on the original image, and the recognized text is displayed alongside. If no text is detected, an appropriate message is displayed.

<br />

<a id="requirements"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/sec-requirements-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/sec-requirements-light.svg" />
  <img alt="IV · Requirements" src="./.github/assets/sec-requirements-dark.svg" width="100%" />
</picture>

- Python 3.7 or higher
- Libraries: `easyocr`, `opencv-python`, `matplotlib`, `numpy`, `scipy`

<br />

<a id="installation"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/sec-installation-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/sec-installation-light.svg" />
  <img alt="V · Installation" src="./.github/assets/sec-installation-dark.svg" width="100%" />
</picture>

1. Clone the repository:

    ```sh
    git clone https://github.com/yourusername/license-plate-recognition.git
    cd license-plate-recognition
    ```

2. Install the required libraries:

    ```sh
    pip install easyocr opencv-python matplotlib numpy scipy
    ```

3. Ensure you have an image named `car11.jpg` in the project directory.

<br />

<a id="usage"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/sec-usage-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/sec-usage-light.svg" />
  <img alt="VI · Usage" src="./.github/assets/sec-usage-dark.svg" width="100%" />
</picture>

1. Run the script:

    ```sh
    python main.py
    ```

2. The script will process the image, detect the license plate, and display the detected text.

<br />

<a id="limitations-and-future-i"></a>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/sec-limitations-and-future-i-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./.github/assets/sec-limitations-and-future-i-light.svg" />
  <img alt="VII · Limitations and Future Improvements" src="./.github/assets/sec-limitations-and-future-i-dark.svg" width="100%" />
</picture>

- Performance may vary depending on image quality, lighting conditions, and angle of the license plate.
- The current implementation may struggle with non-standard license plate formats or heavily distorted text.
- Future improvements could include training custom OCR models for better performance on license plates from specific regions or countries..

<br />

<div align="center">

<a href="https://bassel1000.github.io/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./.github/assets/footer-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./.github/assets/footer-light.svg" />
    <img alt="Crafted in Egypt · bassel1000.github.io" src="./.github/assets/footer-dark.svg" width="100%" />
  </picture>
</a>

</div>
