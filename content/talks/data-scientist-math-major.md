---
title: "How I Became a Data Scientist Despite Having Been a Math Major: The Talk"
date: 2017-10-06
slug: how-i-became-a-data-scientist-the-talk
aliases: [/blog/2017/Oct/06/how-i-became-a-data-scientist-the-talk/]
portfolio: true
Thumbnail: /projects/how.png
description: Video of talk I gave about my path from studying math in undergrad to being a practicing data scientist.
youtube: "Q_UrZ4pmKmI"
---

A few years ago, I wrote [How I Became a Data Scientist Despite Having Been a Math Major](/how/). I later gave this talk at the [Demystify Data Science Conference](https://www.thisismetis.com/demystifying-data-science).

## Summary

- A math degree supplied useful theory, but practical computing, statistics, software engineering, and operations filled important gaps.
- A computer science minor, an operations research master’s degree, supportive employers, and persistent curiosity helped bridge those gaps.
- The audience questions cover how employers value math degrees, whether graduate school helps, and how to learn data science within an existing job.

<details>
<summary>Watch the talk (23 minutes)</summary>

{{< youtube Q_UrZ4pmKmI >}}

</details>

## The promise of a career in mathematics

[00:00](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=0s) Data scientists come from many backgrounds and take different paths. This is the story of my path, with some things that may help you in your own. When I was in college, around 2006, an article in Bloomberg Businessweek described the great future of mathematicians in industry.

This quote from the chief of the mathematics research group at the NSA said, ‘There has never been a better time to be a mathematician.’ That sounded really inspiring to me as a math major. I thought, ‘Okay, this is great. I've chosen the right career path.’

## Proof-based coursework and the jobs employers offer

[00:52](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=52s) My coursework looked different: abstract-algebra-based number theory. I was having a hard time finding anyone eager to hire me to prove number theory results using abstract algebra. There was a disconnect between the media's message—‘It's a great time to know math; it's a great time to be a mathematician’—and my day-to-day work. How was this going to get me a job?

{{< figure src="/images/talks/math-major-coursework.jpg" alt="Undergraduate mathematics coursework, grouped into proof-based courses and numerical analysis" caption="A strong foundation in mathematics, with much more proof-writing than practical computing." link="/images/talks/math-major-coursework.jpg" width="755" height="303" >}}

These courses gave me a strong foundation in math. If this was the best time to be a mathematician, I thought I should be in a great place. But most of the courses were proof-based: working out proofs on paper, with perhaps a little computation on paper.

Numerical analysis involved a little programming, mostly in Mathematica, but not much, and I wasn't building larger software tools. I was trying to connect those classes to the promised career opportunities. I hoped job postings would ask for a bachelor's degree in computer science, experience with C++—which I'd learned a little of—and a deep understanding of the Cauchy integral theorem from complex analysis. No one was hiring for the Cauchy integral theorem. I couldn't find anyone who cared much about what I perceived as math: the work in my classes.

I had this big realization that nobody is hiring based on the ability to prove properties of Hausdorff spaces. It's not Hausdorff spaces in particular; very few jobs are directly related to what you're doing in a math class. If you're studying math, most of the time you're pulling out sheets of paper and proving things based on theorems and definitions you learned in class. Maybe you have a few classes where you're doing some computation, but for the most part you're doing proof-based work. Very few people in their careers, and very few data scientists, spend a lot of time working out mathematical proofs. There was a difference between what these news articles and media perceived as math and its value, and what I was doing in my coursework. The challenge for me has been drawing connections and getting value out of what I studied then to get toward what I can do now.

## What practical data science work looks like

[04:25](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=265s) As an example of what I do now, over the last week I've thought about things like: How can I get scikit-learn to run on AWS Lambda—a machine learning library on a cloud computing tool? How can I communicate with other engineering teams and get them to spend time supporting my data science projects? Those are interpersonal, relationship, and internal sales challenges in a company. How can I fix my Python environment so it works with the fish shell that I have, for some reason, chosen to use on my work computer? Why are my Python scripts suddenly not running?

How can I design experiments to collect data from web users when they exhibit adversarial behavior, which really flies in the face of traditional experimental design? None of these things have anything to do with what I was learning in college in my math classes. Again, there's this disconnect: the greatest time to be a mathematician, and me, as something of a mathematician, doing work that seems completely unrelated. John Cook, a friend and mentor of mine—if you want to become a data scientist and don't read his very prolific blog, you should start—likes to use the term ‘very applied math’ to denote a subset of applied mathematics that's actually applied to real problems.

The way academics use ‘applied math,’ it's usually more about solving differential equations than applying math to real-world problems. John wants to figure out how to do very applied math: math that's actually applied. This is what I'm interested in and what I've tried to become as time has gone on. Looking back at my curriculum, here are some of the holes that made it harder to get into data science. One is very applied statistics.

## The skills missing from a math curriculum

[06:32](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=392s) You could take statistics in school, but it isn't immediately and obviously valuable for applying to real-world problems unless you learn how to do that well. Machine learning was something I knew nothing about. I don't think I'd even heard that term until after I was out of college. I picked up Python in grad school, reading a book about Python. It's been an essential tool for me as a data scientist.

Practical computing skills—command-line tools, version control, things that are essential to me every day—were completely lacking from my curriculum. Software engineering skills: how do you build software that's maintainable and testable, reliable, and readable by others? These were missing. Software operations skills are one of the biggest challenges many data scientists face. How do you get the things you've written in code to run reliably, with monitoring, and scale as the data grows?

These are aspects of data science students aren't learning in math degrees. If you're studying math or a similar discipline—arguably anything in college—you're not going to learn all of this. Perhaps that's for the best; I don't know that colleges should focus on all these things. But you can think about how to fill the gaps yourself and keep learning throughout your career.

## Where mathematical training helped

[08:32](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=512s) Mathematical training certainly helped me understand the theory underlying data science. Machine learning models, statistics, and, in some ways, computing itself have mathematical underpinnings. That foundation lets me understand research papers and theory and work with abstract concepts fairly easily, even though a math degree alone doesn't prepare you for a data science career.

It's been necessary for me in some ways, but it hasn't been sufficient. Unwittingly, I took courses that later played an important role in my data science toolkit, out of my own interest. Through my undergraduate and graduate career, I took five semesters of linear algebra. It's hard to know when you're taking it early in school, but linear algebra is essential to so much computation we do. Understanding it theoretically has helped me pick up machine learning models and algorithms and understand how to debug things when they have issues. I took mathematical statistics and stochastic processes courses, which provided a theoretical foundation for things whose applications I started to understand later.

## Computing and operations research

[10:30](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=630s) For me, the theory often long preceded knowing how it's applied, but many times those things can be applied. Don't discredit the value of those theoretical classes; they can be very useful. I did a computer science minor as an undergraduate. I would commend this highly if you're able to do something like it.

This provided a foundation and some knowledge of programming languages. I learned SQL for the first time in a databases class. An algorithms class has been invaluable in thinking about computing from an efficiency standpoint and using the right data structures and algorithms to solve problems. It's been valuable on top of my math degree. I think it's fair to say a math degree on its own, without computing skills, is essentially useless to most employers except potentially for teachers and professors, if that's a route you want to go. If you're a mathematician who can't program, probably no one is going to want to hire you, because almost all math used in a business or industrial setting requires computing skills.

Another thing that has proven valuable was getting a master's degree in operations research, a field focused on applying mathematical optimization models and similar models to real-world business problems. I did that master's after realizing I wasn't going to be a career mathematician in the traditional sense. I don't know that I would necessarily recommend this route, but for me it's been valuable. It helped me think about how mathematical models apply to real-world problems. My program at North Carolina State University allowed me to take computer science and statistics classes, so I could take machine learning and statistics courses that have proven valuable. It taught me optimization, which is the foundation of so much machine learning and statistics.

## Learning from employers and following curiosity

[13:05](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=785s) In these models, you're trying to find the best model. Those are optimization problems. That's been a valuable tool for me and could be valuable for others, although, again, on its own I don't know that it prepared me for a career. In combination with other things, it's been useful. I've also been fortunate to have employers who patiently taught me and gave me freedom to learn on my own. I've had great coworkers here at Distil Networks and at other companies. I've been in the industry for five years now and have learned an enormous amount through colleagues, company training, and the flexibility to learn things on my own.

A great life skill is never assuming that because you're in a job, you can't be learning more or possibly change. Maybe you can spend a few hours each week picking up Python to apply to a work problem, or something similar. You can learn on the job, and it's great to find an employer who encourages that and great coworkers. Early in your career, one of the best things you can do is find a company where you're working with smart people willing to teach and help you. No matter what you learn in school, there's so much more to learn in industry. One of the most important points is that my insatiable curiosity about computers and problem solving has played a key role in my success.

Ever since I was a kid, I've been curious about computers and using them to solve problems. In college math classes, I often tried to write little scripts in Mathematica or C++ to solve problems I was working on, not because I had to, but because I thought it was interesting to get the computer to do it. In hindsight, that was great preparation for my current work. Wanting to know more, to learn how to automate things and solve problems, is one of the best skills I have in my career.

Alongside education and curiosity, tenacity is one of the most important skills a data scientist can have: a willingness not to give up when problems are hard. We use new tools, frustrating and unreliable computers, and mathematical models that can be confusing. Being willing to keep going until you solve the problem is essential.

## Questions: how employers value math degrees

[16:22](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=982s) **Question:** From an employer's standpoint, do people respect data scientists with math degrees? Are other degrees more relevant?

**Question:** What moral support can we give people with mathematics degrees?

I think there's a weird imbalance here that partially inspired me to think about this. In theory, employers really value math degrees because they think it's the kind of thing they need. In practice, the bigger picture is that a math degree on its own isn't sufficient for a successful career in data science. You need programming skills. You need to think about mathematical modeling in a real-world situation: very applied mathematics.

If you can come to an employer with a math degree and show you have these applied, practical skills, that's valuable. If you only have the math degree and know what you learned in math classes, I think people won't find that very useful. Going back to the first point, it may help you get in the door and get interviews because people think they want math majors, but a lot of people don't really know what a math degree is. What other degrees may be valuable is hard to answer.

In hindsight, if I were doing it all over again, I might try to double major in computer science and statistics. That's probably the most similar thing to data science. Or some combination of math, statistics, and computer science, with a major and some minors. I didn't have much opportunity for applied statistics in my undergraduate program, and that was a hole in my education going forward.

## Questions: master’s degrees and Ph.D.s

[18:46](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=1126s) **Question:** Are master's degrees or Ph.D.s prerequisites for data science, or at least helpful for learning it and entering the field?

I have a master's degree, and a lot of job postings I see want someone with a master's or graduate degree. I know several very successful data scientists who don't have any college degree, but that's probably an exception.

I found getting a master's useful in what I learned beyond my undergraduate degree. If you can do it in a reasonably affordable way, the time commitment of one and a half to two years makes it worthwhile. Some people may know I have a website, shouldigetaphd.com, where I interview people in computing professions more broadly about the value of a Ph.D. I'm generally a skeptic.

I'm skeptical about the career value of a Ph.D. in helping your career and providing essential skills. If you spent the same amount of time in a good job working with smart people, you could get as much value. My recommendation often is to get a master's at the best place you can get into and afford, or do with reasonable loans, and then get into industry as soon as possible. Unless you really want to do a Ph.D. and that sounds great to you. I'm not convinced that it pays off from a career perspective.

## Questions: learning data science on the job

[20:54](https://www.youtube.com/watch?v=Q_UrZ4pmKmI&t=1254s) **Question:** What advice do you have for people who want their companies to train and invest in them as data scientists? Is that something companies advertise? How do you find that path?

I was fortunate to get a job as a data scientist right out of grad school. In hindsight, I was hired by a company that wasn't totally sure why they needed a data scientist or what that meant for them. That was good in some ways: I had flexibility to shape it in ways that were valuable for me. It was bad in other ways: long-term, I didn't end up having a lot of work relevant to what I wanted to do.

I suspect it's harder now than in 2012 to get a data science job with the qualifications I had then. I don't know if that's true for sure. But in whatever field you're currently in, you don't need the title ‘data scientist’ to do data science work. Maybe you're a programmer or a business analyst, and you see data science problems that seem interesting. Start to think like a data scientist and solve problems like one.

I suspect your company will find that valuable. For example, if you're a business analyst, maybe you generate business intelligence reports like Kirk was talking about before. You can start to pick up tools and skills to automate some of that, using Python or R to generate those reports automatically.

## Resources

- [How I Became a Data Scientist Despite Having Been a Math Major](/how/)
- [John D. Cook’s blog](https://www.johndcook.com/blog/)
- [John D. Cook: Very Applied Math](https://www.johndcook.com/veryappliedmath.html)
