Welcome to the HomeClaw wiki!
Actually, HomeClaw is from one project named GPT4People, we designed and implmented it more than half year ago. I did a lot of changes and improvements, also changed its name to HomeClaw. Some of the design ideas are similiar with OpenClaw like the channels, accessing your home computer and allowing LLM do something for you. But I didn't intend to control the computer, I want the home computer to do things for us and protect our privacy too. 
At the beginning, I focused on local LLM running, I also added the support to use CLOUD Model services via Litellm. I added the memory system which is a sandbox for each user. If you have several familiy members, you can use that safely and won't leak your information to another. But if he/she check you computer, we cannot control.:(.
So it is local LLM and cloud LLM supported, multi-user supported, memory based, self-hosted system.
I learned some from OpenClaw, we can reuse the Skillset from OpenClaw directly, I also supported to enhance HomeClaw via build-in plugin (written by python) or external plugin (written by any other language).
We are one agent, but we can support to extended more simply. just run more HomeClaw on your computer or on multiple computers. We also allow one agent to run multi-LLMs, which is configurable. 
For memory, we provide simple combination using sqlite + chroma + kuzu. You can also use Postgres + Qdrant/LanceDB + Neo4j.
Next step:
First, I want to make it much easily to be used by providing some tools, UIs. Second, I want to investigate how to mix the local model and cloud model. So most of things can be done by local model, if needed, we can leverage cloud model. that's the idea. 
