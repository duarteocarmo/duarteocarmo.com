title: A boilerplate for your software factory
date: 2026-12-24
status: published
description: The tools and best practices I use for working in codebases in the age of agents
thumbnail: images/119/azulejo.webp

<center>
<a href="{static}/images/119/azulejo.webp" target="_blank">
<img src="{static}/images/119/azulejo.webp" alt="A cobalt and sky-blue gradient inspired by Portuguese azulejo tiles" style="max-width:100%;border-radius: 2px">
</a>
</center>

Software Factory is one of those terms people in the industry *love* arguing about. So much so that I've avoided writing on the topic until now. 

But recently, [Dan](https://www.saattrupdan.com/posts/2026-12-14-agent-guardrails-for-software-factories) wrote an article that I enjoyed a lot on the topic. He starts with his definition of Software factory and the tools he uses to keep his agents in check. 

Inspired by him, I thought I'd do the same thing. 

Now - I don't consider myself a software engineer per se - but *a lot* of things I manage are usually expressed as code. ML/AI experiments, data pipelines, training code, ablations, evaluations, etc. 

It's funny that I'm not writing much of the code anymore. But I am still 100% responsible for all of it. And since my clients (or I) still depend on the robustness of these systems, there are a few things I want to guarantee: 

1. **Going as fast as possible:** I want to be able to make changes fast. Running experiments, logging experiments, training models, running pipelines, running evaluations. Things need to be fast!
2. **Having a mental model of the system:** I don't need to understand every single line of the codebase, but I do need to have a good idea of how the system is pieced together. How do the critical parts work? How do the different pipes touch each other? I need to have a mental model.
3. **Managing complexity as it grows:** I want a system that stays simple and does not grow into a mess as we add more and more to it. Adding new pieces or changing behaviour should stay easy.

Now - to get to those goals, there are a series of tools and best practices I use. Some are a bit more obscure or conceptual than others, but I think they all play an important part.

1. **Static checks:** [`uv`](https://docs.astral.sh/uv/) takes care of dependency management. If your agent is not using it - it should. [Ruff](https://docs.astral.sh/ruff/) does all the code formatting and checking. [Ty](https://docs.astral.sh/ty/) for types. Everything works well together. I default to "all" rules for everything. And then only exclude rules if I really have to. Lately I've added [vulture](https://github.com/jendrikseipp/vulture) to get rid of any dead code, and [jscpd](https://github.com/kucherenko/jscpd) to detect code duplication across a project. This last one also supports duplication using code embeddings - but I tend to keep things simple. 
2. **Security:** As we are getting sniped by pretty much everything under the sun nowadays - this is getting more and more important. I use [uv dependency cooldowns](https://docs.astral.sh/uv/concepts/resolution/#reproducible-resolutions) and avoid installing anything that is newer than 2 weeks. This allows me to *mostly* stay out of trouble. 
3. **Custom hygiene tools:** I also apply some custom linting rules that are tighter than most. No comments in any of the code. I learned this one from [Lauren Tan](https://x.com/poteto). Agents tend to use them as escape hatches to do stupid things. If the agent needs to point out something bad - it needs to tell me. No files more than 1000 lines. Not because I think this will result in better code quality. But just gives a hard limit to the agent and it is usually pretty good at staying under. No gigantic file headers. When you don't allow for comments - agents tend to spread strings everywhere else. So this is also forbidden. 
4. **Keeping markdown under control:** Agents love writing markdown. You've seen those projects with 24 paragraphs of 8 sentences each that are just impossible to read. And all those AI-generated docs absolutely nobody reads. I use [rumdl](https://github.com/rvben/rumdl) to keep this under control and limit the walls of text. I limit the length of markdown files and paragraphs. I also explicitly tell my agent NOT to write docs that will instantly get outdated. 
5. **A lean AGENTS.md and skills:** If there's a part of your codebase that is human-written, it's your `AGENTS.md`. A plain list of bullets is enough. 1-2 sentences each. Skills go under `.agents/skills/`. Every time your agent, you, or your team do something repeatedly - it should go into a skill. You use GPUs on Verda? Create a `verda` skill. You run on an HPC? Create a skill for that. You create a report for your main evaluation metrics every Monday? Skill for that as well. This allows you to save time whenever you want to do something. But also to standardize the most common operations on your repo. 
6. **Everything is a make command:** The system has a single `Makefile` - this is where everything sits. Tests? `make test`. Run? `make run`. Check? `make check`. You get the idea. There is also a `make help` - that will print out all the most common operations. This saves you and your agent time. And keeps things central.
7. **Strive for configuration:** The main aspects of your system should be in a configuration. New experiments, evaluations, important decisions, prompts, etc. It's much easier to read a diff on a configuration than a 1000 line diff. The critical parts should live on a config. You can quickly catch a weird mistake on a config. New model? New prompt? New eval? New metric? Just a config change away. 

For reference I created [this example](https://github.com/duarteocarmo/agents-md-sandbox) that includes every single rule I've mentioned above. Feel free to point your agent to it.

An interesting aspect of Dan's post is that he argues that a software factory is a system for autonomous software development that is *human-on-the-loop* (HOTL) rather than *human-in-the-loop* (HITL). And that if you strive for the latter - you have just built a nice assistant. 

I see where he's coming from, but I would also argue that if your factory is built *just right* you can actually have BOTH. 

You can let your agent iterate on your system with confidence since you've put all the guardrails in place. But *you* can also work on the most critical parts at the same time. You have the best of both worlds. 

Exciting times!