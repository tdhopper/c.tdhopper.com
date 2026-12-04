---
title: Right Code, Right Place, Right Time
slug: right-code
Thumbnail: /projects/rightcode.png
portfolio: true
date: 2019-01-29
description: Why companies building machine learning products under-invest in engineering and architecture.
tags: null
image: /images/code-review.png
youtube: "BvqLgeNVg0Y"
aliases: [/blog/right-code/]
---

Read the [edited transcript](#transcript) below, with a summary, chapter headings, timestamp links, and downloads.

I gave a talk at Pydata DC 2018 where I tried to articulate some reasons why companies building machine learning products under-invest in engineering and architecture.
I'm very interested in feedback, pointers to other resources on this topic, and a general discussion about how to make more effective ML products.

<iframe src="https://docs.google.com/presentation/d/e/2PACX-1vShM7kGP4WIWtr545IRMv2viQ_xpsn2ouAdYvo1yWuP5EmIWk3wYapKBWMjqua4bRwdeKHFHsz0qPSe/embed?start=false&loop=false&delayms=10000" frameborder="0" width="100%" height="400" allowfullscreen="true" mozallowfullscreen="true" webkitallowfullscreen="true"></iframe>

<small>[Open in Google Docs](https://docs.google.com/presentation/d/1CUfrWaET5cepR9KUXHMe9ChbenEaRAS-9KNyTxAb_HM/edit?usp=sharing)</small>

And the video:

{{< youtube BvqLgeNVg0Y >}}

## Transcript

**Recording length: 39:10.** [Watch on YouTube](https://www.youtube.com/watch?v=BvqLgeNVg0Y) · [Download edited transcript (text)](/transcripts/BvqLgeNVg0Y.txt) · [Download automatic captions (SRT)](/transcripts/BvqLgeNVg0Y.srt)

Generated with AssemblyAI and edited for readability, preserving examples and Q&A. Summaries and headings are editorial additions; brackets mark unclear passages. Timestamp links open the video. Automatic captions may contain recognition errors. Technical descriptions and advice reflect the time of the talk.

### At a glance

- Shipping machine learning requires dependency management, data access, packaging, deployment, monitoring, and security as well as modeling.
- Teams accumulate technical debt when data scientists must solve engineering problems without the authority, support, or resources to build maintainable systems.
- Effective ML products need sustained collaboration among data science, software engineering, and operations; hiring model specialists alone leaves much of the work uncovered.

### Sharing useful work online

[00:00](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=0s) I've never had four screens or two microphones, so this is new for me. I gave a talk at PyData Carolinas two years ago, I think. I can't remember the title; it's on YouTube. The substance of the talk was that data scientists, and really aspiring data scientists, should be more proactive in sharing things online. As I was getting into data science in 2010 and 2011, I was very inspired by seeing things that people in the early data science movement were sharing online.

[00:48](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=48s) I was like, oh, I'm doing similarly interesting things in grad school; just nobody knows about it. So I started to be more proactive about sharing things online. My number one technique for doing that is static websites that require no maintenance, so I do have a handful of them. Pythonplot.com—these are all linked from my website—is a tool I've made to show people how you can make simple exploratory plots in Python.

[01:20](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=80s) I did shouldigetaphd.com a number of years ago, probably five years ago. I interviewed six people in the tech and data science space, some with Ph.D.s and some without, about the questions I wish I'd wrestled with before dropping out of two Ph.D. Programs. Those are free; you can go read them, or buy the Kindle or EPUB version.

[01:53](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=113s) It's the only thing I've ever successfully monetized online, and I've made probably $50. Anyway, I try to do things that I know would be helpful to me and make them available to be helpful for others, which actually is a good introduction to this talk. Several caveats.

### The scope: machine learning in production

[02:18](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=138s) One is that I got moved into the fairness and AI track because of scheduling. I need to leave this afternoon; I was supposed to speak tomorrow. If you're here hoping for a fairness and AI talk, those will start after me, I guess. There's still time to leave.

[02:35](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=155s) Secondly, I'm going to deviate a little from my proposal. I think there's another talk going on about Airflow right now. If you want to talk more about the nitty-gritty of Airflow, it sounded like that was the place to be. I'm going to take this talk on a little more of a meta level as I reflect on some things I've wrestled with in my career and six years in data science. I'm going to see if I can make my laptop more visible because I'm taller than this podium.

[03:13](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=193s) That's good. I don't know if folks are familiar with Robert Chang, I think, from Twitter, who wrote a blog post a few years ago about Type A and Type B data science. Type A is more analysis work, and Type B is more like what people are starting to call machine learning engineering: putting machine learning models into production. I think the profession of data science is diverging to some degree; at least roles are diverging, although I think companies are failing to recognize that. All that to say, this is a talk about my experience in Type B data science: putting machine learning models into products running in production, and the challenges required to do that successfully. I think a lot of companies, particularly non-data scientists, underestimate those challenges, which is ultimately limiting them.

[04:27](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=267s) That's the angle I'm going to take on this. We'll discuss some practical things as well. This is my new favorite way to describe myself: I use the handle @tdhopper online, on Twitter, my website, and various places. I searched TD Hopper on Google Image Search the other day, which I'd never done before. Google Image Search recommends how you can make your topic more refined.

[05:01](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=301s) The first recommendation is data science. Second is Dirichlet processes. I have an open-source package on nonparametric Dirichlet processes for topic models, which you can find and hopefully not use. Not because I don't want you to use it, but because I just don't think you should. It's not that good. I'm an amateur photographer.

[05:25](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=325s) I took several of these pictures in the thumbnails. I have projects on GitHub. I have a blog post about parallelizing Python for the extremely lazy, which is why that says parallelizing.

### Expectations and the daily reality of data science

[05:46](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=346s) Anyway, this is me. I have diverse interests and things online, and I hope they're helpful to you. I work for a company called Cylance. We make antivirus software.

[06:02](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=362s) We're one of several next-generation antivirus software providers, doing model-based detection of malicious software. That brings me to what, in 2010 or 2011, I thought I might be doing as a data scientist. I was reading Elements of Statistical Learning and imagining that the hard part of data science would probably be choosing a kernel for my support vector machines. Six years into my career, I don't think I've ever actually used a support vector machine. My life is much less involved with the nitty-gritty of linear algebra and probability than I thought it would be.

[06:52](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=412s) And it's much more in the nitty-gritty of engineering challenges around data science. Here's what my wife thinks I do. I work from home, so she just sees me sitting around various places in the house with the laptop. I showed her this slide and she said, I quote, "His hands should be typing." So that was her only caveat.

[07:19](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=439s) CEOs of companies with machine learning products, or antivirus companies that use artificial intelligence in their advertising, love to rave about their data scientists and the magic things they do. They work wonders and turn terrible data into perfect predictions. If you're in a similar company, I imagine you've heard with horror how your data science team is described by your CEO or salespeople. I never hear my CEO raving about how great I am at fixing pip problems. My boss knows more about my day-to-day challenges, but we have these bigger visions of shipping machine learning models into production. When he asks for updates, it's: I spent the whole last week trying to get our dependencies and software versions aligned.

[08:41](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=521s) The moments where we're refining our models and getting them out the door are such a small part of the bigger project we're working on. Of course, I want people on Twitter and all of you to think I spend all my time on the cutting edge of deep learning research, figuring out model architectures, doing the most amazing things with deep learning. I think there's a lot of temptation for data scientists to feel like that's where they need to be. Certainly, there are lots of people doing big things with deep learning, but even if you're doing deep learning, it may be one of the easier parts of getting a deep learning model into a production system. I was turned down for a job a few years ago.

[09:45](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=585s) Another thing I've shared online is all the companies I've interviewed at and been turned down by, for roles in the last six years. I hope that's helpful to people. Sometimes I'm known as a data science luminary on Twitter, and especially if you're getting into the industry, it's easy to see people online and think they have all this great success. I've been very fortunate in my career and roles, but I still get turned down for jobs.

[10:27](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=627s) Anyway, I got turned down for a job at a venture-funded deep learning company. They had some well-known deep learning professors starting this company. They were hiring former Ph.D. Students with expertise in deep learning, and deep reinforcement learning in particular. I gave the pitch that I understand enough of the deep learning, but I also have what I think are strong engineering skills and the ability to connect those things to help get your products out the door. I was turned down and given the reason that I didn't know enough about deep learning and its nuances for the product, which I think, to the whole message of this talk, is a very shortsighted view.

[11:25](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=685s) If you want to be a company that has machine learning or deep learning models in production, and you're simply staffing up with people whose expertise is deep learning, you're missing the whole rest of the iceberg. I think icebergs are really cliché in business talks, which I think this is a little bit of, but that's the reality: there's so much that's hard to do from an engineering side that can't be taken for granted. What I actually do is read GitHub issues to try to figure out why I can't install certain pip dependencies for all kinds of projects. I spend a huge amount of time on problems like these, using open-source libraries and libraries we have internally. Obviously, it's not just pip problems, but these types of challenges. If you ask most practicing data scientists, unless they're in a company that's very mature or has really invested in these things...

### The engineering work behind a model

[12:42](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=762s) A lot of data scientists spend a huge amount of time solving mundane technical challenges. For example, how do I install Python dependencies for exploratory data analysis? Simply deciding how to manage Python dependencies in 2018 is a challenge. You can use Conda, pip, requirements.txt files, setuptools, or Pipenv.

[13:22](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=802s) There are all these different options out there. Even choosing is hard, and once you've chosen, getting things to work the way you need is hard. Filter and—this says extra, but should be extract—features from data snapshots on S3. Many times data scientists are hired into a company, and they say, oh, they have all this data, and then it's just disorganized chaos on S3. It's up to you to figure out how to get that data. Maybe you'll have to figure out how to spin up an AWS Spot Instance with enough RAM to load that data into pandas, and maybe you're left entirely on your own.

[14:08](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=848s) How do you get your instance, make sure it's secure, and install all your dependencies so you can run Python? Maybe you then have to jump through hoops to get Python 3 onto the AWS Linux AMI. All these different challenges.

[14:26](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=866s) Maybe you want to configure an EC2 instance and your VPN so you can access your Jupyter or JupyterLab server from your local computer. Jupyter runs in the browser. You're trying to run code on a remote machine that doesn't have a GUI. How do you get that locally? We've probably all done crazy port forwarding or SSH tunneling to make something like this work.

[15:01](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=901s) How do you translate your scikit-learn results into a form that can be reimplemented in production? Very often, data scientists come into companies using Python, or comparable things like R. The engineers working on the product use a completely different stack.

[15:24](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=924s) They're using Java or Scala, JVM-based tools, or Go. Then you have this disconnect: I'm producing these models in scikit-learn; how do I get them to run in my production system?

[15:37](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=937s) You do crazy things to extract your results out of scikit-learn and help your engineers reimplement those in the production model. How do I extract code from random scripts and notebooks and turn it into a Python package? Again, this isn't totally unique to Python, but using Python in a maintainable, shareable, clear way, where you don't just have folders full of scripts and notebooks that only you know how to run and understand, is hard. Instead, you want tools that are generalized and able to run on multiple systems, using Python in an idiomatic way, so that if you hire someone else who knows Python, they're able to understand and reuse it. We take for granted that's an important skill for a data scientist in 2018.

[16:54](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=1014s) Maybe you want shell scripts to bootstrap your EC2 machine and reproduce your analysis. Every time you spin up a machine big enough for the analysis, you don't want to remember some complex chain of apt-get install commands to get the dependencies. You recognize the need to standardize it and put it in a shell script. Maybe you then move Python environments into Docker containers to avoid frustrations with slightly different system configurations or missing compiled libraries. After that, you want to share Docker images with the rest of the team, using Docker in a valuable way rather than rebuilding images every time and defeating the purpose.

[17:56](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=1076s) I think many of us have tried to build a dashboard to monitor the performance of our model predictions in production. We've jumped through various hoops and adapted tools to make them work for our needs. A challenge that many face, and companies can easily leave unsolved, is: how do data scientists schedule tasks to run repeatedly, in a way that lets them deploy their own tasks and have insight into them? How do data scientists do whatever people do with Kubernetes? And worst of all, last but not least, how do we configure AWS permissions?

[18:48](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=1128s) Security is one of the most important aspects of computing today, and not just because I work for a security company. We hear about company after company having data breaches. Sometimes their S3 buckets were public: attackers write scrapers to find public buckets and see if there's valuable data. Many companies and data scientists use S3, Google Cloud, or similar tools to store data. They're trying to make it work in a distributed way, with access from different systems and people. Configuring that correctly is really hard. It probably shouldn't fall on data scientists, but how often does it? This talk comes out of trying to understand that lack of alignment: we talk about data scientists as researchers who understand machine learning, math, statistics, probability, science, and the scientific method.

[20:23](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=1223s) Yet, in my experience talking to data scientists day to day, very few actually spend all that much time working on problems around this expertise they probably have. Their day-to-day life is these more mundane engineering challenges. Does this resonate? Does anyone experience this in your own work? I'll take those nods as quiet amens.

### Explaining the work to company leadership

[21:06](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=1266s) I talk to a lot of people who face this same thing. I've spent time in my career trying to communicate this reality internally in companies, not in an attempt to get out of work, but to get company leadership to recognize that the challenges of data science, and ultimately of running machine learning models in production, are much harder than they would appear. The next few slides are something I've wrestled over probably more than any other talk, and I'm still not totally satisfied with it. I would love to continue this conversation with people who have insight.

[22:13](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=1333s) This is my attempt to understand why this is the situation we have. I gave this talk to some colleagues on Thursday, and afterwards a very helpful colleague said, so what are you hoping people will take away from this talk? That really wasn't clear. I've tried to clarify that. Assuming most of you are data scientists or aspiring data scientists, rather than vice presidents or the people this talk is directed to, my takeaway is twofold. One, I'd like to continue the discussion as to why we have these problems. Secondly, I want to give us all a better framework for articulating our challenges and getting companies to commit to solving them so we can do effective data science work.

### Problem solvers and Rube Goldberg systems

[23:20](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=1400s) Point one is that data scientists solve problems. For many of us, that's one of our greatest skills. Looking back on my career, I've been fortunate with great education and opportunities, but one of my main contributions is tenacity: I'll keep attacking a problem until I solve it. Many data scientists went to grad school, particularly Ph.D. Programs, and this helped them get through. They faced poor documentation, detached advisors, and limited support. They had to figure out how to solve problems and power through to get their research done. Many of us bring that mindset into our companies.

[24:23](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=1463s) Data scientists are technical: they use computers and programming to solve problems. Because they're problem solvers, senior leadership may be tempted to leave them to solve all their technical problems. Maybe that's truer in smaller companies than huge ones; I don't know. They're capable, so therefore they should do it. The risk is that sometimes we, or at least I, invent Rube Goldberg machines. They get the job done, and maybe they're cool to watch, but they're overly complicated, with components that need constant maintenance we shouldn't spend time on. They can be opaque, brittle, unmaintainable, idiosyncratic solutions.

[25:35](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=1535s) If you don't resonate with this, I'm happy for you.

### Engineering responsibilities without engineering support

[25:44](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=1544s) As I've already said, there's a temptation for VPs of engineering and others in similar leadership roles to leave their data scientists to solve their own problems, yet at the same time they don't want their data scientists being engineers. As data scientists solve problems, if their solutions start to sound like engineering solutions, they might get the brakes put on: oh no, you're not engineers; you shouldn't be building this whole architecture or engineering platform to solve your problem. We should leave that to the engineers. My wife is calling me. Yet they don't provide the engineering resources needed to solve the problems. The result is that data scientists are left solving problems under the radar, in a way that ends up being a very nearsighted solution from an engineering perspective. They're building technical debt.

[27:05](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=1625s) They're building problems that will come down the road because they're not allowed to—and maybe sometimes aren't even capable of, through no fault of their own—building the engineering solution their data science problem needs.

[27:22](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=1642s) We can end up with production models being shipped, yet they're a house built on sand. We have a model in production that, for all kinds of reasons, we're unable to retrain. Maybe we're unable to monitor it because we haven't built the monitoring tools. We're unable to redeploy because we had this massive manual deployment process that was seen as our data science work, because we couldn't build an engineering solution that would make deployments work better. This can be reflected in what I was describing about being turned down for that job: data science teams or groups are overrepresented by researchers and machine learning experts, and underrepresented, in terms of their needs, by people who can solve these engineering problems.

### Machine learning and technical debt

[28:33](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=1713s) Great data science, I believe, needs great engineering solutions. Companies can be tempted to think machine learning models just need some data, so we need to give our experts access to data and build a service that makes predictions. It's this very simple thing.

[29:00](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=1740s) They get the data, with no thought given to whether there are labels they can train models with. Then they just need something that makes predictions, without thinking about engineering challenges on the micro and macro levels. On the micro level, can you install your Python dependencies to do your analysis? On the macro level, think about architecture and larger-scale problems. If you haven't read this paper from Google, they published a paper a few years ago called Machine Learning: The High-Interest Credit Card of Technical Debt. It's freely available from Google's website.

[29:46](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=1786s) The first two sentences of the abstract summarize much of what I'm saying: machine learning offers a fantastically powerful toolkit for building complex systems quickly, but it's dangerous to think those quick wins come for free. The paper argues that machine learning can introduce all kinds of technical debt. In the worst case, you can have a production system making predictions that you can't touch or improve over time.

[30:30](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=1830s) They enumerate examples: hidden feedback loops from the effects of a previous model that prevent retraining; unstable data dependencies, so you can't reliably get the data you need; and fixed thresholds in dynamic systems, where hard-coded values don't adapt as situations change. It's a brief paper that doesn't outline all the solutions, but raises many concerns. My additional point is that often the solutions to these science-type problems are engineering solutions.

[31:29](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=1889s) We need better-engineered solutions that understand and can support the math and modeling problems.

### What DevOps promises—and where it fails

[31:47](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=1907s) Also in 2018—and this has been true for a long time, but has really become acknowledged over the last ten years, particularly as we've moved to cloud-based architectures—great engineering needs infrastructure and operations. That becomes a huge part of the engineering challenges today. Think about how much time you spend writing code versus configuring AWS and the like. You've probably heard the term DevOps. This has been a movement over the last ten years, and I think there are often misunderstandings of what that term means. It doesn't have a single definition, which is a challenge, or necessarily even a single history. Generally, it's regarded—and this is a quote from Atlassian's website, which I think is as good as any—as a set of practices that automates the processes between software development and IT teams so they can build, test, and release software faster and more reliably.

[32:59](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=1979s) The concept of DevOps focuses on building a culture of collaboration between teams that historically worked in silos. The promised benefits include increased trust, faster releases, solving critical issues quickly, and better management of unplanned work. The idea is for developers and operations to work together so software can be released faster, more things can be automated, and things are captured in code rather than just people's heads or documentation. Engineers can make smaller, more frequent updates. Deploys are automated, rather than depending on people knowing some complex manual process, and there's a security focus on infrastructure and operations. When that works well, you automate as much as possible, then focus on the product and the problem you're trying to solve instead of spinning your wheels on operational challenges.

[34:28](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=2068s) Yet the reality is that if you have a DevOps team, many times DevOps teams can hinder DevOps practice. Companies rename or name their operations team DevOps, but they're not actually doing DevOps. You still have these silos; you don't have these teams working together. DevOps can become a blocker to moving quickly: you make requests and they never get fulfilled, or they enter a queue and take weeks before the thing happens that you need. Then you have this situation where, on the road to success, there are no shortcuts.

[35:09](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=2109s) And yet you try to take a shortcut and you don't get success.

### Bringing data science, engineering, and operations together

[35:17](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=2117s) DevOps is this idea of developers and operations coming together. I think we need that mindset, principle, and philosophy in data science. Adding machine learning systems makes the whole picture more complicated and the problem harder. By allowing all those responsibilities to fall on data scientists, companies are often shooting themselves in the foot.

[36:00](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=2160s) This is a tweet from a couple of months ago. Pete Skomoroch was at LinkedIn in the heyday of LinkedIn data science and has been a leader in the data science community over the last ten years. He tweeted, as a rule of thumb, you can expect the transition of your enterprise company to machine learning to be about 100 times harder than your transition to mobile. He didn't go into great depth explaining this. I think he was thinking it through and planning a talk of his own. I think companies really miss this point, and I've tried to outline some ways in which that's happened.

[36:48](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=2208s) Maybe what we need is data sci DevOps, where data science and developers work together, developers and operations work together, and operations and data science work together. Instead of just two aspects—developers and operations—we need this integration across all these teams, which is a hard and expensive prospect for companies. Maybe people have already realized this: we see an emerging role of machine learning engineer, focused on these problems and supported by their companies in solving them. I suspect many data scientists in roles like mine are fulfilling a role that would be better called machine learning engineer.

[37:43](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=2263s) My perception is that companies think all these things are changing so fast: data science just appeared, but maybe it already needs to be divided in a way that makes more sense for the success of the company. At the end of the day, we need company leadership to stop thinking there's this magic unicorn role of data scientist who can fulfill all these tasks and execute them effectively.

[38:21](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=2301s) Great machine learning in products requires great engineering and great operations. Without that foundation, and without those groups working together through the lifecycle of a product, I think companies are going to fail to put machine learning models into production successfully.

[38:45](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=2325s) I think the session ends in four minutes. Is that right? If there are any quick questions, I can take those, but I don't want to hold you up from getting to later talks.

[39:02](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=2342s) All right, thank you all very much.

### Resources mentioned

Links to projects and reading discussed in the talk:

- [Google Research: Machine Learning, the High Interest Credit Card of Technical Debt](https://research.google/pubs/machine-learning-the-high-interest-credit-card-of-technical-debt/)
- [Atlassian: What is DevOps?](https://www.atlassian.com/devops)
- [Python Plotting for Exploratory Data Analysis](https://pythonplot.com/)
