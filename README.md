# Text to Video – News to Video Generation 🎥📰

This repository contains an experimental notebook that converts **text / news articles into videos** using AI-based models.  
The core idea is to take **paragraph-level textual input**, process it into a structured format (script/scenes), and generate a corresponding video output.

---

## Notebook Overview

### `news_2_video.ipynb`

This Jupyter Notebook demonstrates:
- Taking **news or paragraph text** as input
- Processing the text into a **script or scene description**
- Generating **visual content / video frames** based on the text
- Combining outputs into a **video format**

The notebook is designed for experimentation and prototyping of **text-to-video pipelines**.

---

## Features

- Paragraph / news article input
- Automatic script or scene generation
- AI-based text-to-video workflow
- Modular structure for easy extension
- Can be adapted for:
  - News summarization videos
  - Educational videos
  - Social media content generation

---

## Workflow (High Level)

1. **Input Text**
   - News article or paragraph text
2. **Text Processing**
   - Cleaning, summarization, or scene extraction
3. **Script / Prompt Generation**
   - Converts text into structured prompts
4. **Video Generation**
   - Generates video frames or clips from prompts
5. **Final Video Output**

---

## 🛠 Requirements

Typical dependencies include:
- Python 3.8+
- Jupyter Notebook
- PyTorch
- Transformers
- Diffusion / Text-to-Video models
- OpenCV / MoviePy (for video assembly)
---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/Paawan19560/Text_to_video.git
   cd Text_to_video
