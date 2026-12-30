---
title: "Wow. Computer."
description: "Navigating sea change"
pubDate: 2026-12-30
draft: false
---

I was eight, maybe younger, when I woke up to a PC on my nightstand. Obviously my dad must have rescued it from his office. My experience with computers at this point had been playing around on a Sun Microsystems SPARC Workstation when visiting his workplace. A very sweet core memory I have of my father is calling him while he was at work so he could help me get from DOS into Windows.

```dos
C:\>
C:\>cd WINDOWS
C:\WINDOWS>
C:\WINDOWS>win
```

He had to tell me to hit CAPS LOCK and to explain "backslash" to me over the phone. And I just typed it all in. It was like an Apollo mission.

I've always loved playing with computers. It was enough to have a terminal, or have a lot of weird system related configurations to explore. I learned about computers watching my dad configure them. He booted up the machine and pressed F1 to open up the BIOS configuration tool. I was so curious about it, and was immediately called to it because now the whole screen was BLUE and there was black and yellow text, and a keyboard driven user interface.

All of this was a toy to me. I didn't need games. I didn't need creative coding. It was already creative. My dad would advise me on configuration things not to touch, but he never kept me away. He couldn't have anyway.

Fast forward to 13 years old. I ended up learning about programming. I learned Perl and Pascal, managed to steal a C compiler off of IRC, and learned how to write C programs. I still have the first edition of K\&R. I learned that there was something called machine code and you could write assembly to write programs at a low level.

```asm
mov ah, 09h         
mov dx, OFFSET msg  
int 21h             
ret                 

msg db 'Hello World$'

```

> It was SO INTERESTING to me that `int 21h` meant that we were going to make a system call, and it would look at the value in the `ah` register to determine which function it would call. `dx` indicated the string's address.

I've always loved writing code by hand. Even when I was a child, [the C++ snippet for a soda can on page 29 of the Half-Life game manual](https://archive.org/details/halflife1998ownersmanual/page/n29/mode/2up)  inspired me.
I loved games so much, but I loved the computer itself even more.

However, in 2024 things really changed. It felt nuts to just let ChatGPT write your code for you. I was so resistant and with the mounting pressure to use AI at work it felt genuinely unjust. More deeply than that, as the models improved I felt like I wouldn't get to experience the joy of learning in any context, even outside of work. It's like the whole reason computers were fun was made obsolete.

# Moving Forward

The change is immense and refusal hasn't shielded me from the consequences of this technology. During these moments when there is more noise than signal and what seems like factions forming rather than there being dialogue, I'll often discover I am at risk of allowing people around me to do the thinking for me and need to step back and work towards my own ground truth.

Moving the technical work out towards specification, good architecture, UX, and taking observability seriously gave me hope. Even if we were not to work with agents, these are first principles things that have always been important and don't automatically take precedence even when we are coding by hand.

It helped to hear folks I respect like Bryan Cantrill, who worked at Sun, talk about how [engineering rigor is alive and well](https://www.youtube.com/watch?v=rsmju4w0nPw), or Russ Cox, who worked on Plan 9 and Go, say he [isn't losing sleep over AI](https://www.youtube.com/watch?v=ZkUohl4R9wA). They don't settle the question for me, but I certainly feel more confident that there is a middle path to walk. Even if the middle path isn't entirely paved, I can turn to first principles thinking to walk forward. I thrive when I don't understand, and there are no hard and fast answers where we are heading.

One crucial moment for me was when I saw [Justin Asher speak about Lean proofs and formalizing all of mathematics](https://www.youtube.com/watch?v=o6LyDQrVvO4). I remember leaving completely shook. Lean formalization would be a tool to solve some of the problems around rigor and non-determinism that worried me. I also realized I'd rather be in rooms like that than sit lamenting a changing world.

I've been giving AI models a real chance, and I'm learning what types of tasks they excel at, or don't. It's honestly been fun to think of new ways to use them. I've started to see AI as infrastructure, a block in my system diagram. I feel like a devops engineer, a researcher, a computer scientist, and a creative and curious kid all at once.

The new speed of prototyping allows me to think harder about why I am building something. For my personal learning it's really great to use it as a tutor, and as a way to help me find the questions when engaging with new subject matter. I experience AI as a ladder to help me get further faster.

We should mourn what came before 2024. But I think this moment needs more of us who have developed a critical lens by learning things the hard way.

I prefer the augment story of AI to the replace story. And so far I don't really feel replaced, I feel augmented, expanded, and engaged. Just like when my dad was on the telephone reading out MS-DOS commands to me.
