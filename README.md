# Hi, I’m Shiv Murmu

I’m a self-taught Python developer and video editor. I build tools that automate parts of audio and video production. I also enjoy tracking down bugs, finding the smallest example that reproduces them, and writing tests to prevent them from coming back.

## Open-source contributions

These are two fixes I’ve submitted for review. Each pull request includes regression tests and details about how the change was checked.

| Pull request | Problem and proposed fix |
| --- | --- |
| [MoviePy #2639](https://github.com/Zulko/moviepy/pull/2639) | FFmpeg reported a video start time of `-0.32` seconds, but MoviePy returned `None`. The patch preserves the minus sign and keeps missing timestamps distinct from zero. |
| [Chatterbox #608](https://github.com/resemble-ai/chatterbox/pull/608) | A line of spaces became a lone period, and leading spaces changed capitalization. The patch normalizes whitespace before checking for empty text or capitalizing the first letter. |

## Tools I use

**Python** · **Git** · **pytest** · **FFmpeg** · **Jupyter** · **Gradio**

## Side projects

[Voice Lab](https://github.com/shiv-murmu/Voice-lab) is a notebook that generates narration on one or two GPUs and joins the audio in script order.
