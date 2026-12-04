---
title: Introduction to Scikit-Learn
slug: scikit
aliases: [/blog/scikit/]
portfolio: true
date: 2013-01-21
description: Talk from the Research Triangle Analysts meetup on Scikit-Learn
Thumbnail: /projects/scikitlearn.png
tags:
 - python
image: preso.png
youtube: "2kx19t8bNMU"
---

Read the [edited transcript](#transcript) below, with a summary, chapter headings, timestamp links, and downloads.

I gave a talk at a recent Research Triangle Analysts meetup on scikit-learn, the excellent machine learning library for Python. You can see the [IPython notebook that I presented from](http://nbviewer.jupyter.org/format/slides/github/tdhopper/Research-Triangle-Analysts--Intro-to-scikit-learn/blob/master/Intro%20to%20Scikit-Learn.ipynb).

{{< youtube "2kx19t8bNMU" >}}

## Transcript

**Recording length: 1:23:05.** [Watch on YouTube](https://www.youtube.com/watch?v=2kx19t8bNMU) · [Download edited transcript (text)](/transcripts/2kx19t8bNMU.txt) · [Download automatic captions (SRT)](/transcripts/2kx19t8bNMU.srt)

Generated with AssemblyAI and edited for readability, preserving examples and Q&A. Summaries and headings are editorial additions; brackets mark unclear passages. Timestamp links open the video. Automatic captions may contain recognition errors. Technical descriptions and advice reflect the time of the talk.

### At a glance

- scikit-learn uses a consistent interface across classifiers, clustering, dimensionality reduction, and feature selection.
- Pipelines combine preprocessing and modeling, including examples with text and mixed categorical and numerical data.
- Cross-validation and parameter search can evaluate whole pipelines, helping avoid misleading results from selecting features before validation.

### Introductions and runnable IPython slides

[00:00](https://www.youtube.com/watch?v=2kx19t8bNMU&t=0s) **Melinda (host):** I'm going to let Tim introduce his talk, and I'm really looking forward to it.

[00:04](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4s) **Tim Hopper:** Thank you, Melinda. It's fun to come here. I guess I've been coming for a year and a half or so. It's fun to actually know people, which I didn't for a while. I know a lot of faces and even some names now, which is exciting.

[00:19](https://www.youtube.com/watch?v=2kx19t8bNMU&t=19s) **Tim Hopper:** If this works, that would be great. Okay. Oh, errors already. Well, I guess back to this first slide.

[00:30](https://www.youtube.com/watch?v=2kx19t8bNMU&t=30s) **Tim Hopper:** I actually made these slides in an IPython notebook, which I'm happy to tell you more about later if you don't know what that means. It's the first time I've ever done that. Last time I gave this presentation with code in it, I was copying code into PowerPoint, and it ended up being filled with errors and discrepancies and various things. This is pretty cool because all these slides are actually runnable code. You can get the notebook on GitHub and run everything in here. This is a new feature in IPython 1.0, which, if you use IPython, you probably have by now. It doesn't work in 0.13, which is the older version. As of Monday, I'm a software engineer at a startup called Parse.ly.

[01:22](https://www.youtube.com/watch?v=2kx19t8bNMU&t=82s) **Tim Hopper:** We do analytics for news websites. Until last week, I was a data scientist at RTI International. My old boss Gail is here and she's hiring, so if you're looking for a job, come talk to her. If you know some Python, she'll be very excited to talk to you. She's a very nice lady, so you should talk to her anyway.

[01:46](https://www.youtube.com/watch?v=2kx19t8bNMU&t=106s) **Audience member:** And I didn't fire him.

[01:48](https://www.youtube.com/watch?v=2kx19t8bNMU&t=108s) **Tim Hopper:** She didn't fire me. In fact, she almost cried when I left.

[01:52](https://www.youtube.com/watch?v=2kx19t8bNMU&t=112s) **Audience member:** I did.

### Why scikit-learn: documentation, design, and Python

[01:53](https://www.youtube.com/watch?v=2kx19t8bNMU&t=113s) **Tim Hopper:** What is scikit-learn? It's a machine learning library in Python. We'll talk a little more about what that means. Brian Shepard is here.

[02:05](https://www.youtube.com/watch?v=2kx19t8bNMU&t=125s) **Audience member:** Already?

[02:06](https://www.youtube.com/watch?v=2kx19t8bNMU&t=126s) **Tim Hopper:** [Beginning of remark unclear.] About how he doesn't like Python. To appease R programmers, I'll start by saying scikit-learn is as if Hadley Wickham had written a machine learning library for Python. From a software perspective, it's as satisfying to use as Hadley Wickham's tools in R. Hopefully that'll calm Brian down a little.

[02:35](https://www.youtube.com/watch?v=2kx19t8bNMU&t=155s) **Tim Hopper:** These are the categories on the scikit-learn website. I apologize for the text size; there's really nothing we can do. Classification, regression, clustering, dimensionality reduction, model selection, and preprocessing. One thing we'll discuss is scikit-learn's incredible documentation. I know people who are teaching themselves machine learning by going through it.

[03:03](https://www.youtube.com/watch?v=2kx19t8bNMU&t=183s) **Tim Hopper:** These break down those categories.

[03:10](https://www.youtube.com/watch?v=2kx19t8bNMU&t=190s) **Tim Hopper:** Oh, bother. Okay, so why scikit-learn? This is plagiarized straight from a pretty good blog post I think is on the O'Reilly blog: six reasons why [name unclear] likes scikit-learn.

[03:27](https://www.youtube.com/watch?v=2kx19t8bNMU&t=207s) **Tim Hopper:** One is commitment to documentation and usability. Usability is what I want to talk about now: it's a nicely designed piece of software, but the documentation is excellent too. As he says, it's something for others in the open-source community to emulate. The models are chosen and implemented by a dedicated team of experts. Smart, talented people develop scikit-learn, and a number have Ph.D.s in machine learning.

[04:00](https://www.youtube.com/watch?v=2kx19t8bNMU&t=240s) **Tim Hopper:** A number are Ph.D. students in machine learning. I meant to include a link to the contributors list on GitHub. It's a very smart group. If you're interested in scikit-learn and you're on Twitter, find and follow the developers. They're active and interesting to follow.

[04:16](https://www.youtube.com/watch?v=2kx19t8bNMU&t=256s) **Tim Hopper:** Scikit-learn covers most machine learning tasks. That may be debatable, among other reasons because defining a machine learning task is hard. But it does a lot of machine learning. Arguably, one limitation is that there isn't much neural network stuff.

[04:37](https://www.youtube.com/watch?v=2kx19t8bNMU&t=277s) **Tim Hopper:** You can decide for yourself whether that's a limitation or a blessing. There's minimal neural network implementation and thus minimal deep learning implementation. But from a more traditional machine learning, data mining perspective, there's a lot in there. Python and PyData: scikit-learn is built in Python, a general-purpose language, which arguably sets it apart from R as a more domain-specific language. Python has a very robust selection of open-source libraries. You can not only build your machine learning library, but build your web server to deploy a website that runs this machine learning model you want. You can do natural language processing. You can build a GUI on your computer if you want.

[05:43](https://www.youtube.com/watch?v=2kx19t8bNMU&t=343s) **Tim Hopper:** In theory, you can do almost anything from a general programming perspective with Python, and you can embed scikit-learn in that. PyData, more specifically: Python over the last few years has really grown in terms of specific tools for data analysis and data manipulation. The pandas library, if you've been around Python at all, you've probably heard about, if not used. It's a DataFrame implementation, copying what R has natively and then extending it in some ways, though there may be limitations in that it's not a native data structure like R has with data frames. But it's a very powerful tool. There's some amount of plotting libraries for Python. I think that's still an area where R is doing better, but that's a fast-changing domain. It looks like in the future we'll have cross-platform, cross-language plotting tools. In general, there's an ever-growing and very good toolset for doing data analysis in Python.

[07:02](https://www.youtube.com/watch?v=2kx19t8bNMU&t=422s) **Tim Hopper:** Focus: scikit-learn has some goals that they're devoted to. While it's a very broad library, they've tried to keep on focus and not get distracted by things that don't really make sense in the library. Among other things, they've tried to keep the tools fairly general-purpose but extensible. If you want to apply it to some domain, that's up to you as the programmer, applying models across different domains. This is also maybe a debatable point: scikit-learn scales to most data problems. You have memory limitations with Python.

[07:45](https://www.youtube.com/watch?v=2kx19t8bNMU&t=465s) **Tim Hopper:** That's changing, as you can go on EC2 now and get a machine with 128 gigs of RAM or something, just from the comfort of your living room, and run your code on that machine remotely. This guy, whose Twitter handle is @bigdata, says scikit-learn scales to most problems, so I'm sure he must be right. But I think that's a partial truth, I guess is what I'll say. There's more and more you can do, but that's not infinitely true.

[08:31](https://www.youtube.com/watch?v=2kx19t8bNMU&t=511s) **Tim Hopper:** Some problems call for distributed solutions, and scikit-learn isn't really at this point your solution for that.

[08:38](https://www.youtube.com/watch?v=2kx19t8bNMU&t=518s) **Audience member:** I think you can use joblib with scikit-learn too.

[08:42](https://www.youtube.com/watch?v=2kx19t8bNMU&t=522s) **Tim Hopper:** Yeah, right, and I don't actually know a lot about that. Maybe if there are more questions you can say something. There are various ways to—

[08:53](https://www.youtube.com/watch?v=2kx19t8bNMU&t=533s) **Audience member:** Joblib actually comes packaged with scikit-learn.

[08:56](https://www.youtube.com/watch?v=2kx19t8bNMU&t=536s) **Tim Hopper:** There are ways beyond native scikit-learn to extend it to distributed systems. Two things this talk is not: one, an introduction to Python. There are good resources for that, and I don't think this is the time or place. If you've programmed at all, you should be able to follow the code reasonably well.

[09:28](https://www.youtube.com/watch?v=2kx19t8bNMU&t=568s) **Tim Hopper:** The other thing: this isn't an introduction to machine learning. If you don't know a lot about machine learning, I'm probably going to use some terminology you don't understand. I would ask you to try to pay attention and pick up the things you do understand. If you want to learn machine learning, reading the documentation of scikit-learn actually isn't a terrible place to start. Instead, what I want to talk about is why I think scikit-learn is a nicely designed piece of software and why that design is conducive to solving machine learning problems in an elegant way, in statistically valid ways, and in ways that are nice to program. We're going to look at that.

### A first classifier with the Iris dataset

[10:23](https://www.youtube.com/watch?v=2kx19t8bNMU&t=623s) **Tim Hopper:** Here's a basic example of what you can do with scikit-learn. Through the datasets submodule, you can get datasets built in on disk or download them from the internet. This is Fisher's iris data, which most people probably know. I'm selecting the first two iris types, target equals zero and target equals one.

[10:51](https://www.youtube.com/watch?v=2kx19t8bNMU&t=651s) **Tim Hopper:** It's a binary classification problem. We have four different measurements of some flowers that were collected a hundred years ago, and we want to predict which flower these four measurements describe without knowing the flower type. The first five rows look like this. The four measurements on the first flower measured are 5.1, 3.5, 1.4, and 0.2. All these first five rows are flowers of type zero.

[11:22](https://www.youtube.com/watch?v=2kx19t8bNMU&t=682s) **Tim Hopper:** I think in the official Fisher's data, it has the names of the iris species, but I don't know them. What can we do? We can say, I want to create a linear discriminant model to discriminate between two classes. I want to take my X matrix, which is my measurements of the flowers, and my y vector, which is the classes, the output of the model. I'm going to fit that linear discriminant model to this data. Everyone cringes as I then use that model to predict the data I just trained the model on, and we find we get this perfect confusion matrix. The model can perfectly predict which class each flower is in.

[12:15](https://www.youtube.com/watch?v=2kx19t8bNMU&t=735s) **Tim Hopper:** That's bad statistics, but you can see that's at least a good linear discriminant model that seems to be training correctly. Something that may be unclear from a programming perspective is that Python is object-oriented. All this information is living inside this lda object, which is an instance of the capital LDA class. When you train the model, all that information is living inside this lda, which is why I'm not catching anything after I call this method to fit the model. Then there's a method on the model called predict. Once I've trained it, I can predict from it.

[13:05](https://www.youtube.com/watch?v=2kx19t8bNMU&t=785s) **Tim Hopper:** Any questions about that?

[13:07](https://www.youtube.com/watch?v=2kx19t8bNMU&t=787s) **Audience member:** Are those methods pretty standard through scikit that you have a fit method and a predict method?

### The common API: fit, predict, transform, and score

[13:11](https://www.youtube.com/watch?v=2kx19t8bNMU&t=791s) **Tim Hopper:** I'm glad you asked, Ryan. I didn't even pay Ryan to ask that. scikit-learn has a nice implementation with four main interfaces. Interface is an object-oriented programming term that doesn't actually apply to Python.

[13:31](https://www.youtube.com/watch?v=2kx19t8bNMU&t=811s) **Tim Hopper:** You don't have interfaces in the Java sense or C++ sense in scikit-learn. But these are basically classes you inherit from. Everything you create in scikit-learn implements these in some kind of way. Almost everything in scikit-learn has a fit method, and a fit method—we'll talk about more—is what makes something an estimator. You can fit this model, and we'll see 'model' gets used very generally, to the data. Then you can do some kind of inference given that fit. Things can also be predictors. Given a fit model, you can call predict on some data without targets, outputs, or dependent variables, and you can predict based on the model you trained.

[14:37](https://www.youtube.com/watch?v=2kx19t8bNMU&t=877s) **Tim Hopper:** This data here, unlike the example I just did, doesn't have to be the same data you fit the model on. It just has to be in the same shape, the same number of columns in your matrix. You can also transform things. What might be a transformation? If you do a principal component analysis and select less than all your columns, the best principal components, you might transform—in that case project—your data onto the principal components.

[15:13](https://www.youtube.com/watch?v=2kx19t8bNMU&t=913s) **Tim Hopper:** Another thing is variable selection: say, give me the best variables, and get a new matrix based on the variable selection. We'll see there are some slightly more complex transformations you can do. The final thing you can do—and Mrs. Stanley, my tenth-grade English teacher, wouldn't be happy about the first three words ending in R and the last one not ending in R—is be a model. A model is basically implementing the score function, which is a way, given this estimator we've trained, to get some kind of score as to how good the estimator is.

[15:59](https://www.youtube.com/watch?v=2kx19t8bNMU&t=959s) **Tim Hopper:** The rest of the talk is mostly going through what these things look like, how these play out, and how these become valuable. Looking at scikit-learn this way, though there's some discussion of it in the documentation, isn't really how it's presented as a tool. This isn't the first thing people talk about. But if you understand this, it allows you to use scikit-learn in its fullest capacity in powerful ways, writing elegant and small amounts of code to solve problems. The big picture of what I'm here to say is that making things work in this paradigm is a well-thought-out programming decision: something that could be emulated and taken advantage of in writing in scikit-learn.

[17:07](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1027s) **Tim Hopper:** To me this is a difference between using scikit-learn and doing machine learning tasks in R. I'm very comfortable in R, but I've never come across anything in R which is a unified framework of machine learning. You have this nice repository of R libraries. If you want a random forest, a logistic regression, a neural network, anything, you can always go and find that. Often install.packages works much better than pip install in Python, so you can get your thing installed very quickly. But you almost without exception have to go read the documentation and understand how that library works in R: what shape does my data need to be to go in, what am I getting out of it, et cetera. If that works for you or for your given problem, that's great. In general, I've become attracted to this clean interface in scikit-learn. If it has the models you need, you can write code that for very different problems might look very similar to the code you wrote for the last problem. You can implement a random forest regression that looks very similar to the logistic regression you just did.

[18:41](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1121s) **Tim Hopper:** Maybe all you need to change is your estimator object, this obj. You can also do dimensionality reduction or preprocessing that looks exactly like fitting your model. That's pretty cool, and we'll see some neat effects in a minute. Any questions?

[19:04](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1144s) **Audience member:** Does it have tools for diagnostics? That's a strength of R: you fit a regression model, and its conclusions may be invalid because of an assumption violation. There are lots of diagnostics to find that out.

[19:19](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1159s) **Tim Hopper:** I'm not sure I have a good answer for you. I'm not a statistician, so I don't have to worry about that.

[19:27](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1167s) **Audience member:** That's scary.

[19:28](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1168s) **Tim Hopper:** Yeah, I'll work for you anywhere, Gail.

[19:36](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1176s) **Tim Hopper:** I think that's a good question. It's something I'd like to explore more and have a better answer for you. I don't know off the top of my head. Anybody else have a comment on that?

[19:49](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1189s) **Audience member:** Sorry, a question on that score.

[19:51](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1191s) **Tim Hopper:** Yeah.

[19:51](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1191s) **Audience member:** My familiarity with scikit-learn is there's a metrics package, and you load that and take your true and your predicted, and it gives you the score. Are you telling me that all the classifiers or regressors have scoring built into them, or are you just saying it in an abstract way?

[20:15](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1215s) **Tim Hopper:** If it has a score method, it has a default scoring function. You can choose a different metric from the metrics package or define your own.

[20:28](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1228s) **Audience member:** All right, each one has its own default scoring method.

[20:32](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1232s) **Tim Hopper:** I think for a continuous thing it would be an R-squared value, and maybe accuracy for discrete values.

[20:43](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1243s) **Tim Hopper:** But you have complete control over that.

### Estimators across supervised and unsupervised tasks

[20:48](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1248s) **Tim Hopper:** An estimator, we've already talked about, is something that implements the fit method. This is from the documentation: it fits a model based on some training data and is capable of inferring some properties on new data. I think the genius of scikit-learn is that almost everything is an estimator, and that doesn't just include statistical models. It does include statistical models: logistic regression, we can create a logistic regression model.

[21:26](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1286s) **Tim Hopper:** We could have added different parameters. The output from running this command prints the parameters it sets by default. Then you can fit a logistic regression to this X and y, still our iris data.

[21:43](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1303s) **Tim Hopper:** But we are by no means limiting ourselves to statistical models as that which implements the fit method. That was the supervised learning example. K-means, an unsupervised clustering method, also implements the fit method. We can create a K-means model. I want to tell it the number of clusters I have is two, because I know that's the case in this problem, and I can fit that to just my X data.

[22:19](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1339s) **Tim Hopper:** I don't need the y data.

[22:24](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1344s) **Tim Hopper:** That's nice: change a couple of words and you've changed from logistic regression to k-means.

[22:35](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1355s) **Tim Hopper:** Dimensionality reduction, as I've already talked about: you can create a PCA model, tell it the number of components you want to get out of the model is two, and call pca.fit exactly like we had done logistic_regression.fit, kmeans.fit. We are training our principal component model, which essentially means doing the SVD to figure out what our PCA model is. Again, very similar construction in our code.

[23:11](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1391s) **Audience member:** I have a question.

[23:12](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1392s) **Tim Hopper:** Yes.

[23:12](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1392s) **Audience member:** What does it do with missing data? Does it only operate—

[23:16](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1396s) **Tim Hopper:** Let's not talk about that.

[23:19](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1399s) **Audience member:** Another problem.

[23:20](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1400s) **Tim Hopper:** It's not as nice as it could be, but there are—

[23:28](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1408s) **Audience member:** Is it different from R in the way it works?

[23:30](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1410s) **Tim Hopper:** There's not just a generic way that R deals with missing data. That depends on what library you're talking about.

[23:45](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1425s) **Audience member:** It does have an estimator, a fit method for imputing data.

[23:48](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1428s) **Tim Hopper:** Yeah, you can do things like impute data, but probably—

[23:56](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1436s) **Audience member:** If you don't, I'm just wondering if it just deletes any record with missing data on one or more variables.

[24:02](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1442s) **Tim Hopper:** I'm not a hundred percent sure about that.

[24:05](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1445s) **Melinda (host):** It depends on the model.

[24:08](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1448s) **Tim Hopper:** Yeah.

[24:08](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1448s) **Melinda (host):** Only if you're using decision trees, but it probably would.

[24:13](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1453s) **Tim Hopper:** I'm sure there are better answers out there for that than I have. That's a good question. Something that's also interesting: with our logistic regression, we did logistic_regression.fit, and everything else since then has only needed the feature matrix. It's going to turn out to be important later that we can actually put a y vector in there anytime, even if it doesn't use the y vector.

[24:50](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1490s) **Tim Hopper:** The principal component analysis is completely unsupervised, but if you want to put a y vector in there, by all means, you're invited to. That is done largely for reasons we'll see later.

[25:10](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1510s) **Tim Hopper:** You can also do feature selection. If you want to select the k best features out of my four features, I can say SelectKBest, k equals three. Again, I can do fit. In this case we need y. We saw supervised learning, unsupervised learning, dimensionality reduction, and feature selection, all with almost the exact same code. You could do find and replace and change a few words in your code, and all of a sudden you're doing a very different operation.

[25:48](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1548s) **Tim Hopper:** In fact, this is just a variable, the first k_best. You could leave that variable. You could change SelectKBest to K-means, and you'd still have k equals three, and it would still run. A very small amount of change to solve a very different problem.

[26:10](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1570s) **Tim Hopper:** All right, that's estimators. Here's a summary of all four of those together to reiterate the similarity in the interface. Any questions about estimators?

[26:25](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1585s) **Audience member:** R has this complicated formula language that I'm sure you've used. It pertains to some models and not others. If you're fitting a regression model, you can have interaction terms. Here, I assume you need to include that in your estimator, or is there some way of—

[26:43](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1603s) **Tim Hopper:** There's a Python library called statsmodels that's been working on a formula tool. Though, just by the language construction, it's not quite as clean as R, because that's standard R.

[27:01](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1621s) **Audience member:** Yeah.

[27:02](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1622s) **Tim Hopper:** I actually don't do too much regression in scikit-learn, so I'm not a hundred percent sure. Anybody know a better answer to that? I didn't come prepared to answer any questions, apparently.

[27:19](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1639s) **Tim Hopper:** Except Brian's. In theory, in my mind anyway, you could implement a fit method that's doing that transformation for you so you don't have to create your matrix. But I'm not sure. I'm sure there are resources out there on how people address that. That could never be as nice in Python as it could be in R, by the fact you can just write random letters in the middle of the function in R without having quotes around it. In Python, it would basically have to be a string, or you'd have to instantiate a bunch of variables to do the formula with.

[28:09](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1689s) **Audience member:** Okay.

[28:10](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1690s) **Tim Hopper:** I know statsmodels has worked on doing that as strings, basically.

[28:16](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1696s) **Melinda (host):** That question does draw that bright line between machine learning and statistical modeling, right? scikit-learn is really machine learning, so inference doesn't seem to be its focus. It seems to be a lot of prediction. That's where it looks like that idea that you have an estimator, and out of that estimator you get a fitter—I've already forgotten all the terms.

[28:45](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1725s) **Melinda (host):** Right.

[28:46](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1726s) **Tim Hopper:** That's a good point. Although, from a machine learning perspective, you could think of a formula as building your features, from a purely pragmatic perspective—

[28:58](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1738s) **Audience member:** In R, that doesn't enable anything that isn't possible by other means.

[29:03](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1743s) **Audience member:** You can build all your features manually and get to the same place.

[29:07](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1747s) **Tim Hopper:** I won't deny it's a clean way to do that. If that's what you're doing, it's very nice. A question?

[29:19](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1759s) **Audience member:** What's kmeans.fit doing? To me, kmeans.predict would be more intuitive, because there's nothing to fit.

[29:29](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1769s) **Tim Hopper:** You still have to learn what your centers are, right? That's what it's doing.

[29:44](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1784s) **Audience member:** You fit, and then you [unclear].

[29:46](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1786s) **Audience member:** Oh, okay. So it's probably pulling out the centroids is what you're saying.

[29:49](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1789s) **Tim Hopper:** As soon as you fit it, you have the centers. You can say, tell me what the centers of my clusters are.

[29:56](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1796s) **Audience member:** And y is just thrown away, ignored there, right?

[29:59](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1799s) **Tim Hopper:** Yes, it is. That's for reasons still to come, so you won't leave the talk early. I think I have k-means here. What can you do with an estimator?

[30:18](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1818s) **Tim Hopper:** I thought I was done with estimators, but one more slide. Once you fit a logistic regression model, you can pull out its coefficients and think about log odds and how the measurements relate to the outcome. With k-means, you have the cluster centers. I said I have two clusters here.

[30:46](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1846s) **Tim Hopper:** These are the centers of those clusters in four-dimensional space. For principal components, you can get the explained variance from projecting into PCA space. There's an explained variance for each principal component. You could have gotten all four principal components too.

[31:14](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1874s) **Tim Hopper:** For SelectKBest, I'm saying get the one best feature, and I can ask what's the support. It's giving me a logical vector saying the third feature, the third measurement, is the best feature. Who's a good statistician and knows what the third measurement is?

[31:41](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1901s) **Tim Hopper:** Anybody could have just guessed, and everyone would have assumed that was correct. All right, that's it with estimators. Sorry for how small that font is, but it turns out the fit method is really just introducing us to the world that allows us to do prediction, scoring, and transformation. Among other things, you could think, 'Explained variance of the PCA is nice, but I actually want to get my PCA matrix out of that and be able to use that to train my logistic regression or something.'

### Prediction and transformation in practice

[32:19](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1939s) **Tim Hopper:** The next part of the API is the predictor. We can fit a logistic regression to the same data, X and y. I have two test instances, which I believe are the average values across both classes. Then we can predict which class they're in.

[32:44](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1964s) **Tim Hopper:** As we might expect, the average of class zero is in class zero, and the average of class one is in class one.

[32:55](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1975s) **Tim Hopper:** There's actually—I can't remember exactly, but I got burned here recently. They changed how they implemented something. I think predict always wants a matrix instead of a single vector. One time I was basically mapping the predict function over an array of vectors. After they changed something inside scikit-learn, that took way longer than if I called predict on the whole matrix. Moral of that story is, you want to try to predict as many things as you have to predict as possible. You want to do them all together as opposed to doing them in series.

[33:43](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2023s) **Tim Hopper:** That's kind of off topic, but probably a lot of hours wasted on debugging that. You can also predict the probabilities if the model supports that. Obviously not all models do. You can get the probability from the logistic regression. These rows sum up to one, so it's the probability of being in one or the other class.

[34:15](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2055s) **Tim Hopper:** I think that's done for consistency. It's annoying in the binary case, but consistent when you have more than two classes.

[34:26](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2066s) **Tim Hopper:** For some models, you have to enable this. With SVM models, you can sometimes tell it to do a little more computation and get probabilities. That's a predictor, which I think is straightforward. Another thing we can do is transform things.

[34:52](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2092s) **Tim Hopper:** We get this transform method, and what transform means depends on the particular model we're talking about. Typically, a transformer is not going to be talking about an actual learning algorithm. Though maybe PCA is a learning algorithm, transform doesn't make sense in the case of a logistic regression. But sometimes there are some surprises. Essentially anything can have a transformer if there's some way in which that makes sense. Sometimes there are transformers when you think there wouldn't be.

[35:32](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2132s) **Tim Hopper:** For PCA, if we want two principal components and want to project our data onto them, we want a matrix of those two components out. That's what we do: fit the model with X, then transform X, projecting into principal component space.

[35:56](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2156s) **Tim Hopper:** If something implements transform, it also implements fit_transform. Sometimes that doesn't matter other than to save you code. In this case, we have two lines of code instead of three. Sometimes there might be instances—and I don't know off the top of my head where this happens—where fit_transform is actually much faster than calling fit and then transform. There are instances where fit doesn't do anything, so transform and fit_transform are the same thing.

[36:37](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2197s) **Tim Hopper:** For example, if my transform operation always takes the first column of the data, you don't have to fit that. You already know what it means. The API still stays fairly consistent.

[36:57](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2217s) **Audience member:** I think the fit method doesn't do anything other than store things in the variables, and it lazily does it during the transform step.

[37:08](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2228s) **Tim Hopper:** When I showed the centers of the K-means and things, those are all computed by the fit method.

[37:18](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2238s) **Audience member:** Oh, okay. At least I've seen the code for the other supervised learning methods, and fit doesn't do anything.

[37:28](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2248s) **Audience member:** I don't know, maybe. I haven't seen K-means specifically.

[37:32](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2252s) **Tim Hopper:** I'm not a hundred percent sure about that. If I were to find the k best features, where k equals one, I can call fit and then transform, or I could have called fit_transform. I'm going to end up with this feature, which we know from looking previously is the third column. So that was the case.

[37:56](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2276s) **Tim Hopper:** The computation had already been done by the fit method before we called transform.

[38:02](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2282s) **Audience member:** When you say that it sets it up to be easily evaluated, then to look at it is to evaluate it, isn't it?

[38:10](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2290s) **Audience member:** Yeah.

### Scoring models and extending the API

[38:13](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2293s) **Tim Hopper:** I don't know. Let's not fight about it now. We can fight about it later. The fourth part of the API was the score function. I'm diverting here to using this dummy classifier.

[38:29](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2309s) **Tim Hopper:** A dummy classifier is used as a baseline classifier, and it's just randomly assigning outputs. I did that so I could get an accuracy of about fifty percent. I'm not sure if this data is linearly separable, but it's at least very close. I would just get a hundred percent accuracy with any model I put on this data, the two classes of Fisher's Iris data. By default, the score function is scoring for model or predictive accuracy.

[39:15](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2355s) **Tim Hopper:** We're just randomly guessing this is zero or one; we're going to get about fifty percent accurate prediction. However, as I was discussing previously, there are a lot of other built-in options for scoring functions you can choose from depending on your problem. You can also create a scoring function. You can define your score to be whatever you want it to be.

[39:53](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2393s) **Tim Hopper:** Any questions about the API? That brings us to maybe the penultimate section of the talk.

[40:02](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2402s) **Audience member:** I want to say that score is sometimes used to mean predict, so it's confusing. People talk about scoring a model and may mean generating predictions. They've twisted the language a little here.

[40:14](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2414s) **Tim Hopper:** Getting statisticians and machine learning people to talk to each other is hard enough, right?

[40:24](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2424s) **Tim Hopper:** And economists have their own language, so I—

[40:30](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2430s) **Audience member:** When you call the fit function, do any of the models that you're familiar with automatically do any cross-validation or subsetting within the fit?

[40:39](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2439s) **Tim Hopper:** Sometimes. We're going to talk about cross-validation here in a minute. I think random forests have some aspects of cross-validation in the model fitting. One of the nice things about the API that I'm not going to talk about a whole lot: you can build anything you want on top of this API. Then you can do computations in scikit-learn using other parts of scikit-learn as long as you're implementing the necessary parts of the API, the fit or the transform. If you wanted, you could also extend any model to include some amount of cross-validation in the model fitting.

[41:37](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2497s) **Audience member:** Sure.

[41:38](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2498s) **Tim Hopper:** What we'll see is that this API makes cross-validation extremely easy. You can do it outside model fitting very nicely.

[41:57](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2517s) **Audience member:** With the four methods you discussed, do the outputs have a specific class, like a scikit-learn class? Or is it a matrix or whatever is relevant for the output?

[42:09](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2529s) **Tim Hopper:** It's whatever is relevant. You always have the model object, which has a bunch of properties, but, for example, the transforms, I think almost universally their output is going to be a NumPy array or matrix. For those knowledgeable about Python, this is all built on top of NumPy. I tried to hide a print statement; this is one place I failed.

[42:43](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2563s) **Tim Hopper:** The word array here indicates that this is a NumPy array, the data structure.

### Combining operations with pipelines

[42:53](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2573s) **Tim Hopper:** I erred on the side of being a cleaner presentation as opposed to Pythonic in some ways. You'll see if you look at the full IPython notebook: for example, I hid all my import cells. There's a little more code actually involved than you'll see in the slides. All right, pipelines are something I used scikit-learn for quite a while before ever touching. After I started using them, I really regretted all the time I spent, particularly all the code I wrote to do things that pipelines handle very elegantly.

[43:38](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2618s) **Tim Hopper:** Pipelines are, in a sense, the big culmination of what this nice API does. If you've ever solved a machine learning problem, which I think a lot of people here have, or maybe even a statistics problem, you know typically you don't get a nice matrix of data and a nice vector of outputs and say, 'Here, your entire problem is just to find a model that does this prediction well.' If you participated in the early days of Kaggle, those are the only times you ever got problems that looked like that. You want to do some preprocessing, maybe some dimensionality reduction. You need to do some data cleaning. If you have text data, you want to run away. But if you can't run away, you'll see on the next slide this can even handle text data.

[44:32](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2672s) **Tim Hopper:** Pipelines let you combine multiple steps of a machine learning problem in one small piece of code. What does that look like? Say we have the same iris data, X and y. For some reason, we've decided on this model: select the three best features out of four, take just the best principal component, then fit a univariate logistic regression to that data. What can I do?

[45:15](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2715s) **Tim Hopper:** I can define this thing called a pipeline, which is a part of scikit-learn. A pipeline takes a list of operations, and in this case we're giving it these three operations: SelectKBest, PCA, and logistic regression. We also have to give each of those operations names, which we'll understand more in a minute. Then we have this pipeline object. If you ignore this part of the code, there's no data here.

[45:47](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2747s) **Tim Hopper:** All we're doing is defining this pipeline. There's nothing happening. We're just grouping three different objects together: SelectKBest, PCA, and logistic regression.

[46:07](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2767s) **Tim Hopper:** One thing to note from a Python perspective is that this is a list; it's not a set, in particular. The order matters. If you've used Enterprise Miner or another graphical machine learning thing, what we're doing is dragging on this SelectKBest block, dragging on the PCA block, and drawing an arrow from SelectKBest into PCA by making it the next one on the list. We're dragging our logistic regression and drawing an arrow in code form. Once you've done that, what you have is another scikit-learn estimator. We've taken these three things, which are estimators on their own, and created a pipeline. This pipeline is itself an estimator. What does it do as an estimator?

[46:58](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2818s) **Tim Hopper:** It implements fit. We can call pipe.fit and plug in our data. We haven't said anything about data up here. In particular, dimensions don't matter to this pipeline as long as the matrix and vector are conformable. It's also a predictor, because its last item is a predictor.

[47:24](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2844s) **Tim Hopper:** The logistic regression. Once we fit the pipeline, we can make a prediction.

[47:31](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2851s) **Tim Hopper:** I didn't do a confusion matrix, but you'll be happy to know that's perfectly predicted data, so it's not a great classifier.

[47:41](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2861s) **Melinda (host):** That is so slick, though. Three things I'm going to do, and—

[47:46](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2866s) **Tim Hopper:** We're just getting warmed up, [name unclear].

[47:50](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2870s) **Audience member:** Could you have chained that, though? Could you have let it evaluate? You know what I'm talking about? You've got your methods there. If you had passed SelectKBest the data, could you then have called the PCA components method on that?

[48:07](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2887s) **Audience member:** You know, dot PCAComponents.

[48:09](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2889s) **Tim Hopper:** For one, Python doesn't handle chaining well because it doesn't handle line breaks well like that. That's the Pythonic answer. Each of— No, it wouldn't work. This isn't JavaScript, Brian.

[48:42](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2922s) **Tim Hopper:** The fit function actually returns a copy of the object, and so—

[48:52](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2932s) **Audience member:** That's fine, I'll take your [word unclear]. It doesn't work. You can tell me over a beer later.

[48:54](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2934s) **Tim Hopper:** [Brief aside unclear.]

[48:59](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2939s) **Tim Hopper:** That's just not the Python way of things.

[49:08](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2948s) **Tim Hopper:** What is this doing on the inside? Every time you call fit on a pipeline, it's saying: take this data, pass it to the first item in my pipeline. What do I want that to do? Call fit and transform, or fit_transform. That's going to output something, a new X vector.

[49:28](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2968s) **Tim Hopper:** The y vector is going to stay the same. Call fit_transform on our PCA. We selected the k best and did fit_transform. We keep doing fit_transform all the way down the chain until we get to the last one. Logistic regression transform doesn't make sense, so in our last one we're just going to call fit, which is what we did here.

[49:47](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2987s) **Tim Hopper:** Typically, and it doesn't have to be this way, your last item is also going to be a predictor, some kind of supervised model. But I guess maybe 'typically' is wrong because if you want to do unsupervised, that's fine too.

[50:01](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3001s) **Audience member:** Your pipeline isn't full of methods; it's full of objects.

[50:04](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3004s) **Tim Hopper:** It is full of objects.

[50:06](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3006s) **Audience member:** When you call fit on that whole pipeline, it determines the appropriate methods to call on the objects inside it.

[50:14](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3014s) **Tim Hopper:** All this is doing is taking this object, calling the fit_transform method, and then passing it down. In good Python fashion, you can inherit from the estimator, transformer, and predictor, which is a nice way to do it. But I'm pretty sure all you actually have to do is implement this method, and it's going to look for that method, try to call it, and hope it spits out the right thing. It's not going to check; it's going to pass whatever it spits out onto your next node. One advantage, as I was saying a minute ago, is you can implement anything that has the fit method and toss it into your pipeline.

[51:08](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3068s) **Tim Hopper:** Something you might want to do then is implement an estimator, which is really some sort of transformer, to, for example, transform nonnumeric data into numeric data in your first step. I think maybe the next slide shows that. Any questions about this before—

[51:25](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3085s) **Audience member:** The fit function doesn't return anything; it just modifies the Python object?

[51:30](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3090s) **Tim Hopper:** It actually returns a copy of the whole estimator object, but fit doesn't return a matrix, for example.

[51:39](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3099s) **Audience member:** Because you don't assign anything to the variable.

[51:41](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3101s) **Tim Hopper:** That's correct.

[51:42](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3102s) **Audience member:** That's why you can't just chain dot, dot, dot in there.

[51:47](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3107s) **Tim Hopper:** It does return a copy of itself, meaning the whole estimator object. There is something returned, and you could come up with some ways of maybe chaining something, but that's not really what it's built for.

[52:02](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3122s) **Audience member:** What if you put a pipeline together, and somewhere in the middle it expects an array, but what you're passing in is defective?

[52:12](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3132s) **Tim Hopper:** It's going to throw an exception.

[52:13](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3133s) **Audience member:** But it won't throw the exception until you hit fit or predict?

[52:17](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3137s) **Tim Hopper:** It depends on where the error happens. Probably it'll happen on—

[52:24](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3144s) **Audience member:** I would expect it to blow up in the fit.

[52:25](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3145s) **Tim Hopper:** I think it'll happen on fit.

[52:27](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3147s) **Audience member:** Okay.

[52:27](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3147s) **Tim Hopper:** Rohit is maybe disagreeing with that, but I'm pretty sure.

[52:31](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3151s) **Audience member:** I mean, I don't know.

[52:34](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3154s) **Tim Hopper:** As is the Python way, everything's going to assume it's getting the right data, the right data structures, and it's going to keep passing it down. It's up to the programmer to ensure you're passing the right data. It's never going to be checking data types, for example. It's just going to try to find those methods you need. Any other questions on this?

### A text-classification pipeline

[53:03](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3183s) **Tim Hopper:** Something else we could do is a text-based pipeline. I spent a lot of time at RTI using scikit-learn for predictive analysis on text. As I said, it's terrible; avoid it if possible. But pipelines can save you tons of code.

[53:26](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3206s) **Tim Hopper:** I deleted a lot of code after I realized I should have been using pipelines. One of the famous examples in text prediction—there are about three text datasets all examples are based on—is newsgroup data. These are from Usenet groups. We can get this: fetch_20newsgroups is part of the datasets submodule in scikit-learn. We can get some news data and some targets.

[54:05](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3245s) **Tim Hopper:** Each post is from one—I'm not old enough to know, what do you call that? Group? Newsgroup, I guess. There are about eleven thousand different posts in here.

[54:29](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3269s) **Tim Hopper:** Here are the names of the twenty groups. Each post comes from one of them. Here's an example post: I have Win 3.0 and downloaded several icons and BMPs, but I can't figure out how to change the wallpaper and use the icons.

[54:53](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3293s) **Tim Hopper:** Any help would be appreciated. I think my mom wrote this this morning.

[55:06](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3306s) **Tim Hopper:** What can we do with that? I don't really want to go into a lot of the details of text analytics. If people have questions, I'd be happy to try to answer them. One thing you can do with text is count vectorization. You can think about each post: if you tokenize it, split it apart into words, you have a list of a bunch of words. You want to get that into some sort of matrix format so you can do prediction on it. One thing you can do is count the occurrences of words in that post and do this vector. Each cell in the vector represents a word, and the number in that cell is the number of times that word occurs in that document. You have as many columns as you have words in the whole eleven thousand different documents.

[55:58](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3358s) **Tim Hopper:** You get a lot of columns there. Just for the sake of memory, I said limit that to a hundred different words. I can't remember exactly how it determines how to [unclear]. Probably doesn't do the hundred most frequent because that would actually be bad, because you'd get a lot of 'a' and [unclear] and various capitalizations of those. This CountVectorizer is taking in a list of documents, a list of strings in the Python terminology—or something that behaves like a list with things that behave like strings, anyway. It's taking in a list of strings and outputting a NumPy matrix or just a numerical matrix.

[56:50](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3410s) **Tim Hopper:** We went from text to a matrix, which we're happier dealing with. Another thing you can do with text is normalize it using TF-IDF. If a word occurs frequently in every document, it's probably meaningless for classification. The word the occurs a lot in English. Its usage won't help you decide whether something is about atheism or Christianity. If it did, that would be an interesting paper.

[57:26](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3446s) **Tim Hopper:** You can normalize by term frequency, which is what we're talking about here, and then inverse document frequency. For each document, we want to divide by the—oh boy. Someone explain this? We're going to divide by how often it appears in the document, divided by—

[57:55](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3475s) **Audience member:** How frequently it appears in documents in general.

[57:59](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3479s) **Tim Hopper:** In your data. Log transformation, right. I wasn't prepared to talk about text analysis, but we're basically normalizing it to hopefully get better predictive power. We went from text through our CountVectorizer and got a matrix.

[58:23](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3503s) **Tim Hopper:** We put a matrix in, called fit_transform on it, and we got another matrix out of the same dimensions.

[58:29](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3509s) **Audience member:** Wouldn't you do TF-IDF first and then vectorize it afterwards?

[58:32](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3512s) **Tim Hopper:** You can't—

[58:33](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3513s) **Audience member:** Because once the words are gone, how are you supposed to do TF-IDF?

[58:38](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3518s) **Tim Hopper:** Every column still—

[58:40](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3520s) **Audience member:** It still has the words.

[58:40](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3520s) **Tim Hopper:** TF-IDF is a bag-of-words model, so it's just depending on word counts.

[58:47](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3527s) **Audience member:** Oh, just counts. So the vectorizer does that?

[58:50](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3530s) **Tim Hopper:** The count vectorizer is counting words.

[58:54](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3534s) **Tim Hopper:** In reality, if you're doing this in scikit-learn, you would call TfidfVectorizer, which is going to combine these two steps. But I wanted more code to talk about poorly. We went from text to a matrix to another matrix. If we have a matrix and know what categories these things are, maybe we can do some kind of prediction on that. In fact, we can do this gradient descent classifier. I'm actually not a hundred percent clear what that model does, but it works for multiple categories easily.

[59:32](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3572s) **Tim Hopper:** We can take in our matrix and our categories, these twenty different Usenet groups. We can call pipe.fit on our data, which is a list of documents, and our y value, which is a list of Usenet categories. We've trained at this point a predictive model on these text documents where we can just pass more text documents into pipe.predict. When you want to predict, it's going to pass it through the CountVectorizer, pass it through the TF-IDF transformer, and then call the predict method on this gradient descent classifier.

[1:00:19](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3619s) **Tim Hopper:** The alternative is to do all this manually, with tons of utility functions for transformations, getting text into the right format, and making sure columns always line up with the right words. You write tons of code, it's full of bugs, and you start banging your head on the desk. It's terrible; I've been through it. When you can instead write five lines to classify text, it's magical. This becomes even more important with cross-validation, which we'll discuss in a bit.

[1:01:02](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3662s) **Tim Hopper:** Maybe next. Any questions there?

### Working with mixed data in pandas

[1:01:07](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3667s) **Tim Hopper:** If you're not excited about this, you've clearly never done text analytics. This is a bit of an aside. If you've used pandas in Python and scikit-learn, you've probably been disappointed that scikit-learn doesn't handle pandas very well. pandas is a DataFrame, and you can have data in more formats than just a numerical vector. scikit-learn doesn't really have functionality to know how to deal with a pandas DataFrame. You still have to have your own step at the beginning to get your DataFrame into at least something that looks like a matrix.

[1:01:47](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3707s) **Tim Hopper:** It can still be a DataFrame, but you can't, for example, have categorical data typically as the input. In scikit-learn, you could have categorical data as long as you have all categorical data, but mixing it up doesn't work as well. This isn't part of scikit-learn natively: someone's built a Python module to help deal with this. It's a tool called sklearn-pandas, and it essentially tries to implement some of this scikit-learn API on something that works nicely with pandas DataFrames. I can have a DataFrameMapper that's going to map my DataFrame into a NumPy array. This is the same format as the pipeline, although the order doesn't matter so much, and you'll see in a minute. I'm saying this is just named 'pet'— Actually, this is selecting the column 'pet', and I want to binarize that column. What you can see is I went from cat, dog, dog, fish to a one in the first column for a cat, a one in the second column for a dog, and one in the third column for a fish. For my 'children' column, I want to scale that: subtract the mean and divide by the standard deviation, or whatever you need to scale for. For the salary, I want to do nothing, so I'm putting a Python None, which is like a null, passing it in.

[1:03:35](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3815s) **Audience member:** When you say pd, do you mean sklearn-pandas?

[1:03:41](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3821s) **Tim Hopper:** This is just a DataFrame. This DataFrameMapper is part of sklearn-pandas. I intended to hide as many modules as possible. pd is getting us a DataFrame object.

[1:03:57](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3837s) **Tim Hopper:** I created this DataFrameMapper. It's basically a fit_transform, or an estimator-transformer in scikit-learn terminology. I can add this mapper into a pipeline. I can map my data into this numerical matrix, which is what I have right here, and then pass that into a principal component analysis and get two principal components. I can call my pipe on this data. I've used the word 'data' several times here as a variable. This is a pandas DataFrame that has categorical and numerical data, and I can call pipe.fit_transform and get a principal—do you like that, Brian? Pretty cool.

[1:04:39](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3879s) **Audience member:** It's all right.

[1:04:40](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3880s) **Tim Hopper:** I can do principal component analysis on my mixed categorical and numeric data.

[1:04:51](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3891s) **Tim Hopper:** If you've used pandas and scikit-learn and haven't used this, I think it's pretty cool to see together. If you haven't used either one, it maybe isn't as interesting. This also saved me a lot of steps. Again, when you come to cross-validation, this is really valuable.

[1:05:11](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3911s) **Tim Hopper:** I have no idea how long I'm supposed to talk.

[1:05:13](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3913s) **Melinda (host):** You get another 15 minutes and then they come to take us away.

[1:05:18](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3918s) **Tim Hopper:** That was created by a guy whose name is @PaulGB on Twitter. If you've seen this map where Facebook did this friend-connection map, Paul actually made this when he was an intern— An intern at Facebook. He made this in R, and he's now a freelancer in Toronto. A super nice guy on Twitter, and he has fixed all the bugs I ever reported in sklearn-pandas, so I like him very much. This entire map was created by mapping friend connections on Facebook. He didn't draw any continents here. It just appeared out of the data, which is pretty cool.

[1:06:00](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3960s) **Tim Hopper:** Facebook data science recently made an updated version of this. This was a couple years ago.

### Cross-validation, grid search, and randomized search

[1:06:10](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3970s) **Tim Hopper:** We'll blast through the most important part in fifteen minutes or less. How can we use all this for model evaluation and selection? I keep talking about cross-validation; let's deliver something. I'm using another part of scikit-learn to create a random dataset, which is pretty cool.

[1:06:35](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3995s) **Tim Hopper:** I'd actually never used this until [unclear], but it's quite handy for demonstration purposes. I'm going to create a classification problem that has a thousand samples and forty features, forty columns. Only six of them are informative. The other thirty-four are random numbers that aren't correlated—I guess they're all random numbers, but not correlated to the outcome.

[1:06:56](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4016s) **Tim Hopper:** There are two outcome classes. Hopefully that makes sense. I'll build a simple pipeline to select the k best features. We'd hope the best number is six, because only six features are informative. Then we'll classify it with a naive random forest classifier.

[1:07:25](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4045s) **Tim Hopper:** What we can do with this pipeline is cross-validation on our model. I'm leaving out here that this is a well-defined model, and these all have—I guess SelectKBest needs a k value. Maybe it defaults to all of them. If you gave parameters to this, you could cross-validate and get a cross-validated score.

[1:07:55](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4075s) **Tim Hopper:** Jumping the gun a little bit, instead what we can do is get a cross-validated score on a whole bunch of models with different parameter configurations and pick the best model out of all of them. For example, this is why we had to name our parts of our pipeline. We can say, 'I want to try all these different k values.' 'select' is the name of my SelectKBest step in the pipeline: select__k. I'm going to try one, six, twenty, and forty.

[1:08:28](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4108s) **Tim Hopper:** 'classify' is my classify step, and the parameter I'm going to change is the number of estimators. This is the number of trees in your random forest. I'm going to try one tree, like a decision tree, ten trees, or a hundred trees.

[1:08:46](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4126s) **Tim Hopper:** I can take this pipeline, which you can think of as a class of models where you can change the parameters. I'm going to try all these different parameter combinations in this pipeline and cross-validate that. You can give as much specification as what kind of cross-validation you want. It probably defaults to three-fold or ten-fold or something like that, but there are powerful cross-validation generators depending on what makes sense for your problem. I can search across all the possible parameter configurations and find out which one's best. This, again, GridSearchCV is an estimator.

[1:09:33](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4173s) **Tim Hopper:** It implements fit. It's going to implement fit, in fact, on a whole bunch of separate models. If I have four parameters here and three parameters here, how many different models do I have? Right, twelve models. Four times three, not four plus three, which is important. I can fit this, and it's going to try all these different models and cross-validate it. It's going to fit every model multiple times and score it on the cross-validation holdout sets.

[1:10:03](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4203s) **Tim Hopper:** Then I can say, 'What's the best parameter configuration?' It tells me the best thing I can do with my random forest is choose ten trees, which seems about good enough for a random forest. I'm very happy it actually says to select six variables. We know we only have six good, informative variables in this data anyway.

[1:10:32](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4232s) **Tim Hopper:** Once we have that, the grid search object has a best estimator object, which we can use for predictions. We've searched over models and found a good one. Unfortunately, we get the curse of dimensionality we discussed: you multiply all the parameters. Here you can dump all the computed output. These are the means of the cross-validated accuracy scores.

[1:11:00](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4260s) **Tim Hopper:** These are the standard deviations, which may interest you, and the parameter configurations. Some are quite good. With a hundred estimators in the random forest and—well, the best one here was 0.9, with ten estimators and six variables.

[1:11:20](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4280s) **Tim Hopper:** Some are poor: a decision tree on the one best variable gets accuracy of 0.72. That's not good here, though for some problems it would be nice.

[1:11:34](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4294s) **Tim Hopper:** I'm talking too quickly about something powerful. We're building models, checking different parameter configurations, getting scores, and choosing the best model cleanly. I'm jumping straight to more boring technical details about dealing with the curse of dimensionality. Those are implemented nicely in scikit-learn too. There are several things we can do, even more than I list here. These are easy options. One is distributing computations across multiple cores.

[1:12:22](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4342s) **Tim Hopper:** These computations, fitting each model, are embarrassingly parallelizable. If you have a bunch of cores in your machine, or can get an EC2 machine that has sixty-four cores and a lot of RAM, you can tell this grid search how many cores you want to use with the n_jobs parameter. Here I gave it a whole bunch more parameters, so the number of combinations it has to choose increases exponentially because you have to multiply these things together. I say do it on one core and fit it, and it's going to take about six seconds. I can say do it on seven cores, because I have eight cores in my shiny new laptop, and it's going to do it in about 1.8 seconds.

[1:13:10](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4390s) **Tim Hopper:** If you thought it should have been seven times faster, you're naive about parallel computation. You should fix that opinion.

[1:13:21](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4401s) **Tim Hopper:** That wasn't mean, but sorry. The other thing you can do is randomization. I studied optimization in grad school. I hate how machine learners are very fast and loose about optimization, but that's the way it is. One thing you can do is: you have this huge grid you want to search across, and instead of searching across all of them, you could just say, 'Let's search some of the points.'

[1:13:50](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4430s) **Tim Hopper:** There's an intuitive reason for doing that. Looking at grid scores, many models give good results. Considering the standard deviation of cross-validation scores, many might be statistically indistinguishable in quality. If I computed all twelve, maybe I could compute five, pick the best, and, if I'm lucky, get a good output. We can do that.

[1:14:23](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4463s) **Tim Hopper:** This is just a grid search again, which we had done previously. It might be slow. In this case, I entered forty—I guess that's actually going to be thirty-nine parameters there and ninety-nine parameters there. Whatever thirty-nine times ninety-nine is, that's a lot of things it has to search over. That's going to take a while.

[1:14:45](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4485s) **Tim Hopper:** You can see my computer did it. It's probably a few minutes. Alternatively, I can change my grid search to a RandomizedSearchCV, CV for cross-validation. I can say limit the number of things you search to ten. Instead of doing thirty-nine times ninety-nine, which is a big number, I'm searching ten of them. In this particular instance, my cross-validation score went down from 0.924 to 0.894 by searching over a much smaller space.

[1:15:20](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4520s) **Tim Hopper:** I didn't do the times here because it would take a while, but in a fraction of the time. In this case, it's a reasonable guess it would be thirty-nine times ninety-nine divided by ten, which is four hundred times faster. That would be a reasonable guess in this case. That's an option, but you're reducing the space you're searching over. Any questions about that or about grid searches?

### Avoiding evaluation mistakes and audience questions

[1:15:58](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4558s) **Tim Hopper:** I feel like that was a little too quick, in that grid searches are the climax of model evaluation and model selection. But if you just want to take a single model, you know what parameters you want, and you just want to score it, you can do that too in this nice way. You're chaining together estimators and creating other estimators like your grid search. You can create an estimator like a cross-validation scorer, which you can fit on your model and get some kind of score out of. That brings me to my conclusion. scikit-learn has an elegant API, which is what I really tried to emphasize in this talk. This is well thought out. If you're using it to its fullest extent, it makes code enjoyable to write. It's very maintainable because you don't have tons of crap to deal with all the cases of cleaning data and preprocessing.

[1:17:02](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4622s) **Tim Hopper:** You can put it together very nicely. It's also in Python, which I think is a nice language. I definitely have criticisms of Python, but for me it is an enjoyable language to write in. I've written in a very large number of languages, and Python is definitely one of my favorites to write in. Sometimes when I run it, I regret that, but it is nice to write it. Pipelines allow complex chains of operations to be easily computed. You're not supposed to put new points in your conclusion, but one thing is: cross-validation can be hard to do if you're doing things like dimensionality reduction. If you choose your best variables and then do cross-validation on those selected best variables, you're doing cross-validation wrong and deceiving yourself.

[1:17:57](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4677s) **Tim Hopper:** Statistically, what you need to do is cross-validation on the whole set of things. If that doesn't make sense to you, The Elements of Statistical Learning is a free PDF, section 7.10.2. You can read that, and you may still be confused, but they tell me that's the resource to go through. Doing cross-validation well, simply from the mechanics of getting your code together and doing the whole chain of operations needed for correct cross-validation, is hard to do in most machine learning programming environments, I think. This is by far, for me, the least painful way I've ever done it.

[1:18:44](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4724s) **Tim Hopper:** In R, I usually just give up. Finally, pipelines combined with grid search make for really easy model selection. You can think of a pipeline as being a whole space of models, and search over that space for the best model. All right, we have three minutes—two, one and a half minutes—for questions. I'm happy to field questions later by email or Twitter. That's about it.

[1:19:15](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4755s) **Tim Hopper:** Anything?

[1:19:18](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4758s) **Audience member:** Dataset sizes and speed? Have you had any experience with kind of really big data?

[1:19:24](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4764s) **Tim Hopper:** What's really big data?

[1:19:25](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4765s) **Audience member:** Terabytes.

[1:19:28](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4768s) **Audience member:** No.

[1:19:28](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4768s) **Tim Hopper:** No, this isn't the right solution.

[1:19:32](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4772s) **Tim Hopper:** What is? You could do a gradient descent model or some really simple thing that you could implement on Hadoop.

[1:19:42](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4782s) **Audience member:** I might have a suggestion on that. I know PyTables is a layer to access a hierarchical data format, and pandas integrates well with it. It's basically: I don't have enough memory space for this dataset that I would really like to operate on all in memory.

[1:20:05](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4805s) **Audience member:** It abstracts that so you can save your data to disk and swap it into and out of memory as— It's needed to perform your calculations. That's a way of getting around 'my dataset is too large to—' In big chunks, I'm assuming. Yeah.

[1:20:24](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4824s) **Audience member:** Yeah.

[1:20:24](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4824s) **Audience member:** So that would be one.

[1:20:26](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4826s) **Tim Hopper:** You could imagine splitting your data and training models that you can then average, but there's just nothing pretty about machine learning on terabytes of data at this point.

[1:20:39](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4839s) **Audience member:** Another thing I would bring up is this library is built on NumPy, the Python numerical array library. A lot of your other statistical and mathematical libraries and extensions in Python are using the same thing. If you have some other library that does something of interest and can get an array out of it, you can use that as input to your things from scikit-learn, or extensions that other people have made from that.

[1:21:16](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4876s) **Audience member:** It makes everything portable if you can use what others have done.

[1:21:23](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4883s) **Tim Hopper:** If you can get the Fortran compiler to install NumPy on your computer, then it's easy.

[1:21:29](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4889s) **Melinda (host):** Am I allowed to put your Twitter handle in here?

[1:21:31](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4891s) **Tim Hopper:** Yeah, there's always a chance, absolutely.

[1:21:36](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4896s) **Melinda (host):** Something else to put in the big bag of [unclear]. Okay, @tdhopper.

[1:21:44](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4904s) **Melinda (host):** On Twitter. Yeah.

[1:21:50](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4910s) **Melinda (host):** Which is actually correct.

[1:21:52](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4912s) **Tim Hopper:** Correct.

[1:21:53](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4913s) **Melinda (host):** @tdhopper, and his Twitter feed is really good, actually. It's got a lot of great stuff on it.

[1:22:00](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4920s) **Tim Hopper:** Thank you, Melinda.

[1:22:02](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4922s) **Tim Hopper:** I hit 20,000 tweets this week, so you can at least be entertained.

[1:22:07](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4927s) **Melinda (host):** We are going to go to the Cameron Village [venue name unclear] for the after-party, which is right around the corner. I did not warn them, so they're probably going to have to split us up if we all descend upon them at once. But we'll buy beer, so they'll be happy.

[1:22:22](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4942s) **Melinda (host):** On the meetup group, let us know how you like this venue, assuming we can get more space, a larger room. Let us know how this time is working for you, and let us know if this is a long drive. I know it's a long drive for Ian. We should really find a spot in Chapel Hill once in a while. If anybody's got a favorite place in Chapel Hill to do this, let's try that.

[1:22:47](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4967s) **Melinda (host):** Thank you guys for coming. It's wonderful to see you. Thank you so much.

[1:22:57](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4977s) **Audience member:** Literally around the corner.

### Resources mentioned

Links to projects and reading discussed in the talk:

- [scikit-learn documentation](https://scikit-learn.org/stable/)
- [The Elements of Statistical Learning (see section 7.10.2)](https://hastie.su.domains/ElemStatLearn/)
