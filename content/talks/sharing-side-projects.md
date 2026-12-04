---
title: "Sharing Your Side Projects Online"
date: 2016-10-05
description: "Tips and strategies for effectively sharing your side projects with the world."
image: preso.png
youtube: "uRul8QdYvqQ"
---

Read the [edited transcript](#transcript) below, with a summary, chapter headings, timestamp links, and downloads.

{{< youtube uRul8QdYvqQ >}}

## Transcript

**Recording length: 39:25.** [Watch on YouTube](https://www.youtube.com/watch?v=uRul8QdYvqQ) · [Download edited transcript (text)](/transcripts/uRul8QdYvqQ.txt) · [Download automatic captions (SRT)](/transcripts/uRul8QdYvqQ.srt)

Generated with AssemblyAI and edited for readability, preserving examples and Q&A. Summaries and headings are editorial additions; brackets mark unclear passages. Timestamp links open the video. Automatic captions may contain recognition errors. Technical descriptions and advice reflect the time of the talk.

### At a glance

- Make small scientific and data projects useful to others with a clear README, an explicit license, runnable examples, and declared dependencies.
- Tim demonstrates notebooks, Binder, command-line tools, and Cookiecutter as ways to make a project easier to try, install, and maintain.
- Sharing code is also an opportunity to practice software engineering and receive feedback; a GitHub profile need not be treated as a complete résumé.

### Who this talk is for

[00:00](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=0s) **Tim Hopper:** If you have a lot of experience, or even some experience, with packaging in Python, using Git and GitHub, or basic ways of sharing and distributing code, this isn't directed at you. But a lot of people are doing interesting things with Python, writing scripts for mathematical or scientific computation or data science, and don't know how to share that code beyond their own computer. That's where I was in grad school, which wasn't that long ago, and a lot of my fellow grad students were like that. I wish I'd had more motivation and direction to share things I was working on. That's why I'm here and what I'd like to talk about.

### Projects that stayed on one computer

[00:51](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=51s) **Tim Hopper:** A little personal history: if you don't count TI-BASIC, I learned to program reading this book in high school to build Lord of the Rings fan sites with PHP and MySQL. Probably for everyone's benefit, none of that code exists today. This was pre-GitHub; there weren't easy ways to share code with people. Everything lived on my machine, and no one ever saw it. In college, I did a lot of interesting things.

[01:28](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=88s) **Tim Hopper:** I studied math and computer science. All the interesting projects, at least the ones that still live on from college, exist only in this folder in my Dropbox. No one's ever seen the C++ pasted in Word documents, which is probably a good thing. I remember doing a report, interesting to me, on approximation methods for the traveling salesman problem. If I were doing it today, I'd like to share it with the world, because I think more people than my professor would be interested.

[02:05](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=125s) **Tim Hopper:** This was the first thing I put on GitHub in grad school at NC State: a Mathematica notebook on simulated annealing. Tragically, GitHub doesn't render Mathematica notebooks. Other than the GitHub description, ‘Class project to visualize simulated annealing,’ there's nothing about how to run it, what dependencies it has, what it might be good for, how others might use it, or how to start looking at it. Mathematica notebooks are less readable than Jupyter Notebook files, so it's essentially useless to anyone.

[02:52](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=172s) **Tim Hopper:** The premise of my talk is that this doesn't have to be the case for you. This was an interesting thing: I implemented simulated annealing from scratch. That isn't hard, but it's neat to walk through, and Mathematica has powerful visualization tools. If I'd taken the time to turn this into HTML and render GIFs, which is easy in Mathematica, this could have been a cool thing on my website for people to see.

### Sharing something other people can use

[03:26](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=206s) **Tim Hopper:** Instead, it's a GitHub project with one star—my star. No one's forked it or is watching it. Probably no one has opened these notebooks. Today, I'm still figuring this out, but one of my more successful projects is a tool for deploying a Twitter bot written in Python to AWS Lambda, so you can run a Twitter bot without needing a server. A small number of people have been happy using it and found it useful.

[04:14](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=254s) **Tim Hopper:** In part, that's because I've learned to do this better, and people benefit from what I've learned about sharing projects. If anyone wants these slides, the link in the bottom-left corner is bit.ly/pydata2016. They're on Google Slides. I'll have a bunch of links coming up, so you might want to pull that up later. My premise is that if you're here at PyData, you probably do interesting things too.

[04:49](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=289s) **Tim Hopper:** You've done some interesting data analysis. Maybe it's a toy problem, but your visualizations differ from someone else's. Or you have a special domain and an open dataset that people aren't looking at publicly. You may be doing all of that on your computer and telling a classmate or coworker, but no one gets to see it. If you take away one thing, I'd like you to have more confidence to take the things you probably do in your free time—the things I do in mine—and share them with a broader audience. The rest of this talk gives you things I've learned that help make that happen. I'm not going into a lot of technical detail.

### Learn Git and understand GitHub

[05:45](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=345s) **Tim Hopper:** The takeaways are things you can learn further in your free time, and I've provided links to help. First, you need to learn Git. It's difficult to use, but you need to know it. I procrastinated for a long time, but it's how software is exchanged these days. Even in personal projects, start learning how to use Git in a way that will eventually let you work well with other people, even if you're not doing that now.

[06:27](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=387s) **Tim Hopper:** It's easy to use Git sloppily on your own in a way that won't work well with a team. Code School has tutorials. The first is free and interactive on their website. I think you have to pay for the others, but that's a good start.

[06:50](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=410s) **Tim Hopper:** This GIF is relevant to anyone who's used Git, no doubt, and it's a great TV show. Something that confused me for longer than I'd like to admit was the difference between Git and GitHub. Understanding that is important. That could be a whole talk, but GitHub has a nice page on how to use it. Basically, GitHub is built on Git and provides a remote repository for managing your source code.

[07:28](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=448s) **Tim Hopper:** Git can communicate with different remote repositories, such as Bitbucket and other services. Even Heroku, if you deploy a website there, functions that way. But GitHub is what people use, and you need to know about it. Going back to the title, ‘Making Your GitHub the Best Résumé It Can Be,’ that was designed a little to draw you in. There's a lot of controversy over treating GitHub as a résumé.

[08:00](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=480s) **Tim Hopper:** If you look at my GitHub, it's about 90% unfinished projects, which may reflect my work life more than I'd like to admit. I don't know that GitHub should be considered your résumé. But if you're interviewing for a job, people will look at it. Making it attractive and inviting, showing that you're doing interesting things rather than having forked scikit-learn once five years ago, is worth doing.

[08:34](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=514s) **Tim Hopper:** It's ultimately to your benefit. ‘Pull request,’ for example, is a weird term. If you don't know what it means, learn the terminology around GitHub. Everyone here is smart enough to understand how it works, but you have to make yourself sit down and get over the hump.

[08:58](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=538s) **Tim Hopper:** That was true for me.

### Write the README first

[09:01](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=541s) **Tim Hopper:** Another piece of advice: when you're analyzing interesting data over a weekend out of curiosity, think about writing a README. There's an idea called README-driven development. People talk about test-driven development and other things, but this idea is to write down clearly, in paragraphs, what you're trying to do and what your project is trying to accomplish. It's helpful for moving your own project forward and for other people looking at it later. Think about working on some interesting code.

[09:54](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=594s) **Tim Hopper:** You're working on this simulated annealing project. Write three paragraphs about what it does. Put a heading, ‘Installation’ or ‘Dependencies,’ and explain how to get it running. Then explain where to see the example code. In 15 minutes, you've made your project go from basically useless to others to at least letting them know whether it might be valuable.

[10:21](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=621s) **Tim Hopper:** Show example output if that's appropriate. If it's a toy project, it's okay to say, ‘I worked on this to teach myself; you don't want to use this in production.’ Just explain what you're doing.

[10:37](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=637s) **Tim Hopper:** Put it in a file called README.md, and it'll show up on the project's front page on GitHub. This is a link to what I think is the original README-driven development article. It's worth reading, and others have written along the same lines. If you're putting software online, seriously consider licensing it.

### Choose a license

[11:06](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=666s) **Tim Hopper:** I'm definitely not a lawyer, but as best I understand it, if you put software online without a license, in the United States it's considered copyrighted and no one can use your code. It's potentially illegal even to copy and paste a snippet. You probably don't want that. You can license it by attaching a license file. I think choosealicense.com is an official GitHub site.

[11:32](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=692s) **Tim Hopper:** I'm not 100% sure of that. My animation is defeating me, but this is the license on one of my projects, notes on Dirichlet processes. It's an MIT license. To add a license to GitHub, you're basically copying and pasting text into a file called LICENSE.md. That's an accepted way to license software.

[12:02](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=722s) **Tim Hopper:** Let's see if I can get to that link.

[12:09](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=729s) **Tim Hopper:** Choosealicense.com walks you through choosing a license for your project. Read it yourself; it's a helpful way to start. It lists projects with various licenses. If nothing else, you can put a public-domain license. They have the Unlicense here. You can declare in your code that people can use this for whatever they want.

[12:43](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=763s) **Tim Hopper:** You can make money from this; you don't even have to attribute it to me. You could consider doing something like that. I've done that with some projects.

### Runnable examples and pyLDAvis

[12:52](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=772s) **Tim Hopper:** It's a small but potentially important thing. It allows people to use what you're working on in what they're working on. You can require attribution back to you, which makes you look good and maybe makes everyone win. Another valuable thing is to include runnable examples. People have been including IPython or Jupyter notebooks recently. There are limitations, but it can be nice. For example, notebooks don't diff well in Git, so version history is hard.

[13:48](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=828s) **Tim Hopper:** Another issue, true of any examples, is that a notebook can get out of date with the rest of your project. Force yourself to update examples when you update code. Still, I think it's a nice approach. A project I like is pyLDAvis, a way to visualize Latent Dirichlet Allocation topic models.

[14:18](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=858s) **Tim Hopper:** It's a way to look at categories of text, based on an R package. Ben Mabey, out of Utah, writes this. You can pip install it and get beautiful visualizations of topics and topic models. When you load this GitHub page, he has a nice README. Everything you're seeing here is text in his README file. You can see the raw file.

[14:55](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=895s) **Tim Hopper:** It's a reStructuredText file, and GitHub renders it on the project's front page. If this had been me a few years ago, I would have written the code, and you'd load the page and see a big index of code. I would have written nothing about how to use or run it. It would have been useless to everyone.

[15:23](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=923s) **Tim Hopper:** Put a README file there, and GitHub renders it. You can quickly see what the project does. It even has a badge showing it's on PyPI so you can pip install it, another showing the build is failing on Travis or something, and one showing the docs are updated on Read the Docs. You can learn to make these update automatically.

[15:47](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=947s) **Tim Hopper:** His README has nice installation instructions. He doesn't have really thorough documentation—actually, maybe it's better than I remember. What he has on Read the Docs is mostly a changelog, but he's included a nice Jupyter notebook, linked from the README and committed in the repository. With text and code, he walks through using the project. On nbviewer, you can look at it; unlike GitHub, nbviewer renders JavaScript, so you can see the topic visualizations there. You can also download the notebook and interact with it yourself.

### Let readers try notebooks with Binder

[16:39](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=999s) **Tim Hopper:** The code is available, so you can rerun and modify the notebook and learn from the examples. It's an interactive way to understand the code. If you're doing an interesting visualization, training a model in your free time, or looking at data in a new way, put together a notebook and publish it so others can download it and look into it. Another project, Binder, lets you add a badge to GitHub. Clicking it spins up a virtual machine to interact with the notebook without cloning it to your computer. This is mybinder.org.

[17:28](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1048s) **Tim Hopper:** They have example projects. The README has a ‘Launch Binder’ button. I don't know if it'll start in time, but it's going to create a virtual machine, install the Python dependencies from the requirements file, and launch the notebook for you.

[18:01](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1081s) **Tim Hopper:** Imagine going back to my example from grad school. I did something cool to turn in to my professor and probably got a fine grade. That was as far as it went. If I'd used a nonproprietary language, known more, and been more motivated to share it, I could have linked it from my blog's about-me page, Twitter, or LinkedIn. A few years later, when applying for a job, people could click through and say, ‘This guy knows how to implement simulated annealing himself,’ instead of, ‘Here's a huge file that's meaningless to me.’

### Engineer even your small projects

[18:44](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1124s) **Tim Hopper:** Now we can look straight into this Binder file. You could do this with your own project as long as it can install the dependencies from pip. It's a powerful way to work. Another important point, which could be a talk, seminar, or class itself: in your side projects, always think about engineering the software. It's tempting to write something thinking you're the only person who will ever see it.

[19:27](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1167s) **Tim Hopper:** You can use x, xx, and xxx as variable names, or x, y, and z, and write horrific nested list comprehensions in Python that no one's going to dissect. It's almost a self-fulfilling prophecy: ‘No one's going to see this software.’ You'll probably write it so you can't share it because it's incomprehensible.

[20:00](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1200s) **Tim Hopper:** If you do that at work, it's a joke to say no one's ever going to see it. At some point, you'll hand it off. Even when you're doing something on the side or something quick, try to use good engineering principles. A huge thing we all do is use magic constants. The worst example is hard-coded file paths throughout the code.

[20:34](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1234s) **Tim Hopper:** We need data, so we put hard-coded file paths everywhere. Then it's impossible to run on a machine without the same username and file structure. If nothing else, define file paths as constants at the top of the code, so people can change them and run it.

[20:57](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1257s) **Tim Hopper:** Another example of magic constants is using numbers that make sense to you but not to another reader. Give your numbers a name by assigning them to a variable. Use descriptive variable names. We've all written things with bad single-character variable names and other problems.

[21:21](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1281s) **Tim Hopper:** Write reusable code. Put things into functions you can call instead of copying and pasting. These are basic things, but force yourself to think about them. Maybe it doesn't make sense to do that the first time, but after getting it to work, go back and put it in a form that makes more logical sense or is more maintainable.

[21:45](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1305s) **Tim Hopper:** Write more functions and give them good names instead of writing a thousand-line script that doesn't call any of your own functions. Split into meaningful chunks.

### Good enough practices in scientific computing

[21:58](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1318s) **Tim Hopper:** A paper just went online called ‘Good Enough Practices in Scientific Computing.’ It would be valuable for a lot of people. They have an outline, and number two is essentially software engineering tips: give functions and variables meaningful names, make dependencies explicit, some of what we're discussing. If you consider what you do scientific computing, it's worth going through. I guess once you turn on animations you can't click links, or maybe I just don't know how.

[22:54](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1374s) **Tim Hopper:** Here's the whole paper.

[23:02](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1382s) **Tim Hopper:** It's a long paper, and they flesh out each point in the outline. It covers data management, software collaboration, project organization, keeping track of changes, and manuscripts, a lot of what we've discussed. Read through it, teach yourself, and over time implement more of those things in your practice. It'll pay off. We're probably all going to write code for jobs, even if you're a student planning to be a scientist rather than a software engineer.

[23:38](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1418s) **Tim Hopper:** Today is the day to stop the generational bad habit of writing terrible, unmaintainable code that we've all learned in grad school.

### Declare your Python version and dependencies

[23:53](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1433s) **Tim Hopper:** Declare your dependencies. Something frustrating at PyData: I was at PyData New York City last year, and people were putting tutorial IPython notebooks online without even saying what version of Python they used. We have two versions of the language whose syntax isn't completely compatible, and they're saying, ‘Go run this,’ without telling me what interpreter it needs. That seems basic.

[24:24](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1464s) **Tim Hopper:** Declare your dependencies, starting with the Python interpreter. Learn virtual environments, or I'd argue for Conda environments. Learn to write requirements files or Conda environment files. Over the last year, I've found Conda environments and environment.yaml files a nice replacement for virtual environments in many cases. Among other things, they let you specify the Python version.

[25:00](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1500s) **Tim Hopper:** Here's an example Conda environment file. You name the environment and specify dependencies, not only Python packages but any binary in the Anaconda repository. You can specify the Python version and PyPI requirements using this pip subsection. Run `conda env create`, specify the environment file, and it'll create an environment with your dependencies, separate from your system-wide Python dependencies.

[25:40](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1540s) **Tim Hopper:** It's a really nice thing. I work at Distil Networks, a computer security company. Our research team does many small research projects, and we have a big GitHub repository with a folder for each project, roughly corresponding to JIRA tickets.

[26:00](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1560s) **Tim Hopper:** When we start a project, we create a folder with the JIRA ticket number. I have a script that creates a Conda environment file named after the folder and adds dependencies I use in most things. To run each other's code, we don't have to know which Python version someone used. Go into the directory, run `conda env create`, and Conda installs the Python version and dependencies. Then you can type IPython and run the code without caring whether the print statements have parentheses. This has been one of the most beneficial tools I've had in the last year, and my team finds it helpful.

[26:53](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1613s) **Tim Hopper:** If you haven't looked at it, I'd encourage you to. It's through Continuum; search for Continuum Anaconda or Conda to learn how.

### Learn Python style and seek feedback

[27:05](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1625s) **Tim Hopper:** People are critical at times of idiomatic or Pythonic code. I think it's worth learning to write code in ways the Python community has deemed valuable and readable. If you want to break the rules, at least know what they are first. Read good books.

[27:42](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1662s) **Tim Hopper:** Python Cookbook is a nice book, and Fluent Python is specifically about the nuances that set Python apart. If you've come from another object-oriented language, you probably write what many would consider bad Python. I came from C++ in college and some Java, and tried to write all my Python the same way, creating a class for everything. I wrote terrible, bloated, unreadable Python. Over the years, I've learned to write Python in ways that make me and my coworkers happier and my code easier to read and maintain. It's worth learning those ideas.

[28:36](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1716s) **Tim Hopper:** Another great thing is getting feedback. One of the most beneficial things was my second job out of grad school, where I worked with many Python programmers for the first time. Before that, I'd been doing Python on my own. People were critical of my work, and I learned and developed so much. Now I get to be the critical one with my coworkers, so it's great.

[28:58](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1738s) **Tim Hopper:** If you're in the area, we have a Python meetup. Chris—did I see Chris here?—one of the event hosts, runs it. It's a great group. Work on things, let others see them and give feedback, and be willing to be told you're wrong or could do something better. My old boss, Andrew Montalenti of Parse.ly, sometimes a PyData speaker, has a document called The Elements of Python Style.

[29:34](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1774s) **Tim Hopper:** It's how Parse.ly has learned to write Python, and it's a good document. It's not the law; you don't have to follow every point. But I strongly think it's worth hearing what others say. It's on GitHub, The Elements of Python Style. Find it, read through it, and think about it.

### Command-line tools and repeatable commands

[30:01](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1801s) **Tim Hopper:** Learn to write command-line tools. It seems daunting, but Python libraries make it pretty easy. A command-line tool lets others interact with code without modifying it. If they need to specify a file path, write a tool that takes the path as a command-line argument and does the analysis.

[30:34](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1834s) **Tim Hopper:** I really love Click. There's a learning curve, but it lets you write nice code for a command-line tool, using Python decorators to specify arguments. There are alternatives, but I've enjoyed this one. Tools like Fabric—which does more than this—let you encapsulate commands, as does a Makefile.

[31:14](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1874s) **Tim Hopper:** Here's a Makefile from a small project. You create commands, the word before the colon, that run a bunch of things together. If your project requires several scripts or commands, encapsulate them. Don't make people copy and paste a bunch of stuff. That gets annoying.

[31:41](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1901s) **Tim Hopper:** There's a short article, ‘Writing a Command Line Tool in Python in Under 60 Seconds.’ I recommend looking at it.

### Make your Python code installable

[31:54](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1914s) **Tim Hopper:** Another thing I put off too long was learning setuptools to make Python code installable. For a long time, to import something, I'd copy and paste or make a symlink to the folder I needed. It took too long to learn setuptools so I could run `python setup.py install`, install the module into my environment, and import it. It's not as hard as you might think. Sit down some weekend and figure it out.

[32:40](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=1960s) **Tim Hopper:** Instead of telling people to copy code into a directory to import it, tell them to git clone the project, cd into it, and run `python setup.py install`. There's a nice tutorial called An Example PyPI Project. It covers setuptools and deploying to PyPI, the Python Package Index. Then someone can use `pip install` to get it from PyPI, only one more step beyond using setuptools.

### A Cookiecutter walkthrough

[33:32](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=2012s) **Tim Hopper:** As a concluding thing, I'd commend Cookiecutter. This is a Python template, but Cookiecutter creates a folder structure and default files for development projects in different languages. There are templates for Flask projects, pip projects, and Python packages. A lot is Python, but there are other languages too.

[34:12](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=2052s) **Tim Hopper:** A Sublime Text plugin, a Django project, a C++ project: all these things. You pip install Cookiecutter, a Python tool, and it gives you a `cookiecutter` command. Run it with the GitHub repository you want as a template. I'll try an example using this Cookiecutter Python package repository.

[34:47](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=2087s) **Tim Hopper:** We can run Cookiecutter, specify the repository, and see if the internet lets it work. It clones the repository and creates a Python project using it as a base. It asks for my name, email, and GitHub username. I'll leave the default project name and description.

[35:17](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=2117s) **Tim Hopper:** My PyPI username is also tdhopper. It asks for the starting version number and whether I want pytest. I like pytest for unit testing. Do I want to deploy to PyPI using Travis?

[35:32](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=2132s) **Tim Hopper:** That's more advanced, but it lets you automatically update PyPI if the software passes the tests. We'll say no for now. Do I want to create a command-line interface with Click, which I just discussed? I like Click, so let's do that. Create an author file?

[35:49](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=2149s) **Tim Hopper:** I'll only have one author, so no. It lets me choose a license; I often use MIT, so we'll do that. This created a directory called Python Boilerplate, the default name. It didn't exist before. All these files were created for us. It's a little overwhelming that you need them for a Python package, but it starts to make sense as you learn.

[36:35](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=2195s) **Tim Hopper:** The core code is in the Python Boilerplate folder. Here's a basic command-line interface and the module where you'll start writing code. It created a basic test folder, a README you can update, a history file for version history, contribution instructions, and, importantly, a basic setup.py file.

[37:09](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=2229s) **Tim Hopper:** We could already install this project with pip. Now we can launch Python and say `import python_boilerplate`. We've imported the module we just created. If you've been working on a script, you can integrate it here. The Makefile has commands to build documentation to upload to Read the Docs. It'll run tests using tox.

[37:58](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=2278s) **Tim Hopper:** You can type `make release` to release to PyPI. It automates a lot of this. These things open doors to things to learn, and it's a nice place to start. Learn what they do and see what happens when you modify them. I've found this project extremely valuable.

### Closing and conference announcements

[38:28](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=2308s) **Tim Hopper:** I'm about out of time. This is a recap of my recommendations, but I'd like to take any questions we're able to take. Jenny has the mic.

[38:38](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=2318s) **Moderator:** We'll only do a couple of questions because the Birds of a Feather sessions are going to start.

[38:43](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=2323s) **Moderator:** While you're thinking of questions, the security doors have been disarmed until five o'clock, so you can leave through them. The Birds of a Feather sessions are under the tents. If you go to the Bluemix group, you can find out where they are.

[38:59](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=2339s) **Moderator:** How about some questions for Tim?

[39:01](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=2341s) **Tim Hopper:** I'm happy to field questions tomorrow or at dinner tonight. You can email me.

[39:05](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=2345s) **Moderator:** Or at your lightning talk about Ibis.

[39:08](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=2348s) **Tim Hopper:** Yeah.

[39:09](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=2349s) **Moderator:** There's one more lightning talk slot if you get out there quickly; you can sign up. How about we dismiss them, Tim, and people can talk to you up here? A round of applause.

[39:20](https://www.youtube.com/watch?v=uRul8QdYvqQ&t=2360s) **Tim Hopper:** Thank you, everyone.

### Resources mentioned

Links to projects and reading discussed in the talk:

- [Choose a License](https://choosealicense.com/)
- [pyLDAvis](https://github.com/bmabey/pyLDAvis)
- [The Elements of Python Style](https://github.com/amontalenti/elements-of-python-style)
- [Click documentation](https://click.palletsprojects.com/)
- [Binder](https://mybinder.org/)
- [Cookiecutter](https://github.com/cookiecutter/cookiecutter)
