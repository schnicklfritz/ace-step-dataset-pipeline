ACE-Step Dataset Pipeline  

Complete end-to-end workflow for ACE-Step LoRA training datasets + Audio2Audio/Text2Audio generation. Raw audio → clean dataset → style conversion workflows.

Two-stage design:

    Stage 1: Audio preprocess (download/normalize/trim/split)

    Stage 2: ACE-Step ComfyUI (dataset prep + generation)

📁 Directory Structure

text
ace-step-dataset-pipeline/
├── preprocess.sh                    # Download + normalize + trim (Stage 1)
├── workflows/
│   ├── style-conversion.json       # Audio2Audio / Text2Audio workflows
│   ├── lora-dataset.json           # LoRA training dataset prep
│   └── audio2audio.json            # Reference audio conversion
├── artists/
│   └── example_artist/
│       ├── urls.txt                # Source audio list (YouTube/local)
│       └── tags.yaml               # Style tags: "genre, instruments"
├── output/                         # Generated audio
└── README.md                       # This file

🚀 Usage Instructions
1. Audio Preprocess (Stage 1)

bash
cd /workspace/pipeline
./preprocess.sh artists/example_artist/urls.txt
# Output: /workspace/prepped/example_artist/*.wav

2. ACE-Step Generation (Stage 2)

bash
# ComfyUI: http://POD_IP:8188
# Drag workflows/style-conversion.json
# Edit: lyrics + tags → Queue Prompt
# Output: /workspace/output/*.mp3

🎛️ Recommended Ports (Overprovisioned)
Port	Service
22	SSH
8188	ComfyUI (ACE-Step workflows)
7865	ACE-Step Gradio
8888	Jupyter (dataset inspection)
8080	CodeServer

Pro Tip: Open all ports upfront. Unused ports are harmless, pod restarts are expensive.
🎤 Workflow Capabilities
Mode	Input	Output
Text2Audio	Lyrics + tags	Full song (vocals + instrumentation)
Audio2Audio	Reference audio	Style-converted audio
Lyric2Vocal	Lyrics only	Vocals over any backing
LoRA Dataset	Audio clips	Training-ready dataset
🔧 Key Scripts

    preprocess.sh: Download → normalize → trim → split clips

    workflows/*.json: Drag-and-drop ComfyUI workflows

    artists/*/tags.yaml: Style conditioning (instruments, genre, mood)

📝 Model-Agnostic Design

text
Swap artists/example_artist/ → any artist
Swap workflows/style-conversion.json → any ACE-Step workflow
Add artists/new_artist/ → instant reuse

🤝 Related Projects

    QuickPod Template Guide (separate repo)
    Docker template creation for cloud GPU platforms

    Applio Workflow (separate repo)
    PAS + RVC voice conversion pipeline

⚠️ Notes

    No stem separation needed—ACE-Step processes full mixes directly

    Ports overprovisioned—scale without pod restarts

    Sequential execution—preprocess → generation

    ComfyUI-native—leverages ACE-Step custom nodes

Raw audio → ACE-Step datasets → style conversion. Model-agnostic, ComfyUI-native.

​
