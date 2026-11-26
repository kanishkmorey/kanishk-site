---
title: "Papers"
# ---- everything below is optional; delete any line you don't need ----
summary: "Papers is a quiet place to write."
status: "Live"             # small label above the title, e.g. Live, In progress, Archived
year: "2026"
role: "Full-Stack Developer"
stack: "React 19, TypeScript, Vite, Cloudflare Pages, Functions, D1, KV"
live: "https://papers.kanishkmorey.com"
github: "https://github.com/kanishkmorey/paper"
---
I have always wanted to write more, write about my progress in different areas, write about my day, write about what I read, see and build, so I thought, what better way than to build my own writing place. The idea is simple: a quiet, minimal and paper-like place to write where one can write however they want, whenever they want.

It runs without requiring login, login is only required when you need to sync across devices.

I wanted this to be always accessible and also for it to not cost too much, so finally I went ahead with cloudflare, static pages and assets can be hosted and delivered freely without any limits. Cloudflare functions, which holds the backend of this serves upto 100,000 requests for free everyday, D1 and KV also have a generous free limit, so even if a few people start using it, it will be free for me, and in case I need to server more requests, which is unlikely, then I can simply upgrade to the $5 plan of cloudflare, it has even generous limits and pay-as-you-go model too. 

![alt](/images/papers-main.png "Papers writing area when not typing")

![alt](/images/papers-not-typing.png "Papers writing area when typing")

The design is simple, as soon as user starts writing everything goes away, and only appears again when the user moves the pointer. This gives a distraction free place to write while not hiding away important functionality. Apart from this there are two rails (can be called sidebars too...maybe?) the left rail contains the abilities to create new pages, notebooks and journals. And the right rail contains the settings button and the login-logout button. In the mobile view it is different, there is only a button in the bottom-right corner, which contains all this functionality. This is the current state, it might change.

A page can hold almost 150,000 words, which roughly equals to 2 full novels. A notebook is just a collection of pages, any page can be associated or disassociated from a notebook. A journal is a special kind of notebook, which has some additional functionality, such as created a new page for everyday/entry, setting pace of writing or logging, progress can be tracked too of any metric that can be written in numbers. I built this feature to serve my personal goals, so it may evolve as others use this.

Go ahead and  at give it a try at [papers](https://papers.kanishkmorey.com), docs and more details are at [paper-docs](https://papers.kanishkmorey.com/help). If you find papers useful, I would love to hear how you're using it. And if you have any suggestions, ideas, or improvements in mind, do let me know!