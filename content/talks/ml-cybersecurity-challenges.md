---
title: "Challenges in Applying Machine Learning to Cybersecurity"
date: 2018-06-23
slug: ml-for-security
aliases: [/blog/ml-for-security/]
portfolio: true
description: Talk on challenges of applying machine learning to cybersecurity
Thumbnail: /projects/bsides2018.png
image: preso.png
youtube: "OS6j1Y2tJLY"
---

Read the [edited transcript](#transcript) below, with a summary, chapter headings, timestamp links, and downloads.

I gave a talk called _Challenges in Applying Machine Learning to Cybersecurity_ at [BSides Asheville](http://bsidesasheville.com). Here are my slides:

<div class="embed-responsive embed-responsive-16by9">
<iframe  class="embed-responsive-item" src="https://docs.google.com/presentation/d/e/2PACX-1vSxsBcas-WSaIchfsPU5uJI5mEiWW9oHxsGuW59H61P_XD-VGCNTaPro92fsWa1ovjyKCu2S4CluBi7/embed?start=false&loop=false&delayms=3000" frameborder="0" width="960" height="569" allowfullscreen="true" mozallowfullscreen="true" webkitallowfullscreen="true"></iframe>
</div>

And the video:

{{< youtube OS6j1Y2tJLY >}}

## Transcript

**Recording length: 51:22.** [Watch on YouTube](https://www.youtube.com/watch?v=OS6j1Y2tJLY) · [Download edited transcript (text)](/transcripts/OS6j1Y2tJLY.txt) · [Download automatic captions (SRT)](/transcripts/OS6j1Y2tJLY.srt)

Generated with AssemblyAI and edited for readability, preserving examples and Q&A. Summaries and headings are editorial additions; brackets mark unclear passages. Timestamp links open the video. Automatic captions may contain recognition errors. Technical descriptions and advice reflect the time of the talk.

### At a glance

- Security models face challenges that toy datasets hide: ambiguous problem definitions, expensive labels, restricted data, and unequal costs for false positives and false negatives.
- Models decay as systems and attackers change; adversarial probing and feedback from blocking decisions complicate both evaluation and retraining.
- Interpretability and regression testing matter because a new model can improve overall accuracy while opening a security hole or blocking legitimate software.

### Background and the limits of AI marketing

[00:02](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2s) **Tim Hopper:** We are ready. Can you just shut that door? Okay. Thank you.

[00:12](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=12s) **Tim Hopper:** I'm Tim Hopper, a data scientist at Cylance. I assume most of you have heard of Cylance, a next-generation antivirus and anti-malware product. This is the first security conference I've spoken at, and actually the first I've attended.

[00:35](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=35s) **Tim Hopper:** Thank you. After I applied to speak, I thought they probably wouldn't be interested, so I bought tickets to the Mandolin Orange concert in Raleigh tonight. I'll have to leave pretty soon after this talk. If you want to get hold of me, I'm happy for you to; I'll stay around for maybe an hour. My background is math and operations research, a kind of applied math, rather than cybersecurity.

[01:07](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=67s) **Tim Hopper:** I did a minor in computer science in college, but I'm relatively new to cybersecurity in my life. I've been doing it for a little over three years in the data science space. I came into cybersecurity through data science and machine learning applications. I've worked at Qadium, then Distil Networks, a malicious web bot mitigation company, and now I'm at Cylance. I love western North Carolina; I grew up visiting my grandparents here and dream of moving here one day. I'm in Raleigh and work remotely for Cylance. I have pictures of the mountains if you'd like to see them.

[01:54](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=114s) **Tim Hopper:** As I start, there's a distinction I think is mostly useless here: machine learning versus artificial intelligence. In the last couple of years, artificial intelligence has had a resurgence as a term, largely through marketing departments. There's really no significant distinction to be made in talking about applying artificial intelligence versus machine learning. My talk is Challenges in Applying Machine Learning to Cybersecurity.

[02:26](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=146s) **Tim Hopper:** You could replace machine learning with artificial intelligence and it would be the same, except people might give you more money if you say artificial intelligence, so it's less challenging. When I looked for articles about AI or machine learning hype in cybersecurity, I also found more reasonable approaches. But executives love posting hype articles on LinkedIn, with things like: the scalability and automation capability of machine learning can efficiently analyze large pools of data, correlate simultaneous events, and learn to separate atypical from typical behaviors, enabling it to detect potential threats even at an advanced level. The title is AI is the future of cybersecurity. There certainly are valuable applications, but it's not a magic bullet. This follows up well on Dan's talk about automating threat intelligence. Someone could say, you don't need all this automation effort; you just need machine learning or artificial intelligence for your threat intelligence work.

[04:02](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=242s) **Tim Hopper:** You don't have to do all this automation—manual automation, that's too much. The reality is that the manual effort, the human effort, isn't going away overnight. Applying machine learning effectively is extraordinarily challenging and thus very expensive.

### Supervised learning in security applications

[04:27](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=267s) **Tim Hopper:** For some technical context, I won't go deeply into what machine learning is. I'll focus on supervised learning, a term many of you have probably heard. Machine learning can roughly be divided into supervised and unsupervised methods. I'm focusing on supervised methods because if they're hard to apply to cybersecurity, unsupervised methods are even harder. These concerns apply to unsupervised methods too.

[05:06](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=306s) **Tim Hopper:** Roughly, supervised learning is methods for algorithmically learning patterns from data—terrible grammar here—and making predictions on unlabeled data. You're trying to learn patterns from data where you have labels for something you want to predict, then apply those patterns to data without labels. In my previous company, in malicious web bot detection, we had essentially enriched NGINX logs coming in. Customers make HTTP requests, we see the request, and we want to predict whether the user or system behind it is malicious. You might manually add labels to a bunch of data and learn patterns that you can use to predict in the future.

[06:14](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=374s) **Tim Hopper:** In the anti-malware case, you can collect binary files, label them as malicious or not, and teach your machine learning model—which is a mathematical formulation—to detect patterns in those files that correlate with maliciousness. Then you make predictions in the future. I'm going to use the term model pretty liberally. It can mean a number of things, but it's really a function we can train on some data to make predictions about something. Training means finding parameters for that function to make specific predictions for your example. Think of a model in the general class as having free parameters you can fit; you automatically learn or mathematically update those parameters based on your data. That's a three-minute introduction to machine learning, to give you context for the terminology in the rest of the talk.

[07:24](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=444s) **Tim Hopper:** Some applications of machine learning in cybersecurity include bot detection, which Distil Networks provides. It's a huge space: companies trying to stop malicious actors stealing data, DDoSing, committing account fraud, and all kinds of other things.

[07:53](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=473s) **Tim Hopper:** It's almost impossible to do strictly manually, if for no other reason than that it happens in real time. You have to respond to HTTP requests instantly. Other applications are intrusion detection, biometric authentication—a huge area these days—and malware detection, as Cylance and others provide using machine learning.

[08:23](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=503s) **Tim Hopper:** Automated penetration testing. And of course, one of the most famous and successful examples is spam detection. We all remember email fifteen years ago, when we got tons of spam into our inbox. Now, if you use a major email provider, you almost never see spam. Those are machine learning models, or probably more realistically, a combination of models and human rules. Spam detection is an incredibly effective system. I think there are reasons about that particular problem that make it easier than others and help make it so successful.

### Why cybersecurity is not a bed of irises

[09:15](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=555s) **Tim Hopper:** If you've studied machine learning at all, even casually, you've probably come across a famous toy dataset, Fisher's iris data. Fisher was a geneticist a hundred years ago or so. He took 150 measurements from three types of irises, measuring four parts of the iris, the numbers on the chart. The varieties' names are pictured on the right. It's a classic machine learning example. If you took statistics before machine learning became all the rage, you could do this with statistical methods too; that distinction is blurry as well.

[10:19](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=619s) **Tim Hopper:** The question becomes: can you train a mathematical model to receive these measurements as input and output the type of iris as the prediction? This is four-dimensional data. The charts on the left attempt to visualize four dimensions in two dimensions by looking at pairs of dimensions together. You can see that in each dimension the data, the colors, are somewhat separated from one another.

[10:59](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=659s) **Tim Hopper:** Even with a pencil, you could draw a line roughly dividing this data. Machine learning is essentially teaching a computer to draw an optimal line in higher-dimensional space. It's a common, popular example: here's how machine learning works.

[11:26](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=686s) **Tim Hopper:** You can pip install scikit-learn, train different models, measure accuracy, and say, great, I have a model that makes predictions. Conceptually, there's overlap with cybersecurity. Whatever your data, whether web logs or binary files, you're thinking of a mathematical, essentially vector-space representation. You transform data into numbers and ask whether you can learn patterns. There is that similarity, yet the reality of a toy problem and effective machine learning in a real-world production environment are worlds apart. I don't want to be a gatekeeper, scare people off, or discourage you from an introductory Coursera class and problems like these.

[12:50](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=770s) **Tim Hopper:** Really, my desire is to encourage you to be a skeptic when you hear companies' marketing spiels about machine learning and artificial intelligence: hopefully ask better questions and evaluate the claims they're making. And to know that Cylance has solved all these problems and our product is perfect.

[13:18](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=798s) **Tim Hopper:** If anybody's listening. Several aspects distinguish this problem from real-world problems, particularly cybersecurity. One is the static dataset: you have 150 data points. You could collect more, but in the toy example it's easier to deal with data you know and that isn't growing.

[13:57](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=837s) **Tim Hopper:** Similarly, it's low-dimensional. Four dimensions are easier for humans to conceptualize and models to find patterns in. There are things about low-dimensional data whose analogies don't extend to higher dimensions. That's a whole other talk.

[14:26](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=866s) **Tim Hopper:** We can conceive things about two, three, or four dimensions, but when we think about hundreds of dimensions, things we might assume don't apply.

[14:42](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=882s) **Tim Hopper:** The data is mostly separable. If you look at those graphs, you could draw a line between the colors pretty effectively. One challenge in more complex problems is defining your features, your numerical representation of data, in a way that makes it separable. The data is pretty interpretable: these are measurements straight from your flowers. Interpretable data makes it easier to interpret how models operate and understand when they're failing.

[15:20](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=920s) **Tim Hopper:** If you wanted more labels, say you had 150 data points and needed 1,000, you could pretty easily go out and collect more measurements, if you can find enough irises. I actually don't know how Fisher's measurements work, but if you understood them, you could train someone else to make the same measurements pretty effortlessly. That certainly isn't the case in cybersecurity. Finally, this problem is somewhat stationary, a technical term in statistics. Here, it's more like how we use it colloquially: the data isn't changing.

[16:19](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=979s) **Tim Hopper:** If we added flowers or did this in real time—say we're an iris-processing factory with a machine taking measurements to identify varieties—it's reasonable to expect measurements won't come from a different data distribution over time. Maybe flowers vary regionally or seasonally, but we'd hope an iris now and one of the same variety years from now have measurements from the same kind of distribution.

[16:56](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1016s) **Tim Hopper:** All that to say, cybersecurity is not a bed of irises. The iris problem is helpful in understanding some aspects of machine learning, yet it really covers up—that's not fair, really. It just isn't as complex as the reality of machine learning and real-world problems. I think covers up is unfair, because Fisher wasn't making any claims that his data would be applicable to people trying to apply machine learning to cybersecurity a hundred years later.

[17:43](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1063s) **Tim Hopper:** You might say this was true before 2009, but now we have convolutional or recurrent neural networks, so it's easy. That's patently false. Deep learning solves some problems extraordinarily well, yet most caveats I'll give still apply. Don't let people trick you into that.

[18:29](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1109s) **Tim Hopper:** For the most part, deep learning isn't categorically different from the things people were doing before it. It does have advancements, but it's not completely different.

[18:44](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1124s) **Tim Hopper:** So 9 challenges to applying machine learning to cybersecurity in the next 25 minutes.

### Challenge 1: defining the problem

[18:53](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1133s) **Tim Hopper:** One is defining the problem. There are all kinds of definitions of cybersecurity. Here's an arbitrary one: safeguarding computer networks and the information they contain from penetration and malicious damage or disruption. In Dan's talk this morning, he said effective threat intelligence requires understanding the problem you're trying to solve.

[19:28](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1168s) **Tim Hopper:** In my relatively limited experience with cybersecurity, coming into this world in the last few years, it's easy to say malicious, damage, or disruption. Yet concretely defining what those mean in a way you can teach a computer to recognize is significantly more challenging. It's not necessarily black or white. Charles Kettering, who was head of research at General Motors in its early days, has a quote: a problem well stated is half solved. That could not be more true in applying machine learning to cybersecurity. Getting to where we know what problem we're trying to solve is at least half the work. In the malicious web bot space, there are two immediate questions. You have traffic coming to your website and want to block malicious bots. The first question is: what is a bot?

[20:58](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1258s) **Tim Hopper:** Does a bot strictly mean a computer operating independently of a human operator? There are all kinds of difficulties there. If you define it, can you detect it? That's another question. Secondly, what's a bot with malicious intent versus one without it? In many ways that depends on the end user. Something might have both malicious and non-malicious purposes or intent.

[21:40](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1300s) **Tim Hopper:** You can get into ethical questions there. All kinds of questions need answers before you decide how to do this.

[21:52](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1312s) **Tim Hopper:** In the malware space, what is malicious software? A temptation for a company blocking malware is to prevent any system from running AutoIt because you can do dangerous things with it. Yet many people use AutoIt as an important part of their toolkit in running their companies. It's an example of software with good and bad uses. I want a definition of malicious software, but just because I define it, can I actually know it when I see the software? How do I know that I can know that?

[22:39](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1359s) **Tim Hopper:** Does the definition of malicious stay constant over time? A simple example is malware from twenty years ago that no longer runs on a system, or malware targeting a system that's been patched so it can't execute its malicious functions. If it can't do damage, do we still consider it malicious? There are more complex examples, but nailing down what you mean by the problem is challenging.

[23:26](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1406s) **Tim Hopper:** Going to a data science team—potentially speaking from experience here—who aren't domain experts in your particular realm of cybersecurity and telling them, go block this malicious thing, then hemming and hawing when they ask what you mean by malicious or damaging, doesn't work. There's no magic thing in data science that knows what malicious means.

### Challenge 2: obtaining reliable labels

[24:03](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1443s) **Tim Hopper:** Similarly, supervised learning is effectively pattern matching. I presented this talk to my colleagues this week, and one colleague's complaint was that there were no dog GIFs. This was the best I could do that was somewhat relevant. Anyway, machine learning requires a sufficiently large amount of accurately coded examples. You're training a computer to recognize patterns.

[24:45](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1485s) **Tim Hopper:** It needs ground truth to recognize patterns from. Usually it needs positive and negative examples: a good number of malicious things and a good number of benign things. This is one of the biggest challenges in machine learning. I saw a relevant tweet last night: from every CEO ever, I thought AI meant we didn't have to label data anymore. That's not the case.

[25:20](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1520s) **Tim Hopper:** Having good labeled data is still essential for machine learning. In image recognition, deep learning has made changes: it has allowed models to learn more things from unlabeled data, then learn faster when you have labeled data. That's deceived people into thinking we don't need labeled data anymore. At Cylance, or anyone doing machine learning in anti-malware, we have teams of human experts executing files in sandboxes, decompiling files, and researching whether things are malicious. We're collecting examples of non-malicious software to store as examples too. We need to learn patterns in malware and non-malicious software.

[26:39](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1599s) **Tim Hopper:** This is a huge challenge, very expensive, and absolutely essential. Going back to the iris example, you could train someone to label iris data by taking measurements. It requires a more advanced skill set to train someone to distinguish examples in the security space, and more advanced skills mean more expense.

[27:18](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1638s) **Tim Hopper:** This is definitely one of the hardest problems in all my examples.

### Challenge 3: the cost of being wrong

[27:25](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1645s) **Tim Hopper:** Challenge three: what's the cost of predicting incorrectly? Machine learning models are never going to be completely right all the time. If you want never to incorrectly say something is malicious, your model is never going to be able to say anything at all. If you're making predictions, you'll be wrong at times. From the business perspective, you need to quantify, or at least attempt to quantify, the implications of a model being wrong, particularly if it's making automated decisions.

[28:10](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1690s) **Tim Hopper:** In malicious web bots, a wrong model might start blocking people trying to buy sale items on Black Friday. You're immediately losing revenue. If you block humans incorrectly, they get mad and may not return. Or you fail to block an advanced botnet and it DDoSes your site. That can be costly. In those cases, lost revenue is easier to quantify. Sometimes the cost of an attack is harder to quantify. In malware, if we fail to block it and customers get ransomware, they blame us.

[29:28](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1768s) **Tim Hopper:** That's costly to them and bad for our reputation. Blocking something incorrectly is an important nuance: it may annoy people, but with malware protection you can whitelist something. It doesn't have the same detrimental effect as blocking someone buying on Black Friday. For a malware provider, there's a huge imbalance between blocking something benign and failing to block something malicious.

[30:09](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1809s) **Tim Hopper:** Failing to block something malicious could have huge detrimental costs. Blocking something that isn't malicious is mostly annoying, unless you do it too much and damage your reputation. That nuance matters when you're fitting a model to your data. Most machine learning models, if you use the default settings, assume those two costs are equal: the cost of a false positive and a false negative. In reality, probably in most spaces, that isn't true.

[30:50](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1850s) **Tim Hopper:** Beyond that, how do you quantify or measure those costs to evaluate models and whether they can be used in production?

[31:07](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1867s) **Tim Hopper:** I'll try to refrain from saying at each point that this is one of the hardest problems, because these are all really challenging problems.

### Challenge 4: model drift and updating

[31:17](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1877s) **Tim Hopper:** Number four: model predictions decay over time. The technical term is model drift. Models used in largely human systems, and maybe other things, tend to get worse unless you continually update them. One advantage of Cylance, or potentially other machine-learning-driven antivirus and anti-malware tools, is that we can block malware in the future with models we train now. We're not just looking at databases of hashes; we're looking at patterns inside malware. We can stop things without having seen them before. That's a huge selling point. Yet if we stopped now and said, we can block malware that hasn't even been written yet, and rested on our laurels and drank a lot of beer, our models would get worse and worse.

[32:30](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1950s) **Tim Hopper:** Malware authors may learn to work around our tools, or systems and operating systems change, so patterns may no longer apply. There could be other reasons, but if we keep using these trained models without updating them, they'll get worse. Once you start, you must stay on top of it. That's true in cybersecurity and other machine learning applications.

[33:17](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=1997s) **Tim Hopper:** Dynamically updated models are rarely used. If someone tells you their model learns all the time as new data comes in, they're probably lying to you. Every marketing team wants to say it, and there are cases where it's possible, but the challenges are typically insurmountable for several reasons. Sometimes a model's structure isn't conducive to online learning, learning from incoming data. There's also too much risk of models being gamed.

[34:02](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2042s) **Tim Hopper:** You could have a model recognizing malware, and someone throws tons of examples at it that force it off course. There are a number of reasons this is really hard. Everyone wants you to think they're doing it, but it's virtually impossible in many applications. An exception is that sometimes you can make local adjustments. Think of Face ID on an iPhone: it has a model making local adjustments to adapt to your face.

### Challenge 5: adversarial behavior

[34:52](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2092s) **Tim Hopper:** That is a real-time example, but it's making changes to small parts of the model. Underlying things still have to be static and updated in a more controlled environment. Adversarial actors have an incentive to bypass your models. Someone made this video when I worked in bot mitigation: a robot arm clicking the I am not a robot box. It's silly, but there's so much reality behind what's going on. The computer has cookies Google thinks are good, so it's not quite as simple as this.

[36:01](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2161s) **Tim Hopper:** If you're trying to stop someone from doing something they have an incentive to do, they'll try to find ways around your model. In malware, we spend a lot of time making models so you can't take malware and add a bunch of junk code that does nothing, or doesn't execute, and suddenly your PE file looks different and the model fails to classify it as malicious. We spend a lot of time hardening our models to prevent that. Malicious actors have financial or other incentives to get around security products, and they'll keep trying. There's a subtler thing here: repeated access to model predictions allows adaptive behavior.

[37:14](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2234s) **Tim Hopper:** If your model is accessible in some sort of oracle form, which unfortunately an antivirus or anti-malware tool is, there are simplistic and more advanced mathematical ways people can—yeah, that's a great way of putting it—model your model. They can intelligently decide how to throw data at it to see what it predicts, then find ways around it. This is basically unavoidable in anti-malware. In other spaces, you may be able to limit someone's access to your model, but in some sense you're giving away data by making predictions visible.

### Challenge 6: feedback loops

[38:14](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2294s) **Tim Hopper:** Challenge six: feedback loops. Blocking malicious actors changes your data. Bot mitigation is a good example. You have web logs you somehow manually classify as malicious or not, then train a model to recognize future malicious actors. You put it into production and block traffic. That changes your logs: you have less malicious traffic. In web logs, a malicious actor doesn't just have one line.

[39:01](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2341s) **Tim Hopper:** They have hundreds, thousands, or millions of log lines. If you stop them effectively, they might have just one or two. You see them a couple of times, block them from your network or from making HTTP requests, and they're gone from your data. Then your model drifts and decays in quality, so you need to retrain. You don't want to retrain on old data; you want new data. But the new data is biased against malicious actors because you're removing them from it.

[39:28](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2368s) **Tim Hopper:** You're training a model on data biased from what would naturally occur without your mitigation strategies. This creates a feedback loop. If you don't account for it, you retrain, get worse predictions, and have to explain why. There's an amazing paper from Google researchers called Machine Learning: The High-Interest Credit Card of Technical Debt. Great title, and a great paper.

[40:07](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2407s) **Tim Hopper:** If you're interested in production machine learning, or already doing it and haven't read this paper, you should. It's approachable, not highly technical. It discusses feedback loops and other production challenges that may scare you off from doing it.

### Challenges 7 and 8: data access and interpretability

[40:39](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2439s) **Tim Hopper:** Challenge seven: data access. I'll speed up a little so I have time for questions. By the nature of security problems, we're dealing with restricted data. Will you, as the researcher, get access to your data to learn patterns and make predictions in the future?

[40:59](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2459s) **Tim Hopper:** Similarly, can you access both malicious and benign data? Sometimes someone is happy to give you examples of malicious data, but can't share benign data because it's their private business files. GDPR is changing this too. If you have customers in Europe, they might be legally prohibited from allowing you to take their data into the U.S. To train a model and send the model back to Europe. We're hiring malware analysts in Ireland specifically to look at data we can't bring to the U.S. It's the reality, but it's changing how people do business.

[42:01](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2521s) **Tim Hopper:** Are you going to be able to get access to the data that you need?

[42:10](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2530s) **Tim Hopper:** Challenge eight: model interpretability. Many classes of models are inherently difficult to explain, by which we mean the predictions they make. Someone asks, why did it make that prediction on this piece of data? Even defining explainability is challenging on its own. Assuming you have a definition, some models do such convoluted things with data that it's difficult to offer anything beyond literally showing what they did: we multiplied these things by these decimals, did these mathematical operations, and got a result. That's meaningless to someone trying to understand why it happened.

[43:04](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2584s) **Tim Hopper:** If you provide a security product that your CEO dogfoods, your CEO will see something blocked, or not blocked, that they don't expect. They'll come to the data science team on Monday morning and say, tell me why this happened. You get to be Mary Poppins [unclear reference to slide] and walk away saying, I can't explain this. But analyst teams, customer success teams, customers, and potentially regulators will want answers. If you haven't thought about this beforehand, it will be hard to provide them. This is a huge question in machine learning generally that people are wrestling with, but it comes up a lot in my work. There's more to be said, but I'll save it for another talk.

### Challenge 9: regressions when models change

[44:16](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2656s) **Tim Hopper:** Finally, this is my worst challenge title: non-Pareto model transitions. It's probably one of the harder things to understand conceptually if you haven't worked with machine learning. As you update models, which we call retraining, they can introduce regressions in classifications. I mean regressions in the software-testing sense, not the statistical sense. A model that once made a correct prediction might suddenly make an incorrect one after an update. Even worse, many methods depend on probabilistic algorithms to find the parameters for training. You can train the exact same model on the exact same data, and in some cases, even if it's a very good model, get different predictions because of the nature of the probabilities.

[45:27](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2727s) **Tim Hopper:** This can introduce security holes. We deal with this in malware. Your model has always blocked some known malware, then you retrain it and, for whatever reason—going back to explainability, it might be hard to explain—it suddenly stops blocking that malware. Or you release a new model, you're blocking malware, and suddenly your new model blocks Microsoft Word on all your customers' computers.

[46:11](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2771s) **Tim Hopper:** It's not universally worse or getting everything wrong. I chose non-Pareto because it's probably not better in every possible instance. It's better in a lot of instances, but in some you have regressions where the model suddenly becomes incorrect. There are ways to deal with this, but the reality is you have to deal with it.

[46:51](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2811s) **Tim Hopper:** You can't just let this happen in many applications. There are probably some where you can get away with it.

### Recap, audience questions, and closing announcements

[47:02](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2822s) **Tim Hopper:** In conclusion, nine challenges in applying machine learning to cybersecurity. One, define the problem. Two, label your data as malicious or not, or whatever your taxonomy is. Three, what's the cost of being wrong? Can you quantify it?

[47:27](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2847s) **Tim Hopper:** If you can quantify it, how expensive is that, and can you fit it into your model? Four, models decay over time. You have to deal with models getting worse as the world changes. Five, adversarial actors have incentives to work around your models.

[47:56](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2876s) **Tim Hopper:** Six, biased feedback loops change retraining and model updates unless you control for the feedback, recognizing that acting on data changes its nature. Seven, can you access the data you need? Can you get it out of Europe? Will customers allow you to have it?

[48:22](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2902s) **Tim Hopper:** Do you have to work on their system? Can you put it in AWS? All these questions. 8, model interpretability. Once you get a machine learning model and it starts making predictions, are you going to be able to tell why those predictions were made and what they mean?

[48:36](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2916s) **Tim Hopper:** Nine, model instability. As models transition, they may suddenly make bad predictions that cause trouble.

[48:51](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2931s) **Tim Hopper:** I'm happy to take questions. I don't know how we're doing on time.

[48:55](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2935s) **Moderator:** We got maybe 1 or 2 minutes.

[48:57](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2937s) **Tim Hopper:** All right.

[48:57](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2937s) **Moderator:** Yeah.

[48:58](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2938s) **Moderator:** Probably take 1 or 2 questions.

[49:04](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2944s) **Audience member:** In terms of decay and instability, is there potential to use machine learning to harvest interesting things, then move what it learns into a new product or classic expert system, where the good things can persist without degrading in the model?

[49:24](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2964s) **Tim Hopper:** The question is whether you can use machine learning to detect interesting things and then somewhat manually put them into an expert system. There's a lot of possibility, depending on the application. You can train a model, then manually review what it detects.

[49:49](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=2989s) **Tim Hopper:** That's completely application dependent. But in many problem spaces there's certainly opportunity for interaction between humans and machine learning models. It's basically like Google, right? Google is a machine learning product that searches and orders the search results, putting the things at the top that you might find interesting. There are many analogies to using analysts and machine learning products together.

[50:29](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=3029s) **Tim Hopper:** All right. We're going to wrap it up there. I'll be around for a little while. If people have more questions, I'm happy to talk. Thank you.

[50:38](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=3038s) **Event organizer:** Again, a coin and a local product here: beer.

[50:45](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=3045s) **Tim Hopper:** I'm excited.

[50:45](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=3045s) **Event organizer:** If you still haven't gotten your T-shirt and have the survey, go get it. After that we'll give T-shirts to people who didn't do the survey. We're also doing a silent auction today and will start collecting for it in a bit.

[51:01](https://www.youtube.com/watch?v=OS6j1Y2tJLY&t=3061s) **Event organizer:** The top prize in the silent auction today is from Chris Nickerson. [Company name unclear] is going to donate a free pen test to anyone who has passed the PCI audit.

### Resources mentioned

Links to projects and reading discussed in the talk:

- [Google Research: Machine Learning, the High Interest Credit Card of Technical Debt](https://research.google/pubs/machine-learning-the-high-interest-credit-card-of-technical-debt/)
- [scikit-learn: The Iris dataset](https://scikit-learn.org/stable/auto_examples/datasets/plot_iris_dataset.html)
- [AutoIt scripting language](https://www.autoitscript.com/site/autoit/)
