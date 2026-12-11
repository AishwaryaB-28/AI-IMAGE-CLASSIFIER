# AI-IMAGE-CLASSIFIER

An interactive web application built with **Streamlit** and **TensorFlow (MobileNetV2)** that classifies uploaded images and displays the top 3 predictions with confidence scores.

 Features
 
- **Pre-trained Deep Learning Model:** Uses MobileNetV2 trained on ImageNet to recognize 1,000+ everyday object categories.
- **Fast Caching:** Caches the loaded model using `@st.cache_resource` so subsequent classifications run immediately.
- **Simple Web Interface:** Upload `.jpg` or `.png` images and view predicted labels and confidence percentages in real time.

Tech Stack

- **Python:** 3.12+ (`>=3.12,<3.15`)
- **Frontend:** [Streamlit](https://streamlit.io)
- **Deep Learning:** [TensorFlow / Keras](https://tensorflow.org) (MobileNetV2)
- **Image Processing:** [OpenCV](https://opencv.org), [Pillow](https://python-pillow.org), [NumPy](https://numpy.org)
- **Package Manager:** [uv](https://astral.sh)
