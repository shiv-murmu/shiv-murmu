# Hi, I’m Shiv Murmu 👋

I’m a self-taught **Python developer and video editor**. When I find myself repeating the same steps in an edit, I look for a way to automate them. I’m also comfortable opening up a laptop and tracing a fault down to the board.

## 🎙️ Voice Lab · From script to voiceover

I built [Voice Lab](https://github.com/shiv-murmu/Voice-lab) to turn a script and a short recording into a WAV file ready for the editing timeline. It runs on Kaggle and supports English and Hindi narration.

**How do you keep a script in order when two GPUs finish at different times?** Voice Lab processes sections in parallel on two T4 GPUs, then stitches the audio together in script order. It also runs on a single T4.

[Explore the notebook](https://github.com/shiv-murmu/Voice-lab/blob/main/Voice_Lab_Dual_T4.ipynb) · [Make your first voiceover](https://github.com/shiv-murmu/Voice-lab#make-your-first-voiceover)

## 🐛 Two bugs I worked on

**[MoviePy #2639](https://github.com/Zulko/moviepy/pull/2639) · The missing minus sign**  
FFmpeg reported a start time of `-0.32` seconds. MoviePy returned `None`. My patch preserves negative timestamps and keeps a missing timestamp distinct from zero.

**[Chatterbox #608](https://github.com/resemble-ai/chatterbox/pull/608) · The period that came from nowhere**  
A line of spaces became a single period. Leading spaces also threw off capitalization. I proposed trimming whitespace before checking for empty text or capitalizing the first letter.

## 🛠️ What I work with

| Area | Hands-on experience |
| --- | --- |
| Python & web | Testing with pytest, packaging Windows apps, building Flask sites with HTML and CSS, configuring domains and hosting |
| AI & audio | Setting up Qwen3-TTS and Chatterbox, managing GPU memory, running local models with Ollama and LM Studio |
| Video & design | Editing in DaVinci Resolve and Premiere Pro, creating motion graphics in After Effects, modelling in Blender |
| Hardware & IT | Building PCs, tracking down overheating and component failures, repairing laptops, troubleshooting Windows with PowerShell |

**Currently learning** how to connect software to physical devices with ROS 2, sensors and servo controllers.

---

I’m looking for **junior software development, web development or IT support roles**. I’m also available for freelance web and video projects.
