---
title: Build a Real Time Machine Learning System
slug: realtime-machine-learning
aliases: [/blog/realtime-machine-learning/]
portfolio: true
date: 2017-05-17
description: Presentation from the Southern Data Science meetup on real time machine learning with Kafka, Streamparse, and Storm.
Thumbnail: /projects/building.png
image: preso.png
youtube: "inB33qWugMw"
---

Read the [edited transcript](#transcript) below, with a summary, chapter headings, timestamp links, and downloads.

I gave a talk at the Data Science Conference on building a realtime machine learning system with Kafka, Streamparse, and Storm. You can see the video on [Youtube](https://www.youtube.com/watch?v=inB33qWugMw)

{{< youtube inB33qWugMw >}}

## Transcript

**Recording length: 28:02.** [Watch on YouTube](https://www.youtube.com/watch?v=inB33qWugMw) · [Download edited transcript (text)](/transcripts/inB33qWugMw.txt) · [Download automatic captions (SRT)](/transcripts/inB33qWugMw.srt)

Generated with AssemblyAI and edited for readability, preserving examples and Q&A. Summaries and headings are editorial additions; brackets mark unclear passages. Timestamp links open the video. Automatic captions may contain recognition errors. Technical descriptions and advice reflect the time of the talk.

### At a glance

- Distil Networks moved bot-detection scoring from an S3, EMR, and Impala pipeline to a streaming system because growing traffic increased latency, operating work, and cost.
- Kafka supplies the event stream, protocol buffers define the interface between Java and Python teams, and Streamparse runs Python classifiers on Apache Storm.
- The resulting topology supports independent deployment, additional classifiers, process-level scaling, and recovery after worker failures without manual intervention.

### Distil Networks and the bot-detection problem

[00:00](https://www.youtube.com/watch?v=inB33qWugMw&t=0s) **Tim Hopper:** [Recording begins mid-sentence.] A post that my colleague wrote, which you can find on Distil's website or at bit.ly/distilml. What is Distil Networks? We block malicious web bots. Our product sits between clients making HTTP requests and our customers' origin servers, and we filter out bad traffic: web scraping, account takeovers, competitive data mining, online fraud, unauthorized vulnerability scans, spam, man-in-the-middle attacks, digital ad fraud, API abuse, and application denial-of-service attacks.

[00:47](https://www.youtube.com/watch?v=inB33qWugMw&t=47s) **Tim Hopper:** We strongly believe this is a huge problem on the internet. We publish an annual Bad Bot Report for the industry. In the most recent report, we claimed nearly 20% of web traffic is bad bots, an enormous amount. Good bots are also a large amount of traffic, such as search engine crawlers. If you want to search on Google, Google needs to know the content of the internet.

[01:27](https://www.youtube.com/watch?v=inB33qWugMw&t=87s) **Tim Hopper:** They're constantly scraping the internet. If you want people to find your website, you want to let those good bots scrape your content. Yet if your competitors create bots to create user accounts on your site or scrape proprietary information, you want to block them. That's what we do at Distil. Our data science team has the task of improving, refining, and tuning that system and finding more bots. That's a really good opportunity for machine learning.

[02:13](https://www.youtube.com/watch?v=inB33qWugMw&t=133s) **Tim Hopper:** Someone at a computer makes an HTTP request. That request gets routed through a Distil server, and we want to route good traffic to the origin servers, which respond with the web content the user wanted. In computer-user terms, someone clicks a link, which sends a text file saying what content they want back. We look at that file and do some things with it before deciding whether the customer should respond with the actual content. Hopefully we can use this to detect malicious bots, then either block them or give them a CAPTCHA. Some clients, for various reasons, just want them monitored, but we handle them in a special way. This seems like a prime opportunity for machine learning. We have relatively well-structured data coming in, and a computer has to decide extremely quickly whether to let traffic through or handle what we call a violation.

### Keeping scoring outside the reverse proxy

[03:31](https://www.youtube.com/watch?v=inB33qWugMw&t=211s) **Tim Hopper:** Something perceived to be malicious. I'm not going to talk today about feature generation, machine learning models, or the science side of this. That's an interesting and very hard problem, but I won't go into it now. What I want to share is the engineering feat we went through last year to modify the system.

[04:07](https://www.youtube.com/watch?v=inB33qWugMw&t=247s) **Tim Hopper:** Before that, one explanation from the technology perspective: the Distil service acts as a reverse proxy handling web requests. If Distil messes up, we essentially stop traffic from going to our client's website. If you're an online store and our client, and we mess up, people can't access your website. As a result, Distil's core systems are very sensitive to failures and very resource constrained. Our machine learning system, at the time being, runs as an asynchronous process.

[04:56](https://www.youtube.com/watch?v=inB33qWugMw&t=296s) **Tim Hopper:** We run models outside these reverse proxy servers. We get traffic out of the servers as log data, process it, then send identifiers back and say, if you see this identifier again, block the traffic. That's context for how we're broadly solving this problem. A few years ago, before I was on the team, our data scientists built an AWS-based system to export data, run models, and send identifiers back to clients. It exported logs from these reverse proxy servers.

### The original S3 and EMR pipeline

[05:50](https://www.youtube.com/watch?v=inB33qWugMw&t=350s) **Tim Hopper:** These enriched web logs went into S3. The first iteration of our system loaded the logs from S3 into an EMR cluster on AWS, inserted the data into Impala tables, computed aggregate features, and streamed those features through Hadoop Streaming into Python classifiers, scikit-learn models. Users who were flagged went to a service that handed them back to the reverse proxy servers so we could block them. It was a monumental feat for our early data science team to get this out the door. All the red here is basically in an EMR cluster, and we had pretrained scikit-learn models inside Hadoop Streaming.

[07:00](https://www.youtube.com/watch?v=inB33qWugMw&t=420s) **Tim Hopper:** How well did this work? I'd say pretty well, considering it was written by two Ph.D.s, one in math and one in electrical engineering. They shipped this, and it operated well in production for a long time. But as time went on, it started to struggle because log volume grew significantly as we added customers and their websites grew.

### Latency, maintenance, and the redesign requirements

[07:29](https://www.youtube.com/watch?v=inB33qWugMw&t=449s) **Tim Hopper:** Classification latency got longer and longer, until it was prohibitively long and starting to be ineffective because identifying malicious users took so long. There were other limitations. From an engineering perspective, it was difficult to update models. We trained them in an external process, then had to add them to these EMR images, which was tedious. It was difficult to maintain.

[08:08](https://www.youtube.com/watch?v=inB33qWugMw&t=488s) **Tim Hopper:** Things failed if logs had corrupted values, and on the web you get insane things coming in through logs. EMR would spew various errors. The other two data scientists were spending a lot of time on operational maintenance. There's an inherent latency in this system because we're batch loading data. It's something like a micro-batch model: we're considering data in batches rather than a streaming paradigm.

[08:55](https://www.youtube.com/watch?v=inB33qWugMw&t=535s) **Tim Hopper:** You have a minimum latency waiting for batches to be big enough to run this. That latency got longer as data volume grew, and we couldn't scale it sufficiently with an EMR cluster. Relatedly, running it was getting more expensive as we paid the AWS bills. That was designed before I joined the team. Our data science team does a lot of its own engineering.

[09:34](https://www.youtube.com/watch?v=inB33qWugMw&t=574s) **Tim Hopper:** All of us mostly learned to be software engineers and learned distributed systems on the job. This was a nice solution in its time. I came along with a little more experience in streaming data systems and engineering these challenges, and brought that perspective. Sorry, I skipped ahead. How well did version one work? By the end, it was a bit of a dumpster fire as we tried to maintain it. We laid out some parameters for a revision of this system.

[10:29](https://www.youtube.com/watch?v=inB33qWugMw&t=629s) **Tim Hopper:** We wanted to run the same models much faster, reducing latency between the original requests and our classifications. We wanted resilience, largely meaning spending less time on maintenance and allowing the system to run. It needed to scale with data volume, hopefully cost-effectively, as client numbers and traffic grew. We wanted flexibility: the earlier system was essentially tied to a single model and feature generation technique.

[11:27](https://www.youtube.com/watch?v=inB33qWugMw&t=687s) **Tim Hopper:** If we wanted a parallel system running other models, we would essentially have had to duplicate the entire process: spin up a separate EMR cluster, customize feature generation, and so on. We wanted something flexible enough to add more models, and independent. Think of this in a microservice framework: scalable and deployable independently of the rest of the system. We solved that with several technology changes.

### Kafka and independent consumers

[12:16](https://www.youtube.com/watch?v=inB33qWugMw&t=736s) **Tim Hopper:** One change was moving away from S3. It was essentially a poor man's database of structured log data: slow and difficult to query, monitor, or act on in a streaming fashion. We removed S3 from this process and moved to Kafka, a distributed message queue. It lets you access a large volume of data in a streaming fashion. Unlike some queuing systems, multiple users can read it. In some sense, the queue doesn't need to know how many consumers are reading, because the consumers monitor their own offsets.

[13:27](https://www.youtube.com/watch?v=inB33qWugMw&t=807s) **Tim Hopper:** That means keeping track of where you are in the queue. As long as you track your own position, you can read it. We can have multiple processes reading this Kafka data. Getting log data from the reverse proxy servers into Kafka was a big undertaking, and it made those logs available as a low-latency stream.

### Protocol buffers between Java and Python

[13:58](https://www.youtube.com/watch?v=inB33qWugMw&t=838s) **Tim Hopper:** Reading from S3 meant effectively reading CSV files. CSVs are great in their own way, but we dealt with corrupted data and related issues. Different teams maintained these systems, CSV files had no type schema, and a lot could go wrong. Instead of putting CSV rows into Kafka, we switched to protocol buffers, a serialization format from Google. Similar to other tools, it lets you create language-neutral, platform-neutral serialized data structures.

[14:51](https://www.youtube.com/watch?v=inB33qWugMw&t=891s) **Tim Hopper:** You define structures in text files, protocol buffer files, then generate code in the language you want to work in to load the serialized data. When data is loaded into Kafka, a Java process converts it to protocol buffer format. A Python process reads it out, and Python bindings to the protocol buffer load the exact same data. We're handing data nicely between Java and Python. This is similar to Thrift; there are other similar systems.

[15:34](https://www.youtube.com/watch?v=inB33qWugMw&t=934s) **Tim Hopper:** It can be quite nice.

### Streamparse and Apache Storm

[15:39](https://www.youtube.com/watch?v=inB33qWugMw&t=939s) **Tim Hopper:** The final technology we moved away from was Amazon Elastic MapReduce, where we ran those Impala clusters. They were expensive. EMR notoriously runs outdated versions of various open-source things, and it became cumbersome to use. We moved to a tool called Streamparse, which was in some sense my big contribution to the project.

[16:08](https://www.youtube.com/watch?v=inB33qWugMw&t=968s) **Tim Hopper:** Streamparse is a Python streaming data platform developed at a startup called Parse.ly, where I worked when we originally developed it. It's built on Apache Storm, a JVM-based tool for distributed streaming computation. Streamparse lets you use Storm's multi-language functionality without worrying about the hassles of doing that natively. It's analogous to using a high-level tool like Spark for MapReduce-type computation instead of writing your own mappers and reducers as people were doing ten years ago.

[17:05](https://www.youtube.com/watch?v=inB33qWugMw&t=1025s) **Tim Hopper:** I'll briefly show what Streamparse looks like and what it allows. In the Storm model, you have streaming data coming in: user-generated events, system-generated events, log events, and so forth. Storm is agnostic about how the data gets in, as long as your process can read it from a streaming platform. Typically, it's high-volume data where you need multiple processes, and more likely multiple computers, to run this. Data enters Storm.

[17:59](https://www.youtube.com/watch?v=inB33qWugMw&t=1079s) **Tim Hopper:** Storm processes it in real time, each event or piece of data individually rather than micro-batching like Spark Streaming, then does something with the results. Typically, you'd write them to another data store. Our data science team is fortunate: we read from Kafka, easily done with a Python library called PyKafka, do our classifications inside Storm, then write back to Kafka. It's relatively simple, without a lot of complex database work.

[18:46](https://www.youtube.com/watch?v=inB33qWugMw&t=1126s) **Tim Hopper:** And then another team ingests the Kafka output with the machine learning classifications and writes those back to our edge nodes, the reverse proxies.

### Spouts, bolts, and distributed computation

[19:01](https://www.youtube.com/watch?v=inB33qWugMw&t=1141s) **Tim Hopper:** This is an abstract view of Storm's internals. Storm lets you define a directed computational graph. A spout is a Python process that reads data and hands it to Storm or Streamparse, which takes it downstream to bolts subscribing to that data. A bolt is a Python process that does computation and emits data in another form. You can define arbitrarily complex directed acyclic graphs for your processing. Each orange and yellow—or orange and green—component here is a little bit of Python code. Streamparse and Storm run it in a distributed environment, so you can parallelize and scale it. They also handle fault tolerance. If a node is lost and fails to process some data, the system automatically tries to replay that data on another component.

[20:39](https://www.youtube.com/watch?v=inB33qWugMw&t=1239s) **Tim Hopper:** I'll hustle through so I can be done in time. Here's an example of a bolt: a Python class inheriting from a Streamparse bolt. It initializes when created, then calls the process function on every piece of data. In a word-count example, the process method increments a counter for each word. There's a link at the bottom right where you can see more.

### Results: speed, flexibility, recovery, and scale

[21:11](https://www.youtube.com/watch?v=inB33qWugMw&t=1271s) **Tim Hopper:** The Streamparse repository has nice examples. This worked out and met our requirements. It's fast: the Storm part processes data with subsecond latency, plenty fast for us. It's also tunable.

[21:31](https://www.youtube.com/watch?v=inB33qWugMw&t=1291s) **Tim Hopper:** Essentially, we can make it faster by throwing more resources at it. It's flexible in adding components. Here's a simple topology: a Kafka spout, a classifier bolt, and the one on the right should say Kafka bolt, which writes data back to Kafka. To add a second classifier, we can drop another component into the graph. It doesn't have to know anything about reading or writing Kafka.

[22:01](https://www.youtube.com/watch?v=inB33qWugMw&t=1321s) **Tim Hopper:** It just has to know what the data looks like coming in and be able to produce scores.

[22:07](https://www.youtube.com/watch?v=inB33qWugMw&t=1327s) **Tim Hopper:** It's resilient. This picture is from Datadog, a service for monitoring distributed systems. The graph shows the rate of reading data over a five-hour window. Right in the middle, a hypervisor running virtual machines with Storm processes died, so it suddenly stopped reading.

[22:36](https://www.youtube.com/watch?v=inB33qWugMw&t=1356s) **Tim Hopper:** Without us doing anything, Storm spun up new processes on other running virtual machines. After a little time, it started reading again and recovered itself. There's a boost where it's reading fast, then it recovers. That was all without intervention on our part.

[23:06](https://www.youtube.com/watch?v=inB33qWugMw&t=1386s) **Tim Hopper:** It's scalable. In this Python code defining the topology, we're saying to run six Python processes in production for the classifier bolt. We could change that to twelve, or whatever number we wanted, and redeploy. It runs more processes to handle a higher data volume. That's extremely easy and flexible for us.

[23:41](https://www.youtube.com/watch?v=inB33qWugMw&t=1421s) **Tim Hopper:** It also gave us independence through this microservice architecture. It's independently deployable and scalable. It requires data coming into Kafka and someone handling Kafka on the way out, but our process runs independently of the other processes. Protocol buffers give us typed, multi-language serialization for incoming and outgoing data, and a nice interface with other teams. We can work in Python and essentially not care what languages the other teams use.

### Further topics and audience questions

[24:22](https://www.youtube.com/watch?v=inB33qWugMw&t=1462s) **Tim Hopper:** If I had more time, here's a long list of things we could discuss. This is a big, complex project: testing, tuning, debugging Streamparse, protocol buffer speed in Python, packaging and deploying scikit-learn models, MessagePack serialization to speed up Storm, replaying data, monitoring Storm, securing Kafka with TLS, C-based bindings for PyKafka, why we didn't use alternatives like Spark Streaming or Flink, tuning Kafka, and maintaining state in Streamparse. There are a lot of topics here. I've turned on the questions.

[25:04](https://www.youtube.com/watch?v=inB33qWugMw&t=1504s) **Tim Hopper:** Someone asked: did you consider other serialization formats, Thrift, Avro, and so on? If so, what did you prefer about Protobuf? I wasn't really part of that decision. Another engineering team looked into it, decided on Protobuf, and I went with it. I think there are a lot of neat tools available.

[25:33](https://www.youtube.com/watch?v=inB33qWugMw&t=1533s) **Tim Hopper:** Protobuf is great, and the others seem great too. We have had issues with the speed of deserializing Protobufs in Python. Figuring out how to compile C-based bindings in Python is a big chore. Certainly consider the options out there. Someone else asked what my hat says. It says nothing.

[26:03](https://www.youtube.com/watch?v=inB33qWugMw&t=1563s) **Tim Hopper:** I just realized I can hear you guys laugh, so you didn't laugh at any of my other jokes.

[26:17](https://www.youtube.com/watch?v=inB33qWugMw&t=1577s) **Moderator:** Anything else, Dan?

[26:19](https://www.youtube.com/watch?v=inB33qWugMw&t=1579s) **Tim Hopper:** There are a few other questions here. Did you hit an upper limit of documents in Kafka you could recover from? How did you handle that balance? Kafka lets you save as much data as you want.

[26:32](https://www.youtube.com/watch?v=inB33qWugMw&t=1592s) **Tim Hopper:** You just decide how much, how many machines you're putting into it. I think we save data in a 36-hour or 24-hour window, and it's plenty big for us. That works fine. Someone asked about using scikit-learn in an enterprise situation.

[26:47](https://www.youtube.com/watch?v=inB33qWugMw&t=1607s) **Tim Hopper:** Did you consider other machine learning packages? Scikit-learn works great if you can run multiple processes to do your computation. It works fine and lets us move nicely between research and production. We didn't consider other packages, but I don't see a good reason not to use scikit-learn in this environment. There are several other questions.

[27:13](https://www.youtube.com/watch?v=inB33qWugMw&t=1633s) **Tim Hopper:** If you want to email me or reach out on Twitter, that'd be great. Thank you, everyone, for hearing me from afar.

[27:20](https://www.youtube.com/watch?v=inB33qWugMw&t=1640s) **Moderator:** Let's give him a big hand.

[27:28](https://www.youtube.com/watch?v=inB33qWugMw&t=1648s) **Moderator:** You did a great job, Tim. Would anyone like to ask questions? I don't know what the time is. [Unclear.]

[27:37](https://www.youtube.com/watch?v=inB33qWugMw&t=1657s) **Moderator:** Thank you, Tim. You can ask him offline. You've got his Twitter handle and can connect on LinkedIn; he'll be happy to answer questions. This shows how passionate our speakers are about this conference.

[27:51](https://www.youtube.com/watch?v=inB33qWugMw&t=1671s) **Moderator:** Nothing can stop them. Their flight was canceled, and they still give the talk. Thank you, Tim. Take care. Bye.

[27:56](https://www.youtube.com/watch?v=inB33qWugMw&t=1676s) **Tim Hopper:** Thank you.

### Resources mentioned

Links to projects and reading discussed in the talk:

- [Apache Kafka](https://kafka.apache.org/)
- [Protocol Buffers overview](https://protobuf.dev/overview/)
- [Streamparse documentation](https://streamparse.readthedocs.io/en/stable/)
- [Apache Storm](https://storm.apache.org/)
