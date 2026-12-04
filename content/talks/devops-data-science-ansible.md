---
title: "Devops Empowered Data Science with Ansible"
date: 2018-07-12
slug: ansible-talk
aliases: [/blog/ansible-talk/]
portfolio: true
description: Talk on using Ansible for data science workflows.
Thumbnail: /projects/ansible.png
tags:
    - Python
image: preso.png
youtube: "LKVtmGtT6qg"
---

Read the [edited transcript](#transcript) below, with a summary, chapter headings, timestamp links, and downloads.

I gave a talk at Scipy 2018 loosely based on my [Ansible tutorial](/blog/automating-python-with-ansible/). Here are my slides:

<iframe src="https://docs.google.com/presentation/d/e/2PACX-1vSHtiQKbpNvd902FzCqhzjZCbt4ldbPnolgSQfQbaPoQk0eweUng7Wkxjb5uDi942Ul0trl3s7C0yQ5/embed?start=false&loop=false&delayms=5000" frameborder="0" width="480" height="389" allowfullscreen="true" mozallowfullscreen="true" webkitallowfullscreen="true"></iframe>

<small>[Open in Google Docs](https://drive.google.com/open?id=1nsgG2YjfE5yWGdsxfzgqDj4SS1isyOIzBUjNa-r8ly0)</small>

And the video:

{{< youtube LKVtmGtT6qg >}}

## Transcript

**Recording length: 28:48.** [Watch on YouTube](https://www.youtube.com/watch?v=LKVtmGtT6qg) · [Download edited transcript (text)](/transcripts/LKVtmGtT6qg.txt) · [Download automatic captions (SRT)](/transcripts/LKVtmGtT6qg.srt)

Generated with AssemblyAI and edited for readability, preserving examples and Q&A. Summaries and headings are editorial additions; brackets mark unclear passages. Timestamp links open the video. Automatic captions may contain recognition errors. Technical descriptions and advice reflect the time of the talk.

### At a glance

- Ansible replaces repeated manual server setup with versioned configuration that can be reused across remote machines.
- The examples build from an inventory and basic modules to YAML playbooks, reusable roles, and a live Miniconda installation.
- The discussion covers idempotence, Ansible Galaxy security, agentless operation, cron configuration, and where to keep playbooks.

### The recurring cost of manual server setup

[00:00](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=0s) **Tim Hopper:** You can tell which of us loved to follow rules in school, because we have our slides in 4:3, which is what we were told to do in the speaker notes. I've noticed most people ignored that, which worked out well for them. This talk is DevOps-Empowered Data Science with Ansible. Using the word DevOps was mostly a marketing ploy to get people here. This is basically a talk for working data scientists, or people doing something similar, who spend time working on commodity machines on AWS or somewhere similar: you get a remote server and SSH into it. It's particularly for those who spend time manually configuring it with all the dependencies they need to run their code or do some research.

[00:58](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=58s) **Tim Hopper:** If the idea of getting on a machine and having to set it up the way you need is foreign to you, thank your DevOps or other support staff who are helping you. You can probably go see another talk because you don't need this. Many of us are doing this ourselves, and my main argument is that there's probably a better way than the way you do it, or the way I often do it. For me, that looks like SSHing into my EC2 machine. I'm very clever: I actually remember to update apt-get and even upgrade the things already installed with apt on the machine.

[01:38](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=98s) **Tim Hopper:** Then I think I might want to use Beautiful Soup to do some scraping. I remember something about lxml errors, so I go ahead and install Python lxml with apt. I go into my code directory, which I somehow got on there with rsync, and create a virtual environment. Oh, look, there's no module named virtual environment, because Python 2 was installed on my machine and I'm trying to use the Python 3 venv module. So I go back and apt-get install python3.

[02:11](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=131s) **Tim Hopper:** Then I can finally create and activate my virtual environment. I install my code, remember I made changes, and want to pull them down from Git. I do git pull—oh wait, Git isn't on my machine either. So I apt-get install git or yum install git and go through all this. Then, because my company wants to save money, I'm working on a spot instance, and suddenly it goes away.

### What configuration management provides

[02:39](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=159s) **Tim Hopper:** Next time I go back and manually set it all up again. It's a bad way to work, but I think a lot of us do it regularly. If this is what you do and you're responsible for it, Ansible is a good alternative. It's in a class of tools called configuration management. If you're a DevOps person and you're insulted by my definition, it's fine. Just relax.

[03:11](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=191s) **Tim Hopper:** I'm trying to help people. Configuration management is effectively trying to get the dependencies you need onto the systems you're using. I like these tools because they're efficient. Hopefully they save you time in the long run. They may take longer at first, but automation saves brainpower too.

[03:30](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=210s) **Tim Hopper:** They're reusable: you can use components in multiple configurations. They're scalable: you can configure multiple systems at once. You can test configurations to see that they have the dependencies needed for automated deployments. They're self-documenting, at least in the sense that what you need on your system is documented in code or configuration files, YAML in Ansible's case.

[04:00](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=240s) **Tim Hopper:** That's better than your system configuration being half in your head and half in bash history. They're versionable: you represent the configuration as text files and put them in your repository. They're reproducible: a stranger could configure an environment, even if that stranger is you returning to the project in four months.

### Getting started with Ansible

[04:30](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=270s) **Tim Hopper:** Ansible is one of several tools roughly doing the same thing: Ansible, SaltStack, Chef, and Puppet. There are lots of nuances between them. I'm proposing Ansible because you can start using it today. It's effectively a Python program that turns a YAML-based DSL into shell commands run over SSH to configure your machine. All you need to start is to pip install Ansible and have SSH access to the machine you want to configure.

[05:06](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=306s) **Tim Hopper:** So here's how you get started. Pip install ansible.

[05:11](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=311s) **Tim Hopper:** Ansible gives you a command-line tool called ansible. You run it locally; it executes things on remote machines and shows results. Here I'm actually running something locally and seeing the result locally, as a Hello World. It has a ping module to see if it can access the machine. I'm basically saying, can you access the machine I'm running this on?

### Inventories and remote connectivity

[05:41](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=341s) **Tim Hopper:** It returns a result saying success. From there I'll set up an Ansible inventory file, essentially a list of systems I want to access. Debian, Amazon, and Ubuntu are IP addresses for Amazon Lightsail machines I've set up in my SSH config, using Amazon's default names. I'm putting them in a file called hosts, which Ansible reads as an inventory of machines to configure. If there's time at the end, we can run something for real on these machines I spun up.

[06:25](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=385s) **Tim Hopper:** Now I could execute this ping command on my local computer, and Ansible will go out. Ping is basically saying, do I have SSH access to these machines? From there we can do the things we want. That's all cool, but the whole point is to get away from configuring our systems with command-line commands. Sorry, I've got one slide ahead of myself. Just pinging is interesting...

### Modules and YAML playbooks

[06:52](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=412s) **Tim Hopper:** We also want to do more interesting things. Ansible has modules, special functionality that allows us to do different tasks. For example, there's a module called package, which goes onto the machines and attempts to install packages. Here I'm saying, use the package module. I'm going to become the root user, because with a lot of package managers you would have to run with sudo and be the root user.

[07:22](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=442s) **Tim Hopper:** What Ansible is saying is, ensure that htop is present on the machines. It's going to run on all the hosts in my inventory, the three machines I listed. Doing this from the command line is great, but what we really want is to put it into files that we can make more complex, save in version control, and use in the future, rather than relying on remembering commands we typed. That exact same command can go in what Ansible calls a playbook, a YAML file representing that command.

[08:05](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=485s) **Tim Hopper:** The ping command can go in there too. This first pings all my systems, then ensures—it says state absent; it should actually say state present—that htop is present on all my systems. I'm saving this as a playbook called scipy-play.yaml. I can run it with the ansible-playbook command, which goes onto each machine, pings it, and makes sure htop is installed.

[08:33](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=513s) **Tim Hopper:** If you're particularly observant and up to date with Linux distributions, you might note that Amazon Linux uses yum, while these other two use apt-get. Ansible's package module tries to abstract that away and decide how to install packages. I don't necessarily need to know. If you're lucky.

### Loops, desired state, and idempotence

[09:08](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=548s) **Tim Hopper:** There are ways that can fail. We can do more complex things, like add loops to YAML files. These are Jinja-templated YAML files. I can define a variable called programs, with a list of programs to install: htop, git, and tmux. Instead of installing one program, I tell the playbook to loop over programs and install each one.

[09:37](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=577s) **Tim Hopper:** I could execute that from my local machine. Ansible converts it into shell commands, then behind the scenes SSHs into my three boxes and makes sure those things are installed. I keep saying make sure they're installed, rather than install, because Ansible and other configuration management tools are based around declaring the state you want your system to be in, rather than telling your system what to do. I'm saying to Ansible, ensure that this thing is installed on the system. If it's already there, you don't need to install it again.

[10:18](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=618s) **Tim Hopper:** And it attempts to make things as idempotent as possible so that you can run it multiple times and your system stays in this state that you desire. And so running it twice isn't going to mess things up for you.

### Built-in modules

[10:34](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=634s) **Tim Hopper:** There are built-in modules, things Ansible can do without you telling it how to do them. You declare what you want done. You can pull from Git, post to Slack, schedule cron jobs, copy files between systems, manage S3 objects, create remote users, add public keys for SSH, run arbitrary shell commands, or send events to Datadog.

[11:05](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=665s) **Tim Hopper:** You can run Makefile targets on a remote computer. There are many other things, from fairly low-level tasks to high-level things like sending messages to Slack.

### Reusable roles and Miniconda

[11:19](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=679s) **Tim Hopper:** If you want to do things customized to your needs, you can define your own Ansible modules. You can write your own Python code, or actually use any language. You can also combine the modules already there into something called roles. A role is a number of different tasks and the variables and configurations around those tasks that you want to execute. The big selling point is that the role becomes reusable in multiple playbooks. Maybe you want to do the same actions on different systems or for different projects.

[11:59](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=719s) **Tim Hopper:** You can reuse the same role. The example here is a role that installs Miniconda. A role uses the folder layout as part of its definition, its syntax, which was hard for me to get my head around originally. This is the file structure: a folder called Miniconda, these subfolders, and YAML files within the subfolders.

[12:27](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=747s) **Tim Hopper:** The folder names and organization matter in the way the role is defined. It has a README where we can put instructions or other information you need. A folder called defaults contains variables in the role that are configurable; we'll see that in a second. The tasks are similar to these playbooks: lists of commands to execute. These are the commands that install Miniconda. Then there are tests we can define to test that the role does what we want.

[13:02](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=782s) **Tim Hopper:** There's also something called vars, similar to defaults. You can think of vars as variables we want to abstract out of the task files, but not something we're going to configure when we use the role. Here's a use of this SciPy role. This is another playbook, which you can think of as a mapping between the servers we want to work on and the work we want to do. Here's my group.

[13:34](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=814s) **Tim Hopper:** I don't think I explained that, but in my inventory file I called these three computers the SciPy group. On those hosts, the SciPy hosts, execute these roles. The only role I have is my Miniconda role. Below that are some variables I want to configure. I'm telling the role to install Miniconda with Python 3 by default, update Conda when you install it—like conda update conda—and create a Conda environment called SciPy with SciPy 1.1.0 installed.

[14:12](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=852s) **Tim Hopper:** I could execute that in the same way as the playbooks before: ansible-playbook, then whatever that file was called.

### Ansible Galaxy and security

[14:22](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=862s) **Tim Hopper:** Ansible, maintained and supported by Red Hat, has a tool called Ansible Galaxy, a big repository for roles. This Miniconda role is one someone has written and published as a GitHub repository, then published through Ansible Galaxy. They have a CLI that downloads these roles to your local system. You could install what we just saw with ansible-galaxy install miniconda, which pulls down this role and lets you use it. One thing to be aware of: you're downloading YAML files, but they're executing arbitrary commands on these remote machines.

[15:13](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=913s) **Tim Hopper:** You must be aware of the security implications. You can't blindly download something and use it; you have to look into what you're using. It's a powerful way to get tools without doing all the setup yourself.

### Putting the workflow together

[15:38](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=938s) **Tim Hopper:** This is a long conclusion slide, but the idea is to give you a framework for using Ansible in data science work. You can install Ansible with pip, set up your inventory file with the machines you want to control, and write roles to encapsulate the tasks, variables, and relevant files for a particular job. You can use Ansible Galaxy to reuse prebuilt roles, and write playbooks to connect your tasks, including your roles.

[16:25](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=985s) **Tim Hopper:** Tasks and roles sort of become the same thing: you encapsulate multiple tasks in a role, and it becomes like a single task. You can map those to the inventory you want to run on, then run your playbooks to configure your systems. Best of all, you can document and track the changes to your systems.

[16:45](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1005s) **Tim Hopper:** If you don't start making ad hoc changes, you can track the configuration in version control, such as Git. I want to show some examples, then have time for questions.

### Live demonstration on three servers

[17:03](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1023s) **Tim Hopper:** Live typing isn't my greatest skill. We can run Ansible's ping module and tell it to ping all these systems on AWS. This is live: the internet is working, and we're communicating with AWS. The machines are defined with these names in my SSH config.

[17:33](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1053s) **Tim Hopper:** Pinging isn't that interesting. You saw it trying to autocomplete. Instead of replying with pong, you can tell ping to reply with an arbitrary string, and it replied with Hello, SciPy. I tried the snake emoji, and it really messed up my terminal. I had to close everything and restart it.

[18:05](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1085s) **Tim Hopper:** This is Python 3 [unclear], so it should work. This is only of limited value, but if you tell Ansible to run three levels of verbose, it can show you what's going on underneath. It's challenging to read, but enlightening: Ansible is converting the commands I'm giving it into SSH commands running on my remote machine. These are all the different SSH flags.

[18:46](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1126s) **Tim Hopper:** What it's actually doing is executing this Python script called ping on the remote machines, getting its output, and returning it to my system. All of this is a YAML DSL around SSH and shell commands. There's nothing fancy going on, but it lets you abstract away a lot of complexity you would otherwise have to handle.

[19:19](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1159s) **Tim Hopper:** We also wrote this role to install Miniconda, and it looks like this.

[19:45](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1185s) **Tim Hopper:** I'm telling it to work on the SciPy hosts. I could put all there, since the only hosts I've defined are SciPy, as you can see in my hosts file. On all those hosts, I want to execute the Miniconda role. That installs Miniconda, but I'm not telling it how.

[20:08](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1208s) **Tim Hopper:** I'm declaring that Miniconda should be installed on the system. We can run this live. I ran it on one machine to test, but haven't run it on the other two, so we'll see whether it runs successfully.

[20:33](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1233s) **Tim Hopper:** It's saying it already found it on the Debian machine, so it's not going to install it again there. Each task is a component of the Miniconda role I downloaded. The role is a whole sequence of tasks that it executes on my machines.

[21:04](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1264s) **Tim Hopper:** This is the last thing in the talk, so I will go ahead and start taking questions as we watch the Conda installer download.

### Questions: naming, structure, agents, and scheduling

[21:17](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1277s) **Moderator:** All right, first question.

[21:23](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1283s) **Audience member:** Hi, thanks for the hands-on talk. Can you clarify something? With everything named SciPy, I'm getting confused: it's the conference, the package, and your hosts. You had a slide saying installing Miniconda with SciPy. What are we talking about? I normally install SciPy with Miniconda.

[21:44](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1304s) **Audience member:** Thank you.

[21:45](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1305s) **Tim Hopper:** That is confusing. This conference is SciPy. I named my group of machines SciPy, and also named my Conda environment SciPy.

[22:01](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1321s) **Tim Hopper:** That was just an ambiguous preposition. I installed Miniconda, then used Miniconda to install the SciPy library.

[22:16](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1336s) **Tim Hopper:** Installing Miniconda with SciPy means using Miniconda to install SciPy, not the other way around. That's exactly it.

[22:31](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1351s) **Audience member:** I know Ansible has a lot of flexibility in the way you can structure the YAML. What do you think are the best practices for that, so you don't end up with a huge ball of code?

[22:47](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1367s) **Tim Hopper:** I'm not really the best person to answer that. As you start to use Ansible, it ends up being incredibly flexible. In many ways it forces you to have structure, but you could put everything into one big playbook and it becomes unwieldy. Then you can start to define roles, and where you define variables and various things can get quite confusing. I would recommend the Ansible documentation first; it's actually very good.

[23:26](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1406s) **Tim Hopper:** At one point last year I sat down and read the documentation, and it's very readable. There's a section called Ansible Best Practices that talks about those things. That's the best place to start. This thing completed, so we can look at one of our machines. The Debian one already had Miniconda, but we can look at this Amazon machine.

[23:57](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1437s) **Tim Hopper:** There we go. This is the real deal, no tricks here. We see that Miniconda is present. It didn't put it on my PATH. I actually haven't been using Conda for the last nine months, so maybe I can remember the commands. There's SciPy on my EC2 machine, installed while we were watching. You can take this exact same thing and use it.

[24:44](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1484s) **Tim Hopper:** Even if you get that far in automating your system and the things you use, I think it's a great step over the alternative: doing it all manually every time.

[24:59](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1499s) **Audience member:** I don't know if you know the answer to this, but in the verbose commands, each one ended with sleep 0. I'm curious why they do that.

[25:12](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1512s) **Tim Hopper:** I have no idea, Aaron, but you are the perfect person to go find that out and let me know. That's a great question.

[25:21](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1521s) **Moderator:** Okay. Yep.

[25:25](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1525s) **Andrew, audience member:** Hello. I'm Andrew from Wharton. We use this; it's amazing. We just switched. We did everything pretty manually before.

[25:31](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1531s) **Andrew, audience member:** The agentless client, where you don't install anything on your clients, made it much easier to implement and move to. That was a big deal for us, and it saves so much time.

[25:45](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1545s) **Tim Hopper:** Thank you. A lot of the other tools, if you use Chef, Salt, or Puppet, require an agent running on the client, and you also have a master interacting with them. Getting started with that is quite hard.

[26:01](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1561s) **Tim Hopper:** A lot harder than using Ansible. That's a big part of why I promote Ansible.

[26:08](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1568s) **Moderator:** We've got time for another 2 quick questions.

[26:18](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1578s) **Audience member:** Have you tried Ansible for scheduling? I see how you set up an environment, but could you do task scheduling, almost like a mini Airflow, or would that be an abuse of it?

[26:32](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1592s) **Tim Hopper:** I don't know of great ways necessarily to do that. One thing I've found effective is that Ansible lets you control cron jobs on a machine; it edits the crontab for you. I've found that manually editing the crontab file always ends up being a disaster.

[27:00](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1620s) **Tim Hopper:** You can specify cron jobs in these YAML files, then tell it to set up cron according to this configuration and install dependencies. That's worked really well for me on one thing I can remember. The biggest challenge was sometimes having to escape quotes on so many levels that you have weird triple quotes and half are escaped. If anyone else has more knowledge of that, it would be interesting.

[27:37](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1657s) **Audience member:** Another plus one for Ansible. It's amazing for provisioning and deployment. My question is about best practices. Do you keep playbooks in one repository and check it out during automated deployments, pulling the playbooks you want? Or do you keep playbooks with the code you're deploying?

[27:58](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1678s) **Tim Hopper:** Again, I don't claim to be an expert on best practices.

[28:02](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1682s) **Tim Hopper:** I would keep them with the code. I think that works well if you're managing this yourself. If you have a person or team more responsible for this ops-type work, it might make sense to have a bigger repository with all your configurations. For the things I do, it's similar to having your requirements.txt or Conda environment file. These are the broader dependencies you need to run some code, and keeping it all in the same place works well.

[28:39](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1719s) **Moderator:** We thank the speaker again.

### Resources mentioned

Links to projects and reading discussed in the talk:

- [Ansible: Getting started](https://docs.ansible.com/projects/ansible/latest/getting_started/index.html)
- [Ansible Galaxy](https://galaxy.ansible.com/)
- [Ansible: cron module documentation](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/cron_module.html)
