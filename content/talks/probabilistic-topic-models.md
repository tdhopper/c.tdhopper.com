---
title: Understanding Probabilistic Topic Models By Simulation
slug: understanding-probabilistic-topic-models-by-simulation
aliases: [/blog/2016/Oct/25/understanding-probabilistic-topic-models-by-simulation/]
Thumbnail: projects/simulation.png
Portfolio: true
date: 2016-10-25
description: Presentation on understanding probabilistic topic models by simulating the generative model
tags:
 - python
 - math
image: preso.png
youtube: "Wy-XhT2sHgM"
---

Read the [edited transcript](#transcript-research-triangle-analysts) below, with a summary, chapter headings, timestamp links, and downloads.

Both recorded versions have transcripts: [Research Triangle Analysts](#transcript-research-triangle-analysts) and [PyData NYC 2015](#transcript-pydata-nyc-2015).

I gave a talk last week at Research Triangle Analysts on understanding probabilistic topic models (specificly LDA) by using Python for simulation. Here's the description:

> Latent Dirichlet Allocation and related topic models are often presented in the form of complicated equations and confusing diagrams. Tim Hopper presents LDA as a generative model through probabilistic simulation in simple Python. Simulation will help data scientists to understand the model assumptions and limitations and more effectively use black box LDA implementations.

You can watch the video on [Youtube](https://www.youtube.com/watch?v=Wy-XhT2sHgM&feature=youtu.be):

{{< youtube "Wy-XhT2sHgM" >}}

I gave a [shorter version of the talk at PyData NYC 2015](https://www.youtube.com/watch?v=_R66X_udxZQ).

{{< youtube "_R66X_udxZQ" >}}

## Transcript: Research Triangle Analysts

**Recording length: 1:10:09.** [Watch on YouTube](https://www.youtube.com/watch?v=Wy-XhT2sHgM) · [Download edited transcript (text)](/transcripts/Wy-XhT2sHgM.txt) · [Download automatic captions (SRT)](/transcripts/Wy-XhT2sHgM.srt)

Generated with AssemblyAI and edited for readability, preserving examples and Q&A. Summaries and headings are editorial additions; brackets mark unclear passages. Timestamp links open the video. Automatic captions may contain recognition errors. Technical descriptions and advice reflect the time of the talk.

### At a glance

- Use Python simulations to connect Gaussian mixture models, categorical data, and latent Dirichlet allocation without starting from equations or plate diagrams.
- Generate documents by sampling document-specific topic proportions and topic-specific word distributions, then understand inference as reversing that process.
- The examples expose LDA’s assumptions: word order is ignored, the topic count is supplied, and computational complexity limits richer models. The talk closes with practical reading and visualization resources.

### Introduction and the goal of the talk

[00:00](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=0s) **Moderator:** We'll talk about understanding probabilistic topic models by simulation, which is very useful in text analysis. Without further ado, I'll turn it over to Tim.

[00:11](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=11s) **Tim Hopper:** I am relieved to find out my skepticism is still healthy, so I'll continue to check in with Melinda on that. Every time I've given a talk, I've apologized for my absence at RTA meetings. I'm pretty sure the last time I was at one was the last time I talked, a year and a half ago, which I'm very embarrassed about. But I'm not going to apologize anymore, because it's obviously meaningless.

[00:41](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=41s) **Tim Hopper:** I really appreciate this group, and I'm glad it's around. I appreciate Melinda, the honorable board, John, Chris, and everyone who helps make this happen. I need to say to Brian Shepard, who's not here and asked whether there would be a video, that it's shameful you're not here, Brian. He's at his daughter's second-grade reading club or something, which is embarrassing. I work at Distil Networks. We block malicious web bots for large websites.

[01:31](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=91s) **Tim Hopper:** We filter out automated malicious traffic from incoming web requests. We have an office in Raleigh and in four other cities. We're currently hiring, not on our data science team, which is what I'm on, but on our data engineering team. If anyone has experience with Java development, HDFS, Impala, or streaming data— If you're interested in talking to me, I can get you in touch with those people. We have an HDFS cluster that grows by something like ten thousand records a second. It's big data, which is actually not sexy. It's terrible. But I'm looking for people to come.

[02:27](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=147s) **Tim Hopper:** It's not my team, but my job every day relies on that system working well. If anyone's interested, talk to me. We're in downtown Raleigh. We're also remote-friendly, but I think they're looking for someone who will be in downtown Raleigh for that position. We have a beautiful new office.

[02:43](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=163s) **Tim Hopper:** Somehow there's a delay between things I work on and how I end up presenting them here. In my previous job, I was developing a Python library for topic modeling. I'm not doing this now, and I left that job a year ago. I've been reminding myself about probabilistic topic models over the past few days. It's a really fun subject, and I hope it's interesting to you.

### What a topic model is

[03:21](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=201s) **Tim Hopper:** The slides are in an IPython notebook, and you can get the notebook at bit.ly/LDA-talk. Does anyone have no idea what probabilistic topic model means? It's totally fine if you don't. What is a topic model?

[03:48](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=228s) **Tim Hopper:** The idea of a topic model is to extract topics from textual data. It's not 'topic' in any technical sense necessarily. Given a bunch of documents, how do you know what topics they're about? You often see this with some sort of data dump, like Hillary Clinton's emails or WikiLeaks. People want to run it through an automated system and say, in summary, what topics are discussed here? Probabilistic topic models are an approach for doing that.

[04:25](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=265s) **Tim Hopper:** We're going to talk about a particular type of probabilistic topic model called latent Dirichlet allocation. It's an intimidating name, but don't let it scare you away.

### Why equations alone can obscure the model

[04:43](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=283s) **Tim Hopper:** Does anybody have a question about that general idea of a topic model? That's a very vague thing. Now we're going to talk about LDA, which takes a very specific interpretation of it. I just said not to be scared away by the name latent Dirichlet allocation. But the premise of this talk is that a lot of the resources out there are quite scary. They scared me for a long time, and I'm here to tell you they don't necessarily need to scare you.

[05:14](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=314s) **Tim Hopper:** If you look on Wikipedia, at least last year, it said LDA is a three-level hierarchical Bayesian model in which each item of a collection is modeled as a finite mixture over an underlying set of topics. Each topic is in turn modeled as a mixture over an underlying set of topic probabilities. If that was helpful to you can excuse yourself because you already understand. If you've done some Bayesian modeling, maybe 'three-level hierarchical Bayesian model' makes a little sense. But that's not very clear, and I doubt reading the Wikipedia article is going to clarify it a whole lot.

[06:03](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=363s) **Tim Hopper:** An alternative definition is this: w sub i, given z sub i and phi, is distributed according to a discrete distribution parameterized by phi. [Tim reads the mathematical notation on the slide.] If you're a statistician and used to reading statistical literature, maybe this is helpful and you can start to think about what's going on. We're describing a hierarchical statistical model. But what's definitely not clear is what this has to do with text documents, or how it even relates to them.

[06:46](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=406s) **Tim Hopper:** I don't think that's particularly helpful. It's not for me.

[06:52](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=412s) **Tim Hopper:** Even worse, I think, are plate models for Bayesian networks. A plate model is a means of summarizing a complex probability model. I took a graduate-level class at NC State in Bayesian networks, which is what this is. For better or worse, I still look at plate models and they mean nothing to me.

[07:26](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=446s) **Tim Hopper:** If they mean something to you, that's great. This is really not helpful to me either. You could look at the likelihood function for latent Dirichlet allocation. I'm not going to read that, for everyone's sake. Again, if you know something about statistical modeling, you could start to pick apart what that means.

[07:52](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=472s) **Tim Hopper:** In any case, you have to sit and think really hard about what that means. It's a pretty complex thing going on there. We've got products, sums, and integrals. Here are four different ways you could define latent Dirichlet allocation. I suspect most people in this room have technical backgrounds, but I doubt any of those definitions will be all that enlightening.

### A generative view of documents

[08:26](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=506s) **Tim Hopper:** The premise of this talk is to illustrate what's going on with latent Dirichlet allocation through Python code and working through an example. Something I haven't emphasized well enough in these slides: often, or arguably always, when you think about statistics from a Bayesian perspective, defining the mathematical model you're trying to fit describes how your data itself is generated. You've heard the term generative model. Instead of simply finding a means to an end for solving your problem, you're describing what your data looks like.

[09:29](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=569s) **Tim Hopper:** When we think of latent Dirichlet allocation, which you still don't really know the meaning of, instead of thinking of a way to take a bunch of documents and extract topics, we're going to ask: how do you generate documents according to a mathematical framework? Ignoring any real-world data for a moment, say we sat down and said, 'I want to use random number generators to construct documents.' How would we do that? It turns out that's what latent Dirichlet allocation is completely premised on.

[10:12](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=612s) **Tim Hopper:** When you solve the statistical problem, you're saying: given that I'm generating documents and I have some documents, what parameters are most likely to have generated them? You solve the model to find those parameters. Then you're saying, 'I think these documents were generated by this mathematical model using statistical sampling.' If that already makes you say, 'I know a lot about math and about English, or another language, and it seems unlikely that you could generate meaningful English sentences using math,' you're on your way to realizing there are serious limitations to looking at documents this way. That's really what we're trying to do, and it's a simplifying assumption we're making.

[11:21](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=681s) **Tim Hopper:** Keep that in mind as we go forward. We're about to get into the meat of this. Any questions at this point?

### Gaussian mixtures and iris measurements

[11:31](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=691s) **Tim Hopper:** Sorry about the labels on these graphs; they're probably hard to read from far away. This is a histogram of sepal length for two of the irises in Fisher's Iris data. Probably most people are familiar with that data. We're just plotting a histogram. A question we could ask is: given that we know this data comes from two different types of flowers, could we discriminate between them and divide it between the two classes, the two sources or kinds of flowers?

[12:13](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=733s) **Tim Hopper:** We're assuming we know this comes from two different types of flowers, which is an interesting assumption on its own, but let's start there. If we wanted to do this in an unsupervised way, without the labels, the most obvious thing would be to divide between what appear to be two modes of the graph. Maybe it has three modes, but there are two really obvious ones. I'm going to divide the histogram by those modes. We could slice it right like that.

[12:54](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=774s) **Tim Hopper:** If you've taken a data mining class, or probably even an introductory statistics class, you know this is something like linear discriminant analysis. It has the same abbreviation as latent Dirichlet allocation, even though they're completely unrelated, which has caused confusion. I'll take one step back before we think about that. Put linear discriminant analysis out of your head for a second. Imagine we separated these into two groups by eyeballing them and put a dividing line down the middle. You have this model for dividing your data between the two groups.

[13:56](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=836s) **Tim Hopper:** Can you then generate more samples that look like the data we have? With what we have so far, all you could do is put a random number on one side of the line or the other. There's no framework here for generating data. What I'm trying to illustrate is the distinction we often make between generative and discriminative models. Here we're not talking about a mathematical model of how data is generated; we're just discriminating between groups of data. But if we move forward to linear discriminant analysis, often we're going to assume each group is Gaussian-distributed and find the two Gaussian distributions that make the most sense for this data.

[14:58](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=898s) **Tim Hopper:** Here's what the real underlying data looks like, straight from Fisher's data. You could download it and make the same histogram yourself. Blue is one type of iris, and green is another. If you look at that and squint enough, you could imagine they're Gaussian distributions.

[15:23](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=923s) **Tim Hopper:** They don't look like perfect bell curves, but there's something like a normal distribution going on. We could define a mathematical model where we sample data from Gaussian distributions with different parameters, giving us these two groups. If we assume each is a Gaussian distribution, what parameters are most likely to have generated this data? In linear discriminant analysis, we're trying to answer that same question without knowing the two colors. Imagine we're back at the previous graph, and we think it's made up of a mixture of Gaussian distributions.

[16:16](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=976s) **Tim Hopper:** These are numbers generated from two different Gaussian, or normal, distributions. What are the most likely parameters for those distributions?

[16:29](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=989s) **Tim Hopper:** The reason I'm hammering on that is that it's the exact framework we're going to think about with latent Dirichlet allocation. I originally gave this talk at PyData in New York City. All the code, which is going to make up a lot of the following slides, is Python. It all makes sense to me; I look at Python every day.

[16:55](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1015s) **Tim Hopper:** If you have questions about things, feel free to ask, but most of it should be pretty readable. Let's see what it would look like to generate data from the model I'm describing. We're going to define mixture proportions. We're assuming the two groups are about the same size, so the proportions are fifty-fifty.

[17:24](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1044s) **Tim Hopper:** The means of our Gaussian distributions are going to be about five and about 6.6. I guessed from here, maybe about five, and here, about 6.6. Then I gave the two distributions standard deviations. I'm defining all these parameters for a model and saying they're going to generate data that looks similar to this. I have a hundred data points.

[17:53](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1073s) **Tim Hopper:** For each data point, I randomly choose one of the iris types: am I A or B, given a fifty-fifty split? Then I generate the sepal length using the mean and standard deviation of one normal distribution or the other. Which one I choose depends on the iris_type I generated in the first line. This says to generate a random normal variate and append it to a list.

[18:25](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1105s) **Tim Hopper:** If I do that, I generate random data that looks like this. If you remember the graph we just had, it looks something like that data, right? Any questions about how we came up with this?

### Sampling parameters and the Dirichlet distribution

[18:47](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1127s) **Tim Hopper:** So far we're manually specifying all the model parameters. To take that further, these are just numbers; we could get them from probability distributions. We could define distributions that generate all these numbers, just for fun. We're going to generate the mixture proportions from something called a Dirichlet distribution.

[19:23](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1163s) **Tim Hopper:** The name probably rings a bell, and I'll talk about it more in a second. We'll assume the means also come from a normal distribution: the means of a normal distribution from a normal distribution. We'll draw the standard deviations from a normal distribution too, because it's easy. A brief aside: what is a Dirichlet distribution? It's a continuous distribution over unit vectors.

[19:48](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1188s) **Tim Hopper:** The Dirichlet distribution is a probability distribution, and a sample drawn from it can itself be considered a probability distribution. That's a little confusing: a distribution where a sample is itself a probability distribution. In our example, a sample from the Dirichlet distribution determines the relative number of data points that go into each group.

[20:17](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1217s) **Tim Hopper:** By sampling from unit vectors, we mean that if we draw a sample, its elements add up to one. In this case, we have just two elements. A Dirichlet sample generates a weight saying how likely our coin is to be heads or tails. We're talking about a two-dimensional Dirichlet distribution. You could also think about it in three dimensions and draw ten random samples from it.

[20:48](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1248s) **Tim Hopper:** If you add the numbers across each sample, they add up to one. You could consider each sample a probability distribution, like a three-sided die where the numbers give the likelihood of landing on each side. If this is the first time you've heard that and it's confusing, hopefully it's a helpful start. I think you'll be able to follow the talk without understanding it. We're thinking about our model in a slightly more Bayesian fashion. We want to generate data that looks like the Iris data.

[21:41](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1301s) **Tim Hopper:** We're going to randomly choose our mixture proportion from a Dirichlet distribution. We'll randomly choose the mean and standard deviation, and then sample a hundred data points. We sample exactly the same way as before, except we're using randomly generated parameters instead of fixed ones. If we run that, we get data that looks like this.

[22:04](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1324s) **Tim Hopper:** It might be shifted or skewed a little differently from our earlier data, but it looks somewhat similar to the original data. This is data we randomly simulated using Python. The code here is just making the plot, so you can ignore it. We randomly generated this data.

[22:29](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1349s) **Tim Hopper:** If we ran all the same code again, we'd get different-looking data. Here's the same code run a second time, and we get completely different-looking data. But we see again these two Gaussian distributions.

### Inference reverses the generative process

[22:49](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1369s) **Tim Hopper:** All we're doing right now is randomly generating data. You may be wondering how this connects to machine learning or Bayesian modeling. This is a big idea in the talk: here we're thinking about generating data forward. Instead, we could start from our data, work backward, and ask what parameters are most likely to have generated this data.

[23:42](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1422s) **Tim Hopper:** We could go back to the Iris histogram with two modes, without knowing which group each point is in, and assume it came from two normal distributions. What parameters are most likely to have generated it? 'Most likely' could mean different things. Maximum likelihood estimation, for example, is one way of defining it. In a Bayesian context, we start with what we call our prior distribution and say we have some idea of what those parameters must have looked like.

[24:35](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1475s) **Tim Hopper:** We start with that, feed in the data, and get a Bayesian estimate. Instead of a single value, as in maximum likelihood estimation, we get a distribution. Those details are important, but a little beside the point here. The idea is to have data, define the process we think generated it, and work backward to find the parameters that made it happen. In this example, given data without cluster assignments and in no particular order, first we specify which cluster we think each point most likely comes from. Then, for each of our two clusters, what mean and standard deviation define that cluster?

[25:28](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1528s) **Tim Hopper:** Related to that, what are the mixture proportions, or relative sizes of the two clusters? Instead of working forward to generate data, we're working backward to find parameters given the data. Yes?

[25:55](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1555s) **Tim Hopper:** Yeah.

### Questions: inference and overlapping clusters

[25:56](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1556s) **Audience member:** When you say find the parameters of each cluster, you talked about a Bayesian approach. Is it repeated simulation to find the optimal set of parameters, or is there an algorithmic way to determine the parameters?

[26:12](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1572s) **Tim Hopper:** That's a very good question. When we talk about finding the parameters, do you run an algorithm to find them, or is there an optimal way to find them?

[26:25](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1585s) **Tim Hopper:** The answer depends on how specifically you define the problem. One possibility is to take the likelihood function—we talked about the likelihood for latent Dirichlet allocation earlier—and frame this completely as an optimization problem. You solve it and get a maximum likelihood or MAP estimate, an MLE or MAP estimate.

[27:05](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1625s) **Tim Hopper:** In a Bayesian context, instead of trying to find fixed parameter values, or point estimates, you often describe them as probability distributions, as we did in sampling. You find the most likely probability distributions, which helps capture uncertainty from noise or other things. You can also frame that as an optimization problem. My background is in operations research, though.

[27:47](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1667s) **Tim Hopper:** I'm pleased to find out everything is actually just an optimization problem. Another possibility is MCMC, Markov chain Monte Carlo, which is arguably also sort of an optimization thing. Essentially, you figure out a way to draw samples from the probability distributions you're modeling. You run it for a long time, and it's painfully slow and spits out random numbers. You interpret those numbers as the distributions describing the parameters of your model. Does that help?

[28:30](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1710s) **Tim Hopper:** If you want to apply this, you need to understand those things at a deeper level. In this talk, I'm not hoping to tell you how to solve latent Dirichlet allocation and actually find topics in a model. I'm hoping to communicate how the model works, which is a big step. It'll help you as you try to solve it and interpret solutions. If you want to do what I just described in Python, there's a library called PyMC3. There's a notebook called Gaussian Mixture Models in PyMC3 that tells you exactly how to fit a Gaussian mixture model, which is what we're describing, to data.

[29:24](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1764s) **Tim Hopper:** This data looks a little like ours. It's going to run all these Markov chains, which give you a bunch of random numbers. It turns out you can interpret those numbers as describing the parameters of your model. It's quite magical and fun if you have the patience to let it run.

[29:40](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1780s) **Tim Hopper:** Anyone who has spent time doing that knows what I mean, I'm sure. Unfortunately, I navigated out of my slides, which is bad news.

[29:57](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1797s) **Tim Hopper:** Oh, good. I also have an IPython notebook.

[30:03](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1803s) **Tim Hopper:** Just one second, and I'll field that question. If you're interested in math, which is my favorite, I have an IPython notebook about deriving the math to do this. To give you an idea of what you're missing out on, you get things like this. My contribution is that I do the math and then write it all out in Python, so you can work through both. I think it's quite a blast.

[30:40](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1840s) **Tim Hopper:** Melinda also thinks so, I bet. A question?

[30:55](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1855s) **Tim Hopper:** The question was: what if your Gaussians overlap? The short answer is you don't have enough data. In that case, you need other dimensions to your problem, or something to figure out how to discriminate.

[31:22](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1882s) **Tim Hopper:** It's not magic, right? If there's no way to tell things apart, doing a lot of fancy math isn't going to let you tell them apart. Does that—

[31:36](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1896s) **Audience member (Melinda):** Rule of thumb: they need to be—sorry, I'm totally interrupting—at least one standard deviation apart, right?

[31:44](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1904s) **Audience member (Melinda):** You need about one standard deviation to separate them.

[31:47](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1907s) **Audience member:** I'm just saying that the first step there, finding the cluster for each group, might not be necessary to find the parameters.

[31:53](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1913s) **Tim Hopper:** For the recording, the question is: if you can't tell your groups apart, can you still find the parameters? One way to think about it is that if you can't discriminate, there may be infinitely many possible ways to discriminate. I don't know exactly what happens if you try to fit something like that with MCMC. Typically, mathematically, if you have an optimization problem with infinitely many possible solutions, it's never going to converge on your solution, or various things could go wrong like that.

[32:27](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1947s) **Tim Hopper:** The reality is, a one-dimensional Gaussian discriminant analysis is only interesting in textbooks. If anyone has a counterexample, I'd be curious. When you start to define models with much more complex data, that's where it gets interesting. I don't know how all of this necessarily happens, but often, if you define models for this kind of thing, you end up with ill-conditioned matrices and numerical instability as you try to solve them. All kinds of disastrous things can go wrong if you have an ill-defined model like that.

### From Gaussian data to categorical data

[33:14](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1994s) **Tim Hopper:** To get Melinda's comment on the recording: she said a rule of thumb is that you want your groups in a Gaussian distribution to be a standard deviation apart before fitting them. That's not related to this slide, but I just thought of it. I say there's nothing inherently special about the normal distribution, which is supposed to make everyone with statistics training laugh, because we know there's everything special about it. Maybe the most special of distributions. But as we were generating data in Python, we were sampling from a normal distribution. It's clear we could throw in any distribution we want.

[34:06](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2046s) **Tim Hopper:** We can define our mixture proportion again, then cluster distributions: numbers that happen to sum to one. For every data point, we randomly choose its cluster. Instead of drawing from a normal distribution, we choose between snake, panda, and bar chart. Anyone knowledgeable about Python knows this is Python 3, because we have beautiful Unicode right there with no errors. If we're in cluster one, there's a 30% chance of snake, 30% chance of panda, and 30% chance of bar chart. [Percentages as stated.]

[35:00](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2100s) **Tim Hopper:** In cluster two, there's a 20% chance of snake, an 80% chance of panda, and no chance of bar chart. We can generate data like that; no one is stopping us. Then we get two groups we can't plot in the same way, but we have a bunch of snakes, pandas, and bar charts.

[35:19](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2119s) **Tim Hopper:** The top group has those; the bottom is the same except there are no bar charts. One is roughly twice as big as the other, give or take a little. We can describe how we generate data any way we want. This is the great promise of Bayesian statistics: if you can describe how you get your data, you can fit a beautiful statistical model to it. The real-world question is whether you can actually fit the model to your data. Often the answer is not for just anything you can describe, but people like to make that claim anyway. We can extend this again. It's hypothetical at the moment, but we'll see how it leads toward our mathematical description of generating documents.

[36:17](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2177s) **Tim Hopper:** Instead of defining mixture proportions and cluster distributions, we can sample our mixture proportions—whether you're in group one or group two—from a Dirichlet distribution. For each group, a cluster distribution defines how likely you are to have snake, panda, or bar chart. We can randomly generate those, then randomly select each of our hundred data points. We don't know what we'll get, but the output looks a little like what we had before. All of this is randomly sampled.

[36:58](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2218s) **Tim Hopper:** You could consider all of this a complex probability distribution, with cluster one and cluster two as a random sample from it. Instead of normal random variates, we have these crazy discrete things described by Unicode.

### Generating documents with a single topic

[37:15](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2235s) **Tim Hopper:** Why do we do that? We're moving closer to describing the creation of documents. As we generated a data point, we randomly chose its group and then chose which word or emoji to generate. What if we stepped it up a little? We have a vocabulary again, and a boring vocabulary to play nicely with Matplotlib. What if we also had two different topics, one called sunshine and one called clouds, or 'sunny' and 'cloud' here?

[38:01](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2281s) **Tim Hopper:** What if the way our words are distributed within the topics is defined by a probability distribution? In the sunny topic, there's a 10% chance of snake, a 30% chance of panda, and a 60% chance of bar chart. Sunny days and bar charts go together. In the cloud topic, there's an 80% chance of snake, a 10% chance of panda, and a 10% chance of bar chart. Down here we're saying there's a 30% chance of a sunny topic and a 70% chance of a cloudy topic.

[38:44](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2324s) **Tim Hopper:** That's a lot to keep track of in your head. Sorry I keep whacking the mic, John. Here we're saying cloudy is 70% and sunny is 30%. Within the cloudy topic, snake is the most likely word. Within sunny, bar chart is the most likely word. We can generate documents based on these parameters.

[39:18](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2358s) **Tim Hopper:** We're assuming we know we have ten documents. As I generate each document, I'll randomly choose its topic and then randomly choose words from that topic. I want to generate document one. I randomly choose its topic from this discrete distribution. There's a 30% chance I get sunny.

[39:41](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2381s) **Tim Hopper:** In this case, I'll randomly choose the document's length from a Poisson distribution. That's fine; you could generate its length however you want. Then I'll generate all the words or emoji in the document from the word distribution corresponding to its topic. Remember, the sunny topic is most likely to be about bar charts.

[40:06](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2406s) **Tim Hopper:** This document about the sunny topic is mostly bar charts. Another sunny document is mostly bar charts. A cloudy document is mostly snakes. Again, cloudy about snakes, cloudy about snakes. Then we're back to a sunny document about bar charts again.

[40:25](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2425s) **Tim Hopper:** Then clouds, about snakes. This is the kind of thing that, when I learned to program my TI-83 calculator in seventh grade, I would have made all day long and thought was the coolest thing. But in reality, it's completely useless, right? Other than making a cool picture, this doesn't help anyone. You don't want to show your boss and say, 'I understand all the documents in our data now.'

[40:56](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2456s) **Tim Hopper:** 'I can randomly generate meaningless documents.' Also, why am I saying documents? You can look here and see emoji, but you could think of these as words.

[41:14](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2474s) **Tim Hopper:** You could make the vocabulary way bigger than three, really large. You could even empirically construct topics by loading a bunch of documents, counting the words, and using those relative or empirical distributions here. You could generate a bunch of words and call it a document.

[41:37](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2497s) **Tim Hopper:** There's one glaring issue, maybe multiple, with calling these documents. Any thoughts? This is the class-participation part. What? There's no punctuation.

[41:50](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2510s) **Tim Hopper:** There's no punctuation. What?

[41:56](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2516s) **Tim Hopper:** There's also only one topic per document. There are at least three glaring issues. The third is that word order is completely arbitrary here. You can see that from the fact that I actually sorted these.

[42:14](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2534s) **Tim Hopper:** This isn't the order they were generated in. I sorted them, but in the way I'm talking about this, word order doesn't matter. Keep that in mind for a second. I thought that was the next slide, but it's coming up in a moment. The other things mentioned, punctuation and one topic per document, are also relevant.

[42:38](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2558s) **Tim Hopper:** Thinking back to our Bayesian model and earlier example, we could try to reverse this process. We've defined a way to generate documents. We could start with a collection of documents, find the topic of each document, and find the distribution over topics. What's the likelihood that a given document is about a given topic? Then, within that topic, how are the words distributed?

[43:07](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2587s) **Tim Hopper:** If your topic is sunshine, how likely is it that you're talking about bar charts? In our heads, maybe we could imagine some mathematical means of starting with documents, thinking about the model, and finding its parameters. These are all our model's parameters. We could try to figure out what they are.

### Limitations and the bag-of-words assumption

[43:36](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2616s) **Tim Hopper:** We're not going to do that, but it turns out you could if you wanted. There are several obvious limitations in thinking about real-world data here. One is a single topic per document. That's a huge limitation if you know much about how documents get written in English, or in any situation. Another implicit assumption I just mentioned is that word order is irrelevant.

[44:08](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2648s) **Tim Hopper:** This is called the bag-of-words assumption. A third thing we didn't talk about is that we're assuming we know the number of topics we're dealing with. We'll move forward and try to deal with the first issue. The other two are implicit in latent Dirichlet allocation. They're massive simplifying assumptions about language that you have to deal with in basic LDA. I put in a slide to try to make that hit home.

[44:52](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2692s) **Tim Hopper:** Again, I gave this at the PyData conference, but for those who don't know, in Python you can type import this. It's an Easter egg that prints something called the Zen of Python. I've concatenated it all together here and stripped out the punctuation. It says, 'Beautiful is better than ugly. Explicit is better than implicit. Simple is better than complex. Complex is better than complicated,' and so on. Without punctuation, it's already a little weird. You could probably go back in and figure out the punctuation here.

[45:33](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2733s) **Tim Hopper:** But with the bag-of-words assumption, the Zen of Python is: 'A, although, although, although, ambiguity, and, are, aren't, at, bad, be, be, be, beats, beautiful.' If someone memorizes that, maybe Chris will let you recite the Zen of Python in alphabetical order at PyData next year. I want you to look at it and say, 'That's absurd. You can't think about the English language and say word order doesn't matter.'

[46:06](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2766s) **Tim Hopper:** That's a huge lie, because people do it all the time in text analysis. Looking at latent Dirichlet allocation through this framework helps you see those limitations. Hopefully this is the healthy skepticism Melinda said I have. LDA has been touted as an impressive, complex Bayesian model developed by machine learning and Bayesian-modeling hotshots: David Blei, I think Michael Jordan, and some of these big names when they were at Berkeley or Columbia or wherever. It's so impressive, the math is extremely complex, computing it is difficult, and all that.

[47:12](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2832s) **Tim Hopper:** But underneath, it's making this really stupid assumption about how language actually works. To be fair, if you've ever tried text analysis, you've also made really stupid assumptions about language, because text, and language in particular, is complex. The comment was that you could be less stupid by considering more complex ways to model things. With Bayesian models, you could often be less stupid if you have exponentially more time to wait. Very quickly, you get to where, if you have a billion years, you could maybe fit your model to a hundred documents.

[48:07](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2887s) **Tim Hopper:** The reality of that goes out the window pretty quickly with many solution methods. Even then, nothing is perfect, because at some level language itself isn't perfect. All right, we're going to take one more step up.

### LDA: mixing topics within a document

[48:32](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2912s) **Tim Hopper:** I'm going to jump ahead. I don't like when speakers do this, but I'm going to. We'll change one thing from the previous model: instead of assuming each document is about a single topic, we'll generate each document as a combination of multiple topics. This Python code describes generating documents one word at a time.

[49:08](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2948s) **Tim Hopper:** To generate a word, we say, 'Python, I want a word.' It says, 'I'm going to flip a coin to decide which document you're in. Then I'll flip a coin specific to that document to decide the topic. Then I'll flip a coin specific to that topic to decide the word.' What I just described, and what we have here in Python, is a generative model called latent Dirichlet allocation.

[49:43](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2983s) **Tim Hopper:** I'm assuming I have ten documents. It's a hard-coded parameter. Something I didn't just mention is that I'll randomly select the document's length, the number of words in it, from a Poisson distribution.

[50:01](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3001s) **Tim Hopper:** You can do that or not. In reality, when you're fitting these models, you know how long your documents are, I hope.

[50:13](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3013s) **Tim Hopper:** I'll choose how long the document is, then a probability distribution called mixture proportion that determines how likely I am to be in one of two topics. I know I have two topics. Now I want to generate all the words in this document. I'll randomly choose one of the topics based on that mixture proportion.

[50:51](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3051s) **Tim Hopper:** I should have clarified this at the start. This mixture proportion is inside the for loop corresponding to this document, so it's specific to this document. The way my two topics are distributed within a document is specific to that document itself. If you think of sunny and cloudy topics, maybe the distribution in this document is 10% sunny and 90% cloudy.

[51:25](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3085s) **Tim Hopper:** In another document, it might be fifty-fifty. I'll generate words given that document-specific proportion.

[51:35](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3095s) **Tim Hopper:** Once I decide on the topic for a word, I'll randomly choose the word from the vocabulary using the word distribution. Here the word distribution is specific to the topic. I think I might have accidentally deleted a slide that set some of this up. Sorry about that, but we'll roll with it. We chose the topic specific to the document, and that topic has an associated distribution of words.

[52:14](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3134s) **Tim Hopper:** That tells us how likely snake, panda, or bar chart is within that topic. Actually, I'm recycling the distributions from the previous example; that's where they came from. I randomly choose the word from that and insert it into my document.

[52:33](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3153s) **Tim Hopper:** That was a confusing explanation and some Python code, but I think it becomes helpful when you see the output. What did I do? I generated ten documents. Each is composed of words generated from one of two topics. The vocabulary is shared between the topics. What differs is the relative frequency of the words within each topic.

[53:02](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3182s) **Tim Hopper:** Sunny and cloudy are both about pandas, snakes, and bar charts. Sunny is more likely to be about bar charts; cloudy is more likely to be about snakes. Document one is mostly from topic sunny. It's a lot of bar-chart talk. Document two is all from topic sunny.

[53:23](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3203s) **Tim Hopper:** Document three is mostly from topic sunny. Down to document six, it's mostly from topic cloudy, which is mostly snakes. Again, I sorted these so the characters occur together, because it's easier to see their frequencies. I also divided the words according to which of the two topics they came from.

[53:54](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3234s) **Tim Hopper:** I used emoji instead of words and a very limited vocabulary: three emoji, or three words. That's to illustrate a point. This is exactly the kind of process latent Dirichlet allocation assumes generated your document. It assumes order is completely irrelevant. The way you order an example like this doesn't matter. LDA knows nothing about the order of your words.

### Shared vocabulary and the inference problem

[54:36](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3276s) **Tim Hopper:** Hopefully that's hitting home. But there's a slightly subtle thing going on that's very interesting. Going back, I said the vocabulary is shared between the two topics. Both topics are about snakes, pandas, and bar charts.

[55:04](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3304s) **Tim Hopper:** If you fit latent Dirichlet allocation to your documents, in theory it can start to detect that the same word, spelled the same way, might be used in different senses. In concrete terms, when you run it, it assigns a topic to every word. It's saying, 'Here are your documents, and here are the topics I think each word is in.' If you use the same word multiple times, it might get assigned to different topics. I've emphasized the simplicity of the model in ignoring word order, but it does have these nuances: it can potentially detect that a word is used in multiple ways.

[56:06](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3366s) **Tim Hopper:** This is an extreme example, but it's a little funny. Hopefully people know there's a grammatically correct sentence: 'Buffalo buffalo Buffalo buffalo buffalo buffalo Buffalo buffalo.' This sentence diagram is from the Wikipedia page; you can look it up and see what it means. I use it because it's one word repeated over and over. Latent Dirichlet allocation would probably fail miserably in this particular example, but it does have the power to detect nuances in how words get used in different ways.

[56:45](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3405s) **Tim Hopper:** Again, we just described generating documents using a random probability model where we fixed parameters or drew them from random distributions. When we do the whole latent Dirichlet allocation process, we'll take a collection of documents. You can think of it as a ragged array of word counts: document one uses 'and' a thousand times, 'the' five hundred times, whatever the words are.

[57:28](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3448s) **Tim Hopper:** We know how long the documents are, exactly which words are in them, and exactly how many documents we have. Those aren't uncertain things; they're known. For each word in each document, we want to find the topic that word came from.

[57:45](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3465s) **Tim Hopper:** We have some number of topics, and we want to assign each word the topic it came from.

[57:55](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3475s) **Tim Hopper:** We also want to know, for each document, how the topics are distributed within it. Given this document, or this Hillary Clinton email, how likely is it to be about weekend plans versus a situation in another country, or something like that?

[58:24](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3504s) **Tim Hopper:** Finally, for a given topic, how are the words distributed within it? These are all things we defined as we generated our documents. Instead, we want to start with documents and find the numbers that characterize those probability distributions. The question is: when you say terms, is that a set of words? Yes, the distribution of terms is the distribution of the vocabulary.

[58:57](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3537s) **Tim Hopper:** Given your topic, it's like a large categorical distribution over your vocabulary. Which word are you likely to generate?

### Solvers, limitations, and resources

[59:12](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3552s) **Tim Hopper:** That's the grand and exciting conclusion of this talk, plus or minus a few more slides. If you want to do this, you need something completely different from what I've described, apart from briefly earlier: very complex mathematical computations. This is the blessing and curse of Bayesian-type models. They can be easy to describe but very complex to solve.

[59:52](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3592s) **Tim Hopper:** You might have heard of MCMC; I know some of you are well acquainted with it. For example, Gibbs sampling or other types of samplers, like the Metropolis sampler. There's also variational inference, which uses approximation-based algorithms. You turn this into an optimization problem and solve a simpler version of that problem.

[1:00:21](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3621s) **Tim Hopper:** There are other things you could do, which I'm happy to talk about if you have more questions. In this model, we've eliminated the concern that there's a single topic per document. As we've already mentioned, there are other limitations. An important one: word order is irrelevant.

[1:00:49](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3649s) **Tim Hopper:** We're considering the bag-of-words model. Hannah Wallach, a well-known machine learning researcher, did her dissertation on this topic, I think—no pun intended—or at least some of her significant contributions. As far as I know, her ideas for dealing with word order haven't been implemented in good solvers, which is too bad. We're also assuming we know the number of topics.

[1:01:21](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3681s) **Tim Hopper:** I haven't hammered on that enough. You have a whole bunch of documents, maybe thousands, and you go to solve this with a computer program. At the command prompt it says, 'How many topics do you have?' You're going to say, 'I have no idea. I want you to tell me. That's the whole point of using this.' But in latent Dirichlet allocation, you have to specify the number of topics. As with K-means, maybe you solve it with multiple numbers and somehow decide which is the best fit.

[1:01:51](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3711s) **Tim Hopper:** You can also use hierarchical Dirichlet process models. This is what I was working on in my last job. The math and computational complexity explode as soon as you do this, but it essentially allows you to make the number of topics a parameter of the model too, using these infinite-dimensional prior distributions. It's very interesting.

[1:02:18](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3738s) **Tim Hopper:** I have a Python-based implementation of a Gibbs sampler for this. If you're extremely patient, you could actually do that, and I'd be happy to talk about it. Those are both real limitations, and there are others. Melinda mentioned punctuation, and there are other things.

[1:02:44](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3764s) **Tim Hopper:** We're assuming each word comes from a single topic. Maybe we could use language more complex than that. I'm showing you this for two reasons. This is from a very good paper on latent Dirichlet allocation, if I remember correctly which one it's from. It's trying to illustrate the generative process.

[1:03:06](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3786s) **Tim Hopper:** It's showing that a document is a distribution of topics. Each circle corresponds to a word, and the color shows the topic. We're generating the word from each topic. You can see the hierarchical framework of the Bayesian model. I think it's interesting because it illustrates what I was illustrating with Python: this hierarchical process for generating a document.

[1:03:45](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3825s) **Tim Hopper:** We want to reverse that process and fit numbers to the probability distributions. Where I think this is misleading, and why I have it here while talking about bag-of-words assumptions, is that it indicates word order matters. LDA knows nothing about the word order. This isn't really how a document is generated: it's just generating a bunch of words, and someone cleverly put them in the right order here. I'm hammering on that, but my more general point is that you really have to evaluate the assumptions you're making with these models.

[1:04:30](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3870s) **Tim Hopper:** I don't want to keep people out of applying predictive analytics and machine learning. But this is the risk if you're new to it, or people on your team are. You apply some very nice library. I think you can do variational inference, which is very fast, with LDA in scikit-learn, for those who program in Python. I'm a full supporter of that, but sometimes the limitations of your model are subtle and hard to understand. This isn't an encouragement to keep out; it's an encouragement to keep studying and trying to understand what you're doing with your models.

[1:05:21](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3921s) **Tim Hopper:** I'll point you to a few resources, and then, if there's time, I'll be happy to answer questions. I think a lot of the literature on this is terrible, to be frank. Even technical literature in good journals is sometimes bad, which is unfortunate. I won't say more than that. David Blei, one of the original developers, has a very good, more friendly introduction to topic models in Communications of the ACM.

[1:06:09](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3969s) **Tim Hopper:** If you're interested in this, I highly recommend reading it. I wouldn't say that for all of David Blei's stuff. He's obviously very talented, but it's not always clear, and you can get lost in the math and hand-waving. This is a really good piece. This next resource is a blog post by Edwin Chen, which takes an approach similar to my presentation. It was an inspiration to me in some ways.

[1:06:43](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=4003s) **Tim Hopper:** It's a friendly introduction to how this works.

[1:06:50](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=4010s) **Tim Hopper:** I recommend that. For Python programmers, the package I recommend is lda by Allen Riddell, who's an academic. It's a Gibbs sampler for LDA. For various reasons, I'm partial to Gibbs sampling over approximation methods like variational methods, which is probably not a fair bias. It's very usable, and I found it more approachable than gensim, which people often recommend. If you're interested in the math, I have resources I'd be happy to point you to, including one I linked earlier, and Finding Scientific Topics by Griffiths and Steyvers. Another really cool tool, if you're doing this, is pyLDAvis by Ben Mabey.

[1:07:40](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=4060s) **Tim Hopper:** Here's a way to visualize topic models using Python and this interactive JavaScript tool. I think these are movie reviews. He's found twenty topics and used multidimensional scaling to plot them on two axes. These are your topics. Hover over each one, and it shows how words are distributed within that topic versus their global distribution. Something I should have done sooner is explain what LDA means by a topic. I never really defined that for you: a topic is a distribution of words.

[1:08:34](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=4114s) **Tim Hopper:** It's extracting words from your own documents organically. You're not specifying the words; you're extracting topics from the documents. Here's a very common topic. It's big, about films and movies: time, good, character, characters, character, film. More obscure topics might be files, Ryan, movie, Tom, series— Hanks, sixth, Oscar. Let's see—that one's mostly about sex. This topic is scream, horror, killer, Smith, summer, slasher. Maybe those are horror movies; also horror movies. Action, Jackie Chan, fight, Hong, fan, Kong, Chinese.

[1:09:29](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=4169s) **Tim Hopper:** You can guess what that topic is about. Disney, animated, animation, wars, story, star. This is a helpful tool for starting to interpret these things, because the models dump a bunch of data back to you and you have to make sense of it. This is a really nice way to do that.

[1:09:49](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=4189s) **Tim Hopper:** I'll stop talking, and I'd be happy to field questions. Sorry, I meant an hour and fifteen minutes, Chris, not an hour.

[1:10:00](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=4200s) **Tim Hopper:** I'm kidding. I don't know when we have to leave, but I'm happy to answer any questions.

### Resources mentioned

Links to projects and reading discussed in the talk:

- [Talk notebook and simulation code](https://github.com/tdhopper/pydata-nyc-2015)
- [David Blei: Probabilistic Topic Models](https://www.cs.columbia.edu/~blei/papers/Blei2012.pdf)
- [Griffiths and Steyvers: Finding Scientific Topics](https://doi.org/10.1073/pnas.0307752101)
- [lda: topic modeling with Gibbs sampling](https://github.com/lda-project/lda)
- [pyLDAvis: interactive topic-model visualization](https://github.com/bmabey/pyLDAvis)

## Transcript: PyData NYC 2015

**Recording length: 39:13.** [Watch on YouTube](https://www.youtube.com/watch?v=_R66X_udxZQ) · [Download edited transcript (text)](/transcripts/_R66X_udxZQ.txt) · [Download automatic captions (SRT)](/transcripts/_R66X_udxZQ.srt)

Generated with AssemblyAI and edited for readability, preserving examples and Q&A. Summaries and headings are editorial additions; brackets mark unclear passages. Timestamp links open the video. Automatic captions may contain recognition errors. Technical descriptions and advice reflect the time of the talk.

### At a glance

- Build an intuition for latent Dirichlet allocation by simulating Gaussian mixtures, discrete clusters, and documents in Python.
- In LDA, each document has a mixture of topics, and each topic is a probability distribution over words; inference works backward from observed documents.
- The bag-of-words assumption and fixed topic count limit what the model can tell you. The closing questions discuss applications, topic correlations, and evaluating whether results are useful.

### What a topic model is

[00:05](https://www.youtube.com/watch?v=_R66X_udxZQ&t=5s) **Tim Hopper:** Thank you, everyone, for coming. I'll get started and make myself a clock. We have 40 minutes, Christine? Is that right?

[00:15](https://www.youtube.com/watch?v=_R66X_udxZQ&t=15s) **Tim Hopper:** My talk is Understanding Probabilistic Topic Models by Simulation. By probabilistic topic models, I mostly mean latent Dirichlet allocation. What is a topic model? I don't know if there's a single definition, but the idea is to use statistical methods to extract the topics discussed in a collection of documents.

[00:50](https://www.youtube.com/watch?v=_R66X_udxZQ&t=50s) **Tim Hopper:** We'll see how latent Dirichlet allocation defines a topic. Broadly, though, we're summarizing a collection of documents based on what they discuss. I'm using topic and document in their everyday senses, rather than a specialized mathematical sense. If you look at Wikipedia, you get this definition of latent Dirichlet allocation.

### Learning the assumptions through simulation

[01:15](https://www.youtube.com/watch?v=_R66X_udxZQ&t=75s) **Tim Hopper:** Like much of the mathematics on Wikipedia, it's not very useful unless you're familiar with the terms—perhaps not even then. You could also look at a statistical description of the generative model, like this one. If you spend a lot of time in that world, it can make sense, which is great. For most people without that statistical training, I don't think it's helpful.

[01:43](https://www.youtube.com/watch?v=_R66X_udxZQ&t=103s) **Tim Hopper:** I would argue that plate models are even less helpful. I don't know anyone who benefits from them. If Andreas claps, I guess I'm right about that. You could also look at a likelihood function. Some people spend enough time with statistics to find that useful. But the analyst interested in analyzing documents isn't necessarily the person developing these statistical models, and for that analyst this isn't a helpful way to look at it. I've spent a lot of time trying to understand latent Dirichlet allocation, related models, and extensions. I've wrestled with poor explanations, watched tutorial videos, and read papers, often coming away confused.

[02:58](https://www.youtube.com/watch?v=_R66X_udxZQ&t=178s) **Tim Hopper:** I'm trying to present LDA in a friendlier framework for people who understand Python or can read straightforward code. I'm assuming you know the basics of code, random number generation, and sampling from probability distributions. I won't explain how sampling works. I hope I'm not adding to the large body of confusing literature on these topics; there's already too much of that.

[03:43](https://www.youtube.com/watch?v=_R66X_udxZQ&t=223s) **Tim Hopper:** We'll start with basic clustering and build toward latent Dirichlet allocation. One more thing: I won't explain how to do statistical inference on LDA. That's a separate problem. I'll explain the model, its assumptions, and how it represents data, rather than how to fit it to data.

### From clustering irises to a generative model

[04:17](https://www.youtube.com/watch?v=_R66X_udxZQ&t=257s) **Tim Hopper:** If you came for inference, I don't mind if you leave. I think explaining that takes more than 40 minutes. Here are measurements from Fisher's iris data, covering two kinds of irises.

[04:38](https://www.youtube.com/watch?v=_R66X_udxZQ&t=278s) **Tim Hopper:** If we didn't know which kind of iris each measurement came from, could we divide the data into two clusters in an unsupervised way? We could use the eyeball method: it looks like there are two modes, so draw a line between them and see whether that correctly clusters the data. Dividing one-dimensional data with a line is what we'd call a discriminative model. It separates the data into two classes.

[05:11](https://www.youtube.com/watch?v=_R66X_udxZQ&t=311s) **Tim Hopper:** That doesn't tell us what distributions the data might have come from. I was going to say it makes no assumptions about the data's distribution, but that's probably not true. Here are the actual two classes Fisher collected. We can start thinking about a generative model: without knowing those classes, can we make assumptions about the distributions that might have generated the data? A Gaussian mixture model, available in PyMC or scikit-learn, assumes each cluster is generated from a Gaussian distribution.

[06:05](https://www.youtube.com/watch?v=_R66X_udxZQ&t=365s) **Tim Hopper:** Inference asks which Gaussian distributions generated the clusters. We're modeling how the data was generated, rather than only trying to separate it. We can simulate that generative process in Python. That's central to this talk, and we'll build it up until we can simulate latent Dirichlet allocation.

[06:41](https://www.youtube.com/watch?v=_R66X_udxZQ&t=401s) **Tim Hopper:** Assume the mixture proportions are 50/50: half the data goes into each cluster. We can also assume these means and standard deviations. Then we write Python code to sample 100 data points from those distributions.

[07:04](https://www.youtube.com/watch?v=_R66X_udxZQ&t=424s) **Tim Hopper:** For each point, we effectively flip a coin to choose the iris type, then generate its sepal length from the corresponding normal distribution. SciPy lets us supply the mean and standard deviation. We append the result to a list.

### Sampling model parameters

[07:28](https://www.youtube.com/watch?v=_R66X_udxZQ&t=448s) **Tim Hopper:** Plotting that gives data looking somewhat like the original. We're trying to replicate that dataset by generating observations from normal distributions. Moving to a Bayesian context, we often represent the mixture proportions, means, and standard deviations as distributions themselves rather than fixed values. We can model the mixture proportions—the fraction of points in each class—with a Dirichlet distribution. Think of it as a distribution over discrete probability distributions.

[08:17](https://www.youtube.com/watch?v=_R66X_udxZQ&t=497s) **Tim Hopper:** In two dimensions, drawing from a Dirichlet distribution is like generating a weighted coin whose weight can vary. The sample specifies that weight. We also draw our mean and standard deviation from normal distributions. The for loop stays the same, but its parameters now come from Dirichlet and normal distributions instead of being hardcoded. The generated data looks different because the parameters differ.

[09:01](https://www.youtube.com/watch?v=_R66X_udxZQ&t=541s) **Tim Hopper:** Running exactly the same code again gives different samples and a different-looking histogram. In a sense, you can think of the histogram itself as a sample from a distribution. Each run samples a new histogram.

[09:27](https://www.youtube.com/watch?v=_R66X_udxZQ&t=567s) **Tim Hopper:** That's a generative model for clusters: data could be generated by this process into two Gaussian clusters. To fit the model to data, we reverse the process. We start with points whose cluster assignments are unknown. We want to find each point's cluster and potentially the parameters: mixture proportions, means, and standard deviations.

[10:07](https://www.youtube.com/watch?v=_R66X_udxZQ&t=607s) **Tim Hopper:** How to do that is another whole talk, but that's how a generative model is used to fit data. You can do it with PyMC. I have a notebook walking through much of the math; look at that or talk to me if you're interested.

### Discrete clusters with emoji

[10:28](https://www.youtube.com/watch?v=_R66X_udxZQ&t=628s) **Tim Hopper:** I say there's nothing inherently special about the normal distribution, which is an utter lie! For a generative model like this, though, we don't have to sample our observations from a normal distribution. We could use any distribution. Here I'll sample a snake, panda, or bar chart from a discrete distribution over three items. Imagine flipping a three-sided coin or rolling a three-sided die, in whatever dimension makes that feasible.

[11:09](https://www.youtube.com/watch?v=_R66X_udxZQ&t=669s) **Tim Hopper:** There's a 30% chance of entering one cluster and a 70% chance of entering the other. [The following explanation clarifies the second proportion as 70%.] I have three clusters here, which I think is a mistake, because I'm discussing only two. For each data point, I first choose a cluster by flipping the biased coin.

[11:47](https://www.youtube.com/watch?v=_R66X_udxZQ&t=707s) **Tim Hopper:** The coin has a 30/70 split. Then I draw a data point from the distribution corresponding to the chosen cluster. For the 30% outcome, I use the first distribution; for the 70% outcome, the second. You could say the third has zero probability of being chosen.

[12:10](https://www.youtube.com/watch?v=_R66X_udxZQ&t=730s) **Tim Hopper:** I sample snake, panda, or bar chart from the chosen distribution. Running the code produces data like this: the first cluster has many snakes, a few pandas, and many bar charts; the second has a handful of snakes and otherwise pandas.

[12:38](https://www.youtube.com/watch?v=_R66X_udxZQ&t=758s) **Tim Hopper:** About 30% of the points are in the first cluster and 70% in the second. Without those cluster assignments, could we work backward and infer them? We'll set inference aside. Again, we can take a Bayesian approach: instead of hardcoding the distributions, sample them from a Dirichlet distribution. Mixture proportions and cluster distributions are still vectors representing probabilities, but now we draw those vectors from the Dirichlet distribution.

[13:28](https://www.youtube.com/watch?v=_R66X_udxZQ&t=808s) **Tim Hopper:** We can generate data again. This time the first cluster is tiny—one snake—and the second contains everything else. This model isn't especially useful on its own; it's an intermediate step between a Gaussian mixture model and latent Dirichlet allocation.

### The bag-of-words assumption

[13:49](https://www.youtube.com/watch?v=_R66X_udxZQ&t=829s) **Tim Hopper:** Let me pause for the bag-of-words assumption. We're modeling discrete things that could be emoji or words. The order in which we generated them is irrelevant to this model. If we tried to infer the model, we could shuffle the snakes, pandas, and bar charts and it wouldn't care. That may make sense for emoji, but with words it starts to matter.

[14:39](https://www.youtube.com/watch?v=_R66X_udxZQ&t=879s) **Tim Hopper:** This may look familiar: 'Beautiful is better than ugly. Explicit is better than implicit. Simple is better than complex.' It's the Zen of Python.

[14:49](https://www.youtube.com/watch?v=_R66X_udxZQ&t=889s) **Tim Hopper:** The bag-of-words assumption treats that string as equivalent to: 'A, although, although, although, ambiguity, and, are, aren't.' That appears far less meaningful, but it's an assumption you're making with latent Dirichlet allocation. Hopefully I'll come back to that.

### Generating documents with one topic each

[15:18](https://www.youtube.com/watch?v=_R66X_udxZQ&t=918s) **Tim Hopper:** That slide isn't where I thought I wanted it. Let's move from sampling two clusters of data to sampling documents, or what statisticians might call grouped data. We still have the three-term vocabulary of snakes, pandas, and bar charts. We also have a boring vocabulary because Matplotlib doesn't handle emoji very nicely yet.

[15:50](https://www.youtube.com/watch?v=_R66X_udxZQ&t=950s) **Tim Hopper:** I'll create topics called sunny and cloudy. Each is a distribution over the vocabulary: a discrete distribution from which we draw a word. That's how latent Dirichlet allocation understands a topic. A topic is a distribution over words.

[16:23](https://www.youtube.com/watch?v=_R66X_udxZQ&t=983s) **Tim Hopper:** Saying a document is about a topic means its words have probabilities of coming from that topic's distribution. Finally, the mixture proportion describes the fraction of documents about each topic: about 70% cloudy, with the rest sunny. [The source transcription repeats 70% for both topics; the two proportions must sum to one.]

[17:02](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1022s) **Tim Hopper:** Within each topic is a distribution over words. Cloudy mostly involves snake, though the names don't necessarily have any natural connection. Sunny mostly involves bar charts and pandas. Again, I can describe a generative model using these topics.

[17:30](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1050s) **Tim Hopper:** For each document, I flip a coin to choose its topic. Then I generate the document length from a Poisson distribution. For each word, I sample from that topic's distribution over words. Unfortunately, the line break on this slide is messed up.

[18:05](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1085s) **Tim Hopper:** Drawing each word from the chosen topic gives us five cloudy documents, mostly snakes, and five sunny documents, mostly pandas and bar charts. We could call this a topic model. We could feed it documents using words instead of emoji and ask which topic each document is about and how words are distributed within each topic. It's not quite latent Dirichlet allocation yet. In LDA, we want documents to contain multiple topics, rather than the single topic per document we have here.

[19:16](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1156s) **Tim Hopper:** Before moving to LDA, here's the inference problem for this simpler model. Given documents, we want to find the topic corresponding to each. If you've read this literature, you've probably heard about latent variables.

[19:35](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1175s) **Tim Hopper:** Each document has a topic that we don't yet know. Latent basically means unknown. We want to find that variable through statistical inference, along with the distribution of topics across all documents and the definition of each topic. Remember, a topic is a distribution over words, like a weighted n-sided die whose sides correspond to words.

[20:17](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1217s) **Tim Hopper:** We want to find the weights on that die. But the model has limitations, including the big one we've mentioned: one topic per document.

[20:28](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1228s) **Tim Hopper:** Books, reports, and other documents usually discuss multiple topics. We also assume word order is irrelevant; unfortunately, that won't improve for now. Finally, we assume we know how many topics to look for. That number is fixed in this model.

### LDA: a topic for every word

[20:53](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1253s) **Tim Hopper:** Can we address the single-topic limitation by sampling a topic for every word? I'll reuse the topics variable we generated earlier: word distributions for the topics. I want to generate ten documents. For each, I first generate its length, doc_length.

[21:24](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1284s) **Tim Hopper:** Then I generate the mixture proportions describing how topics are mixed within that document. It's a discrete distribution over two topics, so it's two-dimensional. For every word, I now use a two-step process. First I choose a topic represented by an integer corresponding to one of the two fixed topics we already have. Then I draw a word from that topic. To recap, for each document I first decide its length by sampling from a distribution.

[22:24](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1344s) **Tim Hopper:** I decide how the topics are distributed within it. Then, for each word up to that length, I choose a topic for the word. That topic is a distribution over words, represented by word_dist. This takes two lines because random.choice can't sample from a list of lists.

[22:51](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1371s) **Tim Hopper:** It can basically sample from a list of integers. I then choose a word from the topic and append it to the document. This is a generative process for latent Dirichlet allocation. With LDA, we're assuming documents were generated according to this process.

[23:16](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1396s) **Tim Hopper:** Running it generates documents like these. Document one has words from sunny and cloudy. We carried the topics over from before: cloudy is mostly snakes, and sunny is mostly pandas and bar charts.

[23:41](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1421s) **Tim Hopper:** Document lengths and topic mixtures vary. Documents four and nine happen to contain only one topic; the others mix topics. You might say these don't look like documents. One reason is that they use emoji rather than words, which we could replace with readable words.

[24:12](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1452s) **Tim Hopper:** Another reason is that I've grouped the words or emoji into two rows by their generating topic. They don't look like sentences. If you noticed that, good: sentences are a meaningless concept to latent Dirichlet allocation. You could also shuffle the word order.

[24:44](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1484s) **Tim Hopper:** The words are generated independently of one another. You could parallelize that and produce them in any order. LDA knows nothing about their order. It's a strange way to write documents, but it illustrates our assumptions and what the model can recognize.

### One word can belong to different topics

[25:13](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1513s) **Tim Hopper:** There's also a subtle, powerful property. Many of you may know the grammatically correct sentence 'buffalo, buffalo, buffalo, buffalo, buffalo, buffalo, buffalo, buffalo.' Here's its parse tree; there's a Wikipedia page under that name. Despite the limitations I've described, a word in LDA doesn't correspond one-to-one with a topic.

[26:02](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1562s) **Tim Hopper:** A word such as buffalo could come from several topics. In theory, with sufficiently rich data, LDA could recognize different senses of the same-looking word and assign them to different topics. One use refers to Buffalo the city, another to the animal; it might distinguish those. That's a subtle but important property separating LDA from more naive topic-finding methods.

### Working backward: the inference problem

[26:52](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1612s) **Tim Hopper:** For LDA inference, we start with a collection of documents. Their words are known, but their topics aren't. For every word in every document, we want to find which topic generated it.

[27:28](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1648s) **Tim Hopper:** We also want each document's distribution over topics and each topic's distribution over words. That's the statistical inference problem. LDA implementations in MALLET, gensim, or Python's lda module take documents and try to find the parameters that generated them.

[28:17](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1697s) **Tim Hopper:** My goal is to help you understand what those output parameters describe. They're parameters of this generative model. When interpreting them or deciding what action to take, be careful not to assume they're doing something they aren't. The model is complex in some respects, but it makes naive assumptions about documents. We're essentially generating them by flipping n-sided coins.

[29:20](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1760s) **Tim Hopper:** Perhaps some of you wonder whether my whole talk was generated by flipping n-sided coins. In reality, human communication is much more complicated. This is complex on one level and an extremely simplistic treatment of language on another.

### Limitations and further reading

[29:47](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1787s) **Tim Hopper:** You can perform inference mathematically with Gibbs sampling, other MCMC methods, or variational inference, and implementations are available online. We addressed the single-topic-per-document limitation, but word order remains irrelevant. Hannah Wallach's dissertation was on this topic.

[30:17](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1817s) **Tim Hopper:** You can look it up. In my opinion, theory in this area has progressed much faster than practical implementations, and I don't know many implementations of her ideas. LDA also assumes we know the number of topics. I haven't emphasized that much, but these libraries require you to supply the topic count in advance. As with k-means, that's a huge assumption.

[30:46](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1846s) **Tim Hopper:** To extend the model beyond that, the main approach is a hierarchical Dirichlet process. I have an implementation called HDPLDA on GitHub and available through Conda. Talk to me first if you're interested in using it: the mathematics is very difficult.

[31:16](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1876s) **Tim Hopper:** It makes sense in theory but is extremely hard in practice. LDA has other limitations too. Just today, I discovered an unusually clear review by David Blei, who did much of the foundational research. It's a 2012 Communications of the ACM article on probabilistic topic models. There's some bad Markdown on the slide here.

[31:51](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1911s) **Tim Hopper:** If this talk makes you want to use LDA, read that paper and think about its discussion of limitations. In Python, many people know gensim, though I haven't had great success with it. Allen Riddell, @ariddell on Twitter and GitHub, has a package called lda. It's a relatively fast Cython implementation, easy to use, with low overhead, and installable through pip. I recommend it.

[32:28](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1948s) **Tim Hopper:** My abstract promised visualization, which I'm not covering, but look at Ben Mabey's pyLDAvis, also installable through pip. Two more resources: Edwin Chen's blog post Introduction to latent Dirichlet allocation takes an approach somewhat analogous to this talk and is a helpful read. For the mathematics of inference, Finding Scientific Topics by Thomas Griffiths and Mark Steyvers is a good starting point.

[33:08](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1988s) **Tim Hopper:** I have no idea how I'm doing on time, but I'm happy to take questions. It's almost five.

### Questions: applications and evaluation

[33:29](https://www.youtube.com/watch?v=_R66X_udxZQ&t=2009s) **Audience member:** Thank you for the talk. Beyond clustering documents, what are some practical applications of topic modeling?

[33:39](https://www.youtube.com/watch?v=_R66X_udxZQ&t=2019s) **Tim Hopper:** You're assuming clustering documents is a practical application, which is debatable! People have extended this to images.

[33:54](https://www.youtube.com/watch?v=_R66X_udxZQ&t=2034s) **Tim Hopper:** I don't know much about that, but finding topics in images—sort of the scenes making up an image—seems interesting. The theoretical research also discusses genetics, such as finding patterns in DNA. I know literally nothing about genetics. Some people here are using LDA to cluster binary files. Are you here?

[34:31](https://www.youtube.com/watch?v=_R66X_udxZQ&t=2071s) **Tim Hopper:** There, in the back. I spoke with them yesterday about malware detection, which I'd never thought of. Is that helpful?

[34:44](https://www.youtube.com/watch?v=_R66X_udxZQ&t=2084s) **Audience member:** What about actual text examples?

[34:50](https://www.youtube.com/watch?v=_R66X_udxZQ&t=2090s) **Audience member:** What are other practical applications of LDA in text analysis?

[34:56](https://www.youtube.com/watch?v=_R66X_udxZQ&t=2096s) **Tim Hopper:** I'm not really an expert on that. One answer is to use each document's topic distribution as a low-dimensional representation of the document.

[35:30](https://www.youtube.com/watch?v=_R66X_udxZQ&t=2130s) **Tim Hopper:** Suppose you have ten topics. Each document has a probability vector describing its distribution over those topics. Think of that as projecting documents into a ten-dimensional space. You take relatively unstructured data, or ragged arrays, and represent it in a lower-dimensional space that hopefully describes some behavior of the documents. That could be a preprocessing step for other algorithms.

[36:13](https://www.youtube.com/watch?v=_R66X_udxZQ&t=2173s) **Tim Hopper:** I don't have much more to add. Someone else had the microphone.

[36:24](https://www.youtube.com/watch?v=_R66X_udxZQ&t=2184s) **Audience member:** Is it possible to assume a correlation between topics?

[36:29](https://www.youtube.com/watch?v=_R66X_udxZQ&t=2189s) **Tim Hopper:** That's a good observation: this model assumes a lot of independence.

[36:37](https://www.youtube.com/watch?v=_R66X_udxZQ&t=2197s) **Tim Hopper:** People developing unsupervised Bayesian models love discussing how easy it is to extend them or embed them in more complex models. The problem is the obscenely difficult mathematics of inference. You can make your generative model arbitrarily complex, but how do you reverse it? I'm sure papers discuss correlations between topics, but the developers never provide decent implementations for doing the inference.

[37:34](https://www.youtube.com/watch?v=_R66X_udxZQ&t=2254s) **Tim Hopper:** So the answer is yes and no, maybe. It's frustrating if you've worked at that boundary between theory and practice.

[37:48](https://www.youtube.com/watch?v=_R66X_udxZQ&t=2268s) **Audience member:** You can apply the model to any collection of documents, even if they have no topic structure. How do you know how well it works on a dataset? Do you have metrics?

[38:04](https://www.youtube.com/watch?v=_R66X_udxZQ&t=2284s) **Tim Hopper:** The best approach I know is to look at the topics and judge whether they say something meaningful and relevant to the data. Without human knowledge of what might make sense, that's a hard question.

[38:31](https://www.youtube.com/watch?v=_R66X_udxZQ&t=2311s) **Tim Hopper:** You could develop metrics, as with k-means, but ultimately how well it's working is somewhat subjective. I think you have to evaluate it on those terms.

[38:52](https://www.youtube.com/watch?v=_R66X_udxZQ&t=2332s) **Moderator:** We've run out of time. [Applause.]

[38:57](https://www.youtube.com/watch?v=_R66X_udxZQ&t=2337s) **Tim Hopper:** Thank you.

### Resources mentioned

Links to projects and reading discussed in the talk:

- [Talk notebook and simulation code](https://github.com/tdhopper/pydata-nyc-2015)
- [David Blei: Probabilistic Topic Models](https://www.cs.columbia.edu/~blei/papers/Blei2012.pdf)
- [Griffiths and Steyvers: Finding Scientific Topics](https://doi.org/10.1073/pnas.0307752101)
- [lda: topic modeling with Gibbs sampling](https://github.com/lda-project/lda)
- [pyLDAvis: interactive topic-model visualization](https://github.com/bmabey/pyLDAvis)
