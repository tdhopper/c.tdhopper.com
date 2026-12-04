---
title: "Five semesters of linear algebra and all I do is solve Python dependency problems"
date: 2022-12-15
description: "My take on the reality of data science work versus academic preparation."
image: images/thinkido.png
youtube: "6flt_3yMNb0"
---

Read the [edited transcript](#transcript) below, with a summary, chapter headings, timestamp links, and downloads.

The written reflection below is a separate adaptation of the talk; the transcript follows it.

{{< youtube 6flt_3yMNb0 >}}

This is a reflection I've carried around for years: the evolution of my career interests and how they relate (or don't relate) to my core passion, which has always been math. It's an overly introspective look at how my love for mathematics led me toward data science and machine learning, only to find myself 10 years later doing basically no pure math in my job.

If you're like me, and I know there are others out there, this one's for you.

### The Gap Between Expectation and Reality

When I was a grad student studying machine learning 10 or 12 years ago, I thought my time would be spent choosing kernels for Support Vector Machines (SVMs). Today, I can confidently say I have *never* needed to choose an SVM kernel.

Of course, what I *want* people on Twitter to think I do is work on deep learning and large language models. What I actually do as a Staff Software Engineer at Varo Bank is often search Stack Overflow for how to solve Python dependency issues, like installing TensorFlow on an M1 Mac. My biggest contributions, in fact, are often figuring out how to get pip to work the way we need it to.

I help build and maintain our feature platform for the data science team at Varo Bank, which involves making machine learning features available for model training and inference. This system design work is great, but a large part of my career has been about trying to master the Python language and its ecosystem and using that knowledge to assist my teams. That means a lot of debugging people's pip issues, Googling for exceptions, and encouraging better software engineering practices. This work is satisfying, but it's certainly not where I expected to end up.

### Following the Math

I really do love math. I loved linear algebra from the get-go; it came pretty naturally to me. I’ve always loved algorithms, algorithmic thinking, and mathematical models. This goes back a long way. When I was eight years old, my mom wrote in a Christmas letter that "Math is entertainment for him".

My passion for math led me to study it as an undergrad at Grove City College. I initially started as a Physics major, dreaming of becoming a professor, but quickly switched to Computer Science when I realized I enjoyed the math side of physics more than the lab work.

However, even as a computer science student, I realized I preferred the abstract, theoretical side (like theory of computation class) over programming. Programming felt like a tool, not the main interest. By the end of my sophomore year, I realized math was truly for me and changed my major. I graduated in 2008 with highest honors in math, having taken my first two semesters of linear algebra plus numerical linear algebra.

Around 2006, while an undergrad, I found a [compelling article in *Business Week*](https://www.bloomberg.com/news/articles/2006-01-22/math-will-rock-your-world). I remember this quote from James R. Schatz, chief of mathematical research group at the NSA: "There has never been a better time to be a mathematician". The article went on to describe what would later be called data science, discussing how companies needed skilled mathematicians and computer scientists to sort through their "swelling oceans of data". To me, that sounded perfect: a job using the math I loved.

### The Academic Detours and the Realization

My academic path continued. I entered the University of Virginia as a PhD student in the history of mathematics (a third semester of linear algebra was included in that program). But I quickly understood that the program was setting me up only for an increasingly unattractive career in academia.

More critically, I started to realize that my math skills alone probably weren't going to be valuable to anybody outside of instruction. I was unskilled despite having a math degree and being good at math, as almost no one was hiring for that directly.

I found Operations Research (OR) next, which seemed like a perfect opportunity to merge math, real-world problems, and computation. I became a PhD student at North Carolina State University. This was 2010–2012, the era when data science was blowing up on Twitter, offering a clear career path using math and computation to solve real problems.

During grad school, I interned at Kiva Systems (now Amazon Robotics) in the algorithms research group. I thought I had hit "the glory land" where I could focus on pure algorithms and optimization problems. However, I was deeply discouraged to find my boss—a PhD who studied vehicle routing problems—spending a lot of his time on the _lowly work_ of getting Java code ready for production. Right then, I committed myself: I would never fall down the route of just becoming a software developer; I was going to do math in my career.

### The Shift to ML Engineering (The Dirty Work)

After leaving grad school, I took a "perfect job" in 2015, working on a DARPA project implementing inference for Bayesian non-parametric models. It involved deriving equations, learning interesting statistics and math, and reading complex papers. But after nine months, the project ended abruptly.

Back on the job market, I had a realization: there isn't an enormous market for algorithm implementers who get to do only the pure work. A great implementation, like those in scikit-learn, PyTorch, or even decades-old Fortran implementations, can be used over and over again.

I shifted back toward traditional data science roles, deciding that if I couldn't be responsible for the underlying algorithms, I could focus on the math modeling side. But in many companies, especially smaller ones where I worked, the engineering barriers to using data science models were often momentous. The math modeling became one of the least important parts because of challenges like political tensions, organizational issues, and massive engineering deficits in getting anything into production.

I got so frustrated with the engineering deficits that I decided to solve those problems first. I became what we now call a Machine Learning Engineer. My goal was to be the change I wanted to see: a data scientist who didn't have to fight with Python dependency issues, who could instead spend time thinking about deep learning architectures or SVM kernels. I decided to do the engineering, the Dirty Work, to enable data scientists to focus on what I thought was the interesting work.

### Finding Joy in Logic and Software

Here’s the unexpected twist: I started to learn that there is something quite enjoyable about writing great software and getting it ready for production. As a software developer, I still get to originate ideas in my head and write them out with my fingertips. Unlike pure math work, I get to see that work scale to millions of people, providing value for a company and its customers. It's satisfying to do something useful.

I don't regret studying math at all. I followed my passions, even though I didn't really have a plan. But reflecting on the 2006 quote that there was "never been a better time to be a mathematician," I think that was misleading.

There has never been a better time to be competent and good at math, but being a mathematician on its own is often a poor career path. Today, I tell most people that math skills without programming skills in 2022 are going to be all but worthless.

While I still cherish the ideas from the three linear algebra texts I studied over the years, I rarely reference them in my day-to-day work. However, I've learned that software provides many of the same joys we find in mathematics:

*   Problem solving
*   Abstractions
*   Worlds generated just by logic
*   Reproducibility
*   Endless areas of study

For me, the beauty of software was often hidden behind the frustrations of things like pip resolution and impossible exceptions. But I’ve learned to uncover the joy of creating things with software, just as in math you can create things with ideas.

My career has been a crazy, unpredictable road, and I suspect it will continue to be that way. I’ve spent far less time thinking about Support Vector Machine kernels and far more time solving Python dependency issues, but it’s turned out all right.

## Transcript

**Recording length: 21:23.** [Watch on YouTube](https://www.youtube.com/watch?v=6flt_3yMNb0) · [Download edited transcript (text)](/transcripts/6flt_3yMNb0.txt) · [Download automatic captions (SRT)](/transcripts/6flt_3yMNb0.srt)

Generated with AssemblyAI and edited for readability, preserving examples and Q&A. Summaries and headings are editorial additions; brackets mark unclear passages. Timestamp links open the video. Automatic captions may contain recognition errors. Technical descriptions and advice reflect the time of the talk.

### At a glance

- Tim traces a path from loving mathematics to building the engineering systems that make data science useful.
- Academic training, robotics research, and a Bayesian modeling project shaped expectations that differed from everyday ML work.
- Software can offer the same pleasures as mathematics: abstraction, logic, problem solving, and seeing ideas become useful.

### A math lover working in software

[00:00](https://www.youtube.com/watch?v=6flt_3yMNb0&t=0s) All right, good morning. I'm Tim Hopper. I'm a staff software engineer at Varo Bank. I'm speaking to you from my home office in Raleigh, North Carolina. I've worked remotely out of Raleigh for almost ten years now.

[00:13](https://www.youtube.com/watch?v=6flt_3yMNb0&t=13s) I hope this talk doesn't disappoint anyone to find out that it's actually not about linear algebra, and it's not about Python dependencies. In particular, if you're too disappointed, you can head over to normconf.com and watch some of the lightning talks for the next half hour. But if you're only a little bit disappointed and you want to talk about those things, I'd be happy to talk about them after the talk because they're two favorite topics of mine. What this talk is, is something I've had in the back of my mind for years: a reflection on the evolution of my own interest in my career and how the two relate and don't relate. In some ways, it's a working out of how I followed my passion, my passion being a love for math.

[00:55](https://www.youtube.com/watch?v=6flt_3yMNb0&t=55s) It led me to data science and machine learning and sent me out the other side of the door, doing work outside of my passions. I think it's possibly an overly introspective discourse on how I got into data science out of my love for math. Now, ten years into it, I do basically no math in my job. I think there are others like me; I've talked to others like me.

### What people think I do—and what I actually do

[01:23](https://www.youtube.com/watch?v=6flt_3yMNb0&t=83s) This is a talk for you, and hopefully others who don't totally get it will benefit as well. This is what my wife thinks I do: hunched over my desk in my home office, occasionally mumbling things about pip and Conda, which she knows nothing about. My mom, on the other hand, tells people I'm a super geek, and she doesn't know what I do. She just thinks I work magic with computers. My CEO, maybe a little too similar to my mom in ways, thinks I'm like Minority Report: a perfect precognition machine making predictions about the future.

[02:07](https://www.youtube.com/watch?v=6flt_3yMNb0&t=127s) My manager, a little closer to home, knows me a little better. This is what he thinks I do. What I thought I would do as a grad student studying machine learning ten or twelve years ago was spend a lot of time choosing kernels for support vector machines. This is actually a plot I made in Mathematica for a paper I wrote on support vector machines as a grad student. I can pretty confidently say I have never needed to choose a kernel for a support vector machine.

[02:42](https://www.youtube.com/watch?v=6flt_3yMNb0&t=162s) On Twitter, of course, this is what I want people to think I do: work on deep learning and large language models and that kind of thing. But what I actually do as a staff software engineer is search Stack Overflow for how to solve my Python dependency issues, like installing TensorFlow on an M1 Mac. If I was a little higher tech, I would include the clip that's famous in so many movies: 'Yep, that's me. You probably wonder how I got here.'

### Building tools for production machine learning

[03:17](https://www.youtube.com/watch?v=6flt_3yMNb0&t=197s) That's what I wonder too some days: how I got here, where my biggest contributions are often figuring out how to get pip to work the way we want it to work. I'm a staff software engineer at Varo Bank. We're a consumer bank, a phone-based bank, trying to make banking accessible to all. I help build and maintain our feature platform for the data science team to make machine learning features available for model training and batch and real-time inference. I also make defining new features very accessible to our data scientists and analysts.

[03:58](https://www.youtube.com/watch?v=6flt_3yMNb0&t=238s) So they have the data they need, when they need it and where they need it, and reliably consistent data across the machine learning lifecycle. I've spent the last five years or so more and more oriented toward helping provide tools and platforms that data scientists need to develop productionized machine learning. I'm really glad I get to be involved in the higher-level and system-level design of things. But I think, in many ways, a lot of my contributions over my career have been trying to master the Python language and its ecosystem and use that knowledge to assist my team and the companies I've worked at. I've spent a lot of time teaching people how to use Python more effectively.

[04:43](https://www.youtube.com/watch?v=6flt_3yMNb0&t=283s) Encouraging better software engineering practices, debugging people's pip issues, Googling boto exceptions, that kind of thing. I enjoy that, and it's satisfying work, but it's not work that I expected to find myself doing. I want to back up a little bit and talk about how I got here, because it's not really where I thought I would end up. I really do love math. I loved linear algebra from the get-go.

### Following a childhood love of mathematics

[05:14](https://www.youtube.com/watch?v=6flt_3yMNb0&t=314s) I think I was maybe that person sitting next to Jesse in linear algebra. It came pretty naturally to me. I've loved algorithms, algorithmic thinking, and mathematical models. This goes back for me at least as far as Bill Clinton's first term in the presidency. In 1993, my parents sent out this Christmas letter when I was eight years old.

[05:36](https://www.youtube.com/watch?v=6flt_3yMNb0&t=336s) Talking about me, my mom said, 'He hates handwriting, but since he learned phonics last year, he peruses the World Book for fun. Math is entertainment for him.' Chris, don't be offended that I used the World Book. We didn't have Wikipedia back then. But I loved math at eight years old.

[05:54](https://www.youtube.com/watch?v=6flt_3yMNb0&t=354s) I think there's indication I loved math even younger than that. I wasn't like Terry Tao, a calculus genius at four, but I've always enjoyed math for as long as I can remember.

[06:10](https://www.youtube.com/watch?v=6flt_3yMNb0&t=370s) Perhaps unsurprisingly, that led me to study math as an undergrad. I went to Grove City College in western Pennsylvania. I actually started as a physics major. I think I had some kind of starry-eyed dream of becoming a physics professor, for whatever reason.

[06:31](https://www.youtube.com/watch?v=6flt_3yMNb0&t=391s) But pretty quickly, I changed to computer science as I realized I was enjoying some of that work. I didn't particularly enjoy the lab side of physics. I enjoyed the math side of physics, unsurprisingly, so I thought maybe computer science would be for me. But pretty quickly as a computer science student, I think my sophomore year, I was taking a theory of computation class.

[06:59](https://www.youtube.com/watch?v=6flt_3yMNb0&t=419s) Which is basically a math class about computation. I was looking around the classroom and realized I was the only person actually enjoying it and really soaking it up. Most of my peers in computer science just wanted to be programming, and I wasn't actually that interested in programming. It seemed like a tool to support the greater cause of studying this interesting, more abstract discipline of computer science. But I wasn't really wanting to be a programmer.

[07:33](https://www.youtube.com/watch?v=6flt_3yMNb0&t=453s) I finally realized math was for me and changed at the end of my sophomore year to be a math major. As an undergrad, I took my first two semesters of linear algebra: introduction to linear algebra and then, later, numerical linear algebra. I graduated in 2008 with highest honors in math. While I was an undergrad, I came across this article. I have no recollection of how I came across it.

### The promise of a mathematical career

[08:05](https://www.youtube.com/watch?v=6flt_3yMNb0&t=485s) It was in BusinessWeek, and I found it online still, from 2006. I remember this quote from the article, from James R. Schatz, chief of the Mathematical Research Group at the National Security Agency: 'There has never been a better time to be a mathematician.' I remember that quote, and I found that very compelling. I was like, 'Well, I could be a mathematician.'

[08:31](https://www.youtube.com/watch?v=6flt_3yMNb0&t=511s) This is great. Never been a better time. The article goes on to describe what people started to call data science four or five years later. It says, 'From fledglings like Inform to tech powerhouses such as IBM, companies are hitching mathematics to business in ways that would have seemed fanciful even a few years ago. Over the past decade, a sizable chunk of humanity has moved its work, play, chat, and shopping online.'

[09:02](https://www.youtube.com/watch?v=6flt_3yMNb0&t=542s) 'We feed networks gobs of digital data that once would have languished on scraps of paper or vanished as forgotten conversations. Even with the most powerful computers and abundant cheap storage, companies can't sort out their swelling oceans of data, much less build businesses on them, without enlisting skilled mathematicians and computer scientists.' I think that's a pretty great description of what would start to develop as data science over the last fifteen years. In hindsight, I think the choice of the term 'mathematician' there was a little skewed and not quite accurate. But for me at the time, I was like, 'This sounds great.'

[09:48](https://www.youtube.com/watch?v=6flt_3yMNb0&t=588s) I love math, and a job that uses math would be perfect for me.

### Graduate school and the discovery of data science

[09:55](https://www.youtube.com/watch?v=6flt_3yMNb0&t=595s) After my undergrad, I entered the University of Virginia as a Ph.D. student in the history of mathematics, which is certainly a talk for another time, not for today. That was a program in the math department. I took my third semester of linear algebra there, advanced linear algebra. But I fairly quickly realized that this program was really only setting me up for a career in academia, and that career path was increasingly unattractive to me, which is probably also a talk for another time. I started to understand that my math skills on their own probably weren't going to be of much value to anybody outside of teaching and instruction. Even then, you need more than just math skills.

[10:46](https://www.youtube.com/watch?v=6flt_3yMNb0&t=646s) But math skills at that time were really all that I had. I had done a little programming in high school. I taught myself PHP to make Lord of the Rings fan sites. Before that, I had done some TI-BASIC, which I don't think there's a NormConf talk on TI-BASIC, but there really should be next time around. I'm sure many of us cut our teeth on TI-BASIC on our graphing calculators.

[11:12](https://www.youtube.com/watch?v=6flt_3yMNb0&t=672s) I'd done a little programming in college, but I wasn't programming at all at this time as a grad student, and getting a job in software wasn't really an option for me. I was realizing I was somewhat skillless despite having a degree in math and being good at math. Nobody really is hiring for that, for the most part. I discovered at some point the discipline of operations research. It seemed like a great opportunity to merge interests in math, real-world problems, and computation.

[11:47](https://www.youtube.com/watch?v=6flt_3yMNb0&t=707s) I found myself as a Ph.D. student again at North Carolina State University, where I spent two and a half years. It was in this era, 2010 to 2012, that data science was really blowing up on Twitter. I was spending more time on Twitter than I should have instead of on my homework, seeing people like the early data science crowd, Hilary Mason, Drew Conway, talking about this thing called data science. It sounded really cool to me, a way to use math, much like I was interested in operations research, to use math and computation to solve these real problems. It seemed like a pretty obvious career path at the time.

[12:33](https://www.youtube.com/watch?v=6flt_3yMNb0&t=753s) I ended up losing my Ph.D. advisor and dropping out with a master's. But in the interim, I was able to start to orient myself toward learning machine learning on the side, as well as in my coursework. I was teaching myself R and Python in that era. It's also where I took my last two linear algebra classes: another numerical linear algebra class and then an applied linear algebra class.

### Algorithms research meets production engineering

[13:04](https://www.youtube.com/watch?v=6flt_3yMNb0&t=784s) Actually, one step back: in the middle of that time in grad school, I was able to talk my way into an internship at Kiva Systems, which is now Amazon Robotics, which James, the MC here, and I share in common. He worked there a few years after I did. I was in the algorithms research group, which was mostly one guy at the time. I thought I had really hit what was going to be the glory land for me, getting to do this more pure algorithms work, focus on thinking about these optimization problems, and work on optimizing warehouse robots. My boss there was a Ph.D. who studied vehicle routing problems at UCLA.

[13:59](https://www.youtube.com/watch?v=6flt_3yMNb0&t=839s) As a starry-eyed grad student who wasn't that interested in software, I was discouraged to find out he was spending a lot of his time on the lowly work of getting Java code ready for production instead of doing what I thought was the pure work of algorithms research. I committed myself that I was never going to fall down the route of just becoming a software developer. I was going to do math in my career. From there, I left grad school. I thought I really found the perfect job for me in 2015.

[14:29](https://www.youtube.com/watch?v=6flt_3yMNb0&t=869s) A friend asked me to come work with him on a DARPA project, building an open-source implementation of inference for Bayesian nonparametric models. It involved a lot of really interesting statistics and math, and a lot of things I knew nothing about that I had to go read papers, learn, and derive equations. It was really fun. Then that two- to three-year project died suddenly after some staff change at DARPA, and I was back on the job market again. After that, I had a realization that there's not this enormous market for algorithm implementers who get to do more of that pure work of understanding the algorithm and implementing it, if only because you implement an algorithm one time, and if you have a good implementation, you get to use it over and over again, as we all use scikit-learn and PyTorch and TensorFlow and whatever over again.

### Becoming a machine learning engineer

[15:31](https://www.youtube.com/watch?v=6flt_3yMNb0&t=931s) Sometimes we use Fortran implementations that were written forty years ago. After that, I shifted back toward more traditional data science roles. I decided if I couldn't be responsible for the underlying algorithms, I could at least work on the math modeling side. But even then, I learned that in many companies, especially smaller companies I've been a part of, the engineering barriers to making effective use of data science models were often momentous. The math modeling was one of the least important parts because there were so many barriers to getting things into production.

[16:10](https://www.youtube.com/watch?v=6flt_3yMNb0&t=970s) You had challenges like getting good data, political and organizational tensions, and these engineering challenges. At some point, I was so frustrated with the engineering deficits that I decided I was going to solve these engineering problems before going back and trying to solve what I thought were interesting data and math modeling problems. I decided, I guess, at this point that I'd become what we now call a machine learning engineer, because I wanted to be a data scientist who doesn't have to fight with Python dependency issues, who could instead spend all my time thinking about the nuances of support vector machine kernels and deep learning architectures. I'd be the change I wanted to see in my companies by doing the engineering required, what I saw as the dirty work, to allow the data scientists to do what I thought was the interesting work.

### Finding the joy of mathematics in software

[17:04](https://www.youtube.com/watch?v=6flt_3yMNb0&t=1024s) But at the same time, I've started to learn that there really is something quite enjoyable about writing great software and getting that software ready for production. If you're willing, it's something that's fun to be a part of. As a software developer, not doing mathy things necessarily, I still get to originate these ideas in my head and write them out with my fingertips. Unlike doing maybe just pure math work, you could see that scale to work for millions of people or more and provide value for a company and its customers. It's fun to do something useful. As much as I enjoy even the pure side of math and proof and various things, getting to see something that can be used and engaged with by others is very satisfying.

[18:00](https://www.youtube.com/watch?v=6flt_3yMNb0&t=1080s) I don't regret at all studying math. I'm actually really glad I did. In many ways I followed my passions, which I don't think is always great advice. I didn't really have a plan as I went into studying math, but it was just the route forward for me, and it's worked out in many ways. But as I think back on this quote, 'There's never been a better time to be a mathematician'— My distrust for the NSA is probably greater on that quote, as well as other things these days, than it was at the time. But I think that was a misleading quote. Not to disparage many mathematicians I know, but there's never been a better time to be competent in math, good at math. Being a mathematician on its own, I think, usually is a pretty poor career path for people. I tell most people today, when people come and ask me about this, I think math skills without programming skills in 2022 are going to be all but worthless, unless you are becoming an instructor. But even then, I think a lot of people in various teaching capacities are going to want those programming skills as well, as they might have opportunities to teach things like data science courses.

[19:33](https://www.youtube.com/watch?v=6flt_3yMNb0&t=1173s) I was overconfident and perhaps oversold the value of being good at math for most of my day-to-day work. These are three of the linear algebra texts I had over the years. I reference very few of the ideas that I ever learned in those things. But sometimes, when the need comes, it's great to have those little pieces of knowledge. At the same time, I've started to learn that software provides many of the same joys we can get in mathematics: problem solving, abstractions, worlds generated just by logic, reproducibility, really endless areas of study.

[20:17](https://www.youtube.com/watch?v=6flt_3yMNb0&t=1217s) I think this was probably obvious to a lot of people, but it wasn't as obvious to me. For me, the joy and beauty of software were often hidden behind the frustrations and challenges of things like pip's resolution, impossible exceptions. But I've learned to uncover that beauty and that joy of getting to create things with software, the way that in math you can create things with ideas. My career has been a crazy, unpredictable road, and I suspect it's going to continue to be that. I've spent a lot of time solving Python dependency issues and a lot less time than I thought thinking about support vector machine kernels.

[20:59](https://www.youtube.com/watch?v=6flt_3yMNb0&t=1259s) But it's turned out all right. After this talk, if other people have sympathized with some of these ideas, if people want to talk about this, I'd be happy to do that.

### Resources mentioned

Links to projects and reading discussed in the talk:

- [NormConf 2022 schedule and recordings](https://normconf.com/)
- [BusinessWeek: Math Will Rock Your World (2006)](https://www.bloomberg.com/news/articles/2006-01-22/math-will-rock-your-world)
- [Math Will Rock Your World: archived BusinessWeek article (PDF)](https://www.mat.uniroma3.it/scuola_orientamento/echi_stampa/archivio/2006/stampa_2006_gennaio-luglio/business-week-23-1-06.pdf)
