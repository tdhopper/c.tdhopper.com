---
title: "Challenges in Applying Machine Learning to Cybersecurity"
date: 2018-06-23
slug: ml-for-security
aliases: [/blog/ml-for-security/]
portfolio: true
description: Talk on challenges of applying machine learning to cybersecurity
Thumbnail: /projects/bsides2018.png
youtube: "OS6j1Y2tJLY"
---

I gave this talk at [BSides Asheville](http://bsidesasheville.com) in 2018 about the practical challenges of applying machine learning to cybersecurity.

## At a glance

- Security models face challenges that toy datasets hide: ambiguous problem definitions, expensive labels, restricted data, and unequal costs for false positives and false negatives.
- Models decay as systems and attackers change; adversarial probing and feedback from blocking decisions complicate both evaluation and retraining.
- Interpretability and regression testing matter because a new model can improve overall accuracy while opening a security hole or blocking legitimate software.

<details>
<summary>Watch the talk (51:22) and browse the slides</summary>

{{< youtube OS6j1Y2tJLY >}}

<iframe  class="embed-responsive-item" src="https://docs.google.com/presentation/d/e/2PACX-1vSxsBcas-WSaIchfsPU5uJI5mEiWW9oHxsGuW59H61P_XD-VGCNTaPro92fsWa1ovjyKCu2S4CluBi7/embed?start=false&loop=false&delayms=3000" frameborder="0" width="960" height="569" allowfullscreen="true" mozallowfullscreen="true" webkitallowfullscreen="true"></iframe>

</details>

## Background and the limits of AI marketing

[00:12](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=12s) I'm a data scientist at Cylance, a next-generation antivirus and anti-malware company. This is the first security conference I've spoken at, and actually the first I've attended.

My background is math and operations research, a kind of applied math, rather than cybersecurity.

I did a computer science minor in college and came into cybersecurity through data science and machine learning. I've worked in this space for a little over three years, at Qadium, then Distil Networks, a malicious web bot mitigation company, and now Cylance. I work remotely from Raleigh.

One distinction I think is mostly useless here is machine learning versus artificial intelligence. In the last couple of years, artificial intelligence has resurged as a term, largely through marketing departments. For the applications I'm discussing, the challenges are the same whichever term you use.

People might give you more money if you say artificial intelligence. I found reasonable articles about its cybersecurity applications, but executives also love posting hype on LinkedIn: claims that machine learning can analyze large pools of data, correlate events, distinguish atypical behavior, and detect advanced threats. There are valuable applications, but it's not a magic bullet. You can't dismiss the effort of automating threat intelligence by saying, just apply machine learning or AI.

The manual, human effort isn't going away overnight. Applying machine learning effectively is extraordinarily challenging and therefore expensive.

## Supervised learning in security applications

[04:27](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=267s) I'll focus on supervised learning. Machine learning can roughly be divided into supervised and unsupervised methods. If supervised methods are difficult to apply to cybersecurity, unsupervised methods are even harder. The concerns here apply to those too.

Supervised learning means algorithmically learning patterns from labeled data and using them to predict labels on new data. At my previous company, we received enriched NGINX logs and wanted to predict whether the user or system behind an HTTP request was malicious. You might manually label a collection of requests, then learn patterns to make future predictions.

In anti-malware, you can collect binary files, label them malicious or not, and train a mathematical model to detect patterns correlated with maliciousness. A model is a function we train on data to make predictions. Training means learning or mathematically updating its free parameters based on that data.

Some applications of machine learning in cybersecurity include bot detection, which Distil Networks provides. It's a huge space: companies trying to stop malicious actors stealing data, DDoSing, committing account fraud, and all kinds of other things.

It's almost impossible to do strictly manually, if for no other reason than that it happens in real time. You have to respond to HTTP requests instantly. Other applications are intrusion detection, biometric authentication—a huge area these days—and malware detection, as Cylance and others provide using machine learning.

Automated penetration testing. And of course, one of the most famous and successful examples is spam detection. We all remember email fifteen years ago, when we got tons of spam into our inbox. Now, if you use a major email provider, you almost never see spam. Those are machine learning models, or probably more realistically, a combination of models and human rules. Spam detection is an incredibly effective system. I think there are reasons about that particular problem that make it easier than others and help make it so successful.

## Why cybersecurity is not a bed of irises

[09:15](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=555s) A famous toy dataset is Fisher's iris data: 150 examples of three iris varieties, with four measurements for each flower. It's a classic machine learning example, though you could also approach it with statistical methods; that distinction is blurry too.

Can you train a model that receives those measurements and predicts the iris variety? To inspect four-dimensional data in two dimensions, you can plot pairs of measurements, coloring points by variety. The groups are somewhat separated.

{{< figure src="/images/talks/OS6j1Y2tJLY/iris-feature-pairs.jpg" alt="Pairwise plots of four iris measurements, colored by flower variety" caption="The iris dataset is small, static, and comparatively easy to inspect." link="/images/talks/OS6j1Y2tJLY/iris-feature-pairs.jpg" width="894" height="654" >}}

Even with a pencil, you could draw a line roughly dividing this data. Machine learning is essentially teaching a computer to draw an optimal line in higher-dimensional space. It's a common, popular example: here's how machine learning works.

You can pip install scikit-learn, train different models, measure accuracy, and say, great, I have a model that makes predictions. Conceptually, there's overlap with cybersecurity. Whatever your data, whether web logs or binary files, you're thinking of a mathematical, essentially vector-space representation. You transform data into numbers and ask whether you can learn patterns. There is that similarity, yet the reality of a toy problem and effective machine learning in a real-world production environment are worlds apart. I don't want to be a gatekeeper, scare people off, or discourage you from an introductory Coursera class and problems like these.

My goal is to encourage skepticism about companies' machine learning and AI marketing, so you can ask better questions and evaluate their claims.

Several aspects distinguish this toy problem from real-world cybersecurity. The dataset is static: just 150 data points. You could collect more, but the toy example lets you work with data you know and that isn't growing.

It's low-dimensional. Four dimensions are easier for humans to conceptualize and for models to find patterns in. Some intuitions from low-dimensional data don't extend to hundreds of dimensions.

We can conceive things about two, three, or four dimensions that stop applying in higher dimensions.

The data is mostly separable: you can draw lines between the colored groups fairly effectively. For complex problems, a challenge is defining features, the numerical representation, so the data becomes separable. Flower measurements are also interpretable. That makes it easier to understand how models operate and when they fail.

If you wanted more labels, say you had 150 data points and needed 1,000, you could pretty easily go out and collect more measurements, if you can find enough irises. I actually don't know how Fisher's measurements work, but if you understood them, you could train someone else to make the same measurements pretty effortlessly. That certainly isn't the case in cybersecurity. Finally, this problem is somewhat stationary, a technical term in statistics. Here, it's more like how we use it colloquially: the data isn't changing.

If we added flowers or did this in real time—say we're an iris-processing factory with a machine taking measurements to identify varieties—it's reasonable to expect measurements won't come from a different data distribution over time. Maybe flowers vary regionally or seasonally, but we'd hope an iris now and one of the same variety years from now have measurements from the same kind of distribution.

Cybersecurity is not a bed of irises. The example helps explain machine learning, but it isn't as complex as real-world problems. That's not a criticism of Fisher: he wasn't claiming his data would apply to cybersecurity a century later.

You might say this was true before 2009, but now we have convolutional or recurrent neural networks, so it's easy. That's patently false. Deep learning solves some problems extraordinarily well, yet most caveats I'll give still apply. Don't let people trick you into that.

For the most part, deep learning isn't categorically different from the things people were doing before it. It does have advancements, but it's not completely different.

## Challenge 1: defining the problem

[18:53](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1133s) First, define the problem. An arbitrary definition of cybersecurity is safeguarding computer networks and their information from penetration, malicious damage, or disruption. Effective threat intelligence requires knowing what problem you're trying to solve.

In my relatively limited experience with cybersecurity, coming into this world in the last few years, it's easy to say malicious, damage, or disruption. Yet concretely defining what those mean in a way you can teach a computer to recognize is significantly more challenging. It's not necessarily black or white. Charles Kettering, who was head of research at General Motors in its early days, has a quote: a problem well stated is half solved. That could not be more true in applying machine learning to cybersecurity. Getting to where we know what problem we're trying to solve is at least half the work. In the malicious web bot space, there are two immediate questions. You have traffic coming to your website and want to block malicious bots. The first question is: what is a bot?

Does a bot strictly mean a computer operating independently of a human operator? There are all kinds of difficulties there. If you define it, can you detect it? That's another question. Secondly, what's a bot with malicious intent versus one without it? In many ways that depends on the end user. Something might have both malicious and non-malicious purposes or intent.

You can get into ethical questions there. All kinds of questions need answers before you decide how to do this.

In the malware space, what is malicious software? A temptation for a company blocking malware is to prevent any system from running AutoIt because you can do dangerous things with it. Yet many people use AutoIt as an important part of their toolkit in running their companies. It's an example of software with good and bad uses. I want a definition of malicious software, but just because I define it, can I actually know it when I see the software? How do I know that I can know that?

Does the definition of malicious stay constant over time? A simple example is malware from twenty years ago that no longer runs on a system, or malware targeting a system that's been patched so it can't execute its malicious functions. If it can't do damage, do we still consider it malicious? There are more complex examples, but nailing down what you mean by the problem is challenging.

Going to a data science team—potentially speaking from experience here—who aren't domain experts in your particular realm of cybersecurity and telling them, go block this malicious thing, then hemming and hawing when they ask what you mean by malicious or damaging, doesn't work. There's no magic thing in data science that knows what malicious means.

## Challenge 2: obtaining reliable labels

[24:03](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1443s) Supervised learning is effectively pattern matching. It requires a sufficiently large collection of accurately coded examples, so a computer has patterns to learn.

It needs ground truth to recognize patterns from. Usually it needs positive and negative examples: a good number of malicious things and a good number of benign things. This is one of the biggest challenges in machine learning. I saw a relevant tweet last night: from every CEO ever, I thought AI meant we didn't have to label data anymore. That's not the case.

Having good labeled data is still essential for machine learning. In image recognition, deep learning has made changes: it has allowed models to learn more things from unlabeled data, then learn faster when you have labeled data. That's deceived people into thinking we don't need labeled data anymore. At Cylance, or anyone doing machine learning in anti-malware, we have teams of human experts executing files in sandboxes, decompiling files, and researching whether things are malicious. We're collecting examples of non-malicious software to store as examples too. We need to learn patterns in malware and non-malicious software.

This is a huge challenge, very expensive, and absolutely essential. Going back to the iris example, you could train someone to label iris data by taking measurements. It requires a more advanced skill set to train someone to distinguish examples in the security space, and more advanced skills mean more expense.

## Challenge 3: the cost of being wrong

[27:25](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1645s) Challenge three: what's the cost of predicting incorrectly? Machine learning models are never going to be completely right all the time. If you want never to incorrectly say something is malicious, your model is never going to be able to say anything at all. If you're making predictions, you'll be wrong at times. From the business perspective, you need to quantify, or at least attempt to quantify, the implications of a model being wrong, particularly if it's making automated decisions.

In malicious web bots, a wrong model might start blocking people trying to buy sale items on Black Friday. You're immediately losing revenue. If you block humans incorrectly, they get mad and may not return. Or you fail to block an advanced botnet and it DDoSes your site. That can be costly. In those cases, lost revenue is easier to quantify. Sometimes the cost of an attack is harder to quantify. In malware, if we fail to block it and customers get ransomware, they blame us.

That's costly to them and bad for our reputation. Blocking something incorrectly is an important nuance: it may annoy people, but with malware protection you can whitelist something. It doesn't have the same detrimental effect as blocking someone buying on Black Friday. For a malware provider, there's a huge imbalance between blocking something benign and failing to block something malicious.

Failing to block something malicious could have huge detrimental costs. Blocking something that isn't malicious is mostly annoying, unless you do it too much and damage your reputation. That nuance matters when you're fitting a model to your data. Most machine learning models, if you use the default settings, assume those two costs are equal: the cost of a false positive and a false negative. In reality, probably in most spaces, that isn't true.

Beyond that, how do you quantify or measure those costs to evaluate models and whether they can be used in production?

## Challenge 4: model drift and updating

[31:17](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1877s) Model predictions decay over time: model drift. In largely human systems, models tend to get worse unless you update them. Cylance and other machine-learning-driven anti-malware tools can block future malware with models trained now, because they're looking at patterns rather than only databases of hashes. That's a major selling point. But if we stopped updating because we can block malware that hasn't been written yet, our models would get worse and worse.

Malware authors may learn to work around our tools, or systems and operating systems change, so patterns may no longer apply. There could be other reasons, but if we keep using these trained models without updating them, they'll get worse. Once you start, you must stay on top of it. That's true in cybersecurity and other machine learning applications.

Dynamically updated models are rarely used. If someone tells you their model learns all the time as new data comes in, they're probably lying to you. Every marketing team wants to say it, and there are cases where it's possible, but the challenges are typically insurmountable for several reasons. Sometimes a model's structure isn't conducive to online learning, learning from incoming data. There's also too much risk of models being gamed.

You could have a model recognizing malware, and someone throws tons of examples at it that force it off course. There are a number of reasons this is really hard. Everyone wants you to think they're doing it, but it's virtually impossible in many applications. An exception is that sometimes you can make local adjustments. Think of Face ID on an iPhone: it has a model making local adjustments to adapt to your face.

## Challenge 5: adversarial behavior

[34:52](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2092s) Face ID is an example of local adaptation in real time, but only small parts of the model change. Other underlying components stay static and are updated in a controlled environment. Security models face adversaries who actively want to bypass them. A video made while I worked in bot mitigation shows a robot arm clicking an I am not a robot checkbox. It's silly, and the computer has cookies Google considers trustworthy, but it illustrates the underlying problem.

If you're trying to stop someone from doing something they have an incentive to do, they'll try to find ways around your model. In malware, we spend a lot of time making models so you can't take malware and add a bunch of junk code that does nothing, or doesn't execute, and suddenly your PE file looks different and the model fails to classify it as malicious. We spend a lot of time hardening our models to prevent that. Malicious actors have financial or other incentives to get around security products, and they'll keep trying. There's a subtler thing here: repeated access to model predictions allows adaptive behavior.

If your model is accessible as an oracle, as anti-malware tools unfortunately are, people can model your model. They can intelligently choose inputs, observe predictions, and find ways around it. That's essentially unavoidable in anti-malware. Elsewhere, you may limit access, but exposing predictions gives away information.

## Challenge 6: feedback loops

[38:14](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2294s) Challenge six: feedback loops. Blocking malicious actors changes your data. Bot mitigation is a good example. You have web logs you somehow manually classify as malicious or not, then train a model to recognize future malicious actors. You put it into production and block traffic. That changes your logs: you have less malicious traffic. In web logs, a malicious actor doesn't just have one line.

They have hundreds, thousands, or millions of log lines. If you stop them effectively, they might have just one or two. You see them a couple of times, block them from your network or from making HTTP requests, and they're gone from your data. Then your model drifts and decays in quality, so you need to retrain. You don't want to retrain on old data; you want new data. But the new data is biased against malicious actors because you're removing them from it.

You're training a model on data biased from what would naturally occur without your mitigation strategies. This creates a feedback loop. If you don't account for it, you retrain, get worse predictions, and have to explain why. There's an amazing paper from Google researchers called Machine Learning: The High-Interest Credit Card of Technical Debt. Great title, and a great paper.

If you're interested in production machine learning, or already doing it and haven't read this paper, you should. It's approachable, not highly technical. It discusses feedback loops and other production challenges that may scare you off from doing it.

## Challenges 7 and 8: data access and interpretability

[40:39](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2439s) Security data is restricted by its nature. Will you, as the researcher, get access to enough of it to learn patterns and make future predictions?

Similarly, can you access both malicious and benign data? Sometimes someone is happy to give you examples of malicious data, but can't share benign data because it's their private business files. GDPR is changing this too. If you have customers in Europe, they might be legally prohibited from allowing you to take their data into the U.S. to train a model and send the model back to Europe. We're hiring malware analysts in Ireland specifically to look at data we can't bring to the U.S. It's the reality, but it's changing how people do business.

Are you going to be able to get access to the data that you need?

Challenge eight: model interpretability. Many classes of models are inherently difficult to explain, by which we mean the predictions they make. Someone asks, why did it make that prediction on this piece of data? Even defining explainability is challenging on its own. Assuming you have a definition, some models do such convoluted things with data that it's difficult to offer anything beyond literally showing what they did: we multiplied these things by these decimals, did these mathematical operations, and got a result. That's meaningless to someone trying to understand why it happened.

If your CEO uses your security product, they'll eventually see something blocked or allowed that surprises them. They'll come to the data science team and ask why it happened. Saying you can't explain it isn't enough. Analyst teams, customer success teams, customers, and potentially regulators will want answers. Without forethought, those answers are hard to provide. It's a huge question in machine learning generally and comes up often in my work.

## Challenge 9: regressions when models change

[44:16](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2656s) I call the final challenge non-Pareto model transitions. Retraining can introduce classification regressions—in the software-testing sense, not the statistical sense. A model that once made a correct prediction may make an incorrect one after an update. Many training methods are probabilistic, so even training the same model on the same data can produce different predictions.

This can introduce security holes. We deal with this in malware. Your model has always blocked some known malware, then you retrain it and, for whatever reason—going back to explainability, it might be hard to explain—it suddenly stops blocking that malware. Or you release a new model, you're blocking malware, and suddenly your new model blocks Microsoft Word on all your customers' computers.

It's not universally worse or getting everything wrong. I chose non-Pareto because it's probably not better in every possible instance. It's better in a lot of instances, but in some you have regressions where the model suddenly becomes incorrect. There are ways to deal with this, but the reality is you have to deal with it.

You can't just let this happen in many applications. There are probably some where you can get away with it.

## Questions: combining models with expert systems

[49:04](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2944s) **Question:** Could machine learning harvest interesting findings, then pass them into a classic expert system or another product, so useful knowledge persists without degrading with the model?

The question is whether you can use machine learning to detect interesting things and then somewhat manually put them into an expert system. There's a lot of possibility, depending on the application. You can train a model, then manually review what it detects.

That's completely application dependent. But in many problem spaces there's certainly opportunity for interaction between humans and machine learning models. It's basically like Google, right? Google is a machine learning product that searches and orders the search results, putting the things at the top that you might find interesting. There are many analogies to using analysts and machine learning products together.

## Resources

- [Google Research: Machine Learning, the High Interest Credit Card of Technical Debt](https://research.google/pubs/machine-learning-the-high-interest-credit-card-of-technical-debt/)
- [scikit-learn: The Iris dataset](https://scikit-learn.org/stable/auto_examples/datasets/plot_iris_dataset.html)
- [AutoIt scripting language](https://www.autoitscript.com/site/autoit/)
