+++
title = "How I solve a problem"
date = 2027-01-01
description = "In this blog I share how I approach problems, and share some tips on debugging"

[taxonomies]
tags = ["programming", "debugging"]

[extra]
giscus = true
social_media_card = "/images/flower_bloom.gif"
+++

![banner](/images/flower_bloom.gif)

> _"Only in death does duty end." -- A Space Marine's vow (WH40k)_

{{< admonition type="info" icon="note" title="TLDR;" text="Think how a user would use this, that's it, no need to read the rest of it." />}}

...

### Understand the problem, not the solution

Think about why something needs to exist and how it will be used. In most cases, when the code you need to work on is user-facing, the changes are very visible and relatively easy to reason about. But when working on the code that runs beneath those abstractions, the impact of your changes is not always immediately visible, and it takes more effort to understand what those changes actually mean for the system.

A few tips:

- Always define the expected behaviour, very clearly, before writing code. Doing Test Driven Development (TDD) is even better.
- Always break down problems into smaller, simpler ones. Stop when you have a problem you can solve. If you can't solve it, divide it further. If you see no end to the dividing, you have probably stepped into a deep rabbit hole. Take a step back and look elsewhere for answers.
- Don't start coding just because you have a vague idea of the problem, but don't keep refining a proposed solution and never actually code it out either. Find some balance and establish a middle ground.

You get better with time.

### Reading code is a skill

If you hear someone say, "This is the age of AI, who writes code by hand? I will just ask ChatGPT." Congrats, that's your interaction with a meat proxy.

Reading code is and will always be a skill, and Anthropic and OpenAI releasing better models every month won't change my mind. But knowing how to read _code_ and knowing where to look and how to make sense of an unfamiliar codebase are two very different things.

If you know where to look and know the expected behaviour, you may not fully understand a piece of code but can still make a reasonable guess about what it does. Cleanly written and documented code helps in this case.

A few tips:

- Get the project running and use it yourself. It's the easiest thing you can do to reduce the friction when picking up a new codebase.
- When reading code, follow the execution path of a feature. It calls functions from all sorts of files, and you can't make much sense of the order in which things happen unless you follow the execution path or have written it yourself. Reading files sequentially doesn't help much.
- Read logs and use `rg` to find stuff (or any kind of global search you are familiar with). It's one of the easiest ways to go from pressing a button to knowing which piece of code was responsible for it. Make use of that Git history. Git is not just for `commit` and `push` to make that chart look green, it's also there to let other developers trace how a feature was developed. Bonus points if you can find useful commit messages. Always write good, concise and clear commit messages.
- Look for similar implementations before writing your own, and keep your code style and design consistent with the rest of the codebase. It helps with debugging and makes things easier for the next developer. We don't want five different ways of solving essentially the same problem in a single codebase, right? (Unless it was a conscious decision.)
- Build a mental model, but don't try to make sense of the whole codebase. Understand the relevant components, how they interact and what responsibilities they have. The Linux kernel is so big today that no single person can reasonably be expected to understand every part of it, not even Linus himself.

Experience makes you better, and accumulating experience takes time and effort.

### Make it work, then make it better

Always punch through. Follow the YAGNI (You Aren't Gonna Need It) principle.

Your first implementation doesn't have to be the best implementation possible. More often than not, actually implementing something will teach you more about the problem than sitting and thinking about all the possible ways of implementing it.

That doesn't mean you should write terrible code and call it a day.

- Don't overengineer. It's a trap and a never-ending rabbit hole.
- Reuse existing abstractions and respect the conventions of the codebase. Don't introduce a new abstraction just because you can.
- Always document. It's not necessary to document every step of the process, but do document the final deliverable. Document why certain decisions were made, especially the ones that aren't obvious from reading the code, especially if the code is doing something ineptly so that another developer does not go around making changes to your code thinking you probably made a mistake.
- Write small, isolated experiments to understand unfamiliar APIs. You don't need to integrate something into your entire project just to figure out how it works.
- Make small, independent and testable changes whenever possible. If a regression happens, you will thank yourself while debugging.
- Don't optimise for problems you don't have. If you think something is slow, measure it before spending hours trying to make it faster.

It's much easier to improve something that exists than to keep improving an imaginary implementation in your head.

### Debugging is not guesswork

Debugging is essentially the process of narrowing down the possibilities until you find the cause of a problem. You don't need to know what's wrong to start debugging, but you do need to know what is supposed to happen and what is happening instead.

If a frontend is displaying incorrect data, the first thing I would do is look at the response from the backend. If the backend is sending the correct data, I have already eliminated a good chunk of the codebase from my search space. If not, I know where to look next. Keep doing this until you find the source of the problem.

A few tips:

- Always try to reproduce the bug before attempting to fix it. Figure out what conditions are necessary for the bug to occur, and try to eliminate the ones that aren't.
- Read the damn error message. Read the stack trace too. A lot of the time, the information you need is already there.
- Make a hypothesis and try to prove or disprove it. Don't randomly change things and hope that something works.
- Question your assumptions. Just because you think a particular function works doesn't mean it does. Some of the most frustrating bugs are in places you have already convinced yourself are working correctly.
- Learn to use a debugger. Print statements are perfectly fine (I use them quite often), but knowing how to use breakpoints, conditional breakpoints and inspect the state of a program at runtime will save you a lot of time.
- Make use of Git. If something worked yesterday and doesn't work today, look at what changed. Learn about `git bisect`.
- Don't change five things at once while debugging. Even if the bug goes away, you won't necessarily know which change fixed it.
- Understand why your fix works. Making a bug disappear and fixing a bug are two very different things. If adding a random null check fixes a crash, at least try to understand why that value was null in the first place.
- Once you fix a bug, write a test for it whenever possible. You don't want to spend another afternoon debugging the same thing six months later.

The goal of debugging is not just to fix the problem, but also to improve your understanding of the system you are working on.

### Learn how to get unstuck

Sometimes you will have absolutely no idea what to do, and sometimes you will spend hours working on something only to realise you have been looking in the wrong place the entire time. It happens.

Knowing when to continue pursuing an approach and when to abandon it is a skill in itself.

- Try to articulate the problem in plain English. Explain what you are trying to do, what you have tried, what you expected to happen and what actually happened. You would be surprised how often you find the answer while doing this. Look up rubber duck debugging.
- Read documentation with a question in mind. You don't have to read the entire documentation of a library to figure out how to use one of its APIs.
- If the documentation doesn't help, read the source code. One of the many benefits of working with open source software is that you can just go and see what something actually does.
- Try to reproduce the problem outside of your project. Create a small program that does just the thing you are struggling with. It's much easier to reason about 20 lines of code than 2,000.
- Use AI, by all means. Ask it to explain things, give you pointers, question your approach or help you find things you might have missed. But don't outsource your thinking to it. If you don't understand why a proposed solution works, you are probably going to have a hard time when it stops working.
- Ask for help. But when you do, provide enough context for the other person to actually help you. Tell them what you are trying to do, what you have already tried and where exactly you are stuck. And please, don't ask to ask, just ask. Don't send someone a "Hi" or "Are you free?" and wait for a response before telling them what you need. Respect other people's time, especially when asking for help in open source communities, where people are often helping you in their own free time. A few things worth reading:
    - [Don't Ask to Ask](https://dontasktoask.com/)
    - [No Hello](https://nohello.net/)
    - [How To Ask Questions The Smart Way](http://www.catb.org/~esr/faqs/smart-questions.html)
- Don't get emotionally attached to an implementation. Just because you spent four hours writing something doesn't mean you should spend another four hours trying to make it work.
- Sometimes, just close your editor and go for a walk. There have been plenty of times when staring at a screen for another hour would have accomplished less than taking a break.

You don't need to know how to solve every problem you come across. You need to know how to make progress on a problem you don't yet know how to solve.

And that, like most other things, comes with time and experience.
