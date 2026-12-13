# RedAlexLiu

I study Environmental Design at Harbin Institute of Technology. I work with images in two ways: building AR experiences in Unity and testing how accurately vision–language models describe what they see.

I'm also learning how language agents use retrieved evidence and how to serve models with vLLM.

## Experiment notes · 实验笔记

**[Did everyone get a faster reply?](https://github.com/RedAlexLiu/RedAlexLiu/blob/main/notes/ten-requests.md)** · [中文](https://github.com/RedAlexLiu/RedAlexLiu/blob/main/notes/ten-requests.md#中文笔记)<br>
I cut the time to collect ten replies almost in half. The eight fastest requests actually took a little longer.

**[When a motorcycle seat becomes a chair](https://github.com/RedAlexLiu/RedAlexLiu/blob/main/notes/seat-or-chair.md)** · [中文](https://github.com/RedAlexLiu/RedAlexLiu/blob/main/notes/seat-or-chair.md#中文笔记)<br>
If a caption gets a better score by saying less, how do we measure what it left out?

## Selected work

| Project | What I worked on |
| :--- | :--- |
| **[vLLM on a single T4](https://github.com/RedAlexLiu/vllm-colab-benchmark)** | I ran Qwen2.5-1.5B-Instruct in Colab. Raising the sequence limit from 2 to 16 cut the time to collect 10 concurrent replies from 22.83 s to 4.36 s in this test. |
| **[MCoT hallucination evaluation](https://github.com/RedAlexLiu/RedAlexLiu/blob/main/notes/seat-or-chair.md)** | Compared two decoding methods on GRIT-3B using the same eight images. In one case, the evaluator counted a motorcycle seat as a chair. |
| **Retrieval for chest X-ray reports** | Studied RA-RRG and used Python to check image paths, view labels and missing report text across 4,168 IU X-ray records. I flagged 30 records labeled `notCXR`. |
| **Cultural heritage in AR** | Built the Unity AR app for a team project on a multimodal cultural heritage knowledge graph. Our project won first prize in HIT's first-year project program. |
