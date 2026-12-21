# BaraBoo

**A multimodal voice assistant that decides when it needs to look at the world around it.**

BaraBoo is a Python-based research prototype developed in 2023 for CS 839: Building Interactive Systems at the University of Wisconsin–Madison. It combines streaming speech recognition, language-model reasoning, computer vision, and speech synthesis into a conversational interface.

The idea is simple: a voice assistant should be able to recognize when a spoken question cannot be answered from language alone. Rather than send every question through a vision pipeline, BaraBoo asks the language model whether visual information is needed and captures an image only when the model requests it.

## Historical context

BaraBoo's [original implementation was committed on May 8, 2023](https://github.com/SamarthMM/BaraBoo/commit/98b5e9085ef13ed9d971fa95f9db19c7ddb37d02), before [ChatGPT began rolling out voice and image capabilities on September 25, 2023](https://openai.com/index/chatgpt-can-now-see-hear-and-speak/). [Real-time video in ChatGPT voice conversations followed in December 2024](https://help.openai.com/en/articles/6825453-chatgpt-release-notes).

The project explored a similar interaction paradigm using the tools available at the time: separate speech, vision, and language models connected through model-driven tool invocation and on-demand visual grounding. Unlike later native multimodal models, BaraBoo used semantic object labels rather than directly reasoning over images or video.

## What it does

- **Conversational interaction:** Accepts spoken questions addressed to BaraBoo and reads responses aloud.
- **Model-driven tool use:** Uses a lightweight markup protocol to distinguish a direct answer from a request for visual context.
- **On-demand visual grounding:** Captures a webcam frame, detects objects, and provides their semantic labels to the language model for a follow-up inference.
- **Session context:** Maintains conversation history and includes local date and time in the initial language-model request.
- **Concurrent processing:** Runs speech recognition and camera processing in separate Python processes, communicating with the main application through multiprocessing pipes.

## Architecture

```mermaid
flowchart TD
    A["Microphone"] --> B["Streaming speech-to-text"]
    B --> C["Wake-word detection and query"]
    C --> D["LLM: query + session history"]
    D --> E{"Visual context requested?"}
    E -->|No| H["Text response"]
    E -->|Yes| F["Webcam capture and object localization"]
    F --> G["LLM: query + object labels"]
    G --> H
    H --> I["Text-to-speech"]
    I --> J["Speaker"]
```

### How visual grounding works

The language model is prompted to respond using a small markup vocabulary:

| Tag | Purpose |
| --- | --- |
| `<query>` | The user's transcribed question |
| `<history>` | In-memory conversation history |
| `<context>` | Request for a camera snapshot and object labels |
| `<label>` | Object names returned by the vision service |
| `<answer>` | The response to be spoken |

When the model requests context, the main process sends a capture command to the vision worker. The worker adjusts the frame's contrast and brightness, saves a snapshot, and calls Google Cloud Vision's object localization API. The object names—not the raw image—are passed back to the language model in a second inference request. This keeps the language and visual components separate and makes the vision step conditional on the question.

The model receives object labels rather than image embeddings or pixels. As such, this is a modular, tool-augmented multimodal system, not an end-to-end vision-language model.

## Technology stack

| Component | Implementation |
| --- | --- |
| Language reasoning | OpenAI GPT-3.5 Turbo (original 2023 integration) |
| Speech recognition | Google Cloud Speech-to-Text, streaming API |
| Computer vision | OpenCV and Google Cloud Vision object localization |
| Speech synthesis | Google Cloud Text-to-Speech and pydub |
| Audio acquisition | PyAudio, 16 kHz mono PCM, 100 ms chunks |
| Coordination | Python multiprocessing processes and pipes |

The speech worker buffers microphone audio asynchronously and forwards finalized transcripts to the main process. The vision worker maintains a camera preview and responds to snapshot requests. The main process coordinates inference, context collection, and speech output.

## Repository structure

```text
BaraBoo/
├── main.py                 # Conversation loop, LLM routing and coordination
├── speechModel.py          # Streaming speech recognition and synthesis
├── visionModel.py          # Webcam capture and object localization
├── environment_root.yml    # Original Conda environment export
├── requirements.txt        # Original Python package export
├── spec_file_root.txt      # Original Conda package specification
├── en-US-News-K.wav         # Audio sample / synthesis output path
└── LICENSE                 # MIT license
```

## Running the original prototype

> This repository preserves the original 2023 implementation. Its historical dependency exports contain machine-specific paths and platform-specific builds. A clean installation has not been validated against current API versions.

### 1. Prepare the environment

You'll need a desktop environment with a webcam, microphone, and speakers; Python; the native PortAudio library for PyAudio; and a Google Cloud project and OpenAI API account.

Clone the repository and create an isolated environment. The original environment used Python 3.9.16.

```bash
git clone https://github.com/SamarthMM/BaraBoo.git
cd BaraBoo
conda create -n baraboo -c conda-forge python=3.9 portaudio ffmpeg
conda activate baraboo
```

The key packages in the original implementation were:

```bash
python -m pip install \
  "numpy<2" \
  openai==0.27.6 \
  opencv-python==4.7.0.72 \
  google-auth==2.17.3 \
  google-cloud-speech==2.19.0 \
  google-cloud-vision==3.4.1 \
  google-cloud-texttospeech==2.14.1 \
  PyAudio==0.2.13 pydub==0.25.1 six
```

These versions are provided for historical reproduction, not as a supported modern environment. Platform-specific audio dependencies, API compatibility, and model/voice availability may require adjustments.

### 2. Configure credentials privately

Enable the Speech-to-Text, Vision, and Text-to-Speech APIs in your Google Cloud project. The original scripts load local service-account credentials from two JSON files:

- `baraboo.json`: speech recognition and object localization.
- `baraboo839-197edc827eca.json`: text-to-speech synthesis.

Use your own appropriately scoped credentials; the names above are filenames expected by the original scripts, not credentials distributed with the repository.

In `main.py`, replace the placeholder API-key assignment with an environment-variable lookup (requires adding `import os`):

```python
openai.api_key = os.environ["OPENAI_API_KEY"]
```

Set the environment variable privately before starting the application. The original code uses the legacy OpenAI client interface; confirm that your chosen model is available, or update the integration before running.

Never commit API keys or service-account files. Exclude credential files, generated snapshots, and locally generated audio from version control. Use test data and a disposable or appropriately restricted cloud project when experimenting.

### 3. Start the assistant

From the repository root:

```bash
python main.py
```

For additional logging:

```bash
python main.py --debug_mode
```

Address the assistant by saying “Baraboo,” followed by a question. Use “exit” or “quit” to request shutdown.

### Example interactions

Illustrative prompts (not recorded benchmark results):

- **General knowledge:** “Baraboo, explain how a rainbow forms.”
- **Visual context:** “Baraboo, what objects can you see?”
- **Grounded reasoning:** “Baraboo, what could I do with the objects in front of me?”
- **Conversational context:** Ask a follow-up question about an earlier topic.

## Design considerations and limitations

BaraBoo explores a modular approach to multimodal interaction and conditional tool invocation. It is intentionally a prototype rather than a production assistant.

- Vision is limited to object labels returned by the external service; it cannot reliably reason about fine visual details, spatial relationships, or text in images.
- The language model is responsible for requesting visual context via markup rather than native function calling or schema-validated tool invocation. Unexpected model outputs can interrupt the interaction.
- Conversation history is an unbounded, in-memory string. The original follow-up path does not consistently retain the final visually grounded answer.
- Microphone audio is streamed to Google Cloud during the session, including before the wake word is detected. The webcam preview runs continuously, and requested snapshots are saved locally and sent to Google Cloud Vision. Prompts and derived object labels are sent to OpenAI.
- Responses may be incorrect, and no accuracy, latency, or user-study results are published in this repository. This is not a substitute for a validated accessibility or safety-critical system.
- The original integration predates current model and SDK interfaces; dependency modernization, configuration cleanup, automated tests, and more robust worker lifecycle management would be natural next steps.

## License

Released under the [MIT License](LICENSE).
`
