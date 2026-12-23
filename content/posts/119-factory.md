# An opinionated factory boilerplate 

Software Factory is one of those loaded terms people in the industry love arguing about. So much so that I've avoided writing on the topic until now. Recently, [Dan](https://www.saattrupdan.com/posts/2026-12-14-agent-guardrails-for-software-factories) wrote an article that I enjoyed a lot on the topic. He talks about his definition of Software factory and some of the tools he uses to keep agents in check. 

Now - I don't consider myself a software engineer - but a lot of things I need to manage are expressed as code. Machine Learning experiments, data pipelines, training code, ablations, etc. The funny thing is - that I am not writing much of the code anymore. But I am still responsible for most of it. 

And being that the case. There are some things I strive for: 

1. **Going as fast as possible:** I want to be able to make changes fast. Running experiments, logging experiments, training models, running pipelines, running evaluations. Things need to be fast. 
2. **Having a mental model of the system**: I don't need to understand every little thing. But I need to have a good idea of how the system is pieced together. How do the critical parts work? How do the different pipes touch each other?
3. **Managing complexity:** I want a system that stays simple and not complex. Where adding new pieces or changing behaviour is easy, and *stays* easy. 

To achieve this - here are the key tools and patterns that have worked for me. Some of them are tools, others are habits/best practices. But I think all of them play an important part. 



- uv, ruff and ty: uv takes care of dependency management, installing etc. If your agent is not using it - it should. Ruff does all the code formatting and checking. Ty takes care of type checking. They work well together. 
- vulture: vulture takes care of checking for any dead code in the codebase. I don't want it - neither should my agent. 
- jscpd: this nice nifty little tool checks for code duplication across the codebase. You can also configure it to use embeddings, etc. But I tend to leave things simple. 
- security: I use [uv dependency cooldowns](https://docs.astral.sh/uv/concepts/resolution/#reproducible-resolutions) to avoid any 3rd party package that is older than N weeks. This allows me to "mostly" stay out of trouble. This is becoming more and more important. 
- no comments in the code: Agents love to write comments. And then those comments get outdated and then your code files become comment files. I don't allow for any comment on any code. If it wants to point out something dangerous - it can let me know or write some docs about it. I have a small linting script that catches them. 
- no files more than X lines: Not because I think files that are more than 1000 lines make for poor systems. But I just like things nicely organized. And it's easy for agents to follow those guidelines. Via a linting script. 
- no gigantic file headers: when I don't let agents write code comments - they try to put a bunch of explanations on file headers - I also forbid those. Also via a linting script. 
- everything is a make command: The system has a single Makefile - this is where everything sits. Tests? make test. Run? Make run. Check? Make check. You get the idea. There is also a make help - that will print out all the most common operations. This saves you and your agent time. And keeps things central.
- repeated operations go into skills: everytime your agent, you, or your team do something repeatedly - it should go into a skill. You use GPUs on verda? Create a verda skill. You run on an HPC? Create a skill for that. You create a report for your main evaluation metrics every monday? Skill for that as well. This allows you to save time whenever you want to do something. But also to standardize the most common operations on your repo. 
- avoid walls of slop: You have seen those projects with 34 paragraphs of AI generated slop on GitHub. Now - I don't have anything against those. I just don't like reading that much. On my projects I use rumdl to lint markdown files. And limit lengths of markdown files and paragraphs. We don't need walls of text that nobody is going to read. 
- agents.md is glanceable: it should be a plain list if bullets with human/agent written instructions. don't write things that will get outdated. Don't write about code when it already has the code. Short 1/2 sentence bullets no more no less. 
- strive for configuration: The main aspects of your system should be in a configuration. New experiments, evaluations, important decisions, prompts, etc. It's much easier to read a diff on a configuration than a 1000 line diff. The critical parts should live on a config. You can quickly catch a weird mistake on a config. New model? New prompt? New eval? New metric? Just a config change away. 

If you're curious - I've made a small dummy project right here that includes most of these. So you can just copy to your own use case. 

An interesting aspect of Dan's post is that he argues that his definition of software factory is about a system for autonomous software development that is *human-on-the-loop* (HOTL) rather than *human-in-the-loop* (HITL). I would argue that if your factory boilerplate is done just right you can actually have both. Your agent can iterate quickly because it has all the necessary guardrails to build on the system. But you can also think deeply and drive the most important decisions. You have the best of both worlds. 



