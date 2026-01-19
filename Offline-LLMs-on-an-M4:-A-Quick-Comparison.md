After spending several days testing a variety of local LLMs on an M4 machine, I’ve settled on a handful that strike a useful balance between speed and quality. Of course they can’t match the capabilities of today’s cloud‑based services, but on an M4 they come surprisingly close to the performance or accuracy best cloud models were two years ago.

**Models (ranked from slowest to fastest)**  

| Model | Strengths | Typical Use Cases |
|-------|-----------|-------------------|
| **qwen/qwen3‑coder‑30b** | Most popular offline coding model; solid accuracy on programming tasks. | Specialized code generation and debugging. |
| **gpt‑oss‑20b** | ChatGPT‑like conversational style; reliable for general knowledge queries. | Conversational agents and general‑purpose Q&A. |
| **nvidia-nemotron‑3‑nano‑30b‑a3b‑mlx** | Strong all‑round performance; fast inference and good coding ability. | Both conversational tasks and programming assistance. |
| **google/gemma‑3‑27b** | Decent quality; acceptable for many tasks despite slower speed. | General purpose use where a bit more latency is tolerable. |
| **mistralai/ministral‑3‑3b** | Good trade‑off between accuracy and speed; well‑balanced for many applications. | Everyday chat, question answering, and light coding. |
| **llama‑3.2‑3b‑instruct** | Very fast; produces reasonable results for straightforward prompts. | Quick responses where speed outweighs depth of knowledge. |
| **lfm2.5‑1.2b‑instruct** | Extremely fast (≈ 300 tokens/sec); useful for rapid prototyping, though it may hallucinate or lack knowledge in niche areas. | Light‑weight tasks and exploratory testing; best when occasional errors are acceptable. |

These six models represent the most useful options I’ve encountered so far. There are many others on the list, but trying them out proved to be a time sink—not worth your (or my) effort.
