# Hi, I’m Shiv Murmu

I’m a self-taught Python developer and video editor. I build tools for narration and video production, and I contribute fixes to the libraries behind those workflows.

## [Voice Lab](https://github.com/shiv-murmu/Voice-lab) · Narration on Kaggle

Voice Lab turns a script and a reference recording into a WAV voiceover. The Gradio interface lets you choose between Qwen3-TTS and Chatterbox, adjust pauses, and save a project to finish later.

The engineering challenge was keeping a long script in order while generating sections in parallel. On two T4 GPUs, each worker picks up the next available section. Voice Lab joins the results by script position, even when a later section finishes first. The same notebook runs sequentially on a single T4.

[Get v1.0.0](https://github.com/shiv-murmu/Voice-lab/releases/tag/v1.0.0) · [Try the English and Hindi examples](https://github.com/shiv-murmu/Voice-lab#make-your-first-voiceover) · [Explore the tests](https://github.com/shiv-murmu/Voice-lab/blob/main/tests/test_notebook.py)

## Open-source work

These are two fixes I’ve submitted for review. Each pull request includes regression tests and details about how the change was checked.

| Pull request | Problem and proposed fix |
| --- | --- |
| [MoviePy #2639](https://github.com/Zulko/moviepy/pull/2639) | FFmpeg reported a video start time of `-0.32` seconds, but MoviePy returned `None`. The patch preserves the minus sign and keeps missing timestamps distinct from zero. |
| [Chatterbox #608](https://github.com/resemble-ai/chatterbox/pull/608) | A line of spaces became a lone period, and leading spaces changed capitalization. The patch normalizes whitespace before checking for empty text or capitalizing the first letter. |

## Tools I use

**Python** · **FFmpeg** · **Gradio** · **Jupyter** · **Kaggle** · **pytest** · **Git**
