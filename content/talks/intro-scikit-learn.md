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
youtube: "2kx19t8bNMU"
---

I gave a talk at a recent Research Triangle Analysts meetup on scikit-learn, the excellent machine learning library for Python. You can see the [IPython notebook that I presented from](https://github.com/tdhopper/intro-to-scikit-learn/blob/master/Intro%20to%20Scikit-Learn.ipynb).

## At a glance

- scikit-learn uses a consistent interface across classifiers, clustering, dimensionality reduction, and feature selection.
- Pipelines combine preprocessing and modeling, including examples with text and mixed categorical and numerical data.
- Cross-validation and parameter search can evaluate whole pipelines, helping avoid misleading results from selecting features before validation.

<details>
<summary>Watch the talk · 1 hour 23 minutes</summary>

{{< youtube "2kx19t8bNMU" >}}

</details>

## Runnable IPython examples

[00:30](https://www.youtube.com/watch?v=2kx19t8bNMU&t=30s) I made these slides in an IPython notebook. Last time I gave a presentation with code, I copied code into PowerPoint and ended up with errors and discrepancies. These slides are runnable code: you can get the notebook on GitHub and run everything in it. This is a feature of IPython 1.0; it doesn't work in the older 0.13 version.

## Why scikit-learn: documentation, design, and Python

[01:53](https://www.youtube.com/watch?v=2kx19t8bNMU&t=113s) What is scikit-learn? It's a machine learning library in Python.

To appease R programmers, I'll start by saying scikit-learn is as if Hadley Wickham had written a machine learning library for Python. From a software perspective, it's as satisfying to use as Hadley Wickham's tools in R.

The scikit-learn website lists classification, regression, clustering, dimensionality reduction, model selection, and preprocessing. Its documentation is incredible. I know people who are teaching themselves machine learning by going through it.

Why scikit-learn? I'm borrowing six reasons from a blog post I think was on the O'Reilly blog.

One is commitment to documentation and usability. Usability is what I want to talk about now: it's a nicely designed piece of software, but the documentation is excellent too. As he says, it's something for others in the open-source community to emulate. The models are chosen and implemented by a dedicated team of experts. Smart, talented people develop scikit-learn, and a number have Ph.D.s in machine learning.

Scikit-learn covers most machine learning tasks. That may be debatable, among other reasons because defining a machine learning task is hard. But it does a lot of machine learning. Arguably, one limitation is that there isn't much neural network stuff.

You can decide for yourself whether that's a limitation or a blessing. There's minimal neural network implementation and thus minimal deep learning implementation. But from a more traditional machine learning, data mining perspective, there's a lot in there. Python and PyData: scikit-learn is built in Python, a general-purpose language, which arguably sets it apart from R as a more domain-specific language. Python has a very robust selection of open-source libraries. You can not only build your machine learning library, but build your web server to deploy a website that runs this machine learning model you want. You can do natural language processing. You can build a GUI on your computer if you want.

In theory, you can do almost anything from a general programming perspective with Python, and you can embed scikit-learn in that. PyData, more specifically: Python over the last few years has really grown in terms of specific tools for data analysis and data manipulation. The pandas library, if you've been around Python at all, you've probably heard about, if not used. It's a DataFrame implementation, copying what R has natively and then extending it in some ways, though there may be limitations in that it's not a native data structure like R has with data frames. But it's a very powerful tool. There's some amount of plotting libraries for Python. I think that's still an area where R is doing better, but that's a fast-changing domain. It looks like in the future we'll have cross-platform, cross-language plotting tools. In general, there's an ever-growing and very good toolset for doing data analysis in Python.

Focus: scikit-learn has some goals that they're devoted to. While it's a very broad library, they've tried to keep on focus and not get distracted by things that don't really make sense in the library. Among other things, they've tried to keep the tools fairly general-purpose but extensible. If you want to apply it to some domain, that's up to you as the programmer, applying models across different domains. This is also maybe a debatable point: scikit-learn scales to most data problems. You have memory limitations with Python.

That's changing, as you can go on EC2 now and get a machine with 128 gigs of RAM or something, just from the comfort of your living room, and run your code on that machine remotely. This guy, whose Twitter handle is @bigdata, says scikit-learn scales to most problems, so I'm sure he must be right. But I think that's a partial truth, I guess is what I'll say. There's more and more you can do, but that's not infinitely true.

Some problems call for distributed solutions, and scikit-learn isn't really at this point your solution for that.

**Audience member:** I think you can use joblib with scikit-learn too.

I don't actually know a lot about joblib's support for distributed computation, but there are various ways to extend scikit-learn.

**Audience member:** Joblib actually comes packaged with scikit-learn.

There are ways beyond native scikit-learn to extend it to distributed systems. Two things this talk is not: one, an introduction to Python. There are good resources for that, and I don't think this is the time or place. If you've programmed at all, you should be able to follow the code reasonably well.

The other thing: this isn't an introduction to machine learning. If you don't know a lot about machine learning, I'm probably going to use some terminology you don't understand. I would ask you to try to pay attention and pick up the things you do understand. If you want to learn machine learning, reading the documentation of scikit-learn actually isn't a terrible place to start. Instead, what I want to talk about is why I think scikit-learn is a nicely designed piece of software and why that design is conducive to solving machine learning problems in an elegant way, in statistically valid ways, and in ways that are nice to program. We're going to look at that.

## A first classifier with the Iris dataset

[10:23](https://www.youtube.com/watch?v=2kx19t8bNMU&t=623s) Here's a basic example of what you can do with scikit-learn. Through the datasets submodule, you can get datasets built in on disk or download them from the internet. This is Fisher's iris data, which most people probably know. I'm selecting the first two iris types, target equals zero and target equals one.

It's a binary classification problem. We have four measurements for each flower, and we want to predict the flower type from those measurements. The first flower's measurements are 5.1, 3.5, 1.4, and 0.2. The first five rows are all flowers of type zero.

I think in the official Fisher's data, it has the names of the iris species, but I don't know them. What can we do? We can say, I want to create a linear discriminant model to discriminate between two classes. I want to take my X matrix, which is my measurements of the flowers, and my y vector, which is the classes, the output of the model. I'm going to fit that linear discriminant model to this data. Everyone cringes as I then use that model to predict the data I just trained the model on, and we find we get this perfect confusion matrix. The model can perfectly predict which class each flower is in.

That's bad statistics, but you can see that's at least a good linear discriminant model that seems to be training correctly. Something that may be unclear from a programming perspective is that Python is object-oriented. All this information is living inside this lda object, which is an instance of the capital LDA class. When you train the model, all that information is living inside this lda, which is why I'm not catching anything after I call this method to fit the model. Then there's a method on the model called predict. Once I've trained it, I can predict from it.

**Audience member:** Are those methods pretty standard through scikit that you have a fit method and a predict method?

## The common API: fit, predict, transform, and score

[13:11](https://www.youtube.com/watch?v=2kx19t8bNMU&t=791s) scikit-learn has four main interfaces. Interface is an object-oriented programming term that doesn't actually apply to Python in quite the same way.

You don't have interfaces in the Java sense or C++ sense in scikit-learn. But these are basically classes you inherit from. Everything you create in scikit-learn implements these in some kind of way. Almost everything in scikit-learn has a fit method, and a fit method—we'll talk about more—is what makes something an estimator. You can fit this model, and we'll see 'model' gets used very generally, to the data. Then you can do some kind of inference given that fit. Things can also be predictors. Given a fit model, you can call predict on some data without targets, outputs, or dependent variables, and you can predict based on the model you trained.

This data here, unlike the example I just did, doesn't have to be the same data you fit the model on. It just has to be in the same shape, the same number of columns in your matrix. You can also transform things. What might be a transformation? If you do a principal component analysis and select less than all your columns, the best principal components, you might transform—in that case project—your data onto the principal components.

Another thing is variable selection: say, give me the best variables, and get a new matrix based on the variable selection. We'll see there are some slightly more complex transformations you can do. The final thing you can do—and Mrs. Stanley, my tenth-grade English teacher, wouldn't be happy about the first three words ending in R and the last one not ending in R—is be a model. A model is basically implementing the score function, which is a way, given this estimator we've trained, to get some kind of score as to how good the estimator is.

The rest of the talk is mostly going through what these things look like, how these play out, and how these become valuable. Looking at scikit-learn this way, though there's some discussion of it in the documentation, isn't really how it's presented as a tool. This isn't the first thing people talk about. But if you understand this, it allows you to use scikit-learn in its fullest capacity in powerful ways, writing elegant and small amounts of code to solve problems. The big picture of what I'm here to say is that making things work in this paradigm is a well-thought-out programming decision: something that could be emulated and taken advantage of in writing in scikit-learn.

To me this is a difference between using scikit-learn and doing machine learning tasks in R. I'm very comfortable in R, but I've never come across anything in R which is a unified framework of machine learning. You have this nice repository of R libraries. If you want a random forest, a logistic regression, a neural network, anything, you can always go and find that. Often install.packages works much better than pip install in Python, so you can get your thing installed very quickly. But you almost without exception have to go read the documentation and understand how that library works in R: what shape does my data need to be to go in, what am I getting out of it, et cetera. If that works for you or for your given problem, that's great. In general, I've become attracted to this clean interface in scikit-learn. If it has the models you need, you can write code that for very different problems might look very similar to the code you wrote for the last problem. You can implement a random forest regression that looks very similar to the logistic regression you just did.

Maybe all you need to change is your estimator object. Dimensionality reduction or preprocessing can look exactly like fitting a model, with useful consequences for combining operations.

**Audience member:** Does it have tools for diagnostics? That's a strength of R: you fit a regression model, and its conclusions may be invalid because of an assumption violation. There are lots of diagnostics to find that out.

I'm not sure I have a good answer about regression diagnostics.

It's something I'd like to explore more and have a better answer for. I don't know off the top of my head.

**Audience member:** My familiarity with scikit-learn is there's a metrics package, and you load that and take your true and your predicted, and it gives you the score. Are you telling me that all the classifiers or regressors have scoring built into them, or are you just saying it in an abstract way?

If it has a score method, it has a default scoring function. You can choose a different metric from the metrics package or define your own.

**Audience member:** All right, each one has its own default scoring method.

I think for a continuous thing it would be an R-squared value, and maybe accuracy for discrete values.

But you have complete control over that.

## Estimators across supervised and unsupervised tasks

[20:48](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1248s) An estimator, we've already talked about, is something that implements the fit method. This is from the documentation: it fits a model based on some training data and is capable of inferring some properties on new data. I think the genius of scikit-learn is that almost everything is an estimator, and that doesn't just include statistical models. It does include statistical models: logistic regression, we can create a logistic regression model.

We could have added different parameters. The output from running this command prints the parameters it sets by default. Then you can fit a logistic regression to this X and y, still our iris data.

But we are by no means limiting ourselves to statistical models as that which implements the fit method. That was the supervised learning example. K-means, an unsupervised clustering method, also implements the fit method. We can create a K-means model. I want to tell it the number of clusters I have is two, because I know that's the case in this problem, and I can fit that to just my X data.

I don't need the y data.

That's nice: change a couple of words and you've changed from logistic regression to k-means.

Dimensionality reduction, as I've already talked about: you can create a PCA model, tell it the number of components you want to get out of the model is two, and call pca.fit exactly like we had done logistic_regression.fit, kmeans.fit. We are training our principal component model, which essentially means doing the SVD to figure out what our PCA model is. Again, very similar construction in our code.

**Audience member:** What does scikit-learn do with missing data?

**Audience member:** Is it different from R in the way it works?

There's not just a generic way that R deals with missing data. That depends on what library you're talking about.

**Audience member:** It does have an estimator, a fit method for imputing data.

You can do things like impute data.

**Audience member:** If you don't, I'm just wondering if it just deletes any record with missing data on one or more variables.

I'm not a hundred percent sure about that.

**Audience member:** It depends on the model.

I'm sure there are better answers about missing-data handling than I have. Another useful detail: logistic regression takes both X and y, but the unsupervised estimators we've used only need the feature matrix. We can still pass a y vector even to an estimator that doesn't use it. That will matter when we combine estimators later.

The principal component analysis is completely unsupervised, but if you want to put a y vector in there, by all means, you're invited to. That is done largely for reasons we'll see later.

You can also do feature selection. If you want to select the k best features out of my four features, I can say SelectKBest, k equals three. Again, I can do fit. In this case we need y. We saw supervised learning, unsupervised learning, dimensionality reduction, and feature selection, all with almost the exact same code. You could do find and replace and change a few words in your code, and all of a sudden you're doing a very different operation.

In fact, this is just a variable, the first k_best. You could leave that variable. You could change SelectKBest to K-means, and you'd still have k equals three, and it would still run. A very small amount of change to solve a very different problem.

**Audience member:** R has this complicated formula language that I'm sure you've used. It pertains to some models and not others. If you're fitting a regression model, you can have interaction terms. Here, I assume you need to include that in your estimator, or is there some way of—

There's a Python library called statsmodels that's been working on a formula tool. Though, just by the language construction, it's not quite as clean as R, because that's standard R.

I don't actually do much regression in scikit-learn, so I'm not a hundred percent sure about its support for formulas.

In theory, you could implement a fit method that transforms a formula for you, so you don't have to create the matrix manually. I'm not sure how people generally address that. Python's syntax can't work quite like R's: in R, you can write variable names in a formula without quotes. In Python, you'd need a string or instantiated variables to represent it.

I know statsmodels has worked on doing that as strings, basically.

**Audience member:** That question does draw that bright line between machine learning and statistical modeling, right? scikit-learn is really machine learning, so inference doesn't seem to be its focus. It seems to be a lot of prediction. That's where it looks like that idea that you have an estimator, and out of that estimator you get a fitter—I've already forgotten all the terms.

That's a good point. Although, from a machine learning perspective, you could think of a formula as building your features, from a purely pragmatic perspective—

**Audience member:** In R, that doesn't enable anything that isn't possible by other means.

**Audience member:** You can build all your features manually and get to the same place.

I won't deny that R's formula language is a clean, convenient way to specify a model.

**Audience member:** What's kmeans.fit doing? To me, kmeans.predict would be more intuitive, because there's nothing to fit.

You still have to learn what your centers are, right? That's what it's doing.

**Audience member:** Oh, okay. So it's probably pulling out the centroids is what you're saying.

As soon as you fit it, you have the centers. You can say, tell me what the centers of my clusters are.

**Audience member:** And y is just thrown away, ignored there, right?

Yes, y is ignored by K-means. The consistent calling convention will matter when we build pipelines.

Once you fit a logistic regression model, you can inspect its coefficients and think about log odds and how the measurements relate to the outcome. With K-means, you have the cluster centers. In this example there are two clusters.

These are the centers of those clusters in four-dimensional space. For principal components, you can get the explained variance from projecting into PCA space. There's an explained variance for each principal component. You could have gotten all four principal components too.

For SelectKBest, I can ask for the one best feature and inspect its support. The result is a logical vector indicating that the third measurement was selected.

The fit method introduces the operations that follow: prediction, scoring, and transformation. Explained variance from PCA is useful, but I may also want the transformed matrix so I can train a logistic regression on it.

## Prediction and transformation in practice

[32:19](https://www.youtube.com/watch?v=2kx19t8bNMU&t=1939s) The next part of the API is the predictor. We can fit a logistic regression to the same data, X and y. I have two test instances, which I believe are the average values across both classes. Then we can predict which class they're in.

As we might expect, the average of class zero is in class zero, and the average of class one is in class one.

There's actually—I can't remember exactly, but I got burned here recently. They changed how they implemented something. I think predict always wants a matrix instead of a single vector. One time I was basically mapping the predict function over an array of vectors. After they changed something inside scikit-learn, that took way longer than if I called predict on the whole matrix. Moral of that story is, you want to try to predict as many things as you have to predict as possible. You want to do them all together as opposed to doing them in series.

You can also predict probabilities if the model supports them. Not all models do. Logistic regression can return a probability for each class. Each row sums to one.

I think that's done for consistency. It's annoying in the binary case, but consistent when you have more than two classes.

For some models, you have to enable this. With SVM models, you can sometimes tell it to do a little more computation and get probabilities. That's a predictor, which I think is straightforward. Another thing we can do is transform things.

We get this transform method, and what transform means depends on the particular model we're talking about. Typically, a transformer is not going to be talking about an actual learning algorithm. Though maybe PCA is a learning algorithm, transform doesn't make sense in the case of a logistic regression. But sometimes there are some surprises. Essentially anything can have a transformer if there's some way in which that makes sense. Sometimes there are transformers when you think there wouldn't be.

For PCA, if we want two principal components and want to project our data onto them, we want a matrix of those two components out. That's what we do: fit the model with X, then transform X, projecting into principal component space.

If something implements transform, it also implements fit_transform. Sometimes that doesn't matter other than to save you code. In this case, we have two lines of code instead of three. Sometimes there might be instances—and I don't know off the top of my head where this happens—where fit_transform is actually much faster than calling fit and then transform. There are instances where fit doesn't do anything, so transform and fit_transform are the same thing.

For example, if my transform operation always takes the first column of the data, you don't have to fit that. You already know what it means. The API still stays fairly consistent.

**Audience member:** I think the fit method doesn't do anything other than store things in the variables, and it lazily does it during the transform step.

The K-means cluster centers are computed by the fit method.

**Audience member:** Oh, okay. At least I've seen the code for the other supervised learning methods, and fit doesn't do anything.

**Audience member:** I don't know, maybe. I haven't seen K-means specifically.

I'm not a hundred percent sure about all those implementations. With SelectKBest and k equal to one, I can call fit and then transform, or fit_transform, and get the selected feature: the third column in our example.

The computation had already been done by the fit method before we called transform.

**Audience member:** When you say that it sets it up to be easily evaluated, then to look at it is to evaluate it, isn't it?

## Scoring models and extending the API

[38:13](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2293s) The fourth part of the API is score. I'll use a dummy classifier to illustrate it.

A dummy classifier is used as a baseline classifier, and it's just randomly assigning outputs. I did that so I could get an accuracy of about fifty percent. I'm not sure if this data is linearly separable, but it's at least very close. I would just get a hundred percent accuracy with any model I put on this data, the two classes of Fisher's Iris data. By default, the score function is scoring for model or predictive accuracy.

We're just randomly guessing this is zero or one; we're going to get about fifty percent accurate prediction. However, as I was discussing previously, there are a lot of other built-in options for scoring functions you can choose from depending on your problem. You can also create a scoring function. You can define your score to be whatever you want it to be.

**Audience member:** I want to say that score is sometimes used to mean predict, so it's confusing. People talk about scoring a model and may mean generating predictions. They've twisted the language a little here.

**Audience member:** When you call the fit function, do any of the models that you're familiar with automatically do any cross-validation or subsetting within the fit?

Sometimes. We're going to talk about cross-validation here in a minute. I think random forests have some aspects of cross-validation in the model fitting. One of the nice things about the API that I'm not going to talk about a whole lot: you can build anything you want on top of this API. Then you can do computations in scikit-learn using other parts of scikit-learn as long as you're implementing the necessary parts of the API, the fit or the transform. If you wanted, you could also extend any model to include some amount of cross-validation in the model fitting.

What we'll see is that this API makes cross-validation extremely easy. You can do it outside model fitting very nicely.

**Audience member:** With the four methods you discussed, do the outputs have a specific class, like a scikit-learn class? Or is it a matrix or whatever is relevant for the output?

The output is whatever is relevant. You always have the model object and its properties. For transforms, I think the output is almost universally a NumPy array or matrix. scikit-learn is built on NumPy.

## Combining operations with pipelines

[42:53](https://www.youtube.com/watch?v=2kx19t8bNMU&t=2573s) I used scikit-learn for quite a while before touching pipelines. After I started using them, I regretted the time I'd spent writing code for operations that pipelines handle elegantly. The full IPython notebook includes the imports omitted from the presentation.

Pipelines are the culmination of this API. A machine learning problem usually doesn't arrive as a clean matrix and output vector, ready for you to choose a prediction model. Maybe the early Kaggle problems looked like that. Usually you need preprocessing, dimensionality reduction, and data cleaning. Text data needs its own transformations too.

Pipelines let you combine multiple steps of a machine learning problem in one small piece of code. What does that look like? Say we have the same iris data, X and y. For some reason, we've decided on this model: select the three best features out of four, take just the best principal component, then fit a univariate logistic regression to that data. What can I do?

A Pipeline takes an ordered list of operations. In this example they're SelectKBest, PCA, and logistic regression. Each operation also gets a name. At this point there's no data involved: we're defining the pipeline, not fitting it.

```python
from sklearn import datasets
from numpy import logical_or
from sklearn.linear_model import LogisticRegression
from sklearn.decomposition import PCA
from sklearn.feature_selection import SelectKBest
from sklearn.pipeline import Pipeline

iris = datasets.load_iris()
subset = logical_or(iris.target == 0, iris.target == 1)

X = iris.data[subset]
y = iris.target[subset]

pipe = Pipeline([
          ("select", SelectKBest(k = 3)),
          ("pca", PCA(n_components = 1)),
          ("classify", LogisticRegression())
          ])

pipe.fit(X, y)

pipe.predict(X)
```

One thing to note from a Python perspective is that this is a list; it's not a set, in particular. The order matters. If you've used Enterprise Miner or another graphical machine learning thing, what we're doing is dragging on this SelectKBest block, dragging on the PCA block, and drawing an arrow from SelectKBest into PCA by making it the next one on the list. We're dragging our logistic regression and drawing an arrow in code form. Once you've done that, what you have is another scikit-learn estimator. We've taken these three things, which are estimators on their own, and created a pipeline. This pipeline is itself an estimator. What does it do as an estimator?

The pipeline implements fit, so we can call pipe.fit with our data. Its matrix and target vector must be conformable. The pipeline is also a predictor because its last step, logistic regression, is a predictor.

Once we fit the pipeline, we can make a prediction.

The predictions perfectly match the training data. As with the earlier example, that isn't a useful evaluation of a classifier.

**Audience member:** Could you chain these methods instead? If you passed data to SelectKBest, could you then call the PCA components method on the result?

I don't think that chaining would work in the way you're describing. Python doesn't handle line breaks in a chain that way as conveniently. That isn't the style of interface this pipeline is built around.

The fit function returns an estimator object, rather than a matrix of transformed data.

Inside a pipeline, fit passes the data to the first object and calls fit_transform, or fit followed by transform. That produces a new feature matrix for the next step.

The y vector is going to stay the same. Call fit_transform on our PCA. We selected the k best and did fit_transform. We keep doing fit_transform all the way down the chain until we get to the last one. Logistic regression transform doesn't make sense, so in our last one we're just going to call fit, which is what we did here.

Typically, and it doesn't have to be this way, your last item is also going to be a predictor, some kind of supervised model. But I guess maybe 'typically' is wrong because if you want to do unsupervised, that's fine too.

**Audience member:** Your pipeline isn't full of methods; it's full of objects.

**Audience member:** When you call fit on that whole pipeline, it determines the appropriate methods to call on the objects inside it.

All this is doing is taking this object, calling the fit_transform method, and then passing it down. In good Python fashion, you can inherit from the estimator, transformer, and predictor, which is a nice way to do it. But I'm pretty sure all you actually have to do is implement this method, and it's going to look for that method, try to call it, and hope it spits out the right thing. It's not going to check; it's going to pass whatever it spits out onto your next node. One advantage, as I was saying a minute ago, is you can implement anything that has the fit method and toss it into your pipeline.

You might implement an estimator-transformer to convert nonnumeric data into numeric data as the first step of a pipeline.

**Audience member:** The fit function doesn't return anything; it just modifies the Python object?

It returns the estimator object, but not a matrix, for example.

**Audience member:** Because you don't assign anything to the variable.

**Audience member:** That's why you can't just chain dot, dot, dot in there.

There is an estimator object returned, so you could imagine ways of chaining operations. But that's not really what this interface is built for.

**Audience member:** What if you put a pipeline together, and somewhere in the middle it expects an array, but what you're passing in is defective?

It's going to throw an exception.

**Audience member:** But it won't throw the exception until you hit fit or predict?

It depends on where the error happens, but I think it will happen during fit.

**Audience member:** I would expect it to blow up in the fit.

The pipeline assumes it's receiving the right data structures and keeps passing results down the chain. It's up to the programmer to supply the right data. It looks for the methods it needs and calls them.

## A text-classification pipeline

[53:03](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3183s) Something else we could do is a text-based pipeline. I spent a lot of time at RTI using scikit-learn for predictive analysis on text. As I said, it's terrible; avoid it if possible. But pipelines can save you tons of code.

I deleted a lot of code after I realized I should have been using pipelines. One of the famous examples in text prediction—there are about three text datasets all examples are based on—is newsgroup data. These are from Usenet groups. We can get this: fetch_20newsgroups is part of the datasets submodule in scikit-learn. We can get some news data and some targets.

Each post comes from one newsgroup. There are about eleven thousand posts in this dataset.

There are twenty groups, and each post comes from one. An example asks: 'I have Win 3.0 and downloaded several icons and BMPs, but I can't figure out how to change the wallpaper and use the icons. Any help would be appreciated.'

What can we do with that? I don't really want to go into a lot of the details of text analytics. If people have questions, I'd be happy to try to answer them. One thing you can do with text is count vectorization. You can think about each post: if you tokenize it, split it apart into words, you have a list of a bunch of words. You want to get that into some sort of matrix format so you can do prediction on it. One thing you can do is count the occurrences of words in that post and do this vector. Each cell in the vector represents a word, and the number in that cell is the number of times that word occurs in that document. You have as many columns as you have words in the whole eleven thousand different documents.

That gives us a lot of columns. For memory reasons, I limited the vocabulary to a hundred words. I can't remember exactly how the hundred are selected; common words and capitalization are things to consider. CountVectorizer takes a list of documents—strings, or objects that behave like them—and returns a numerical matrix.

We went from text to a matrix, which we're happier dealing with. Another thing you can do with text is normalize it using TF-IDF. If a word occurs frequently in every document, it's probably meaningless for classification. The word the occurs a lot in English. Its usage won't help you decide whether something is about atheism or Christianity. If it did, that would be an interesting paper.

TF-IDF combines term frequency within a document with inverse document frequency. I'm losing the exact explanation here—can someone help?

**Audience member:** How frequently it appears in documents in general.

Right, with a log transformation. I wasn't prepared to go into the details of text analysis, but we're normalizing counts to hopefully get better predictive power. CountVectorizer takes us from text to a count matrix.

We put a matrix in, called fit_transform on it, and we got another matrix out of the same dimensions.

**Audience member:** Wouldn't you do TF-IDF first and then vectorize it afterwards?

**Audience member:** Because once the words are gone, how are you supposed to do TF-IDF?

The matrix still has one column for each word in the vocabulary.

**Audience member:** It still has the words.

TF-IDF is a bag-of-words model, so it's just depending on word counts.

**Audience member:** Oh, just counts. So the vectorizer does that?

The count vectorizer is counting words.

In reality, if you're doing this in scikit-learn, you would call TfidfVectorizer, which is going to combine these two steps. But I wanted more code to talk about poorly. We went from text to a matrix to another matrix. If we have a matrix and know what categories these things are, maybe we can do some kind of prediction on that. In fact, we can do this gradient descent classifier. I'm actually not a hundred percent clear what that model does, but it works for multiple categories easily.

We can take in our matrix and our categories, these twenty different Usenet groups. We can call pipe.fit on our data, which is a list of documents, and our y value, which is a list of Usenet categories. We've trained at this point a predictive model on these text documents where we can just pass more text documents into pipe.predict. When you want to predict, it's going to pass it through the CountVectorizer, pass it through the TF-IDF transformer, and then call the predict method on this gradient descent classifier.

```python
from sklearn.pipeline import Pipeline
from sklearn.datasets import fetch_20newsgroups
from sklearn.feature_extraction.text import CountVectorizer
from sklearn.feature_extraction.text import TfidfTransformer
from sklearn.linear_model import SGDClassifier

news = fetch_20newsgroups()
data = news.data
category = news.target

pipe = Pipeline([
    ('vect', CountVectorizer(max_features = 100)),
    ('tfidf', TfidfTransformer()),
    ('clf', SGDClassifier()),
])

pipe.fit(data, category)
```

The alternative is to do all this manually, with tons of utility functions for transformations, getting text into the right format, and making sure columns always line up with the right words. You write tons of code, it's full of bugs, and you start banging your head on the desk. It's terrible; I've been through it. When you can instead write five lines to classify text, it's magical. This becomes even more important with cross-validation, which we'll discuss in a bit.

## Working with mixed data in pandas

[1:01:07](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3667s) If you're not excited about this, you've clearly never done text analytics. This is a bit of an aside. If you've used pandas in Python and scikit-learn, you've probably been disappointed that scikit-learn doesn't handle pandas very well. pandas is a DataFrame, and you can have data in more formats than just a numerical vector. scikit-learn doesn't really have functionality to know how to deal with a pandas DataFrame. You still have to have your own step at the beginning to get your DataFrame into at least something that looks like a matrix.

The input can still be a DataFrame, but mixing categorical and numerical data doesn't work as well in scikit-learn natively. sklearn-pandas provides a DataFrameMapper implementing the familiar API. It maps a DataFrame into a NumPy array. For the 'pet' column, we binarize cat, dog, dog, fish: each animal has its own column. For 'children', we scale by subtracting the mean and dividing by the standard deviation. For 'salary', we pass None to leave the values unchanged.

```python
from sklearn.decomposition import PCA
from sklearn.pipeline import Pipeline
import pandas as pd
import numpy as np
import sklearn.preprocessing, sklearn.decomposition, sklearn.linear_model, sklearn.pipeline, sklearn.metrics
from sklearn_pandas import DataFrameMapper, cross_val_score

data = pd.DataFrame({
    'pet':      ['cat', 'dog', 'dog', 'fish', 'cat', 'dog', 'cat', 'fish'],
    'children': [4., 6, 3, 3, 2, 3, 5, 4],
    'salary':   [90, 24, 44, 27, 32, 59, 36, 27]
})

mapper = DataFrameMapper([
     ('pet', sklearn.preprocessing.LabelBinarizer()),
     ('children', sklearn.preprocessing.StandardScaler()),
     ('salary', None)
])

pipe = Pipeline([
    ("mapper", mapper),
    ("pca", PCA(n_components=2))
])
pipe.fit_transform(data) # 'data' is a data frame, not a numpy array!
```

**Audience member:** When you say pd, do you mean sklearn-pandas?

pd creates the pandas DataFrame. DataFrameMapper comes from sklearn-pandas.

The DataFrameMapper is an estimator-transformer. I can add it to a pipeline, map the mixed categorical and numerical DataFrame into a numerical matrix, and pass that into PCA to get two principal components. Calling pipe.fit_transform handles the whole sequence.

I can do principal component analysis on my mixed categorical and numeric data.

If you've used pandas and scikit-learn and haven't used this, I think it's pretty cool to see together. If you haven't used either one, it maybe isn't as interesting. This also saved me a lot of steps. Again, when you come to cross-validation, this is really valuable.

sklearn-pandas was created by @PaulGB on Twitter. He also made Facebook's friend-connection map as an intern at Facebook, using R. He's now a freelancer in Toronto and has fixed every bug I've reported in sklearn-pandas. The map draws friend connections, without explicitly drawing continents; their outlines appear from the data.

## Cross-validation, grid search, and randomized search

[1:06:10](https://www.youtube.com/watch?v=2kx19t8bNMU&t=3970s) How can we use all this for model evaluation and selection? scikit-learn can generate a random dataset for demonstrating cross-validation.

I'll create a classification problem with a thousand samples and forty features. Only six features are informative. The other thirty-four are random numbers uncorrelated with the outcome.

There are two outcome classes. Hopefully that makes sense. I'll build a simple pipeline to select the k best features. We'd hope the best number is six, because only six features are informative. Then we'll classify it with a naive random forest classifier.

What we can do with this pipeline is cross-validation on our model. I'm leaving out here that this is a well-defined model, and these all have—I guess SelectKBest needs a k value. Maybe it defaults to all of them. If you gave parameters to this, you could cross-validate and get a cross-validated score.

Jumping the gun a little bit, instead what we can do is get a cross-validated score on a whole bunch of models with different parameter configurations and pick the best model out of all of them. For example, this is why we had to name our parts of our pipeline. We can say, 'I want to try all these different k values.' 'select' is the name of my SelectKBest step in the pipeline: select__k. I'm going to try one, six, twenty, and forty.

'classify' is my classify step, and the parameter I'm going to change is the number of estimators. This is the number of trees in your random forest. I'm going to try one tree, like a decision tree, ten trees, or a hundred trees.

I can take this pipeline, which you can think of as a class of models where you can change the parameters. I'm going to try all these different parameter combinations in this pipeline and cross-validate that. You can give as much specification as what kind of cross-validation you want. It probably defaults to three-fold or ten-fold or something like that, but there are powerful cross-validation generators depending on what makes sense for your problem. I can search across all the possible parameter configurations and find out which one's best. This, again, GridSearchCV is an estimator.

It implements fit. It's going to implement fit, in fact, on a whole bunch of separate models. If I have four parameters here and three parameters here, how many different models do I have? Right, twelve models. Four times three, not four plus three, which is important. I can fit this, and it's going to try all these different models and cross-validate it. It's going to fit every model multiple times and score it on the cross-validation holdout sets.

```python
from sklearn.feature_selection import SelectKBest
from sklearn.pipeline import Pipeline
from sklearn.grid_search import GridSearchCV, RandomizedSearchCV
from sklearn import datasets
from sklearn.ensemble import RandomForestClassifier

# Create sample dataset
X, y = datasets.make_classification(n_samples = 1000, n_features = 40, n_informative = 6, n_classes = 2)

# Pipeline for Feature Selection to Random Forest
pipe = Pipeline([
  ("select", SelectKBest()),
  ("classify", RandomForestClassifier())
])

# Define parameter grid
param_grid = {
  "select__k" : [1, 6, 20, 40],
  "classify__n_estimators" : [1, 10, 100],

}
gs = GridSearchCV(pipe, param_grid)

# Search over grid
gs.fit(X, y)

gs.best_params_

print gs.best_estimator_.predict(X.mean(axis = 0))
```

Then I can say, 'What's the best parameter configuration?' It tells me the best thing I can do with my random forest is choose ten trees, which seems about good enough for a random forest. I'm very happy it actually says to select six variables. We know we only have six good, informative variables in this data anyway.

Once we have that, the grid search object has a best estimator object, which we can use for predictions. We've searched over models and found a good one. Unfortunately, we get the curse of dimensionality we discussed: you multiply all the parameters. Here you can dump all the computed output. These are the means of the cross-validated accuracy scores.

These are the standard deviations, which may interest you, and the parameter configurations. Some are quite good. With a hundred estimators in the random forest and—well, the best one here was 0.9, with ten estimators and six variables.

Some are poor: a decision tree on the one best variable gets accuracy of 0.72. That's not good here, though for some problems it would be nice.

We're building models, checking parameter configurations, getting scores, and choosing the best model in a clean way. Searching the full space can be expensive. One way to manage that cost is to distribute the computations across multiple cores.

These computations, fitting each model, are embarrassingly parallelizable. If you have a bunch of cores in your machine, or can get an EC2 machine that has sixty-four cores and a lot of RAM, you can tell this grid search how many cores you want to use with the n_jobs parameter. Here I gave it a whole bunch more parameters, so the number of combinations it has to choose increases exponentially because you have to multiply these things together. I say do it on one core and fit it, and it's going to take about six seconds. I can say do it on seven cores, because I have eight cores in my shiny new laptop, and it's going to do it in about 1.8 seconds.

Another option is randomization. I studied optimization in grad school, and machine learners' approach to optimization can seem fast and loose to me. Instead of searching every point in a huge grid, we could search some of the points.

There's an intuitive reason for doing that. Looking at grid scores, many models give good results. Considering the standard deviation of cross-validation scores, many might be statistically indistinguishable in quality. If I computed all twelve, maybe I could compute five, pick the best, and, if I'm lucky, get a good output. We can do that.

This is just a grid search again, which we had done previously. It might be slow. In this case, I entered forty—I guess that's actually going to be thirty-nine parameters there and ninety-nine parameters there. Whatever thirty-nine times ninety-nine is, that's a lot of things it has to search over. That's going to take a while.

You can see my computer did it. It's probably a few minutes. Alternatively, I can change my grid search to a RandomizedSearchCV, CV for cross-validation. I can say limit the number of things you search to ten. Instead of doing thirty-nine times ninety-nine, which is a big number, I'm searching ten of them. In this particular instance, my cross-validation score went down from 0.924 to 0.894 by searching over a much smaller space.

I didn't time this example, but it runs in a fraction of the time. Searching thirty-nine times ninety-nine combinations rather than ten might reasonably be around four hundred times slower here. Randomized search reduces the portion of the parameter space you examine.

## Avoiding evaluation mistakes and audience questions

[1:15:58](https://www.youtube.com/watch?v=2kx19t8bNMU&t=4558s) Grid search combines model evaluation and selection. If you already know the parameters for a single model and only want to score it with cross-validation, you can do that too. The same consistent API lets you build estimators out of other estimators. That's the main point: scikit-learn's API makes the code enjoyable to write and maintain, without a pile of special cases for cleaning and preprocessing.

Python is one of my favorite languages to write in, even though I have criticisms of it and sometimes regret that choice when I run the code. Pipelines let you compute complex chains of operations. They also matter for correct cross-validation. If you first select the best variables and then cross-validate using only those selected variables, you're doing cross-validation wrong and deceiving yourself.

Statistically, what you need to do is cross-validation on the whole set of things. If that doesn't make sense to you, The Elements of Statistical Learning is a free PDF, section 7.10.2. You can read that, and you may still be confused, but they tell me that's the resource to go through. Doing cross-validation well, simply from the mechanics of getting your code together and doing the whole chain of operations needed for correct cross-validation, is hard to do in most machine learning programming environments, I think. This is by far, for me, the least painful way I've ever done it.

Finally, pipelines combined with grid search make model selection easy. Think of a pipeline as a space of models and search that space for the best model.

**Audience member:** Dataset sizes and speed? Have you had any experience with kind of really big data?

What's really big data?

**Audience member:** Terabytes.

No, scikit-learn isn't the right solution for terabytes of data in this setting.

What is? You could do a gradient descent model or some really simple thing that you could implement on Hadoop.

**Audience member:** I might have a suggestion on that. I know PyTables is a layer to access a hierarchical data format, and pandas integrates well with it. It's basically: I don't have enough memory space for this dataset that I would really like to operate on all in memory.

**Audience member:** It abstracts that storage so you can save data to disk and swap chunks into and out of memory as needed for calculations. That can help when a dataset is too large to fit in memory.

You could imagine splitting your data and training models that you can then average, but there's just nothing pretty about machine learning on terabytes of data at this point.

**Audience member:** Another thing I would bring up is this library is built on NumPy, the Python numerical array library. A lot of your other statistical and mathematical libraries and extensions in Python are using the same thing. If you have some other library that does something of interest and can get an array out of it, you can use that as input to your things from scikit-learn, or extensions that other people have made from that.

**Audience member:** It makes everything portable if you can use what others have done.

If you can get the Fortran compiler to install NumPy on your computer, then it's easy.

## Resources

- [scikit-learn documentation](https://scikit-learn.org/stable/)
- [The Elements of Statistical Learning (see section 7.10.2)](https://hastie.su.domains/ElemStatLearn/)
