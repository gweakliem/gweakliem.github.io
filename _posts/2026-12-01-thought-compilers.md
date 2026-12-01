---
title: "Thought Compilers"
date: 2026-12-01
published: True
---

<blockquote class="bluesky-embed" data-bluesky-uri="at://did:plc:qk4aygkaai3mo6p6gd3jgjpu/app.bsky.feed.post/3n3mh6ww7yk2l" data-bluesky-cid="bafyreihcf42oi6rg4vngten5qxbhw66eal65bg672suq5nlim2mhexta7i" data-bluesky-embed-color-mode="system"><p lang="en">How would you say the transition to compilers compared to what’s going on now? Were you or your colleagues concerned about your skills not being useful? Was there a feeling that compiled code was somehow illegitimate?</p>&mdash; Paul VanKoughnett (firstflagPOISONED) (<a href="https://bsky.app/profile/did:plc:qk4aygkaai3mo6p6gd3jgjpu?ref_src=embed">@pvk.bsky.social</a>) <a href="https://bsky.app/profile/did:plc:qk4aygkaai3mo6p6gd3jgjpu/post/3n3mh6ww7yk2l?ref_src=embed">December 1, 2026 at 7:24 AM</a></blockquote><script async src="https://embed.bsky.app/static/embed.js" charset="utf-8"></script>

I got asked this earlier today, but the response was going to be long, so here I am.

The context on this question was a long ranty thread where I talked about early in my career, when there was still active debate about whether compilers could match expert humans at writing optimized assembly code. Things moved fast back then, too: Java came out about 2 years after I started as a SWE, promising "write once, run anywhere" and never having to worry about memory leaks again. I also discovered Python, Perl, and Ruby almost 3 years in, and the productivity gains that came from dispensing with the compile-run-test loop. Then networking became ubiquitous, which opened up a whole new set of possibilities.

But that's not the only transition that happened! I started focusing on data engineering about 10 years ago and there was serious debate about whether you could run analytics workloads in the cloud, 10 years after AWS launched S3 and EC2. These days, that's standard and the "local data" movement is the upstart now.

Then there was the mobile transition. I'm not really a frontend guy, but there's no denying that changed how we think about building user interfaces. The idea of serving a page is pretty quaint now, people just build services that serve JSON payloads and the rendering is on the client.

In 1994, I wasn't worried about a compiler taking my job. A few months after I graduated, I read [Decline and Fall of the American Programmer](https://books.google.com/books/about/Decline_Fall_of_the_American_Programmer.html?id=H6JQAAAAMAAJ) that predicted:

> The American Programmer is about to share the fate of the dodo bird. By the end of this decade, I foresee massive unemployment among the ranks of American programmers, systems analysts, and software engineers. Not because fifth-generation computers will eliminate the need for programming, or because users will begin writing their own programs. No, the reason will be far simpler: international competition will put American programmers out of work, just as Japanese competition put American automobile workers out of work in the 1970s.

I've never been worried about skills because the market strongly incentivizes upgrading my skills. It wasn't that compiled code was illegitimate, but I've seen a lot of shade thrown at code written by offshore teams. Sometimes that was deserved, but sometimes the blame should have been gone to the people managing the project or the company that conceived it but didn't put in the work to define it correctly. Communicating is difficult even when all the incentives are aligned.

We used to joke about the "whiteboard compiler" that would take our diagram and write the code, or about the "Do what I mean" compiler that divined our intent from poorly conceived code. There were the projects that were built off a napkin drawing from lunch. There were more mundane revolutions like project wizards that helped you bootstrap a project or WYSIWYG editors for GUIs. The reality now is that we have the whiteboard compiler. We have DWIM error correction. You can dash out some thoughts on a virtual napkin and have deployed code in an afternoon. Four years into the AI boom, none of this is remarkable anymore. I say all the time that what I currently do routinely was straight-up science fiction when I was in college.

In my view, the AI debate is fundamentally a labor debate. Software engineers will learn new skills, in spite of the rumors of $400/hr COBOL jobs, I've never had an incentive to learn COBOL, but the way I work now is dramatically different than the way I work today, because I gained new tools and learned new processes. My prediction is that in five years, I will work in a way that's dramatically different from the way I do today, and I will be dissappointed if that's not true.