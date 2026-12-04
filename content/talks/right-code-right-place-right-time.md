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

I gave this talk at PyData DC 2018 about why companies building machine learning products under-invest in engineering and architecture. I'm interested in feedback, related resources, and how we can make more effective ML products.

## At a glance

- Shipping machine learning requires dependency management, data access, packaging, deployment, monitoring, and security as well as modeling.
- Teams accumulate technical debt when data scientists must solve engineering problems without the authority, support, or resources to build maintainable systems.
- Effective ML products need sustained collaboration among data science, software engineering, and operations; hiring model specialists alone leaves much of the work uncovered.

<details>
<summary>Watch the talk (39:10) and browse the slides</summary>

{{< youtube BvqLgeNVg0Y >}}

<iframe src="https://docs.google.com/presentation/d/e/2PACX-1vShM7kGP4WIWtr545IRMv2viQ_xpsn2ouAdYvo1yWuP5EmIWk3wYapKBWMjqua4bRwdeKHFHsz0qPSe/embed?start=false&loop=false&delayms=10000" frameborder="0" width="100%" height="400" allowfullscreen="true" mozallowfullscreen="true" webkitallowfullscreen="true"></iframe>

<small>[Open in Google Docs](https://docs.google.com/presentation/d/1CUfrWaET5cepR9KUXHMe9ChbenEaRAS-9KNyTxAb_HM/edit?usp=sharing)</small>

</details>

## Sharing useful work online

[00:00](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=0s) I gave a talk at PyData Carolinas two years ago about why data scientists, and aspiring data scientists, should be more proactive in sharing things online. As I was getting into data science in 2010 and 2011, I was inspired by what people in the early data science movement were sharing.

I was doing similarly interesting things in grad school; nobody knew about them. So I started sharing more online. My favorite technique is static websites that require no maintenance. One is [Python Plotting for Exploratory Data Analysis](https://pythonplot.com/), which shows how to make simple exploratory plots in Python.

I also created shouldigetaphd.com, interviewing six people in tech and data science, some with Ph.D.s and some without, about questions I wish I'd wrestled with before dropping out of two Ph.D. programs. You can read those interviews for free or buy the Kindle or EPUB version.

It's the only thing I've successfully monetized online, and I've made probably $50. I try to make things I know would help me available to help others.

## The scope: machine learning in production

[02:35](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=155s) I'm reflecting on challenges I've wrestled with in six years of data science, rather than focusing on a particular tool such as Airflow.

Robert Chang, I think, from Twitter wrote about Type A and Type B data science. Type A is more analysis work; Type B is what people are starting to call machine learning engineering: putting models into production. The profession is diverging, or at least its roles are, although I think companies are failing to recognize that. My experience here is in Type B: putting machine learning into products running in production. Many companies, particularly non-data scientists, underestimate what's required to do that successfully.

I have an open-source package on nonparametric Dirichlet processes for topic models, although I wouldn't recommend using it. It's not that good. I'm also an amateur photographer.

I have projects on GitHub and a blog post about parallelizing Python for the extremely lazy. I hope these things are helpful to other people.

## Expectations and the daily reality of data science

[05:46](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=346s) I work for Cylance, which makes antivirus software.

We're one of several next-generation antivirus software providers, doing model-based detection of malicious software. That brings me to what, in 2010 or 2011, I thought I might be doing as a data scientist. I was reading Elements of Statistical Learning and imagining that the hard part of data science would probably be choosing a kernel for my support vector machines. Six years into my career, I don't think I've ever actually used a support vector machine. My life is much less involved with the nitty-gritty of linear algebra and probability than I thought it would be.

I work from home, so my wife sees me sitting in various places around the house with a laptop. When I illustrated what she thinks I do, her only caveat was, 'His hands should be typing.' My day-to-day work is much more about engineering challenges than I expected.

CEOs of companies with machine learning products, or antivirus companies that use artificial intelligence in their advertising, love to rave about their data scientists and the magic things they do. They work wonders and turn terrible data into perfect predictions. If you're in a similar company, I imagine you've heard with horror how your data science team is described by your CEO or salespeople. I never hear my CEO raving about how great I am at fixing pip problems. My boss knows more about my day-to-day challenges, but we have these bigger visions of shipping machine learning models into production. When he asks for updates, it's: I spent the whole last week trying to get our dependencies and software versions aligned.

The moments where we're refining our models and getting them out the door are such a small part of the bigger project we're working on. Of course, I want people on Twitter and all of you to think I spend all my time on the cutting edge of deep learning research, figuring out model architectures, doing the most amazing things with deep learning. I think there's a lot of temptation for data scientists to feel like that's where they need to be. Certainly, there are lots of people doing big things with deep learning, but even if you're doing deep learning, it may be one of the easier parts of getting a deep learning model into a production system. I was turned down for a job a few years ago.

Another thing I've shared online is all the companies I've interviewed at and been turned down by, for roles in the last six years. I hope that's helpful to people. Sometimes I'm known as a data science luminary on Twitter, and especially if you're getting into the industry, it's easy to see people online and think they have all this great success. I've been very fortunate in my career and roles, but I still get turned down for jobs.

Anyway, I got turned down for a job at a venture-funded deep learning company. They had some well-known deep learning professors starting this company. They were hiring former Ph.D. students with expertise in deep learning, and deep reinforcement learning in particular. I gave the pitch that I understand enough of the deep learning, but I also have what I think are strong engineering skills and the ability to connect those things to help get your products out the door. I was turned down and given the reason that I didn't know enough about deep learning and its nuances for the product, which I think, to the whole message of this talk, is a very shortsighted view.

If you want machine learning or deep learning models in production and staff up only with deep learning experts, you're missing the rest of the iceberg. That's a cliché in business talks, but there's so much difficult engineering that can't be taken for granted. I spend a huge amount of time reading GitHub issues to figure out why I can't install pip dependencies, both for open-source and internal libraries. It's not just pip problems, but many similar challenges. Most practicing data scientists recognize this, unless they're in a mature company that has invested heavily in solving them.

## The engineering work behind a model

[12:42](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=762s) A lot of data scientists spend a huge amount of time solving mundane technical challenges. For example, how do I install Python dependencies for exploratory data analysis? Simply deciding how to manage Python dependencies in 2018 is a challenge. You can use Conda, pip, requirements.txt files, setuptools, or Pipenv.

Even choosing among those options is hard, and getting the one you choose to work as needed is hard. How do you filter and extract features from data snapshots on S3? Companies hire data scientists and say they have all this data, but it's disorganized chaos on S3. You must figure out how to get it, perhaps by spinning up an AWS Spot Instance with enough RAM to load it into pandas. You may be left entirely on your own.

How do you get your instance, make sure it's secure, and install all your dependencies so you can run Python? Maybe you then have to jump through hoops to get Python 3 onto the AWS Linux AMI. All these different challenges.

Maybe you want to configure an EC2 instance and your VPN so you can access your Jupyter or JupyterLab server from your local computer. Jupyter runs in the browser. You're trying to run code on a remote machine that doesn't have a GUI. How do you get that locally? We've probably all done crazy port forwarding or SSH tunneling to make something like this work.

How do you translate your scikit-learn results into a form that can be reimplemented in production? Very often, data scientists come into companies using Python, or comparable things like R. The engineers working on the product use a completely different stack.

They're using Java or Scala, JVM-based tools, or Go. Then you have this disconnect: I'm producing these models in scikit-learn; how do I get them to run in my production system?

You do crazy things to extract your results out of scikit-learn and help your engineers reimplement those in the production model. How do I extract code from random scripts and notebooks and turn it into a Python package? Again, this isn't totally unique to Python, but using Python in a maintainable, shareable, clear way, where you don't just have folders full of scripts and notebooks that only you know how to run and understand, is hard. Instead, you want tools that are generalized and able to run on multiple systems, using Python in an idiomatic way, so that if you hire someone else who knows Python, they're able to understand and reuse it. We take for granted that's an important skill for a data scientist in 2018.

Maybe you want shell scripts to bootstrap your EC2 machine and reproduce your analysis. Every time you spin up a machine big enough for the analysis, you don't want to remember some complex chain of apt-get install commands to get the dependencies. You recognize the need to standardize it and put it in a shell script. Maybe you then move Python environments into Docker containers to avoid frustrations with slightly different system configurations or missing compiled libraries. After that, you want to share Docker images with the rest of the team, using Docker in a valuable way rather than rebuilding images every time and defeating the purpose.

I think many of us have tried to build a dashboard to monitor the performance of our model predictions in production. We've jumped through various hoops and adapted tools to make them work for our needs. A challenge that many face, and companies can easily leave unsolved, is: how do data scientists schedule tasks to run repeatedly, in a way that lets them deploy their own tasks and have insight into them? How do data scientists do whatever people do with Kubernetes? And worst of all, last but not least, how do we configure AWS permissions?

Security is one of the most important aspects of computing today, and not just because I work for a security company. We hear about company after company having data breaches. Sometimes their S3 buckets were public: attackers write scrapers to find public buckets and see if there's valuable data. Many companies and data scientists use S3, Google Cloud, or similar tools to store data. They're trying to make it work in a distributed way, with access from different systems and people. Configuring that correctly is really hard. It probably shouldn't fall on data scientists, but how often does it? This talk comes out of trying to understand that lack of alignment: we talk about data scientists as researchers who understand machine learning, math, statistics, probability, science, and the scientific method.

Yet in conversations with data scientists, I find very few spend much time working on the problems their expertise prepares them for. Their day-to-day lives are these more mundane engineering challenges.

## Explaining the work to company leadership

[21:06](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=1266s) I've tried to communicate this reality inside companies, not to get out of work, but to help leadership recognize that running machine learning in production is much harder than it appears. I'm still working out how best to articulate it and would like to continue the discussion.

My takeaway is twofold. I want us to keep discussing why we have these problems, and I want a better framework for articulating our challenges and getting companies to commit to solving them so we can do effective data science.

## Problem solvers and Rube Goldberg systems

[23:20](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=1400s) Point one is that data scientists solve problems. For many of us, that's one of our greatest skills. Looking back on my career, I've been fortunate with great education and opportunities, but one of my main contributions is tenacity: I'll keep attacking a problem until I solve it. Many data scientists went to grad school, particularly Ph.D. programs, and this helped them get through. They faced poor documentation, detached advisors, and limited support. They had to figure out how to solve problems and power through to get their research done. Many of us bring that mindset into our companies.

Data scientists are technical: they use computers and programming to solve problems. Because they're problem solvers, senior leadership may be tempted to leave them to solve all their technical problems. Maybe that's truer in smaller companies than huge ones; I don't know. They're capable, so therefore they should do it. The risk is that sometimes we, or at least I, invent Rube Goldberg machines. They get the job done, and maybe they're cool to watch, but they're overly complicated, with components that need constant maintenance we shouldn't spend time on. They can be opaque, brittle, unmaintainable, idiosyncratic solutions.

## Engineering responsibilities without engineering support

[25:44](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=1544s) As I've already said, there's a temptation for VPs of engineering and others in similar leadership roles to leave their data scientists to solve their own problems, yet at the same time they don't want their data scientists being engineers. As data scientists solve problems, if their solutions start to sound like engineering solutions, they might get the brakes put on: oh no, you're not engineers; you shouldn't be building this whole architecture or engineering platform to solve your problem. We should leave that to the engineers. Yet they don't provide the engineering resources needed to solve the problems. The result is that data scientists are left solving problems under the radar, in a way that ends up being a very nearsighted solution from an engineering perspective. They're building technical debt.

They're building problems that will come down the road because they're not allowed to—and maybe sometimes aren't even capable of, through no fault of their own—building the engineering solution their data science problem needs.

We can end up with production models being shipped, yet they're a house built on sand. We have a model in production that, for all kinds of reasons, we're unable to retrain. Maybe we're unable to monitor it because we haven't built the monitoring tools. We're unable to redeploy because we had this massive manual deployment process that was seen as our data science work, because we couldn't build an engineering solution that would make deployments work better. This can be reflected in what I was describing about being turned down for that job: data science teams or groups are overrepresented by researchers and machine learning experts, and underrepresented, in terms of their needs, by people who can solve these engineering problems.

## Machine learning and technical debt

[28:33](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=1713s) Great data science, I believe, needs great engineering solutions. Companies can be tempted to think machine learning models just need some data, so we need to give our experts access to data and build a service that makes predictions. It's this very simple thing.

They get the data, with no thought given to whether there are labels they can train models with. Then they just need something that makes predictions, without thinking about engineering challenges on the micro and macro levels. On the micro level, can you install your Python dependencies to do your analysis? On the macro level, think about architecture and larger-scale problems. If you haven't read this paper from Google, they published a paper a few years ago called Machine Learning: The High-Interest Credit Card of Technical Debt. It's freely available from Google's website.

The first two sentences of the abstract summarize much of what I'm saying: machine learning offers a fantastically powerful toolkit for building complex systems quickly, but it's dangerous to think those quick wins come for free. The paper argues that machine learning can introduce all kinds of technical debt. In the worst case, you can have a production system making predictions that you can't touch or improve over time.

They enumerate examples: hidden feedback loops from the effects of a previous model that prevent retraining; unstable data dependencies, so you can't reliably get the data you need; and fixed thresholds in dynamic systems, where hard-coded values don't adapt as situations change. It's a brief paper that doesn't outline all the solutions, but raises many concerns. My additional point is that often the solutions to these science-type problems are engineering solutions.

We need better-engineered solutions that understand and can support the math and modeling problems.

## What DevOps promises—and where it fails

[31:47](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=1907s) Also in 2018—and this has been true for a long time, but has really become acknowledged over the last ten years, particularly as we've moved to cloud-based architectures—great engineering needs infrastructure and operations. That becomes a huge part of the engineering challenges today. Think about how much time you spend writing code versus configuring AWS and the like. You've probably heard the term DevOps. This has been a movement over the last ten years, and I think there are often misunderstandings of what that term means. It doesn't have a single definition, which is a challenge, or necessarily even a single history. Generally, it's regarded—and this is a quote from Atlassian's website, which I think is as good as any—as a set of practices that automates the processes between software development and IT teams so they can build, test, and release software faster and more reliably.

The concept of DevOps focuses on building a culture of collaboration between teams that historically worked in silos. The promised benefits include increased trust, faster releases, solving critical issues quickly, and better management of unplanned work. The idea is for developers and operations to work together so software can be released faster, more things can be automated, and things are captured in code rather than just people's heads or documentation. Engineers can make smaller, more frequent updates. Deploys are automated, rather than depending on people knowing some complex manual process, and there's a security focus on infrastructure and operations. When that works well, you automate as much as possible, then focus on the product and the problem you're trying to solve instead of spinning your wheels on operational challenges.

Yet the reality is that if you have a DevOps team, many times DevOps teams can hinder DevOps practice. Companies rename or name their operations team DevOps, but they're not actually doing DevOps. You still have these silos; you don't have these teams working together. DevOps can become a blocker to moving quickly: you make requests and they never get fulfilled, or they enter a queue and take weeks before the thing happens that you need.

## Bringing data science, engineering, and operations together

[35:17](https://www.youtube.com/watch?v=BvqLgeNVg0Y&t=2117s) DevOps is this idea of developers and operations coming together. I think we need that mindset, principle, and philosophy in data science. Adding machine learning systems makes the whole picture more complicated and the problem harder. By allowing all those responsibilities to fall on data scientists, companies are often shooting themselves in the foot.

This is a tweet from a couple of months ago. Pete Skomoroch was at LinkedIn in the heyday of LinkedIn data science and has been a leader in the data science community over the last ten years. He tweeted, as a rule of thumb, you can expect the transition of your enterprise company to machine learning to be about 100 times harder than your transition to mobile. He didn't go into great depth explaining this. I think he was thinking it through and planning a talk of his own. I think companies really miss this point, and I've tried to outline some ways in which that's happened.

Maybe what we need is data sci DevOps, where data science and developers work together, developers and operations work together, and operations and data science work together. Instead of just two aspects—developers and operations—we need this integration across all these teams, which is a hard and expensive prospect for companies. Maybe people have already realized this: we see an emerging role of machine learning engineer, focused on these problems and supported by their companies in solving them. I suspect many data scientists in roles like mine are fulfilling a role that would be better called machine learning engineer.

My perception is that companies think all these things are changing so fast: data science just appeared, but maybe it already needs to be divided in a way that makes more sense for the success of the company. At the end of the day, we need company leadership to stop thinking there's this magic unicorn role of data scientist who can fulfill all these tasks and execute them effectively.

Great machine learning in products requires great engineering and great operations. Without that foundation, and without those groups working together through the lifecycle of a product, I think companies are going to fail to put machine learning models into production successfully.

## Resources

- [Google Research: Machine Learning, the High Interest Credit Card of Technical Debt](https://research.google/pubs/machine-learning-the-high-interest-credit-card-of-technical-debt/)
- [Atlassian: What is DevOps?](https://www.atlassian.com/devops)
- [Python Plotting for Exploratory Data Analysis](https://pythonplot.com/)
