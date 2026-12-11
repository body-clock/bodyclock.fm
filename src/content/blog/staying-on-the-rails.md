---
title: 'Staying on the Rails'
description: "How I get my agents to write good Rails code with a simple AGENTS.md, repo guidelines, RuboCop limits, and stacked PRs."
date: '2026-12-14'
tags: ['rails', 'agentic development', 'dx', 'rubocop']
---

I've been focusing a lot on creating good Rails code with my agents. This involves a couple of different pieces, and it has been tremendously beneficial to my workflows.

### The pieces

1. **A good AGENTS.md file.** [Phil Schmid's article on writing good agents](https://www.philschmid.de/writing-good-agents) is a great one, and I've kind of used it as my bible.
2. **Rails guidelines baked into the repository documentation.** I adapted [Thoughtbot's article](https://thoughtbot.com/blog/enforcing-your-ruby-style-guide-on-ai-generated-code) and [their coding standards for Rails](https://github.com/thoughtbot/guides/tree/main/rails/ai-rules). These get referenced from my AGENTS.md using progressive disclosure, i.e. I have a line that says "when you make Rails changes, check them against the guidelines". [Palkan's layered Rails skills](https://github.com/palkan/layered-rails-skills) are worth a look here too.
3. **Existing deterministic code quality tools.** RuboCop is more important than ever for readability. I enforce max 8 lines per method and 100 lines per class, kind of Sandi Metz style with some adaptations. Feed the output back into the agents and you'll notice a big jump in quality IMHO.
4. **The repository itself.** The best documentation for your agent is how your repository already looks. It looks at how you have already done things and works in that style. If domain logic is complicated and overlapping, expect that to get worse. Refactoring messy pieces of your codebase will help your agent in the future.

### On context

I would make the argument that messy code involves a lot more back and forth to get quality output. Getting simple guidelines into your context early can eliminate the need for a long back and forth and save context and tokens in the long run.

That's also why I mention a simple AGENTS.md file with progressive disclosure. The agent will pull those things into context when it needs them, not all the time.

Rails itself is great because it really is its own set of rules. For me, these guidelines are just really another set of opinions on top of those.

### PR stacks

Something else that I've found really useful: if your PR is getting unwieldy, consider asking your agents to split it into a [stack](https://docs.github.com/en/pull-requests/how-tos/stacked-pull-requests). I have a skill for this that works pretty well. The output PRs are often much more readable when broken up a bit.

I love PR stacks. I don't think I could go back to not using them.

### Working on a team

It can get tricky if people have different ways of doing things, but I suppose it has always and will continue to always be that way. I've just found having something in the repo works quite well because people are using different agents with different opinions and it gives a good starting point, without having to explicitly reference anything in particular.

I built an API with a team from start to finish in about a month using these strategies, but YMMV. It may not work for some workflows. Just one way of doing things. It's worked quite well for me and my team.
