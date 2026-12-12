[README.md](https://github.com/user-attachments/files/36265992/README.md)
# ZEEX AI – AI-Powered Sales Coach

## Project Overview

ZEEX AI – AI-Powered Sales Coach is a proof-of-concept application that analyzes sales conversation audio and produces structured sales intelligence. It transcribes the recording, extracts relevant sales information, evaluates checklist activities, and generates coaching recommendations.

## Implemented Technology Stack

- **Python** – application logic and processing
- **Whisper Large-v3** – speech-to-text transcription and timestamped segments
- **Qwen3-8B** – large language model for conversation analysis and structured information extraction
- **PyTorch** – model execution
- **Hugging Face Transformers** – loading and running the language model
- **Accelerate and BitsAndBytes** – model loading and 4-bit quantization support
- **Gradio** – interactive user interface
- **FFmpeg** – audio decoding and processing
- **Kaggle GPU Notebook** – development and POC execution environment

## Key Capabilities

- Upload a sales conversation recording
- Transcribe audio using Whisper Large-v3
- Retain transcription timestamps
- Generate a conversation summary
- Extract products, brands, competitor mentions, stock information, pricing discussions, promotions, objections, commitments, and follow-ups
- Evaluate sales activities using a structured checklist
- Calculate a checklist-based performance score
- Identify high-priority gaps
- Generate actionable coaching recommendations
- Return a structured JSON report

## Solution Workflow

1. The user uploads a sales conversation audio recording through the Gradio interface.
2. FFmpeg and the audio-processing pipeline prepare the recording for transcription.
3. Whisper Large-v3 generates the transcript and timestamped segments.
4. Qwen3-8B analyzes the transcript and extracts sales-related information into a structured response.
5. Python validation and scoring logic checks the extracted information and evaluates the sales checklist.
6. The application displays the analysis and report in the Gradio interface.

## Running the Proof of Concept

1. Open `ZEEX_AI_Sales_Coach.ipynb` in Kaggle.
2. Select a GPU accelerator compatible with the model and notebook configuration.
3. Install the required Python packages. The Kaggle environment may already provide a compatible PyTorch/CUDA installation; avoid replacing it unnecessarily.
4. Ensure FFmpeg is available in the environment.
5. Execute the notebook cells in order.
6. Upload a sales conversation audio file in the Gradio application and select **Analyze Conversation**.

## Important Implementation Notes

- The language model is run locally in the notebook environment; the POC does not require a paid LLM inference API.
- Whisper provides transcription timestamps. **Speaker diarization is not implemented in this POC**, so speaker identities should not be treated as verified unless a diarization component is added and evaluated.
- The checklist performance score measures checklist coverage based on the implemented scoring logic. It is **not** a measure of model accuracy.
- Processing times and results depend on the input recording, GPU availability, model loading, and runtime environment.

## Repository Contents

- `ZEEX_AI_Sales_Coach.ipynb` – working proof-of-concept source notebook
- `README.md` – project overview, architecture workflow, and execution guidance
- `requirements.txt` – core Python dependencies

## Project Status

**Proof of Concept (POC).** This repository documents the implemented notebook workflow and its current capabilities. Production deployment, systematic model evaluation, and speaker diarization are separate enhancement areas.
