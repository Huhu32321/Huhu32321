<div align="center">

# Hi, I'm Yuhui Cao 曹宇辉 👋

**XR · 3D Gaussian Splatting · Conversational AI & LLM agents**

MSc Computer Science (AR/VR), Trinity College Dublin — Distinction
Seeking PhD positions starting 2027

[![Website](https://img.shields.io/badge/Website-huhu32321.github.io-67e8f9?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=0b1020)](https://huhu32321.github.io)
[![Email](https://img.shields.io/badge/Email-caoyuhui321%40gmail.com-a78bfa?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0b1020)](mailto:caoyuhui321@gmail.com)
[![YouTube](https://img.shields.io/badge/YouTube-Demos-f472b6?style=for-the-badge&logo=youtube&logoColor=white&labelColor=0b1020)](https://www.youtube.com/@YuhuiCao-u5f)

</div>

---

### 🧪 Research prototypes (2026)

Small, runnable prototypes, each asking one narrow question about language models in 3D / XR interfaces. Every one has an online demo and a small evaluation whose rubric and cases were committed before the first run.

**Talking about reconstructed 3D scenes**

| Prototype | Question → what the evaluation found | |
|---|---|---|
| [**Point and Ask**](https://github.com/Huhu32321/point-and-ask) | Pointing at stones in a 3D wall model and asking about *"this one"* or *"the one to its left"*: which context lets the model refer to the right stones? Adjacency data makes relational questions right every time (vs 3 in 5 from pixels); Set-of-Mark screenshots + data score best overall. | [▶ Demo](https://huhu32321.github.io/point-and-ask/) |
| [**Say and Place**](https://github.com/Huhu32321/say-and-place) | Furnishing a Gaussian-splat park by pointing and talking: should the LLM compute coordinates or return references that code resolves? References: 81% of commands right; self-computed coordinates: 48%, failing mostly on angles and directions. | [▶ Demo](https://huhu32321.github.io/say-and-place/) |
| [**Trust the Twin**](https://github.com/Huhu32321/trust-the-twin) | Reconstruction quality shown *in place* on a splat digital twin (coverage heatmap, cameras, problem areas) next to a conventional per-photo PSNR chart: the two conditions of a situated-visualization study. | [▶ Demo](https://huhu32321.github.io/trust-the-twin/) |

**Agents and people in XR**

| Prototype | Question → what the evaluation found | |
|---|---|---|
| [**Same Task, Two Interfaces**](https://github.com/Huhu32321/ui-agent-2d-vs-xr) | One vision-language GUI agent books the same visit on a 2D page and on floating XR panels: 100% vs 27% success, mostly because it never finds panels outside its view. A controls list exported from the scene graph brings XR back to 100%. | [▶ Replay](https://huhu32321.github.io/ui-agent-2d-vs-xr/) |
| [**Privacy-aware AR Assistant**](https://github.com/Huhu32321/privacy-aware-ar-assistant) | An always-on AR assistant that blurs bystander faces and covers screens on-device before a cloud vision model sees the frame. Leakage of hidden facts drops from 0.89 to 0.16 with scene-question utility unchanged. | [▶ Demo](https://huhu32321.github.io/privacy-aware-ar-assistant/) |
| [**Open Player Model: The Long Room**](https://github.com/Huhu32321/open-player-heritage) | A heritage-library exploration game that shows players how it models their exploration style and lets them contest it. Code-written explanations keep every number supported by the player's data (vs 78% of free LLM drafts). | [▶ Play](https://huhu32321.github.io/open-player-heritage/) |

### 🔭 Research

- **CISE — Conversational Immersive Scene Exploration** (MSc dissertation, 2026)
3D Gaussian Splatting reconstructions of Trinity College heritage sites + an LLM guide you can talk to while exploring.
[📄 Dissertation](https://drive.google.com/file/d/1As1x6es4IQkaW6iYtm1VJuxniRbGLSQb/view?usp=sharing) · [▶ Demo](https://youtu.be/0I_N5mmurss)
- **Path Planning of Robot Fish Based on RRT and Artificial Potential Field Algorithm** — CCIE 2024, first author

### 🛠 Projects

| Project | What it is |
|---|---|
| [**Stone by Stone**](https://github.com/Huhu32321/stone-by-stone) | Per-stone digital twin of a Dublin rubble-masonry wall from handheld photos — SfM, 3D Gaussian Splatting, multi-view stone segmentation, clickable three.js viewer. The reconstructions behind the prototypes above. |
| [**AgentRig**](https://github.com/Huhu32321/agentrig) | LLM-agent pipeline from one concept image to a rigged, playable UE5 character; arm-anchored joint placement cuts joint error on stylised (chibi) bodies 2.5× (Blender · UE5.7 Python · VLM) |
| [**StarRoll**](https://github.com/tcd-starroll-group/starroll) | Open-source AR stargazing & social app — live AR star map, photo star recognition, star-anchored blogs and chat (Vue 3 · Three.js · FastAPI) |
| [Seasonal Trinity](https://youtu.be/Z1Uu8RD1W4I) | Immersive Trinity College scene across the seasons |
| [MetaHuman Pipeline](https://youtu.be/vCOM_wbW9RM) | Digital-human creation & animation workflow |

### 🧰 Toolbox

![Unity](https://img.shields.io/badge/Unity-000?style=flat-square&logo=unity)
![Unreal Engine](https://img.shields.io/badge/Unreal_Engine-0E1128?style=flat-square&logo=unrealengine)
![Blender](https://img.shields.io/badge/Blender-F5792A?style=flat-square&logo=blender&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000?style=flat-square&logo=threedotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vue](https://img.shields.io/badge/Vue_3-35495E?style=flat-square&logo=vuedotjs)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![OpenAI](https://img.shields.io/badge/LLM_APIs-412991?style=flat-square&logo=openai&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white)

---

<div align="center"><sub>📍 Dublin, Ireland · Open to PhD / research roles worldwide</sub></div>
