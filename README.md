# Echos-AI

Fine-tuned Mistral model for Echoes of the Forgotten.



\# 🕯️ Echoes-AI: The Knight's Core



This repository contains the training data and configuration for \*\*Echoes-AI\*\*, a custom fine-tuned version of Mistral-7B. This AI serves as the "narrative and technical engine" for the game \*Echoes of the Forgotten\*.



\## 🌌 Project Overview

Echoes-AI is a multi-tasking model designed to bridge the gap between creative storytelling and technical game development. It is optimized to assist with:

\* \*\*Melancholic Prose:\*\* Writing lore for the fractured world of Sky.

\* \*\*Game Scripting:\*\* Generating GDScript for Godot.

\* \*\*Physical Computing:\*\* Writing C++ for Arduino interactions.

\* \*\*3D Geometry:\*\* Generating procedural shapes using OpenSCAD.



\---



\## 🛠️ Local Setup \& Usage



To run this model locally using \*\*Ollama\*\*, follow these steps:



1\.  \*\*Download the Model:\*\* Obtain the `mistral-7b-instruct-v0.3.Q4\_K\_M.gguf` file.

2\.  \*\*Clone this Repo:\*\* ```bash

&#x20;   git clone \[https://github.com/blankbook101/Echos-AI.git](https://github.com/blankbook101/Echos-AI.git)

&#x20;   cd Echos-AI

&#x20;   ```

3\.  \*\*Register the Model:\*\*

&#x20;   ```bash

&#x20;   ollama create echoes-knight -f Modelfile

&#x20;   ```

4\.  \*\*Run:\*\*

&#x20;   ```bash

&#x20;   ollama run echoes-knight

&#x20;   ```



\---



\## 🏷️ Interaction Tags

This model uses specific triggers to switch between its specialized "brains":



| Tag | Use Case |

| :--- | :--- |

| `\[STORY]` | Narrative \& Lore |

| `\[CODE]` | Game Logic (Godot) |

| `\[ARDUINO]` | Hardware Interactions |

| `\[SCAD]` | 3D Modeling (OpenSCAD) |

