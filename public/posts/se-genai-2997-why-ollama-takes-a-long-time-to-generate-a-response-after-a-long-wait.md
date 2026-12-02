# Why ollama takes a long time to generate a response after a long wait?

Curated at: `2026-12-02T21:37:10.286224+00:00`
Model: `Public Q&A`
Author: `ReflectYourCharacter`
Tags: `public-q&a, GenAI Stack Exchange, llm, ollama`
Source: https://genai.stackexchange.com/questions/2997/why-ollama-takes-a-long-time-to-generate-a-response-after-a-long-wait


## Why It Is Good

- Public Q&A from GenAI Stack Exchange.
- Question score: 2; answer score: 1.
- Viewed 171 times on the source site.

## Question

I'm running Ollama on Ubuntu. When I restart my system and ask my first question, it takes a long time to receive the first response. After that, subsequent questions are answered very quickly. If I wait about 20 minutes without submitting any questions, the next response takes just as long as the initial one. Why does this happen, and is there a way to prevent it so that responses are always generated quickly?

## Answer

If you are running Ollama as a systemd service on Ubuntu and the model is reloaded every time you submit the first question, you need to edit the service file: /etc/systemd/system/ollama.service Add the following line: Environment="OLLAMA_KEEP_ALIVE=-1" And restart the ollama/service with: systemctl restart ollama This setting means that when you submit a question, the corresponding model is loaded into memory, or into VRAM if you are using a GPU and remains there indefinitely until you explicitly unload it. You can also enter a specific time period. Otherwise, Ollama unloads the model from memory after a certain period of inactivity. This is why subsequent requests take longer again, the model first has to be loaded back into memory. If you have an NVIDIA graphics card, you can monitor this using nvidia-smi to check whether the model remains loaded in VRAM. This way, the model stays loaded and subsequent requests can be processed without having to reload it each time. Alternatively, you can change the amount of time all models are loaded into memory by setting the OLLAMA_KEEP_ALIVE environment variable when starting the Ollama server. The OLLAMA_KEEP_ALIVE variable uses the same parameter types as the keep_alive parameter types mentioned above. Refer to the section explaining how to configure the Ollama server to correctly set the environment variable. The keep_alive API para...
