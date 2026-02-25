# MiniVision - Vision Language Model Interface

A lightweight web-based vision-language model that combines SmolLM2-135M with CLIP for image understanding and question answering.

## Demo Video
Watch the demo: [https://drive.google.com/file/d/1yaj9g40fhuidtRml8gCuv2IrjjkP1Uek/view?usp=sharing](https://drive.google.com/file/d/1yaj9g40fhuidtRml8gCuv2IrjjkP1Uek/view?usp=sharing)

## Overview

MiniVision is a vision-language AI system that can answer questions about images. It uses:
- **SmolLM2-135M-Instruct** - A compact language model for text generation
- **CLIP (ViT-Base-Patch32)** - Vision encoder for image understanding
- **Custom MLP Adapter** - Bridges visual and language representations

The system splits images into patches (full image + 4 quadrants) for better detail recognition and generates natural language responses through a Flask web interface.

## Features

- Upload images and ask questions about them
- Multiple model checkpoints support
- Adjustable generation parameters (temperature, top-k, top-p, penalties)
- Real-time streaming text generation
- Automatic model unloading after inactivity
- Remote access support (local network, port forwarding, ngrok)
- Modern dark-themed UI with responsive design

## Quick Start

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

2. Run the server:
   ```bash
   python app.py
   ```

3. Open your browser and go to `http://localhost:5000`

## Usage

1. Select a model and checkpoint from the dropdown
2. Click "Load Model" and wait for it to load
3. Upload an image
4. Enter your question in the prompt box
5. Adjust generation parameters if needed
6. Click "Generate" to get the answer

## Remote Access Options

### Local Network Access
Access from devices on the same WiFi using your local IP:
```bash
http://YOUR_LOCAL_IP:5000
```

### Public Access via Ngrok
For access from anywhere:
```bash
python app.py --ngrok
```

### Custom Port
```bash
python app.py --port=8080
```

## Project Structure

```
├── app.py                      # Flask server
├── templates/
│   └── index.html             # Web interface
├── models/
│   └── test_0/
│       ├── main.py            # Model initialization
│       ├── load.py            # Generation logic
│       └── checkpoints/       # Model weights
├── requirements.txt           # Dependencies
└── README.md
```

## Technical Details

- **Image Processing**: Images are split into 5 patches (global + 4 quadrants) for enhanced detail
- **Generation**: Custom sampling with top-k, top-p filtering and repetition penalties
- **Efficiency**: 4-bit quantization on GPU, automatic model unloading after 5 minutes
- **Streaming**: Real-time token-by-token response generation

## Requirements

- Python 3.8+
- CUDA-capable GPU (recommended) or CPU
- 4GB+ RAM
- Modern web browser

## License

Open source project for educational and research purposes. 
