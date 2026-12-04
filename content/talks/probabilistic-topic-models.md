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
youtube: "Wy-XhT2sHgM"
---

I gave a talk at Research Triangle Analysts on understanding probabilistic topic models, specifically LDA, through Python simulation. I also gave a [shorter version at PyData NYC 2015](https://www.youtube.com/watch?v=_R66X_udxZQ).

## At a glance

- Use Python simulations to connect Gaussian mixture models, categorical data, and latent Dirichlet allocation without starting from equations or plate diagrams.
- Generate documents by sampling document-specific topic proportions and topic-specific word distributions, then understand inference as reversing that process.
- The examples expose LDA’s assumptions: word order is ignored, the topic count is supplied, and computational complexity limits richer models. The talk closes with practical reading and visualization resources.

## Research Triangle Analysts

<details>
<summary>Watch the talk · 1 hour 10 minutes</summary>

{{< youtube "Wy-XhT2sHgM" >}}

[Open on YouTube](https://www.youtube.com/watch?v=Wy-XhT2sHgM&feature=youtu.be)

</details>

### Introduction and the goal of the talk

[02:43](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=163s) In my previous job, I developed a Python library for topic modeling. It's a fun subject. My goal here is to show how the model works and what assumptions it makes.

### What a topic model is

[03:21](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=201s) The simulation code is available in an IPython notebook at bit.ly/LDA-talk.

The idea of a topic model is to extract topics from textual data. It's not 'topic' in any technical sense necessarily. Given a bunch of documents, how do you know what topics they're about? You often see this with some sort of data dump, like Hillary Clinton's emails or WikiLeaks. People want to run it through an automated system and say, in summary, what topics are discussed here? Probabilistic topic models are an approach for doing that.

We're going to talk about a particular type of probabilistic topic model called latent Dirichlet allocation. It's an intimidating name, but don't let it scare you away.

### Why equations alone can obscure the model

[04:43](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=283s) A topic model is a broad idea. LDA takes a specific interpretation of it. A lot of the resources out there can be intimidating; they scared me for a long time. They don't necessarily need to scare you.

Wikipedia describes LDA as a three-level hierarchical Bayesian model in which each item of a collection is modeled as a finite mixture over an underlying set of topics. Each topic is in turn modeled as a mixture over an underlying set of topic probabilities. If you've done Bayesian modeling, 'three-level hierarchical Bayesian model' might make sense. But that's not very clear on its own, and I doubt reading the Wikipedia article will clarify it a whole lot.

A statistical description says that a word, given its topic assignment and the topic's word probabilities, is sampled from a discrete distribution. If you're a statistician used to that notation, it may help you think about this hierarchical model. What's less clear is what the notation has to do with text documents.

I don't think that's particularly helpful. It's not for me.

Even worse, I think, are plate models for Bayesian networks. A plate model is a means of summarizing a complex probability model. I took a graduate-level class at NC State in Bayesian networks, which is what this is. For better or worse, I still look at plate models and they mean nothing to me.

You could also look at the likelihood function for latent Dirichlet allocation. If you know statistical modeling, you can start to pick it apart.

The likelihood is complex, with products, sums, and integrals. These are four ways to define LDA: a verbal Bayesian description, statistical notation, a plate model, and a likelihood function. Even with a technical background, none may be especially enlightening.

### A generative view of documents

[08:26](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=506s) I'll illustrate LDA through Python code and an example. In a Bayesian approach, defining the mathematical model often means describing how the data itself is generated. That's the idea of a generative model. Instead of simply finding a means to an end for solving a problem, you describe what the data looks like.

When we think of latent Dirichlet allocation, which you still don't really know the meaning of, instead of thinking of a way to take a bunch of documents and extract topics, we're going to ask: how do you generate documents according to a mathematical framework? Ignoring any real-world data for a moment, say we sat down and said, 'I want to use random number generators to construct documents.' How would we do that? It turns out that's what latent Dirichlet allocation is completely premised on.

When you solve the statistical problem, you're saying: given that I'm generating documents and I have some documents, what parameters are most likely to have generated them? You solve the model to find those parameters. Then you're saying, 'I think these documents were generated by this mathematical model using statistical sampling.' If that already makes you say, 'I know a lot about math and about English, or another language, and it seems unlikely that you could generate meaningful English sentences using math,' you're on your way to realizing there are serious limitations to looking at documents this way. That's really what we're trying to do, and it's a simplifying assumption we're making.

### Gaussian mixtures and iris measurements

[11:31](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=691s) Consider a histogram of sepal length for two types of iris in Fisher's Iris data. Given that the measurements come from two kinds of flowers, could we divide the data between those two classes?

We're assuming we know there are two types of flowers, an interesting assumption on its own. Without the labels, an obvious approach is to divide the histogram between its two prominent modes. There might be three modes, but two are especially clear. We could draw a dividing line between them.

If you've taken a data mining class, or probably even an introductory statistics class, you know this is something like linear discriminant analysis. It has the same abbreviation as latent Dirichlet allocation, even though they're completely unrelated, which has caused confusion. I'll take one step back before we think about that. Put linear discriminant analysis out of your head for a second. Imagine we separated these into two groups by eyeballing them and put a dividing line down the middle. You have this model for dividing your data between the two groups.

Can you then generate more samples that look like the data we have? With what we have so far, all you could do is put a random number on one side of the line or the other. There's no framework here for generating data. What I'm trying to illustrate is the distinction we often make between generative and discriminative models. Here we're not talking about a mathematical model of how data is generated; we're just discriminating between groups of data. But if we move forward to linear discriminant analysis, often we're going to assume each group is Gaussian-distributed and find the two Gaussian distributions that make the most sense for this data.

The underlying Iris measurements form two overlapping histograms. Blue is one type of iris and green is another. They aren't perfect bell curves, but you could imagine treating them as Gaussian distributions.

{{< figure src="/images/talks/Wy-XhT2sHgM/iris-mixture.png" alt="Sepal-length histograms for two iris species shown as overlapping distributions" caption="The iris groups motivate a generative model: sample a group, then sample its measurement." link="/images/talks/Wy-XhT2sHgM/iris-mixture.png" width="486" height="350" >}}

We could define a mathematical model that samples measurements from two Gaussian distributions with different parameters. If we assume each group has a Gaussian distribution, which parameters are most likely to have generated the observed data? Now imagine we don't know the color labels. We think the data is a mixture of Gaussian distributions and want to infer that mixture.

These are numbers generated from two different Gaussian, or normal, distributions. What are the most likely parameters for those distributions?

That's the framework we'll use for latent Dirichlet allocation too. The examples that follow are Python code.

Let's generate data from this model. First, define the mixture proportions. We'll assume the two groups are about the same size, so the proportions are fifty-fifty.

I'll use Gaussian means of about five and 6.6, guessed from the histogram, and supply a standard deviation for each distribution. I'm choosing parameters that I think will generate similar-looking data. We'll sample a hundred data points.

For each data point, I randomly choose one of the iris types: am I A or B, given a fifty-fifty split? Then I generate the sepal length using the mean and standard deviation of one normal distribution or the other. Which one I choose depends on the iris_type I generated in the first line. This says to generate a random normal variate and append it to a list.

The randomly generated measurements look somewhat like the original Iris data.

### Sampling parameters and the Dirichlet distribution

[18:47](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1127s) So far we're manually specifying all the model parameters. To take that further, these are just numbers; we could get them from probability distributions. We could define distributions that generate all these numbers, just for fun. We're going to generate the mixture proportions from something called a Dirichlet distribution.

We'll also sample the means from a normal distribution, and the standard deviations from a normal distribution because it's easy. What is a Dirichlet distribution? In the sense we need here, it generates vectors whose elements sum to one.

The Dirichlet distribution is a probability distribution, and a sample drawn from it can itself be considered a probability distribution. That's a little confusing: a distribution where a sample is itself a probability distribution. In our example, a sample from the Dirichlet distribution determines the relative number of data points that go into each group.

By sampling from unit vectors, we mean that if we draw a sample, its elements add up to one. In this case, we have just two elements. A Dirichlet sample generates a weight saying how likely our coin is to be heads or tails. We're talking about a two-dimensional Dirichlet distribution. You could also think about it in three dimensions and draw ten random samples from it.

Each sample adds up to one. You can think of a three-dimensional sample as a weighted three-sided die: the numbers give the chance of landing on each side. This is a way of thinking about the model in a more Bayesian fashion. We still want to generate data resembling the Iris measurements.

Randomly choose the mixture proportion from a Dirichlet distribution, randomly choose the means and standard deviations, then sample a hundred measurements. The sampling loop is the same as before; its parameters are now generated rather than fixed.

The simulated histogram may be shifted or skewed differently from the earlier one, but it has a similar structure. All those measurements were randomly generated in Python.

Run the same code again and you get different parameters and a different-looking histogram, still made from two Gaussian distributions.

### Inference reverses the generative process

[22:49](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1369s) All we're doing right now is randomly generating data. You may be wondering how this connects to machine learning or Bayesian modeling. This is a big idea in the talk: here we're thinking about generating data forward. Instead, we could start from our data, work backward, and ask what parameters are most likely to have generated this data.

We could go back to the Iris histogram with two modes, without knowing which group each point is in, and assume it came from two normal distributions. What parameters are most likely to have generated it? 'Most likely' could mean different things. Maximum likelihood estimation, for example, is one way of defining it. In a Bayesian context, we start with what we call our prior distribution and say we have some idea of what those parameters must have looked like.

We start with that, feed in the data, and get a Bayesian estimate. Instead of a single value, as in maximum likelihood estimation, we get a distribution. Those details are important, but a little beside the point here. The idea is to have data, define the process we think generated it, and work backward to find the parameters that made it happen. In this example, given data without cluster assignments and in no particular order, first we specify which cluster we think each point most likely comes from. Then, for each of our two clusters, what mean and standard deviation define that cluster?

What are the mixture proportions, or relative sizes of the two clusters? Instead of generating data from parameters, we're working backward to find parameters from the data.

### Questions: inference and overlapping clusters

[25:56](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1556s) **Audience member:** When you say find the parameters of each cluster, you talked about a Bayesian approach. Is it repeated simulation to find the optimal set of parameters, or is there an algorithmic way to determine the parameters?

The answer depends on how specifically you define the problem. One possibility is to take the likelihood function—we talked about the likelihood for latent Dirichlet allocation earlier—and frame this completely as an optimization problem. You solve it and get a maximum likelihood or MAP estimate, an MLE or MAP estimate.

In a Bayesian context, instead of trying to find fixed parameter values, or point estimates, you often describe them as probability distributions, as we did in sampling. You find the most likely probability distributions, which helps capture uncertainty from noise or other things. You can also frame that as an optimization problem. My background is in operations research, though.

I'm pleased to find out everything is actually an optimization problem. Another possibility is MCMC, Markov chain Monte Carlo. You find a way to draw samples from the probability distributions you're modeling. Run it for a long time, and it spits out random numbers that you interpret as distributions describing the model parameters. It can be painfully slow.

If you want to apply this, you need to understand those things at a deeper level. In this talk, I'm not hoping to tell you how to solve latent Dirichlet allocation and actually find topics in a model. I'm hoping to communicate how the model works, which is a big step. It'll help you as you try to solve it and interpret solutions. If you want to do what I just described in Python, there's a library called PyMC3. There's a notebook called Gaussian Mixture Models in PyMC3 that tells you exactly how to fit a Gaussian mixture model, which is what we're describing, to data.

This data looks a little like ours. It's going to run all these Markov chains, which give you a bunch of random numbers. It turns out you can interpret those numbers as describing the parameters of your model. It's quite magical and fun if you have the patience to let it run.

I also have an IPython notebook deriving the mathematics and writing it out in Python, so you can work through both the derivation and the code.

The question was: what if your Gaussians overlap? The short answer is you don't have enough data. In that case, you need other dimensions to your problem, or something to figure out how to discriminate.

It's not magic. If there's no way to tell two things apart, doing fancy mathematics won't necessarily let you tell them apart.

**Audience member (Melinda):** A rule of thumb is that the groups need to be at least one standard deviation apart, right?

**Audience member:** I'm just saying that the first step there, finding the cluster for each group, might not be necessary to find the parameters.

If you can't tell the groups apart, can you still find the parameters? There may be infinitely many ways to divide the observations. I don't know exactly what happens if you fit that with MCMC. Mathematically, if an optimization problem has infinitely many possible solutions, it may not converge to your solution, or other things may go wrong.

The reality is, a one-dimensional Gaussian discriminant analysis is only interesting in textbooks. If anyone has a counterexample, I'd be curious. When you start to define models with much more complex data, that's where it gets interesting. I don't know how all of this necessarily happens, but often, if you define models for this kind of thing, you end up with ill-conditioned matrices and numerical instability as you try to solve them. All kinds of disastrous things can go wrong if you have an ill-defined model like that.

### From Gaussian data to categorical data

[33:14](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=1994s) Melinda's rule of thumb was to have the Gaussian groups a standard deviation apart before fitting them. Moving on: I say there's nothing inherently special about the normal distribution. That's meant to make people with statistics training laugh; there's everything special about it. But in the Python generative model, we could replace normal observations with any distribution we want.

We can define our mixture proportion again, then cluster distributions: numbers that happen to sum to one. For every data point, we randomly choose its cluster. Instead of drawing from a normal distribution, we choose between snake, panda, and bar chart. Anyone knowledgeable about Python knows this is Python 3, because we have beautiful Unicode right there with no errors. If we're in cluster one, there's a 30% chance of snake, 30% chance of panda, and 30% chance of bar chart. [Percentages as stated.]

In cluster two, there's a 20% chance of snake, an 80% chance of panda, and no chance of bar chart. We can generate data like that; no one is stopping us. Then we get two groups we can't plot in the same way, but we have a bunch of snakes, pandas, and bar charts.

One group contains snakes, pandas, and bar charts; the other has no bar charts. One is roughly twice as big as the other. We can describe how data is generated in many ways. That's the promise of Bayesian statistics: describe how you get the data and fit a statistical model to it. The practical question is whether you can actually fit that model. Not every model you can describe is tractable. We'll extend this toward a mathematical description of generating documents.

Instead of defining mixture proportions and cluster distributions, we can sample our mixture proportions—whether you're in group one or group two—from a Dirichlet distribution. For each group, a cluster distribution defines how likely you are to have snake, panda, or bar chart. We can randomly generate those, then randomly select each of our hundred data points. We don't know what we'll get, but the output looks a little like what we had before. All of this is randomly sampled.

You could consider all of this a complex probability distribution, with cluster one and cluster two as a random sample from it. Instead of normal random variates, we have these crazy discrete things described by Unicode.

### Generating documents with a single topic

[37:15](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2235s) We're getting closer to generating documents. Until now, each observation meant choosing a group and then an emoji. Let's introduce a vocabulary and two topics, sunny and cloudy. The examples use snake, panda, and bar chart; the plotting code also uses text labels because they work more easily with Matplotlib.

Each topic has a probability distribution over words. In sunny, there's a 10% chance of snake, 30% chance of panda, and 60% chance of bar chart. Sunny days and bar charts go together. In cloudy, there's an 80% chance of snake, 10% chance of panda, and 10% chance of bar chart. We'll use a 30% chance of choosing sunny and a 70% chance of choosing cloudy.

Within cloudy, snake is the most likely word. Within sunny, bar chart is the most likely. Those probabilities let us generate documents.

We're assuming we know we have ten documents. As I generate each document, I'll randomly choose its topic and then randomly choose words from that topic. I want to generate document one. I randomly choose its topic from this discrete distribution. There's a 30% chance I get sunny.

In this case, I'll randomly choose the document's length from a Poisson distribution. That's fine; you could generate its length however you want. Then I'll generate all the words or emoji in the document from the word distribution corresponding to its topic. Remember, the sunny topic is most likely to be about bar charts.

Sunny documents mostly contain bar charts. Cloudy documents mostly contain snakes. Each document's topic determines its distribution over words.

When I learned to program my TI-83 calculator in seventh grade, I would have made things like this all day and thought they were the coolest thing. On its own, though, this isn't useful beyond making a picture. You wouldn't show your boss and say, 'I understand all our documents now.'

We can generate meaningless documents. Why call them documents when they contain emoji? Think of the emoji as words.

You could make the vocabulary way bigger than three, really large. You could even empirically construct topics by loading a bunch of documents, counting the words, and using those relative or empirical distributions here. You could generate a bunch of words and call it a document.

There are glaring issues with calling these documents. One is that there's no punctuation.

There's also only one topic per document, and word order is arbitrary. I actually sorted the emoji for display.

The displayed order isn't the generated order. Under this model, word order doesn't matter. The lack of punctuation and the one-topic-per-document assumption are also relevant limitations.

Thinking back to our Bayesian model and earlier example, we could try to reverse this process. We've defined a way to generate documents. We could start with a collection of documents, find the topic of each document, and find the distribution over topics. What's the likelihood that a given document is about a given topic? Then, within that topic, how are the words distributed?

If your topic is sunshine, how likely is it that you're talking about bar charts? In our heads, maybe we could imagine some mathematical means of starting with documents, thinking about the model, and finding its parameters. These are all our model's parameters. We could try to figure out what they are.

### Limitations and the bag-of-words assumption

[43:36](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2616s) We're not going to do that, but it turns out you could if you wanted. There are several obvious limitations in thinking about real-world data here. One is a single topic per document. That's a huge limitation if you know much about how documents get written in English, or in any situation. Another implicit assumption I just mentioned is that word order is irrelevant.

Ignoring word order is the bag-of-words assumption. A third limitation is that we assume we know the number of topics. We'll address the single-topic limitation next. Ignoring order and specifying a topic count remain major simplifying assumptions in basic LDA.

In Python, import this prints the Zen of Python: 'Beautiful is better than ugly. Explicit is better than implicit. Simple is better than complex. Complex is better than complicated,' and so on. Strip away the punctuation and it gets harder to read, though you could probably reconstruct the punctuation.

Under the bag-of-words assumption, the Zen of Python is equivalent to an alphabetical list: 'A, although, although, although, ambiguity, and, are, aren't, at, bad, be, be, be, beats, beautiful.' That ought to feel absurd. How can you talk about English and say word order doesn't matter?

People do it all the time in text analysis. Looking at LDA through this generative framework helps expose its limitations. It's an impressive, complex Bayesian model developed by people such as David Blei and Michael Jordan. The mathematics is complex and computation is difficult.

But underneath, it's making this really stupid assumption about how language actually works. To be fair, if you've ever tried text analysis, you've also made really stupid assumptions about language, because text, and language in particular, is complex. The comment was that you could be less stupid by considering more complex ways to model things. With Bayesian models, you could often be less stupid if you have exponentially more time to wait. Very quickly, you get to where, if you have a billion years, you could maybe fit your model to a hundred documents.

Many richer models quickly become impractical to solve. Even then, nothing is perfect, because language itself isn't perfect.

### LDA: mixing topics within a document

[48:32](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=2912s) Let's change one thing: instead of assuming each document is about a single topic, generate it as a combination of multiple topics. The Python code generates documents one word at a time.

To generate a word, we say, 'Python, I want a word.' It says, 'I'm going to flip a coin to decide which document you're in. Then I'll flip a coin specific to that document to decide the topic. Then I'll flip a coin specific to that topic to decide the word.' What I just described, and what we have here in Python, is a generative model called latent Dirichlet allocation.

We'll generate ten documents, a fixed parameter. For each one, I'll sample its length, the number of words, from a Poisson distribution.

You can do that or not. In reality, when you're fitting these models, you know how long your documents are, I hope.

I'll choose how long the document is, then a probability distribution called mixture proportion that determines how likely I am to be in one of two topics. I know I have two topics. Now I want to generate all the words in this document. I'll randomly choose one of the topics based on that mixture proportion.

The mixture proportion is inside the loop for a document, so it's specific to that document. One document might be 10% sunny and 90% cloudy.

In another document, it might be fifty-fifty. I'll generate words given that document-specific proportion.

Once I choose the topic for a word, I randomly choose the word from that topic's vocabulary distribution. We choose a document-specific topic, then use that topic's associated distribution of words.

That distribution determines how likely snake, panda, or bar chart is. I'm reusing the topic distributions from the previous example. Choose a word and insert it into the document.

The output is ten documents, each composed of words generated from two possible topics. Both topics use the same vocabulary; what differs is the relative frequency of each word.

Sunny and cloudy are both about pandas, snakes, and bar charts. Sunny is more likely to be about bar charts; cloudy is more likely to be about snakes. Document one is mostly from topic sunny. It's a lot of bar-chart talk. Document two is all from topic sunny.

Document three is mostly sunny. Document six is mostly cloudy, so it contains mostly snakes. I sorted the words to make their frequencies easier to see and grouped them by which topic generated them.

In this output, ☀ is sunny and ☁ is cloudy:

| Document | Sunny ☀ | Cloudy ☁ |
| --- | --- | --- |
| 01 | 🐍🐍🐍🐼🐼🐼📊📊📊📊📊📊 | 🐍 |
| 02 | 🐍🐼🐼📊📊📊📊📊 | — |
| 03 | 🐍🐼🐼🐼📊📊📊📊📊 | 🐍🐍 |
| 04 | 🐍📊📊 | — |
| 05 | 🐍🐼📊 | 🐍🐍🐍🐍🐍🐍🐼 |
| 06 | 📊 | 🐍🐍🐍🐍🐍🐍🐍🐍📊 |
| 07 | 🐼 | 🐍🐍🐍🐍🐍🐍🐍🐍🐍🐍🐍🐍🐼🐼 |
| 08 | 🐍🐍🐼📊📊📊📊📊📊📊📊 | — |
| 09 | — | 🐍🐍🐍🐍🐍🐍🐍🐍🐍🐼🐼 |
| 10 | 🐍🐍🐼🐼📊📊📊📊📊📊📊 | 🐍🐍🐍🐍🐍🐍📊 |

I used emoji instead of words and a very limited vocabulary: three emoji, or three words. That's to illustrate a point. This is exactly the kind of process latent Dirichlet allocation assumes generated your document. It assumes order is completely irrelevant. The way you order an example like this doesn't matter. LDA knows nothing about the order of your words.

### Shared vocabulary and the inference problem

[54:36](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3276s) There's a subtle property worth noticing: sunny and cloudy share a vocabulary. Both are distributions over snakes, pandas, and bar charts.

If you fit latent Dirichlet allocation to your documents, in theory it can start to detect that the same word, spelled the same way, might be used in different senses. In concrete terms, when you run it, it assigns a topic to every word. It's saying, 'Here are your documents, and here are the topics I think each word is in.' If you use the same word multiple times, it might get assigned to different topics. I've emphasized the simplicity of the model in ignoring word order, but it does have these nuances: it can potentially detect that a word is used in multiple ways.

The grammatically correct sentence 'Buffalo buffalo Buffalo buffalo buffalo buffalo Buffalo buffalo' is an extreme example of the same written word having different senses. There's a sentence diagram on Wikipedia. LDA would probably fail miserably on this particular sentence, but it can potentially distinguish different uses of the same word across a richer collection of documents.

Again, we just described generating documents using a random probability model where we fixed parameters or drew them from random distributions. When we do the whole latent Dirichlet allocation process, we'll take a collection of documents. You can think of it as a ragged array of word counts: document one uses 'and' a thousand times, 'the' five hundred times, whatever the words are.

We know how long the documents are, exactly which words are in them, and exactly how many documents we have. Those aren't uncertain things; they're known. For each word in each document, we want to find the topic that word came from.

We have some number of topics, and we want to assign each word the topic it came from.

We also want to know, for each document, how the topics are distributed within it. Given this document, or this Hillary Clinton email, how likely is it to be about weekend plans versus a situation in another country, or something like that?

Finally, for a given topic, how are the words distributed within it? These are all things we defined as we generated our documents. Instead, we want to start with documents and find the numbers that characterize those probability distributions. The question is: when you say terms, is that a set of words? Yes, the distribution of terms is the distribution of the vocabulary.

Given your topic, it's like a large categorical distribution over your vocabulary. Which word are you likely to generate?

### Solvers, limitations, and resources

[59:12](https://www.youtube.com/watch?v=Wy-XhT2sHgM&t=3552s) Understanding the generative process is different from solving the inference problem. Actually finding the parameters requires complex mathematical computation. That's the blessing and curse of Bayesian models: they can be easy to describe and difficult to solve.

You might have heard of MCMC; I know some of you are well acquainted with it. For example, Gibbs sampling or other types of samplers, like the Metropolis sampler. There's also variational inference, which uses approximation-based algorithms. You turn this into an optimization problem and solve a simpler version of that problem.

There are other methods too. Our model has eliminated the one-topic-per-document limitation, but word order is still irrelevant.

We're considering the bag-of-words model. Hannah Wallach, a well-known machine learning researcher, did her dissertation on this topic, I think—no pun intended—or at least some of her significant contributions. As far as I know, her ideas for dealing with word order haven't been implemented in good solvers, which is too bad. We're also assuming we know the number of topics.

Imagine supplying thousands of documents to a program and being asked, 'How many topics do you have?' You might say, 'I have no idea. I wanted you to tell me.' But LDA requires the topic count in advance. As with K-means, you might fit several counts and decide which seems best.

You can also use hierarchical Dirichlet process models. This is what I was working on in my last job. The math and computational complexity explode as soon as you do this, but it essentially allows you to make the number of topics a parameter of the model too, using these infinite-dimensional prior distributions. It's very interesting.

I have a Python implementation of a Gibbs sampler for the hierarchical Dirichlet process model, if you're extremely patient. There are other limitations too, including the punctuation issue mentioned earlier.

We also assume each word comes from a single topic. Language might be more complex than that. A diagram of the generative process makes both the hierarchical structure and a potential source of confusion visible.

{{< figure src="/images/talks/Wy-XhT2sHgM/lda-generative-process.jpg" alt="Diagram of document topic mixtures and topic assignments for individual words" caption="LDA generates a topic for each word, then generates the word from that topic." link="/images/talks/Wy-XhT2sHgM/lda-generative-process.jpg" width="1163" height="645" >}}

*Figure from David Blei’s [Probabilistic Topic Models (2012)](https://www.cs.columbia.edu/~blei/papers/Blei2012.pdf).*

The diagram represents a document as a distribution of topics. Each circle is a word, with its color indicating the topic. We generate the word from that topic's distribution. That's the hierarchy we've been simulating in Python.

Inference reverses that process to fit the probability distributions. What I find misleading about the diagram is that it can suggest word order matters. LDA knows nothing about word order. It generates a collection of words; someone has arranged the diagram's words into meaningful sentences. The larger point is that you have to evaluate your model's assumptions.

I don't want to keep people out of applying predictive analytics and machine learning. But this is the risk if you're new to it, or people on your team are. You apply some very nice library. I think you can do variational inference, which is very fast, with LDA in scikit-learn, for those who program in Python. I'm a full supporter of that, but sometimes the limitations of your model are subtle and hard to understand. This isn't an encouragement to keep out; it's an encouragement to keep studying and trying to understand what you're doing with your models.

For further reading, David Blei has a good, more approachable introduction to topic models in Communications of the ACM. A lot of the literature is hard to follow, including some technical papers in good journals.

I highly recommend that article. Blei is obviously talented, though some of his work can be hard to follow through the mathematics and hand-waving. This piece is clear. Edwin Chen's introduction takes an approach similar to this presentation and helped inspire it.

I recommend that. For Python programmers, the package I recommend is lda by Allen Riddell, who's an academic. It's a Gibbs sampler for LDA. For various reasons, I'm partial to Gibbs sampling over approximation methods like variational methods, which is probably not a fair bias. It's very usable, and I found it more approachable than gensim, which people often recommend. If you're interested in the math, I have resources I'd be happy to point you to, including one I linked earlier, and Finding Scientific Topics by Griffiths and Steyvers. Another really cool tool, if you're doing this, is pyLDAvis by Ben Mabey.

pyLDAvis is an interactive Python and JavaScript visualization tool. In this movie-review example, twenty topics are arranged on two axes using multidimensional scaling. Hover over a topic to see how its word distribution compares with the global distribution. A topic in LDA is exactly that: a distribution over words.

The topics emerge from the documents rather than from a list of words you specified. A large, common topic contains terms such as film, movie, time, good, and character. More specific topics include Ryan, Tom, Hanks, sixth, and Oscar; another is mostly about sex. A horror topic has scream, horror, killer, Smith, summer, and slasher. An action topic has Jackie Chan, fight, Hong, fan, Kong, and Chinese.

Another topic includes Disney, animated, animation, wars, story, and star. You can start to guess what these topics describe. A fitted model returns a lot of numbers; this tool helps you interpret them.

### Resources

- [Talk notebook and simulation code](https://github.com/tdhopper/pydata-nyc-2015)
- [David Blei: Probabilistic Topic Models](https://www.cs.columbia.edu/~blei/papers/Blei2012.pdf)
- [Griffiths and Steyvers: Finding Scientific Topics](https://doi.org/10.1073/pnas.0307752101)
- [lda: topic modeling with Gibbs sampling](https://github.com/lda-project/lda)
- [pyLDAvis: interactive topic-model visualization](https://github.com/bmabey/pyLDAvis)


## PyData NYC 2015

- Build an intuition for latent Dirichlet allocation by simulating Gaussian mixtures, discrete clusters, and documents in Python.
- In LDA, each document has a mixture of topics, and each topic is a probability distribution over words; inference works backward from observed documents.
- The bag-of-words assumption and fixed topic count limit what the model can tell you. The closing questions discuss applications, topic correlations, and evaluating whether results are useful.

<details>
<summary>Watch the shorter talk · 39 minutes</summary>

{{< youtube "_R66X_udxZQ" >}}

</details>

### What a topic model is

[00:15](https://www.youtube.com/watch?v=_R66X_udxZQ&t=15s) My talk is Understanding Probabilistic Topic Models by Simulation. By probabilistic topic models, I mostly mean latent Dirichlet allocation. What is a topic model? I don't know if there's a single definition, but the idea is to use statistical methods to extract the topics discussed in a collection of documents.

We'll see how latent Dirichlet allocation defines a topic. Broadly, though, we're summarizing a collection of documents based on what they discuss. I'm using topic and document in their everyday senses, rather than a specialized mathematical sense. If you look at Wikipedia, you get this definition of latent Dirichlet allocation.

### Learning the assumptions through simulation

[01:15](https://www.youtube.com/watch?v=_R66X_udxZQ&t=75s) Like much of the mathematics on Wikipedia, it's not very useful unless you're familiar with the terms—perhaps not even then. You could also look at a statistical description of the generative model, like this one. If you spend a lot of time in that world, it can make sense, which is great. For most people without that statistical training, I don't think it's helpful.

Plate models are even less helpful to me. A likelihood function can help someone who spends a lot of time with statistics, but an analyst who wants to understand documents isn't necessarily a developer of statistical models. I've spent a lot of time trying to understand LDA and its extensions, wrestling with explanations, tutorial videos, and papers and often coming away confused.

I'm trying to present LDA in a friendlier framework for people who understand Python or can read straightforward code. I'm assuming you know the basics of code, random number generation, and sampling from probability distributions. I won't explain how sampling works. I hope I'm not adding to the large body of confusing literature on these topics; there's already too much of that.

We'll start with basic clustering and build toward latent Dirichlet allocation. One more thing: I won't explain how to do statistical inference on LDA. That's a separate problem. I'll explain the model, its assumptions, and how it represents data, rather than how to fit it to data.

### From clustering irises to a generative model

[04:17](https://www.youtube.com/watch?v=_R66X_udxZQ&t=257s) Consider measurements from Fisher's Iris data for two types of iris.

If we didn't know which kind of iris each measurement came from, could we divide the data into two clusters in an unsupervised way? We could use the eyeball method: it looks like there are two modes, so draw a line between them and see whether that correctly clusters the data. Dividing one-dimensional data with a line is what we'd call a discriminative model. It separates the data into two classes.

That doesn't tell us what distributions the data might have come from. I was going to say it makes no assumptions about the data's distribution, but that's probably not true. Here are the actual two classes Fisher collected. We can start thinking about a generative model: without knowing those classes, can we make assumptions about the distributions that might have generated the data? A Gaussian mixture model, available in PyMC or scikit-learn, assumes each cluster is generated from a Gaussian distribution.

Inference asks which Gaussian distributions generated the clusters. We're modeling how the data was generated, rather than only trying to separate it. We can simulate that generative process in Python. That's central to this talk, and we'll build it up until we can simulate latent Dirichlet allocation.

Assume fifty-fifty mixture proportions: half the observations go into each cluster. Supply means and standard deviations, then write Python code to sample a hundred observations from the two distributions.

For each point, we effectively flip a coin to choose the iris type, then generate its sepal length from the corresponding normal distribution. SciPy lets us supply the mean and standard deviation. We append the result to a list.

### Sampling model parameters

[07:28](https://www.youtube.com/watch?v=_R66X_udxZQ&t=448s) Plotting that gives data looking somewhat like the original. We're trying to replicate that dataset by generating observations from normal distributions. Moving to a Bayesian context, we often represent the mixture proportions, means, and standard deviations as distributions themselves rather than fixed values. We can model the mixture proportions—the fraction of points in each class—with a Dirichlet distribution. Think of it as a distribution over discrete probability distributions.

In two dimensions, drawing from a Dirichlet distribution is like generating a weighted coin whose weight can vary. The sample specifies that weight. We also draw our mean and standard deviation from normal distributions. The for loop stays the same, but its parameters now come from Dirichlet and normal distributions instead of being hardcoded. The generated data looks different because the parameters differ.

Running exactly the same code again gives different samples and a different-looking histogram. In a sense, you can think of the histogram itself as a sample from a distribution. Each run samples a new histogram.

That's a generative model for clusters: data could be generated by this process into two Gaussian clusters. To fit the model to data, we reverse the process. We start with points whose cluster assignments are unknown. We want to find each point's cluster and potentially the parameters: mixture proportions, means, and standard deviations.

How to do that is another whole talk, but that's how a generative model is used to fit data. You can do it with PyMC. I have a notebook walking through much of the math; look at that or talk to me if you're interested.

### Discrete clusters with emoji

[10:28](https://www.youtube.com/watch?v=_R66X_udxZQ&t=628s) I say there's nothing inherently special about the normal distribution, which is an utter lie! For a generative model like this, though, we don't have to sample our observations from a normal distribution. We could use any distribution. Here I'll sample a snake, panda, or bar chart from a discrete distribution over three items. Imagine flipping a three-sided coin or rolling a three-sided die, in whatever dimension makes that feasible.

There's a 30% chance of choosing the first cluster and a 70% chance of choosing the second. The code includes a third cluster, which is a mistake in this two-cluster example. For each observation, first choose a cluster with that biased coin.

The coin has a 30/70 split. Then I draw a data point from the distribution corresponding to the chosen cluster. For the 30% outcome, I use the first distribution; for the 70% outcome, the second. You could say the third has zero probability of being chosen.

I sample snake, panda, or bar chart from the chosen distribution. Running the code produces data like this: the first cluster has many snakes, a few pandas, and many bar charts; the second has a handful of snakes and otherwise pandas.

About 30% of the points are in the first cluster and 70% in the second. Without those cluster assignments, could we work backward and infer them? We'll set inference aside. Again, we can take a Bayesian approach: instead of hardcoding the distributions, sample them from a Dirichlet distribution. Mixture proportions and cluster distributions are still vectors representing probabilities, but now we draw those vectors from the Dirichlet distribution.

We can generate data again. This time the first cluster is tiny—one snake—and the second contains everything else. This model isn't especially useful on its own; it's an intermediate step between a Gaussian mixture model and latent Dirichlet allocation.

### The bag-of-words assumption

[13:49](https://www.youtube.com/watch?v=_R66X_udxZQ&t=829s) Let me pause for the bag-of-words assumption. We're modeling discrete things that could be emoji or words. The order in which we generated them is irrelevant to this model. If we tried to infer the model, we could shuffle the snakes, pandas, and bar charts and it wouldn't care. That may make sense for emoji, but with words it starts to matter.

This may look familiar: 'Beautiful is better than ugly. Explicit is better than implicit. Simple is better than complex.' It's the Zen of Python.

The bag-of-words assumption treats that string as equivalent to: 'A, although, although, although, ambiguity, and, are, aren't.' That appears far less meaningful, but it's an assumption you're making with latent Dirichlet allocation. Hopefully I'll come back to that.

### Generating documents with one topic each

[15:18](https://www.youtube.com/watch?v=_R66X_udxZQ&t=918s) Now let's move from two clusters of observations to documents, or grouped data. We still have our three-term vocabulary: snake, panda, and bar chart. The plotting code uses text labels because Matplotlib doesn't handle emoji very nicely yet.

I'll create topics called sunny and cloudy. Each is a distribution over the vocabulary: a discrete distribution from which we draw a word. That's how latent Dirichlet allocation understands a topic. A topic is a distribution over words.

A document being about a topic means its words have probabilities of coming from that topic's distribution. The mixture proportion describes the share of documents about each topic: 70% cloudy and the remainder sunny.

Within each topic is a distribution over words. Cloudy mostly involves snake, though the names don't necessarily have any natural connection. Sunny mostly involves bar charts and pandas. Again, I can describe a generative model using these topics.

For each document, flip a coin to choose a topic. Sample the document length from a Poisson distribution. For each word, sample from the chosen topic's distribution over words.

Drawing each word from the chosen topic gives us five cloudy documents, mostly snakes, and five sunny documents, mostly pandas and bar charts. We could call this a topic model. We could feed it documents using words instead of emoji and ask which topic each document is about and how words are distributed within each topic. It's not quite latent Dirichlet allocation yet. In LDA, we want documents to contain multiple topics, rather than the single topic per document we have here.

Before moving to LDA, here's the inference problem for this simpler model. Given documents, we want to find the topic corresponding to each. If you've read this literature, you've probably heard about latent variables.

Each document has a topic that we don't yet know. Latent basically means unknown. We want to find that variable through statistical inference, along with the distribution of topics across all documents and the definition of each topic. Remember, a topic is a distribution over words, like a weighted n-sided die whose sides correspond to words.

We want to find the weights on that die. But the model has limitations, including the big one we've mentioned: one topic per document.

Books, reports, and other documents usually discuss multiple topics. We also assume word order is irrelevant; unfortunately, that won't improve for now. Finally, we assume we know how many topics to look for. That number is fixed in this model.

### LDA: a topic for every word

[20:53](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1253s) Can we address the single-topic limitation by sampling a topic for every word? I'll reuse the topics variable we generated earlier: word distributions for the topics. I want to generate ten documents. For each, I first generate its length, doc_length.

Then I generate the mixture proportions describing how topics are mixed within that document. It's a discrete distribution over two topics, so it's two-dimensional. For every word, I now use a two-step process. First I choose a topic represented by an integer corresponding to one of the two fixed topics we already have. Then I draw a word from that topic. To recap, for each document I first decide its length by sampling from a distribution.

I decide how the topics are distributed within it. Then, for each word up to that length, I choose a topic for the word. That topic is a distribution over words, represented by word_dist. This takes two lines because random.choice can't sample from a list of lists.

It can basically sample from a list of integers. I then choose a word from the topic and append it to the document. This is a generative process for latent Dirichlet allocation. With LDA, we're assuming documents were generated according to this process.

Running it generates documents like these. Document one has words from sunny and cloudy. We carried the topics over from before: cloudy is mostly snakes, and sunny is mostly pandas and bar charts.

Document lengths and topic mixtures vary. Documents four and nine happen to contain only one topic; the others mix topics. You might say these don't look like documents. One reason is that they use emoji rather than words, which we could replace with readable words.

Another reason is that I've grouped the words or emoji into two rows by their generating topic. They don't look like sentences. If you noticed that, good: sentences are a meaningless concept to latent Dirichlet allocation. You could also shuffle the word order.

The words are generated independently of one another. You could parallelize that and produce them in any order. LDA knows nothing about their order. It's a strange way to write documents, but it illustrates our assumptions and what the model can recognize.

### One word can belong to different topics

[25:13](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1513s) There's a subtle, powerful property. The grammatically correct sentence 'Buffalo buffalo Buffalo buffalo buffalo buffalo Buffalo buffalo' uses the same written word in several senses. Despite the limitations I've described, a word in LDA doesn't correspond one-to-one with a topic.

A word such as buffalo could come from several topics. In theory, with sufficiently rich data, LDA could recognize different senses of the same-looking word and assign them to different topics. One use refers to Buffalo the city, another to the animal; it might distinguish those. That's a subtle but important property separating LDA from more naive topic-finding methods.

### Working backward: the inference problem

[26:52](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1612s) For LDA inference, we start with a collection of documents. Their words are known, but their topics aren't. For every word in every document, we want to find which topic generated it.

We also want each document's distribution over topics and each topic's distribution over words. That's the statistical inference problem. LDA implementations in MALLET, gensim, or Python's lda module take documents and try to find the parameters that generated them.

My goal is to help you understand what those output parameters describe. They're parameters of this generative model. When interpreting them or deciding what action to take, be careful not to assume they're doing something they aren't. The model is complex in some respects, but it makes naive assumptions about documents. We're essentially generating them by flipping n-sided coins.

Perhaps you wonder whether this whole talk was generated by flipping n-sided coins. Human communication is much more complicated. The model is complex on one level and an extremely simplistic treatment of language on another.

### Limitations and further reading

[29:47](https://www.youtube.com/watch?v=_R66X_udxZQ&t=1787s) You can perform inference mathematically with Gibbs sampling, other MCMC methods, or variational inference, and implementations are available online. We addressed the single-topic-per-document limitation, but word order remains irrelevant. Hannah Wallach's dissertation was on this topic.

You can look it up. In my opinion, theory in this area has progressed much faster than practical implementations, and I don't know many implementations of her ideas. LDA also assumes we know the number of topics. I haven't emphasized that much, but these libraries require you to supply the topic count in advance. As with k-means, that's a huge assumption.

To extend the model beyond that, the main approach is a hierarchical Dirichlet process. I have an implementation called HDPLDA on GitHub and available through Conda. Talk to me first if you're interested in using it: the mathematics is very difficult.

It makes sense in theory but is extremely hard in practice. LDA has other limitations too. David Blei, who did much of the foundational research, wrote an unusually clear 2012 Communications of the ACM review of probabilistic topic models.

If this talk makes you want to use LDA, read that paper and think about its discussion of limitations. In Python, many people know gensim, though I haven't had great success with it. Allen Riddell, @ariddell on Twitter and GitHub, has a package called lda. It's a relatively fast Cython implementation, easy to use, with low overhead, and installable through pip. I recommend it.

My abstract promised visualization, which I'm not covering, but look at Ben Mabey's pyLDAvis, also installable through pip. Two more resources: Edwin Chen's blog post Introduction to latent Dirichlet allocation takes an approach somewhat analogous to this talk and is a helpful read. For the mathematics of inference, Finding Scientific Topics by Thomas Griffiths and Mark Steyvers is a good starting point.

### Questions: applications and evaluation

[33:29](https://www.youtube.com/watch?v=_R66X_udxZQ&t=2009s) **Audience member:** Thank you for the talk. Beyond clustering documents, what are some practical applications of topic modeling?

You're assuming clustering documents is a practical application, which is debatable! People have extended this to images.

I don't know much about image applications, but finding topics or scenes in images seems interesting. The theoretical literature also discusses genetics, such as patterns in DNA, though I know nothing about genetics. Some people here are using LDA to cluster binary files.

I spoke with them yesterday about malware detection, an application I hadn't considered.

**Audience member:** What about actual text examples?

**Audience member:** What are other practical applications of LDA in text analysis?

I'm not really an expert on that. One answer is to use each document's topic distribution as a low-dimensional representation of the document.

Suppose you have ten topics. Each document has a probability vector describing its distribution over those topics. Think of that as projecting documents into a ten-dimensional space. You take relatively unstructured data, or ragged arrays, and represent it in a lower-dimensional space that hopefully describes some behavior of the documents. That could be a preprocessing step for other algorithms.

**Audience member:** Is it possible to assume a correlation between topics?

That's a good observation: this model assumes a lot of independence.

People developing unsupervised Bayesian models love discussing how easy it is to extend them or embed them in more complex models. The problem is the obscenely difficult mathematics of inference. You can make your generative model arbitrarily complex, but how do you reverse it? I'm sure papers discuss correlations between topics, but the developers never provide decent implementations for doing the inference.

So the answer is yes and no, maybe. It's frustrating if you've worked at that boundary between theory and practice.

**Audience member:** You can apply the model to any collection of documents, even if they have no topic structure. How do you know how well it works on a dataset? Do you have metrics?

The best approach I know is to look at the topics and judge whether they say something meaningful and relevant to the data. Without human knowledge of what might make sense, that's a hard question.

You could develop metrics, as with k-means, but ultimately how well it's working is somewhat subjective. I think you have to evaluate it on those terms.

### Resources

- [Talk notebook and simulation code](https://github.com/tdhopper/pydata-nyc-2015)
- [David Blei: Probabilistic Topic Models](https://www.cs.columbia.edu/~blei/papers/Blei2012.pdf)
- [Griffiths and Steyvers: Finding Scientific Topics](https://doi.org/10.1073/pnas.0307752101)
- [lda: topic modeling with Gibbs sampling](https://github.com/lda-project/lda)
- [pyLDAvis: interactive topic-model visualization](https://github.com/bmabey/pyLDAvis)
