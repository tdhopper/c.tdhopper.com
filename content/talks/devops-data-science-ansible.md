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
youtube: "LKVtmGtT6qg"
---

I gave this talk at SciPy 2018, loosely based on my [Ansible tutorial](/blog/automating-python-with-ansible/).

## At a glance

- Ansible replaces repeated manual server setup with versioned configuration that can be reused across remote machines.
- The examples build from an inventory and basic modules to YAML playbooks, reusable roles, and a live Miniconda installation.
- The discussion covers idempotence, Ansible Galaxy security, agentless operation, cron configuration, and where to keep playbooks.

<details>
<summary>Watch the talk (28:48) and browse the slides</summary>

{{< youtube LKVtmGtT6qg >}}

<iframe src="https://docs.google.com/presentation/d/e/2PACX-1vSHtiQKbpNvd902FzCqhzjZCbt4ldbPnolgSQfQbaPoQk0eweUng7Wkxjb5uDi942Ul0trl3s7C0yQ5/embed?start=false&loop=false&delayms=5000" frameborder="0" width="480" height="389" allowfullscreen="true" mozallowfullscreen="true" webkitallowfullscreen="true"></iframe>

<small>[Open in Google Docs](https://drive.google.com/open?id=1nsgG2YjfE5yWGdsxfzgqDj4SS1isyOIzBUjNa-r8ly0)</small>

</details>

## The recurring cost of manual server setup

[00:00](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=0s) This is for data scientists who work on remote servers, such as commodity machines on AWS, and spend time manually configuring dependencies before they can run code or do research.

If someone else handles that setup, thank your DevOps or support staff. Many of us do it ourselves, and there's probably a better way than what we often do. For me, it starts with SSHing into an EC2 machine. I remember to update apt-get and upgrade what's already installed.

Then I think I might want to use Beautiful Soup to do some scraping. I remember something about lxml errors, so I go ahead and install Python lxml with apt. I go into my code directory, which I somehow got on there with rsync, and create a virtual environment. Oh, look, there's no module named virtual environment, because Python 2 was installed on my machine and I'm trying to use the Python 3 venv module. So I go back and apt-get install python3.

Then I can finally create and activate my virtual environment. I install my code, remember I made changes, and want to pull them down from Git. I do git pull—oh wait, Git isn't on my machine either. So I apt-get install git or yum install git and go through all this. Then, because my company wants to save money, I'm working on a spot instance, and suddenly it goes away.

## What configuration management provides

[02:39](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=159s) Next time, I manually set it all up again. It's a bad way to work, but many of us do it regularly. Ansible is an alternative, in a class of tools called configuration management.

Configuration management is effectively getting the dependencies you need onto the systems you're using. These tools may take longer at first, but hopefully save time in the long run. Automation saves brainpower too.

They're reusable: you can use components in multiple configurations. They're scalable: you can configure multiple systems at once. You can test configurations to see that they have the dependencies needed for automated deployments. They're self-documenting, at least in the sense that what you need on your system is documented in code or configuration files, YAML in Ansible's case.

That's better than your system configuration being half in your head and half in bash history. They're versionable: you represent the configuration as text files and put them in your repository. They're reproducible: a stranger could configure an environment, even if that stranger is you returning to the project in four months.

## Getting started with Ansible

[04:30](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=270s) Ansible is one of several tools roughly doing the same thing: Ansible, SaltStack, Chef, and Puppet. There are lots of nuances between them. I'm proposing Ansible because you can start using it today. It's effectively a Python program that turns a YAML-based DSL into shell commands run over SSH to configure your machine. All you need to start is to pip install Ansible and have SSH access to the machine you want to configure.

Ansible gives you a command-line tool called ansible. You run it locally; it executes tasks on remote machines and shows the results. Its ping module checks whether it can access a machine. You can start with a local Hello World, checking access to the machine you're running it on.

## Inventories and remote connectivity

[05:41](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=341s) An Ansible inventory is a list of the systems you want to access. For this example, Debian, Amazon, and Ubuntu are names in my SSH config for three Amazon Lightsail machines. I put those names in a file called hosts, which Ansible reads as the inventory of machines to configure.

When I run the ping command locally, Ansible checks SSH access to those machines. But the goal is to get away from configuring systems with commands we have to remember.

## Modules and YAML playbooks

[06:52](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=412s) Ansible modules perform tasks such as installing packages. The package module ensures a package is in the desired state. Installing system packages usually requires root privileges, so this task uses become to run with those privileges.

The desired state is that htop is present on all three machines in my inventory. Rather than remembering a command, I can record the tasks in a YAML playbook, save it in version control, and reuse it.

This playbook first pings the hosts, then ensures htop is installed. I save it as scipy-play.yaml and run it with ansible-playbook.

```yaml
- hosts: all
  tasks:
    - name: ping all hosts
      ping:
    - name: install htop
      package:
        name: htop
        state: present
      become: yes
```

Amazon Linux uses yum, while the Debian and Ubuntu machines use apt-get. Ansible's package module tries to abstract that away and decide how to install packages. I don't necessarily need to know which package manager each machine uses, although that abstraction can fail.

## Loops, desired state, and idempotence

[09:08](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=548s) We can add loops to these Jinja-templated YAML files. I define a variable called programs, with htop, git, and tmux. Rather than installing one program, the playbook loops over programs and installs each one.

I could execute that from my local machine. Ansible converts it into shell commands, then behind the scenes SSHs into my three boxes and makes sure those things are installed. I keep saying make sure they're installed, rather than install, because Ansible and other configuration management tools are based around declaring the state you want your system to be in, rather than telling your system what to do. I'm saying to Ansible, ensure that this thing is installed on the system. If it's already there, you don't need to install it again.

And it attempts to make things as idempotent as possible so that you can run it multiple times and your system stays in this state that you desire. And so running it twice isn't going to mess things up for you.

## Built-in modules

[10:34](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=634s) There are built-in modules, things Ansible can do without you telling it how to do them. You declare what you want done. You can pull from Git, post to Slack, schedule cron jobs, copy files between systems, manage S3 objects, create remote users, add public keys for SSH, run arbitrary shell commands, or send events to Datadog.

You can run Makefile targets on a remote computer. There are many other things, from fairly low-level tasks to high-level things like sending messages to Slack.

## Reusable roles and Miniconda

[11:19](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=679s) If you want to do things customized to your needs, you can define your own Ansible modules. You can write your own Python code, or actually use any language. You can also combine the modules already there into something called roles. A role is a number of different tasks and the variables and configurations around those tasks that you want to execute. The big selling point is that the role becomes reusable in multiple playbooks. Maybe you want to do the same actions on different systems or for different projects.

For example, a role can install Miniconda. A role uses its folder layout as part of its definition, which was hard for me to get my head around initially: a Miniconda folder contains subfolders with YAML files.

The folder names and organization matter. A README holds instructions; defaults holds configurable variables; tasks holds the commands to install Miniconda. Tests can check whether the role does what we want.

There's also vars, similar to defaults. These are variables abstracted out of the task files, but not intended for configuration when using the role. A playbook maps the servers to the work we want to do.

I called the three computers the SciPy group in my inventory. The playbook executes the Miniconda role on those hosts. Its configuration installs Miniconda with Python 3, updates Conda, and creates a Conda environment called SciPy with SciPy 1.1.0 installed.

I execute that with ansible-playbook and the playbook filename, just as before.

## Ansible Galaxy and security

[14:22](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=862s) Ansible, maintained and supported by Red Hat, has a role repository called Ansible Galaxy. The Miniconda role is one someone wrote and published on GitHub and through Galaxy. The ansible-galaxy CLI downloads it locally so I can use it. Remember that although the files are YAML, they execute arbitrary commands on remote machines.

You must be aware of the security implications. You can't blindly download something and use it; you have to look into what you're using. It's a powerful way to get tools without doing all the setup yourself.

## Putting the workflow together

[15:38](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=938s) The workflow is to install Ansible with pip, define an inventory of machines, and write roles that encapsulate the tasks, variables, and files for a job. You can reuse roles from Ansible Galaxy and write playbooks connecting tasks and roles to your machines.

Tasks and roles sort of become the same thing: you encapsulate multiple tasks in a role, and it becomes like a single task. You can map those to the inventory you want to run on, then run your playbooks to configure your systems. Best of all, you can document and track the changes to your systems.

If you avoid ad hoc changes and keep configuration in version control, such as Git, you can track how your systems change.

## Live demonstration on three servers

[17:03](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1023s) In the live demonstration, I run Ansible's ping module against the three AWS machines named in my SSH config.

Instead of pong, ping can reply with an arbitrary string such as Hello, SciPy. I tried the snake emoji, and it messed up my terminal badly enough that I had to close everything and restart it.

Running Ansible with three levels of verbosity shows what's happening underneath. It's hard to read, but enlightening: Ansible converts the task into SSH commands running on the remote machine.

What it's actually doing is executing this Python script called ping on the remote machines, getting its output, and returning it to my system. All of this is a YAML DSL around SSH and shell commands. There's nothing fancy going on, but it lets you abstract away a lot of complexity you would otherwise have to handle.

The Miniconda role runs on the same SciPy hosts. Since they're the only hosts I've defined, I could also specify all. I tell Ansible to execute the role, without telling it how to install Miniconda.

On those hosts, Ansible ensures Miniconda is installed. I tested the role on one of the three machines, and now run it on the other two.

I'm declaring the state I want—Miniconda installed—rather than prescribing the installation steps.

Ansible finds Miniconda already installed on the Debian machine and doesn't install it again. It executes the role's sequence of tasks on the other machines.

## Questions: naming, structure, agents, and scheduling

[21:23](https://www.youtube.com/watch?v=LKVtmGtT6qg&t=1283s) **Question:** With everything named SciPy—the conference, the package, and your hosts—what does installing Miniconda with SciPy mean? I normally install SciPy with Miniconda.

I named my group of machines and my Conda environment SciPy, as well as being at the SciPy conference. That makes the example confusing.

The intended meaning is that I installed Miniconda, then used it to install the SciPy library.

**Question:** I know Ansible has a lot of flexibility in the way you can structure the YAML. What do you think are the best practices for that, so you don't end up with a huge ball of code?

I'm not really the best person to answer that. As you start to use Ansible, it ends up being incredibly flexible. In many ways it forces you to have structure, but you could put everything into one big playbook and it becomes unwieldy. Then you can start to define roles, and where you define variables and various things can get quite confusing. I would recommend the Ansible documentation first; it's actually very good.

At one point last year, I sat down and read the documentation. It's readable, and the Ansible Best Practices section is the place I'd start. Meanwhile, the installation has completed on the Amazon machine; Debian already had Miniconda.

Miniconda is present on the EC2 machine. It didn't put itself on my PATH, but SciPy is installed. Even getting this far with automation is a great improvement over configuring the system manually every time.

**Question:** In the verbose commands, each one ended with sleep 0. Why?

I have no idea, Aaron. You're the perfect person to find out and let me know.

**Audience comment:** I'm Andrew from Wharton. We just switched to Ansible after doing everything pretty manually.

The agentless client, where you don't install anything on your clients, made it much easier to implement and move to. That was a big deal for us, and it saves time.

Other tools such as Chef, Salt, or Puppet can require an agent on the client and a master interacting with it. Getting started with that is harder than Ansible.

That's a big part of why I promote Ansible.

**Question:** Could you use Ansible for task scheduling, almost like a mini Airflow, or would that be an abuse of it?

I don't know of great ways necessarily to do that. One thing I've found effective is that Ansible lets you control cron jobs on a machine; it edits the crontab for you. I've found that manually editing the crontab file always ends up being a disaster.

You can specify cron jobs in these YAML files, then tell it to set up cron according to this configuration and install dependencies. That's worked really well for me on one thing I can remember. The biggest challenge was sometimes having to escape quotes on so many levels that you have weird triple quotes and half are escaped. If anyone else has more knowledge of that, it would be interesting.

**Question:** Do you keep playbooks in one repository and pull them during automated deployments, or keep them with the code you're deploying?

Again, I don't claim to be an expert on best practices.

I would keep them with the code. I think that works well if you're managing this yourself. If you have a person or team more responsible for this ops-type work, it might make sense to have a bigger repository with all your configurations. For the things I do, it's similar to having your requirements.txt or Conda environment file. These are the broader dependencies you need to run some code, and keeping it all in the same place works well.

## Resources

- [Ansible: Getting started](https://docs.ansible.com/projects/ansible/latest/getting_started/index.html)
- [Ansible Galaxy](https://galaxy.ansible.com/)
- [Ansible: cron module documentation](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/cron_module.html)
