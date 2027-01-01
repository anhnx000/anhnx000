<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:1E3A8A,100:38BDF8&height=220&section=header&text=Nguy%E1%BB%85n%20Xu%C3%A2n%20Anh&fontSize=52&fontColor=ffffff&fontAlignY=36&desc=AI%20Engineer%20%C2%B7%20AI%20Agents%20%C2%B7%20LLM%20Systems%20%C2%B7%20Embodied%20AI&descSize=18&descAlignY=58&animation=fadeIn" width="100%" alt="Nguyễn Xuân Anh, AI Engineer" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=38BDF8&center=true&vCenter=true&width=640&lines=Building+in-car+AI+agents+%40+Vingroup;Deploying+VLA+policies+on+a+Unitree+G1;From+agent+design+down+to+GPU+kernels" alt="Building in-car AI agents at Vingroup" />

<p>
  <a href="mailto:xuananhbka@gmail.com"><img src="https://img.shields.io/badge/Email-xuananhbka%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://www.linkedin.com/in/anhnx000/"><img src="https://img.shields.io/badge/LinkedIn-anhnx000-0A66C2?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2ZmZmZmZiIgZD0iTTIwLjQ0NyAyMC40NTJoLTMuNTU0di01LjU2OWMwLTEuMzI4LS4wMjctMy4wMzctMS44NTItMy4wMzctMS44NTMgMC0yLjEzNiAxLjQ0NS0yLjEzNiAyLjkzOXY1LjY2N0g5LjM1MVY5aDMuNDE0djEuNTYxaC4wNDZjLjQ3Ny0uOSAxLjYzNy0xLjg1IDMuMzctMS44NSAzLjYwMSAwIDQuMjY3IDIuMzcgNC4yNjcgNS40NTV2Ni4yODZ6TTUuMzM3IDcuNDMzYy0xLjE0NCAwLTIuMDYzLS45MjYtMi4wNjMtMi4wNjUgMC0xLjEzOC45Mi0yLjA2MyAyLjA2My0yLjA2MyAxLjE0IDAgMi4wNjQuOTI1IDIuMDY0IDIuMDYzIDAgMS4xMzktLjkyNSAyLjA2NS0yLjA2NCAyLjA2NXptMS43ODIgMTMuMDE5SDMuNTU1VjloMy41NjR2MTEuNDUyek0yMi4yMjUgMEgxLjc3MUMuNzkyIDAgMCAuNzc0IDAgMS43Mjl2MjAuNTQyQzAgMjMuMjI3Ljc5MiAyNCAxLjc3MSAyNGgyMC40NTFDMjMuMiAyNCAyNCAyMy4yMjcgMjQgMjIuMjcxVjEuNzI5QzI0IC43NzQgMjMuMiAwIDIyLjIyMiAwaC4wMDN6Ii8%2BPC9zdmc%2BCg%3D%3D" alt="LinkedIn"/></a>
  <img src="https://img.shields.io/badge/Hanoi-Vietnam-34A853?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Location"/>
</p>

</div>

---

## About me

I'm **Andy** (Nguyễn Xuân Anh), an AI Engineer at **VinFast** (Vingroup). I build AI agents for the in-car voice assistant, where the driver feels every extra second of latency. Before that I built service-robot agents at **VinSmartFuture**, multi-agent systems for banking at **VietinBank**, AMD and NVIDIA GPU kernels at **Moreh**, and medical imaging and vehicle data models at **VinBigData**.

I take LLM systems from prototype to production: agents that understand the request, pick the right tool, and answer reliably within a latency budget. I also write the async backend services, serve the models, and work on GPU kernels for both AMD and NVIDIA.

Outside work I run Isaac GR00T vision-language-action policies on a real Unitree G1 humanoid, with safety limits for closed-loop runs. I also wrote [**viet-nhu-nguoi**](https://github.com/anhnx000/viet-nhu-nguoi-vietnamese-humanizer), an open-source agent skill that makes AI-written Vietnamese read like a person wrote it.

<table>
  <tr>
    <td align="center" width="20%"><h3>100M</h3><sub>customer records processed<br/>in one ML pipeline</sub></td>
    <td align="center" width="20%"><h3>30×</h3><sub>faster pipeline<br/>after optimization</sub></td>
    <td align="center" width="20%"><h3>35%</h3><sub>smaller model at<br/>91% segmentation accuracy</sub></td>
    <td align="center" width="20%"><h3>🥈</h3><sub>First Runner-Up, FPT AI<br/>Open Hackathon 2025</sub></td>
    <td align="center" width="20%"><h3>🥇</h3><sub>Champion, HUST Vietnam<br/>Logistics Young Talent</sub></td>
  </tr>
</table>

---

## Projects

Most of my day-to-day work is in private company repos. These are the public ones I work on outside that.

<table>
<tr>
<td width="50%" valign="top">

**[viet-nhu-nguoi](https://github.com/anhnx000/viet-nhu-nguoi-vietnamese-humanizer)**<br/>
<sub>Agent Skills · Python · CI</sub>

Makes AI-written Vietnamese and English read like a person wrote it, without changing the facts. It comes with a 0–100 AI-voice scanner and a number checker. Works in Claude Code, Codex, Cursor, Gemini CLI, and OpenCode.

</td>
<td width="50%" valign="top">

**[unitree-lerobot-anhnx](https://github.com/anhnx000/unitree-lerobot-anhnx)**<br/>
<sub>Isaac GR00T · LeRobot · Unitree SDK</sub>

Runs GR00T pick-and-place policies on a real Unitree G1, with open-loop and closed-loop evaluation and async inference with temporal ensembling. A safety layer handles joint limits, velocity caps, soft start, and emergency stop.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[cloudxr-vs-ipad](https://github.com/anhnx000/cloudxr-vs-ipad)**<br/>
<sub>Swift · NVIDIA CloudXR · Lua</sub>

Streams XR from a Linux GPU server to an iPad over NVIDIA CloudXR. The iOS client has remote record control, and the server captures on the GPU. Tests are in Lua.

</td>
<td width="50%" valign="top">

**[ai-agents-masterclass](https://github.com/anhnx000/ai-agents-masterclass)**<br/>
<sub>LangGraph · PydanticAI</sub>

Working examples of web-search agents, custom tools, multi-step workflows, and agent graph visualization.

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**[linux_setups](https://github.com/anhnx000/linux_setups)**<br/>
<sub>Bash · Ubuntu</sub>

Ubuntu workstation recipes I maintain: GNOME themes, shell and dev tooling, self-hosted web services, phone alerts, and Claude Code setups.

</td>
</tr>
</table>

---

## Experience

### AI Engineer, VinFast
*Aug 2026 – Present*

- Develop an LLM **navigation agent** for the in-car voice assistant, covering tool calling, multi-turn dialogue, and end-to-end evaluation.
- Built a rule-based fast path that skips the LLM for simple requests, cutting **latency** on those turns.
- Built a self-hosted **RAG/GraphRAG** system for engineering documents with permission-aware search and cited answers.

### AI Engineer, VinSmartFuture
*Jan 2026 – Jul 2026*

- Built a Vietnamese/English **robot receptionist** on LangGraph with intent routing and RAG over Qdrant.
- Streamed speech and action commands over **SSE** and parsed them mid-generation, so the robot starts acting before it finishes speaking.
- Put **Cerebras, Azure OpenAI, and self-hosted vLLM** behind one interface, shipped it on Kubernetes, and added Langfuse tracing.

### AI Engineer, VietinBank
*Sep 2024 – Dec 2025*

- Built **multi-agent systems** with tool and data access through **MCP**, deployed on Kubernetes.
- Built a **Text-to-SQL chatbot** for customer information, with services for chat history and feedback.
- Mined **100M customer data points** for deep tagging and product matching, and made the pipeline **30× faster**.

<details>
<summary><b>Earlier roles: Moreh, VinBigData, Hebela</b></summary>

<br/>

**AI, GPU Engineer, Moreh** · *Sep 2023 – Jun 2024*
- Converted CPU-based functions into GPU kernels and optimized AI model kernels on **AMD GPUs** (HIP/ROCm) and **NVIDIA GPUs** (CUDA).
- Benchmarked performance and latency across AMD and NVIDIA GPUs, and worked with vLLM for on-premises LLM deployment.

**AI Engineer, VinBigData** · *Apr 2022 – Jul 2023*
- MS lesion segmentation at **91% accuracy** with **35% fewer parameters**, and a driving-behavior model at **90% accuracy**.

**Data Scientist, Hebela** · *Jun 2021 – Mar 2022*
- Led a team of 4 on product matching across Shopee, Tiki, and Lazada, from crawling to visualization.

</details>

---

## Awards

<div align="center">

<a href="https://www.facebook.com/tuyendungVTB/posts/pfbid02BRigDSVDv2mU6RhcynXfjfveCjGX3cjJ5n5ihdEhVXLe4Ssonn8zC7bGi4d8tBenl"><img src="fpt-ai-open-hackathon-2025.jpg" width="640" alt="VietinBank BDA team holding the First Runner-Up board at FPT AI Open Hackathon 2025"/></a>

<sub>VietinBank BDA team at FPT AI Open Hackathon 2025, Hanoi</sub>

</div>

- 🥈 **First Runner-Up**, [FPT AI Open Hackathon 2025](https://www.facebook.com/tuyendungVTB/posts/pfbid02BRigDSVDv2mU6RhcynXfjfveCjGX3cjJ5n5ihdEhVXLe4Ssonn8zC7bGi4d8tBenl), co-organized by FPT and NVIDIA, with the VietinBank BDA team
- 🥇 **Champion**, HUST Vietnam Logistics Young Talent
- 🥉 **Second Runner-Up**, [ART Hackathon](https://www.linkedin.com/feed/update/urn:li:activity:6818063053377019904/)
- 🥉 **Third Place**, IBM Hackathon

---

## How I build AI systems

- I design multi-agent workflows with intent routing, tool use, memory, structured outputs, and human-in-the-loop steps.
- To keep latency down, I stream over SSE, act on partial outputs, and put provider fallback behind a single LLM interface.
- I trace every agent step with Langfuse and evaluate answers before they reach users.
- I deploy models with vLLM and ONNX, profile with Nsight Systems, and tune kernels when the GPU is the bottleneck.
- On real robots, I run open-loop checks before closed-loop runs, set hard safety limits, and use async inference to keep control smooth.

---

## Tech stack

<div align="center">

**Agents & LLMs**

<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangGraph"/>
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain"/>
<img src="https://img.shields.io/badge/PydanticAI-E92063?style=flat-square&logo=pydantic&logoColor=white" alt="PydanticAI"/>
<img src="https://img.shields.io/badge/MCP-000000?style=flat-square&logo=anthropic&logoColor=white" alt="MCP"/>
<img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude Code"/>
<img src="https://img.shields.io/badge/vLLM-30A2FF?style=flat-square" alt="vLLM"/>
<img src="https://img.shields.io/badge/Qdrant-DC244C?style=flat-square" alt="Qdrant"/>
<img src="https://img.shields.io/badge/Langfuse-0A0A0A?style=flat-square" alt="Langfuse"/>
<img src="https://img.shields.io/badge/LiveKit-FF6352?style=flat-square" alt="LiveKit"/>

**Backend & Delivery**

<img src="https://skillicons.dev/icons?i=py,fastapi,postgres,redis,docker,kubernetes,gitlab,aws,linux,bash&theme=dark" alt="Python, FastAPI, PostgreSQL, Redis, Docker, Kubernetes, GitLab, AWS, Linux, Bash"/>

**ML, Inference & GPU**

<img src="https://skillicons.dev/icons?i=pytorch,tensorflow,sklearn,opencv,cpp,anaconda&theme=dark" alt="PyTorch, TensorFlow, scikit-learn, OpenCV, C++, Anaconda"/>
<br/>
<img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA"/>
<img src="https://img.shields.io/badge/HIP_%2F_ROCm-ED1C24?style=flat-square&logo=amd&logoColor=white" alt="HIP / ROCm"/>
<img src="https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white" alt="ONNX"/>
<img src="https://img.shields.io/badge/cuML_%2F_cuDF-7400B8?style=flat-square&logo=nvidia&logoColor=white" alt="RAPIDS"/>
<img src="https://img.shields.io/badge/Nsight_Systems-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="Nsight"/>

**Robotics & Embodied AI**

<img src="https://skillicons.dev/icons?i=ros,swift&theme=dark" alt="ROS, Swift"/>
<br/>
<img src="https://img.shields.io/badge/Isaac_GR00T-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="Isaac GR00T"/>
<img src="https://img.shields.io/badge/LeRobot-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="LeRobot"/>
<img src="https://img.shields.io/badge/Unitree_G1-111111?style=flat-square" alt="Unitree G1"/>
<img src="https://img.shields.io/badge/CloudXR-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="NVIDIA CloudXR"/>

</div>

---

## Get in touch

I'm open to **Senior AI Engineer**, **AI Agent Engineer**, **LLM/Backend Engineer**, and **Applied AI** roles, especially where latency and reliability are real constraints. Email me at [xuananhbka@gmail.com](mailto:xuananhbka@gmail.com) or message me on [LinkedIn](https://www.linkedin.com/in/anhnx000/).

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:38BDF8,50:1E3A8A,100:0F172A&height=120&section=footer" width="100%" alt="" />

</div>
