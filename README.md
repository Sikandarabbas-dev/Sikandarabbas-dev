<p align="center">
  <img src="./assets/hero-banner.svg" width="100%" alt="Sikandar Abbas — AI/ML Research Enthusiast | Computer Science Student">
</p>

<p align="center">
  Computer Science student working toward research in machine learning, language models and multimodal AI.
</p>

<p align="center">
  <a href="mailto:sikandar.info5@gmail.com"><img src="https://img.shields.io/badge/Email-1F3A5F?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://www.linkedin.com/in/sikandarabbas1/"><img src="https://img.shields.io/badge/LinkedIn-1F3A5F?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://github.com/Sikandarabbas-dev"><img src="https://img.shields.io/badge/GitHub-1F3A5F?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a>
</p>

## About Me

I am a BS Computer Science student at Green International University, Lahore. My work began with machine learning and deep learning applications and has moved steadily toward language models and generative systems.

I enjoy taking a model from an idea to a working system, then asking what it gets right, where it fails and why. I am currently contributing to an academic project on student performance prediction, which is my first structured experience of research.

## Research Interests

<table>
  <tr>
    <td width="50%" valign="top">
      <b>Machine Learning and Deep Learning</b><br>
      <sub>Predictive modelling, neural networks, transfer learning and computer vision</sub>
    </td>
    <td width="50%" valign="top">
      <b>Large Language Models and NLP</b><br>
      <sub>LLM-based systems, prompt design, text representation and text similarity</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>Generative and Multimodal AI</b><br>
      <sub>Text and image generation, and systems that combine language and vision models</sub>
    </td>
    <td width="50%" valign="top">
      <b>AI in Education</b><br>
      <sub>Predictive modelling with educational data and its use in understanding student performance</sub>
    </td>
  </tr>
</table>

## Research-Oriented Projects

### [Deep Learning Food Recognition](https://github.com/Sikandarabbas-dev/deep-learning-food-classification)
<sub>Computer Vision · Transfer Learning · Semester project, team of three</sub>

- **Problem:** Recognising a dish from a photo, rather than searching for it by name, to retrieve its ingredients, nutrition and recipe.
- **Approach:** A CNN built on MobileNetV2 and trained with transfer learning on a small dataset of ten local dishes. Predictions below a confidence threshold are rejected to reduce false positives.
- **My work:** I led the deep learning component: preparing and preprocessing the dataset, training and tuning the model in Google Colab, converting it to TensorFlow Lite, and building the on-device inference pipeline in the Flutter app. The model reached about 75% accuracy on a held-out test set of 58 images.

<code>TensorFlow</code> <code>TensorFlow Lite</code> <code>MobileNetV2</code> <code>CNNs</code> <code>Flutter</code> <code>Firebase</code>

### [NLP Resume Screening System](https://github.com/Sikandarabbas-dev/Nlp-resume-screening-system)
<sub>Natural Language Processing · Text Similarity</sub>

- **Problem:** Keyword search misses skills phrased differently, while pure text similarity can reward resumes that sound relevant but lack required skills.
- **Approach:** Two signals combined into one explainable score: TF-IDF cosine similarity between resume and job description (40%), and rule-based coverage of required skills using word-boundary matching (60%).
- **My work:** I designed the scoring method and built the screening engine, a Flask REST API for ranking candidates, and a sample-data script to test it end to end.

<code>Python</code> <code>scikit-learn</code> <code>TF-IDF</code> <code>Cosine Similarity</code> <code>Flask</code> <code>MySQL</code>

### [NeuraStudio — Multimodal Generative AI](https://github.com/Sikandarabbas-dev/Neura-GenAI-Studio)
<sub>LLMs · Generative AI · Multimodal AI · Semester project, team of three</sub>

- **Problem:** Conversational AI and image generation usually live in separate tools, which slows down experimentation.
- **Approach:** A single interface that routes each prompt to a conversational LLM or a text-to-image model, with a separately engineered system prompt for each mode.
- **My work:** I led the AI integration layer: designing and iteratively refining the system prompts, and connecting the Groq API (Llama 3.1 8B) and the xAI image API, including request and error handling.

<code>Llama 3.1 8B</code> <code>Groq API</code> <code>xAI API</code> <code>Prompt Engineering</code> <code>Next.js</code>

### [Predictive Maintenance System](https://github.com/Sikandarabbas-dev/predictive-maintenance-system)
<sub>Machine Learning · Predictive Modelling · Sensor Data</sub>

- **Problem:** Estimating equipment failure risk from sensor readings before a breakdown occurs.
- **Approach:** A Random Forest classifier trained on runtime hours, temperature, vibration and pressure. It falls back to a rule-based risk score when there is not yet enough labelled failure data to train on.
- **My work:** I built the model, a Flask API for logging readings and requesting predictions, and a generator that simulates machines degrading over time to test the system end to end.

<code>Python</code> <code>scikit-learn</code> <code>Random Forest</code> <code>NumPy</code> <code>Flask</code> <code>MySQL</code>

## Technical Skills

<table>
  <tr>
    <td><b>Programming</b></td>
    <td>Python · Java · SQL</td>
  </tr>
  <tr>
    <td><b>Machine Learning</b></td>
    <td>scikit-learn · NumPy · Predictive Modelling · Random Forest · Statistical Analysis</td>
  </tr>
  <tr>
    <td><b>Deep Learning</b></td>
    <td>TensorFlow · TensorFlow Lite · CNNs · Transfer Learning · MobileNetV2</td>
  </tr>
  <tr>
    <td><b>LLMs and Generative AI</b></td>
    <td>LLM APIs (Groq, xAI) · Prompt Engineering · Text-to-Image Generation · TF-IDF and Text Similarity</td>
  </tr>
  <tr>
    <td><b>Development Tools</b></td>
    <td>Git · GitHub · Flask · Next.js · React · Flutter · MySQL · Google Colab</td>
  </tr>
  <tr>
    <td><b>Research and Data Analysis</b></td>
    <td>Data Preprocessing · Data Analysis · Literature Review · Research Methodology · Technical Documentation</td>
  </tr>
</table>

## Education

**BS Computer Science**<br>
Green International University, Lahore, Pakistan<br>
<sub>In progress</sub>

## Academic & Research Highlights

- **Student academic performance prediction** (ongoing): contributing to an academic research project on predicting student performance from educational data, including dataset preparation, preprocessing, support for predictive modelling and technical documentation.
- **Lead on AI components in two team semester projects:** the deep learning model in Food Recognition and the LLM integration in NeuraStudio.
- **Certification:** Data Science: Building Machine Learning Models, HarvardX (2026).

## Contact

I am looking for Master's research opportunities in AI/ML, particularly in language models and multimodal AI, and am glad to hear from researchers working in these areas.

**Email:** [sikandar.info5@gmail.com](mailto:sikandar.info5@gmail.com)<br>
**LinkedIn:** [linkedin.com/in/sikandarabbas1](https://www.linkedin.com/in/sikandarabbas1/)<br>
**GitHub:** [github.com/Sikandarabbas-dev](https://github.com/Sikandarabbas-dev)
