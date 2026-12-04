---
title: "How I Became a Data Scientist Despite Having Been a Math Major: The Talk"
date: 2017-10-06
slug: how-i-became-a-data-scientist-the-talk
aliases: [/blog/2017/Oct/06/how-i-became-a-data-scientist-the-talk/]
portfolio: true
Thumbnail: /projects/how.png
description: Video of talk I gave about my path from studying math in undergrad to being a practicing data scientist.
image: preso.png
youtube: "Q_UrZ4pmKmI"
---

Read the [edited transcript](#transcript) below, with a summary, chapter headings, timestamp links, and downloads.

A few years ago, I wrote a post called [How I Became a Data Scientist Despite Having Been a Math Major](/how/). I recently gave a talk on the same topic at the [Demystify Data Science Conference](https://www.thisismetis.com/demystifying-data-science).

{{< youtube Q_UrZ4pmKmI >}}

## Transcript

**Recording length: 23:39.** [Watch on YouTube](https://www.youtube.com/watch?v=Q_UrZ4pmKmI) · [Download edited transcript (text)](/transcripts/Q_UrZ4pmKmI.txt) · [Download automatic captions (SRT)](/transcripts/Q_UrZ4pmKmI.srt)

Generated with AssemblyAI and edited for readability, preserving examples and Q&A. Summaries and headings are editorial additions; brackets mark unclear passages. Timestamp links open the video. Automatic captions may contain recognition errors. Technical descriptions and advice reflect the time of the talk.

### At a glance

- A math degree supplied useful theory, but practical computing, statistics, software engineering, and operations filled important gaps.
- Tim traces the roles of a computer science minor, an operations research master’s degree, supportive employers, and persistent curiosity in his path to data science.
- The audience questions cover how employers value math degrees, whether graduate school helps, and how to learn data science within an existing job.

### The promise of a career in mathematics

[00:00](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=0s) **Tim Hopper:** I'm excited to talk about this topic. It's near and dear to my heart. I've talked to a lot of data scientists, and a lot of us come from different backgrounds and have had different paths. This is the tale of my path to data science, and hopefully you'll be able to glean some things that may be helpful in your own. When I was back in college, around 2006, there was an article in Bloomberg Businessweek about the great future of mathematicians in the career and industry world.

[00:33](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=33s) **Tim Hopper:** This quote from the chief of the mathematics research group at the NSA said, ‘There has never been a better time to be a mathematician.’ That sounded really inspiring to me as a math major. I thought, ‘Okay, this is great. I've chosen the right career path.’

### Proof-based coursework and the jobs employers offer

[00:52](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=52s) **Tim Hopper:** But when I was sitting in my classes doing work, this is what I was seeing. Here's a picture from one of my textbooks: abstract-algebra-based number theory. I was having a hard time finding anyone beating down my door to hire me to do proofs about number theory using abstract algebra. There was a disconnect between what I was hearing from this news article and other media—‘It's a great time to know math; it's a great time to be a mathematician’—and what I was actually doing day to day. How is this going to get me a job? These are the math classes I took in college, to give you a little context.

[01:34](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=94s) **Tim Hopper:** Probably a lot of these look familiar to many of you if you're studying math or related fields. This is a really good foundation in math. If this is the best time to be a mathematician, I thought I should be in a great place. But as you look at these, all the ones on the left are basically proof-based. I'm working out proofs on paper and maybe doing a little computation on paper here and there.

[02:03](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=123s) **Tim Hopper:** In the ones on the right, numerical analysis, I was doing a little programming, mostly in Mathematica, but not a lot, or even building bigger software tools. I was trying to figure out how to get from what I was doing in my classes to this promised world of the best time to be a mathematician. When I was looking at job postings, I was hoping somebody would say, ‘You should have a bachelor's degree in computer science or similar experience with C++, which I had learned a little about in school, and you definitely need a very deep understanding of the Cauchy integral theorem.’ Complex analysis. But no one was hiring for the Cauchy integral theorem, and I couldn't find anybody who cared all that much about what I perceived to be math or what I was doing in my math classes.

[02:57](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=177s) **Tim Hopper:** I had this big realization that nobody is hiring based on the ability to prove properties of Hausdorff spaces. It's not Hausdorff spaces in particular; very few jobs are directly related to what you're doing in a math class. If you're studying math, most of the time you're pulling out sheets of paper and proving things based on theorems and definitions you learned in class. Maybe you have a few classes where you're doing some computation, but for the most part you're doing proof-based work. Very few people in their careers, and very few data scientists, spend a lot of time working out mathematical proofs. There was a difference between what these news articles and media perceived as math and its value, and what I was doing in my coursework. The challenge for me has been drawing connections and getting value out of what I studied then to get toward what I can do now.

### What practical data science work looks like

[04:25](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=265s) **Tim Hopper:** As an example of what I do now, over the last week I've thought about things like: How can I get scikit-learn to run on AWS Lambda—a machine learning library on a cloud computing tool? How can I communicate with other engineering teams and get them to spend time supporting my data science projects? Those are interpersonal, relationship, and internal sales challenges in a company. How can I fix my Python environment so it works with the fish shell that I have, for some reason, chosen to use on my work computer? Why are my Python scripts suddenly not running?

[05:05](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=305s) **Tim Hopper:** How can I design experiments to collect data from web users when they exhibit adversarial behavior, which really flies in the face of traditional experimental design? None of these things have anything to do with what I was learning in college in my math classes. Again, there's this disconnect: the greatest time to be a mathematician, and me, as something of a mathematician, doing work that seems completely unrelated. John Cook, a friend and mentor of mine—if you want to become a data scientist and don't read his very prolific blog, you should start—likes to use the term ‘very applied math’ to denote a subset of applied mathematics that's actually applied to real problems.

[05:56](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=356s) **Tim Hopper:** The way academics use ‘applied math,’ it's usually more about solving differential equations than applying math to real-world problems. John wants to figure out how to do very applied math: math that's actually applied. This is what I'm interested in and what I've tried to become as time has gone on. Looking back at my curriculum, here are some of the holes that made it harder to get into data science. One is very applied statistics.

### The skills missing from a math curriculum

[06:32](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=392s) **Tim Hopper:** You could take statistics in school, but it isn't immediately and obviously valuable for applying to real-world problems unless you learn how to do that well. Machine learning was something I knew nothing about. I don't think I'd even heard that term until after I was out of college. I picked up Python in grad school, reading a book about Python [title unclear]. It's been an essential tool for me as a data scientist.

[07:05](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=425s) **Tim Hopper:** Practical computing skills—command-line tools, version control, things that are essential to me every day—were completely lacking from my curriculum. Software engineering skills: how do you build software that's maintainable and testable, reliable, and readable by others? These were missing. Software operations skills are one of the biggest challenges many data scientists face. How do you get the things you've written in code to run reliably, with monitoring, and scale as the data grows?

[07:47](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=467s) **Tim Hopper:** These are aspects of data science that students aren't learning in math classes or math degrees. I'll walk through how I got to where I am despite these holes. If there's one takeaway I can offer, if you're studying math or a similar discipline—arguably anything in college—you're not going to learn all of this. In some ways, maybe that's for the best. I don't know that colleges necessarily should focus on all of these things. But you can think about how to fill the holes in your own life, and, even more importantly, how to constantly learn throughout your career.

### Where mathematical training helped

[08:32](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=512s) **Tim Hopper:** That's an essential aspect of a data science career. Here are a few items in how I became a data scientist despite not having all these things in my education. As much as I would say a mathematics degree doesn't really prepare you for a career in data science, math is certainly essential in understanding its theoretical underpinnings. Machine learning models, statistics, and, in some ways, computing itself have mathematical underpinnings. Having that has been valuable: I can understand research papers, understand theory, and deal with abstract concepts fairly easily.

[09:29](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=569s) **Tim Hopper:** It's been necessary for me in some ways, but it hasn't been sufficient. Unwittingly, I took courses that later played an important role in my data science toolkit, out of my own interest. Through my undergraduate and graduate career, I took five semesters of linear algebra. It's hard to know when you're taking it early in school, but linear algebra is essential to so much computation we do. Understanding it theoretically has helped me pick up machine learning models and algorithms and understand how to debug things when they have issues. I took mathematical statistics and stochastic processes courses, which provided a theoretical foundation for things whose applications I started to understand later.

### Computing and operations research

[10:30](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=630s) **Tim Hopper:** For me, the theory often long preceded knowing how it's applied, but many times those things can be applied. Don't discredit the value of those theoretical classes; they can be very useful. I did a computer science minor as an undergraduate. I would commend this highly if you're able to do something like it.

[11:00](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=660s) **Tim Hopper:** This provided a foundation and some knowledge of programming languages. I learned SQL for the first time in a databases class. An algorithms class has been invaluable in thinking about computing from an efficiency standpoint and using the right data structures and algorithms to solve problems. It's been valuable on top of my math degree. I think it's fair to say a math degree on its own, without computing skills, is essentially useless to most employers except potentially for teachers and professors, if that's a route you want to go. If you're a mathematician who can't program, probably no one is going to want to hire you, because almost all math used in a business or industrial setting requires computing skills.

[12:08](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=728s) **Tim Hopper:** Another thing that has proven valuable was getting a master's degree in operations research, a field focused on applying mathematical optimization models and similar models to real-world business problems. I did that master's after realizing I wasn't going to be a career mathematician in the traditional sense. I don't know that I would necessarily recommend this route, but for me it's been valuable. It helped me think about how mathematical models apply to real-world problems. My program at North Carolina State University allowed me to take computer science and statistics classes, so I could take machine learning and statistics courses that have proven valuable. It taught me optimization, which is the foundation of so much machine learning and statistics.

### Learning from employers and following curiosity

[13:05](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=785s) **Tim Hopper:** In these models, you're trying to find the best model. Those are optimization problems. That's been a valuable tool for me and could be valuable for others, although, again, on its own I don't know that it prepared me for a career. In combination with other things, it's been useful. I've also been fortunate to have employers who patiently taught me and gave me freedom to learn on my own. I've had great coworkers here at Distil Networks and at other companies. I've been in the industry for five years now and have learned an enormous amount through colleagues, company training, and the flexibility to learn things on my own.

[13:52](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=832s) **Tim Hopper:** A great life skill is never assuming that because you're in a job, you can't be learning more or possibly change. Maybe you can spend a few hours each week picking up Python to apply to a work problem, or something similar. You can learn on the job, and it's great to find an employer who encourages that and great coworkers. Early in your career, one of the best things you can do is find a company where you're working with smart people willing to teach and help you. No matter what you learn in school, there's so much more to learn in industry. One of the most important points is that my insatiable curiosity about computers and problem solving has played a key role in my success.

[14:53](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=893s) **Tim Hopper:** Ever since I was a kid, I've been curious about computers and using them to solve problems. In college math classes, I often tried to write little scripts in Mathematica or C++ to solve problems I was working on, not because I had to, but because I thought it was interesting to get the computer to do it. In hindsight, that was great preparation for my current work. Wanting to know more, to learn how to automate things and solve problems, is one of the best skills I have in my career.

[15:32](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=932s) **Tim Hopper:** In combination with my education, that's helped me get where I am today. I'll add one final point. One of the most important skills data scientists have today, on top of curiosity and the desire for problem solving, is tenacity and a willingness not to give up when problems are hard. So many of us use new technologies and tools, computers that are frustrating and unreliable, and mathematical models that can be confusing. Being willing to keep going until you get your problem solved is an essential part of this work. I'll stop now for questions.

### Questions: how employers value math degrees

[16:22](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=982s) **Moderator:** Tim, thank you so much. The Q&A is blowing up because this is relevant to many people in the conference. I'd like to talk more about the value of math degrees or math education, especially from an employer's standpoint. From your experience, do people respect data scientists who have degrees in math? Are other degrees potentially more relevant?

[16:49](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=1009s) **Moderator:** What kind of moral support can we give people with mathematics degrees?

[16:55](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=1015s) **Tim Hopper:** I think there's a weird imbalance here that partially inspired me to think about this. In theory, employers really value math degrees because they think it's the kind of thing they need. In practice, the bigger picture is that a math degree on its own isn't sufficient for a successful career in data science. You need programming skills. You need to think about mathematical modeling in a real-world situation: very applied mathematics.

[17:29](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=1049s) **Tim Hopper:** If you can come to an employer with a math degree and show you have these applied, practical skills, that's valuable. If you only have the math degree and know what you learned in math classes, I think people won't find that very useful. Going back to the first point, it may help you get in the door and get interviews because people think they want math majors, but a lot of people don't really know what a math degree is. What other degrees may be valuable is hard to answer.

[18:14](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=1094s) **Tim Hopper:** In hindsight, if I were doing it all over again, I might try to double major in computer science and statistics. That's probably the most similar thing to data science. Or some combination of math, statistics, and computer science, with a major and some minors. I didn't have much opportunity for applied statistics in my undergraduate program, and that was a hole in my education going forward.

[18:45](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=1125s) **Moderator:** Great.

### Questions: master’s degrees and Ph.D.s

[18:46](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=1126s) **Moderator:** We're also getting a few questions [audience names unclear] about the merit of advanced degrees, either a master's or a Ph.D. These are common degrees in data science. Are they prerequisites, or at least helpful for learning data science and getting into the field?

[19:08](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=1148s) **Tim Hopper:** I have a master's degree, and a lot of job postings I see want someone with a master's or graduate degree. I know several very successful data scientists who don't have any college degree, but that's probably an exception.

[19:30](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=1170s) **Tim Hopper:** I found getting a master's useful in what I learned beyond my undergraduate degree. If you can do it in a reasonably affordable way, the time commitment of one and a half to two years makes it worthwhile. Some people may know I have a website, shouldigetaphd.com, where I interview people in computing professions more broadly about the value of a Ph.D. I'm generally a skeptic.

[20:07](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=1207s) **Tim Hopper:** I'm skeptical about the career value of a Ph.D. in helping your career and providing essential skills. If you spent the same amount of time in a good job working with smart people, you could get as much value. My recommendation often is to get a master's at the best place you can get into and afford, or do with reasonable loans, and then get into industry as soon as possible. Unless you really want to do a Ph.D. and that sounds great to you. I'm not convinced that it pays off from a career perspective.

### Questions: learning data science on the job

[20:54](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=1254s) **Moderator:** Okay, thank you. Tim, you've been fortunate to have an employer help you acclimate to what's necessary to become a good data scientist. An audience member [name unclear] asks what tips you have for people looking to be trained and invested in internally by their companies to become data scientists. Is this something companies advertise? How do you go down that path?

[21:23](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=1283s) **Tim Hopper:** That's an important thing to think about.

[21:28](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=1288s) **Tim Hopper:** I was fortunate to get a job as a data scientist right out of grad school. In hindsight, I was hired by a company that wasn't totally sure why they needed a data scientist or what that meant for them. That was good in some ways: I had flexibility to shape it in ways that were valuable for me. It was bad in other ways: long-term, I didn't end up having a lot of work relevant to what I wanted to do.

[22:05](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=1325s) **Tim Hopper:** I suspect it's harder now than in 2012 to get a data science job with the qualifications I had then. I don't know if that's true for sure. But in whatever field you're currently in, you don't need the title ‘data scientist’ to do data science work. Maybe you're a programmer or a business analyst, and you see data science problems that seem interesting. Start to think like a data scientist and solve problems like one.

[22:59](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=1379s) **Tim Hopper:** I suspect your company will find that valuable. For example, if you're a business analyst, maybe you generate business intelligence reports like Kirk was talking about before. You can start to pick up tools and skills to automate some of that, using Python or R to generate those reports automatically.

[23:24](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=1404s) **Moderator:** Hey Tim, we're unfortunately going to have to cut you off.

[23:26](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=1406s) **Moderator:** We're out of time, but thank you for jumping in and answering these great questions.

[23:30](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=1410s) **Tim Hopper:** Thank you.

### Resources mentioned

Links to projects and reading discussed in the talk:

- [How I Became a Data Scientist Despite Having Been a Math Major](/how/)
- [John D. Cook’s blog](https://www.johndcook.com/blog/)
- [John D. Cook: Very Applied Math](https://www.johndcook.com/veryappliedmath.html)
