---
title: Build a Real Time Machine Learning System
slug: realtime-machine-learning
aliases: [/blog/realtime-machine-learning/]
portfolio: true
date: 2017-05-17
description: Presentation from the Southern Data Science meetup on real time machine learning with Kafka, Streamparse, and Storm.
Thumbnail: /projects/building.png
youtube: "inB33qWugMw"
---

I gave this talk at the Data Science Conference about building a real-time machine learning system with Kafka, Streamparse, and Storm.

## At a glance

- Distil Networks moved bot-detection scoring from an S3, EMR, and Impala pipeline to a streaming system because growing traffic increased latency, operating work, and cost.
- Kafka supplies the event stream, protocol buffers define the interface between Java and Python teams, and Streamparse runs Python classifiers on Apache Storm.
- The resulting topology supports independent deployment, additional classifiers, process-level scaling, and recovery after worker failures without manual intervention.

<details>
<summary>Watch the talk (28:02)</summary>

{{< youtube inB33qWugMw >}}

</details>

## Distil Networks and the bot-detection problem

[00:00](https://www.youtube.com/watch?v=inB33qWugMw&t=0s) At Distil Networks, we block malicious web bots. Our product sits between clients making HTTP requests and customers' origin servers, filtering out bad traffic: web scraping, account takeovers, competitive data mining, online fraud, unauthorized vulnerability scans, spam, man-in-the-middle attacks, digital ad fraud, API abuse, and application denial-of-service attacks.

We strongly believe this is a huge problem on the internet. We publish an annual Bad Bot Report for the industry. In the most recent report, we claimed nearly 20% of web traffic is bad bots, an enormous amount. Good bots are also a large amount of traffic, such as search engine crawlers. If you want to search on Google, Google needs to know the content of the internet.

They're constantly scraping the internet. If you want people to find your website, you want to let those good bots scrape your content. Yet if your competitors create bots to create user accounts on your site or scrape proprietary information, you want to block them. That's what we do at Distil. Our data science team has the task of improving, refining, and tuning that system and finding more bots. That's a really good opportunity for machine learning.

Someone at a computer makes an HTTP request. That request gets routed through a Distil server, and we want to route good traffic to the origin servers, which respond with the web content the user wanted. In computer-user terms, someone clicks a link, which sends a text file saying what content they want back. We look at that file and do some things with it before deciding whether the customer should respond with the actual content. Hopefully we can use this to detect malicious bots, then either block them or give them a CAPTCHA. Some clients, for various reasons, just want them monitored, but we handle them in a special way. This seems like a prime opportunity for machine learning. We have relatively well-structured data coming in, and a computer has to decide extremely quickly whether to let traffic through or handle what we call a violation.

## Keeping scoring outside the reverse proxy

[03:31](https://www.youtube.com/watch?v=inB33qWugMw&t=211s) This is an engineering problem as well as a modeling problem. Feature generation and model selection are hard, but here I want to focus on how we redesigned the system around them.

Distil acts as a reverse proxy. If it fails, people can't reach our customers' websites. For an online store, that's immediately costly. The core systems are sensitive to failures and resource constrained, so our machine learning runs asynchronously, outside the reverse proxy servers.

We run models outside these reverse proxy servers. We get traffic out of the servers as log data, process it, then send identifiers back and say, if you see this identifier again, block the traffic. That's context for how we're broadly solving this problem. A few years ago, before I was on the team, our data scientists built an AWS-based system to export data, run models, and send identifiers back to clients. It exported logs from these reverse proxy servers.

## The original S3 and EMR pipeline

[05:50](https://www.youtube.com/watch?v=inB33qWugMw&t=350s) The enriched web logs went into S3. The first system loaded them into an AWS EMR cluster, inserted them into Impala tables, computed aggregate features, then used Hadoop Streaming to send those features into pretrained Python scikit-learn classifiers. A service sent the identifiers of flagged users back to the reverse proxies so we could block them. Getting this system into production was a monumental feat for the early data science team.

{{< figure src="/images/talks/inB33qWugMw/original-emr-pipeline.jpg" alt="Original bot-detection pipeline from reverse-proxy logs through S3, EMR, and Impala into Python classifiers" caption="The original batch-oriented scoring pipeline." link="/images/talks/inB33qWugMw/original-emr-pipeline.jpg" width="880" height="494" >}}

How well did this work? I'd say pretty well, considering it was written by two Ph.D.s, one in math and one in electrical engineering. They shipped this, and it operated well in production for a long time. But as time went on, it started to struggle because log volume grew significantly as we added customers and their websites grew.

## Latency, maintenance, and the redesign requirements

[07:29](https://www.youtube.com/watch?v=inB33qWugMw&t=449s) Classification latency got longer and longer, until it was prohibitively long and starting to be ineffective because identifying malicious users took so long. There were other limitations. From an engineering perspective, it was difficult to update models. We trained them in an external process, then had to add them to these EMR images, which was tedious. It was difficult to maintain.

Things failed if logs had corrupted values, and on the web you get insane things coming in through logs. EMR would spew various errors. The other two data scientists were spending a lot of time on operational maintenance. There's an inherent latency in this system because we're batch loading data. It's something like a micro-batch model: we're considering data in batches rather than a streaming paradigm.

You have a minimum latency waiting for batches to be big enough to run this. That latency got longer as data volume grew, and we couldn't scale it sufficiently with an EMR cluster. Relatedly, running it was getting more expensive as we paid the AWS bills. That was designed before I joined the team. Our data science team does a lot of its own engineering.

Our team mostly learned software engineering and distributed systems on the job. The original system was a good solution in its time. I brought more experience with streaming data systems, and together we laid out requirements for a revision. By the end, maintaining version one had become a bit of a dumpster fire.

We wanted to run the same models much faster, reducing latency between the original requests and our classifications. We wanted resilience, largely meaning spending less time on maintenance and allowing the system to run. It needed to scale with data volume, hopefully cost-effectively, as client numbers and traffic grew. We wanted flexibility: the earlier system was essentially tied to a single model and feature generation technique.

If we wanted a parallel system running other models, we would essentially have had to duplicate the entire process: spin up a separate EMR cluster, customize feature generation, and so on. We wanted something flexible enough to add more models, and independent. Think of this in a microservice framework: scalable and deployable independently of the rest of the system. We solved that with several technology changes.

## Kafka and independent consumers

[12:16](https://www.youtube.com/watch?v=inB33qWugMw&t=736s) One change was moving away from S3. It was essentially a poor man's database of structured log data: slow and difficult to query, monitor, or act on in a streaming fashion. We removed S3 from this process and moved to Kafka, a distributed message queue. It lets you access a large volume of data in a streaming fashion. Unlike some queuing systems, multiple users can read it. In some sense, the queue doesn't need to know how many consumers are reading, because the consumers monitor their own offsets.

That means keeping track of where you are in the queue. As long as you track your own position, you can read it. We can have multiple processes reading this Kafka data. Getting log data from the reverse proxy servers into Kafka was a big undertaking, and it made those logs available as a low-latency stream.

## Protocol buffers between Java and Python

[13:58](https://www.youtube.com/watch?v=inB33qWugMw&t=838s) Reading from S3 meant effectively reading CSV files. CSVs are great in their own way, but we dealt with corrupted data and related issues. Different teams maintained these systems, CSV files had no type schema, and a lot could go wrong. Instead of putting CSV rows into Kafka, we switched to protocol buffers, a serialization format from Google. Similar to other tools, it lets you create language-neutral, platform-neutral serialized data structures.

You define structures in text files, protocol buffer files, then generate code in the language you want to work in to load the serialized data. When data is loaded into Kafka, a Java process converts it to protocol buffer format. A Python process reads it out, and Python bindings to the protocol buffer load the exact same data. We're handing data nicely between Java and Python. This is similar to Thrift; there are other similar systems.

## Streamparse and Apache Storm

[15:39](https://www.youtube.com/watch?v=inB33qWugMw&t=939s) The final technology we moved away from was Amazon Elastic MapReduce, where we ran those Impala clusters. They were expensive. EMR notoriously runs outdated versions of various open-source things, and it became cumbersome to use. We moved to a tool called Streamparse, which was in some sense my big contribution to the project.

Streamparse is a Python streaming data platform developed at a startup called Parse.ly, where I worked when we originally developed it. It's built on Apache Storm, a JVM-based tool for distributed streaming computation. Streamparse lets you use Storm's multi-language functionality without worrying about the hassles of doing that natively. It's analogous to using a high-level tool like Spark for MapReduce-type computation instead of writing your own mappers and reducers as people were doing ten years ago.

In the Storm model, streaming data can be user-generated events, system events, or logs. Storm is agnostic about the source, as long as a process can read it as a stream. Typically, volume is high enough to require multiple processes and, more likely, multiple computers.

Storm processes it in real time, each event or piece of data individually rather than micro-batching like Spark Streaming, then does something with the results. Typically, you'd write them to another data store. Our data science team is fortunate: we read from Kafka, easily done with a Python library called PyKafka, do our classifications inside Storm, then write back to Kafka. It's relatively simple, without a lot of complex database work.

And then another team ingests the Kafka output with the machine learning classifications and writes those back to our edge nodes, the reverse proxies.

## Spouts, bolts, and distributed computation

[19:01](https://www.youtube.com/watch?v=inB33qWugMw&t=1141s) Storm lets you define a directed computational graph. A spout is a Python process that reads data and hands it to Storm or Streamparse, which routes it to subscribing bolts. A bolt is a Python process that computes something and emits data in another form. These pieces can form complex directed acyclic graphs. Storm and Streamparse run the Python components across a distributed environment, handling parallelism, scale, and fault tolerance. If a node fails before processing data, the system tries to replay it on another component.

{{< figure src="/images/talks/inB33qWugMw/storm-topology.jpg" alt="Directed Storm topology connecting a data-reading spout to processing bolts" caption="Spouts read the stream; bolts perform the computation." link="/images/talks/inB33qWugMw/storm-topology.jpg" width="880" height="494" >}}

A bolt can be a Python class inheriting from a Streamparse bolt. It initializes when created, then calls its process method on each piece of data. In a word-count example, that method increments a counter for each word. The Streamparse repository has more examples.

## Results: speed, flexibility, recovery, and scale

[21:11](https://www.youtube.com/watch?v=inB33qWugMw&t=1271s) This met our requirements. The Storm component processes data with subsecond latency, plenty fast for us, and it's tunable.

We can make it faster by adding resources. The simple topology is a Kafka spout, a classifier bolt, and a Kafka output bolt. To add another classifier, we drop another component into the graph. It doesn't need to know how to read or write Kafka; it only needs to understand the input and produce scores.

Our Datadog monitoring graph shows the reading rate over five hours. In the middle, a hypervisor running virtual machines with Storm processes died, and the system stopped reading.

Without us doing anything, Storm spun up new processes on other running virtual machines. After a little time, it started reading again and recovered itself. There's a boost where it's reading fast, then it recovers. That was all without intervention on our part.

{{< figure src="/images/talks/inB33qWugMw/worker-failure-recovery.jpg" alt="Datadog throughput graph showing a drop during hypervisor failure and catch-up afterward" caption="The system recovered and caught up after a hypervisor failure." link="/images/talks/inB33qWugMw/worker-failure-recovery.jpg" width="880" height="494" >}}

It's scalable. Our topology configuration runs six Python processes in production for the classifier bolt. We could change that to twelve, or whatever number we wanted, and redeploy. It runs more processes to handle a higher data volume. That's extremely easy and flexible for us.

It also gave us independence through this microservice architecture. It's independently deployable and scalable. It requires data coming into Kafka and someone handling Kafka on the way out, but our process runs independently of the other processes. Protocol buffers give us typed, multi-language serialization for incoming and outgoing data, and a nice interface with other teams. We can work in Python and essentially not care what languages the other teams use.

## Further topics and questions

[24:22](https://www.youtube.com/watch?v=inB33qWugMw&t=1462s) This is a complex project with many other topics worth discussing: testing and debugging Streamparse, protocol buffer speed in Python, packaging and deploying scikit-learn models, MessagePack serialization to speed up Storm, replaying data, monitoring Storm, securing Kafka with TLS, C-based PyKafka bindings, alternatives such as Spark Streaming or Flink, tuning Kafka, and maintaining state in Streamparse.

**Question:** Did you consider other serialization formats, such as Thrift or Avro? Why Protobuf?

Another engineering team made that decision; I wasn't involved. I went with Protobuf. There are several good tools available.

Protobuf has worked well, though we've had problems with Python deserialization speed. Compiling C-based bindings is a chore, so consider the alternatives too.

**Question:** Did you hit an upper limit on the documents Kafka could retain for recovery? How did you balance that?

Kafka lets you retain as much data as you provide resources for.

You decide how much data to keep and how many machines to use. I think our retention window is 36 or 24 hours, which is plenty for us.

**Question:** Did you consider other machine learning packages for enterprise use?

Scikit-learn works well if you can run multiple processes for computation. It lets us move smoothly between research and production. We didn't consider other packages; I don't see a good reason not to use scikit-learn in this environment.

## Resources

- [Apache Kafka](https://kafka.apache.org/)
- [Protocol Buffers overview](https://protobuf.dev/overview/)
- [Streamparse documentation](https://streamparse.readthedocs.io/en/stable/)
- [Apache Storm](https://storm.apache.org/)
