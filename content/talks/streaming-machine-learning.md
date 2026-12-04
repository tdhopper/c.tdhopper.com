---
title: "How to use streaming machine learning for real-time data"
date: 2024-08-08
description: "A talk about implementing streaming machine learning systems for processing real-time data."
image: preso.png
youtube: "Y1-Ls5zt1h0"
---

Read the [edited transcript](#transcript) below, with a summary, chapter headings, timestamp links, and downloads.

{{< youtube Y1-Ls5zt1h0 >}}

## Transcript

**Recording length: 51:11.** [Watch on YouTube](https://www.youtube.com/watch?v=Y1-Ls5zt1h0) · [Download edited transcript (text)](/transcripts/Y1-Ls5zt1h0.txt) · [Download automatic captions (SRT)](/transcripts/Y1-Ls5zt1h0.srt)

Generated with AssemblyAI and edited for readability, preserving examples and Q&A. Summaries and headings are editorial additions; brackets mark unclear passages. Timestamp links open the video. Automatic captions may contain recognition errors. Technical descriptions and advice reflect the time of the talk.

### At a glance

- A feature store combines batch and streaming data so the same feature definitions can support model training and real-time predictions.
- Varo reused its machine learning feature platform to supply real-time metrics to business rules engines and customer-facing products through a small gRPC service.
- Sharing features across teams brings domain knowledge into machine learning, but requires careful SQL, data-quality checks, safe deployments, and usable documentation.

### The platform team at Varo

[00:03](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=3s) **Tim Hopper:** Thank you for venturing down to the bottom floor. This is the first talk I've been to on the fourth floor, so I appreciate y'all coming down here. My talk is How to Use Streaming Machine Learning for Real-Time Data. It's mostly going to be about data rather than machine learning.

[00:21](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=21s) **Tim Hopper:** Fair warning: you have time to find another talk if you'd still like. I am Tim Hopper, a senior staff software engineer on the machine learning platform team at Varo Bank. Varo is the first fintech, or anything related to financial services, that I've worked at.

[00:44](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=44s) **Tim Hopper:** Many years ago, I was more interested in the models themselves. I gradually started solving engineering challenges that my teams faced and eventually became an engineer full-time. My role is to help people developing machine learning models solve business problems efficiently, without getting caught up in the engineering and data challenges that often face those efforts. For those unfamiliar with Varo, we're the first nationally chartered consumer tech bank in the US, or neobank. We're a venture-funded startup. We started as Varo Money with a banking partner, and then in 2019 we received a federal charter.

[01:43](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=103s) **Tim Hopper:** Among other things relevant to this talk, that gives us full control over our banking data and the data from our banking core. It lets us do things some of our neobank competitors can't. We were built from the ground up for Americans striving to get ahead, particularly people living paycheck to paycheck. We combine the agility of a technology company with the security of a regulated financial institution. You can see some of our accolades there. Find out more at varomoney.com or Varo Bank on social media.

[02:26](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=146s) **Tim Hopper:** That's the end of my advertisement for Varo Bank. It's a neat, unique company, unlike anywhere I've worked. Actually, one more slide on Varo, to give you context: we provide the Varo Believe Card, which functions more like a debit card but lets you build credit. We offer a high-yield savings account and Varo Advance, essentially a fixed-price payday advance that gives qualifying customers access to money ahead of time.

### Machine learning use cases and features

[03:08](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=188s) **Tim Hopper:** It's a consumer bank that's friendly to its customers. We're trying to be a place where people are happy having their money, without predatory practices or fees on everything. What does machine learning look like at Varo? We already serve several parts of the company, with many other potential applications. As a startup without the baggage of older banks, there's a lot of opportunity to change things through approaches like machine learning. We do things like data-driven lending decisions.

[04:05](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=245s) **Tim Hopper:** Like any bank, we have to manage risk. We use machine learning for anti-money laundering, considering the risk that a customer is a money launderer. We also detect fraudulent transactions. In marketing, we use it for ad targeting, identifying people likely to become bank customers. On the product side, we label transactions: we want to know what type a transaction is so we can present that information usefully to the customer.

[04:45](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=285s) **Tim Hopper:** In operations—this will be the only mention of LLMs in the talk—we've recently started looking into large language models to augment our staff's knowledge. Instead of searching many documents and sources, we're exploring whether we can integrate that information into a chatbot. At least for now, it's for support staff rather than customers, to speed up customer service. My team's main contribution across these applications is building the platform that enables them. If you've worked in machine learning, you know much of it has developed in an ad hoc way over the last 15 years. Each model put into production might have used a different approach. We're providing a framework and platform to make that process consistent and easier for our data scientists.

[06:07](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=367s) **Tim Hopper:** Machine learning ultimately depends on features: the data we put into models. This differs from how software developers use the word. A software feature is a distinguishing characteristic of a product, something you might add for a user. In machine learning, a feature is a data point used as an input to a model.

[06:35](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=395s) **Tim Hopper:** Research over the years shows that one of the best ways to improve model predictions is to have more and better data. We see that with LLMs. Powerful mathematics and models underlie them, but the amount of data we can use for training has opened the door. The same is true for machine learning beyond complicated neural networks. For the last six or seven years, I've focused on helping data scientists get the features they need to train models and generate predictions, or run inference, in production.

[07:38](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=458s) **Tim Hopper:** What features might a bank define? Days since a customer's last point-of-sale transaction; average account balance to date; average balance over a rolling 90-day window; standard deviation of the balance; average direct deposit amount; or the customer's occupation. Those are some obvious possibilities if we sit down and think about what might be predictive. More complex features combine data from different places, sometimes involving banking details or prediction problems beyond my understanding. There are many possibilities for defining features, but ultimately they're data.

[08:40](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=520s) **Tim Hopper:** If you've worked in data engineering, this isn't very different from a traditional data ingestion or ETL platform. We have data in one form and place, transform it, and load it somewhere else so it becomes available to models. There are nuances to making that process effective for machine learning that aren't part of today's talk. In many ways, though, it's a data engineering task: how do we get model inputs from data the company has or can access? That's what I spend my time thinking about and helping people with.

### Batch data, change data capture, and Kafka

[09:46](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=586s) **Tim Hopper:** At Varo, we have a couple of primary data sources. One is batch data, which we feed into feature generation. We have a data lake or warehouse populated by software services within the company. Alongside our banking core, we have a microservice architecture for various products and other banking functions. Those services generate data in Postgres databases. Through a standard process, we copy changes from the databases into our data lake. If you insert a row or change a database in some way, we capture those deltas and use them to represent the data available in production.

[10:57](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=657s) **Tim Hopper:** As a chartered bank, we essentially have access to all our customer data. Neobanks using a banking partner might not. That data in our lake can potentially support additional customer products beyond the fundamental banking experience. That's one source we want to turn into machine learning features. The other is streaming data, potentially the same underlying data shown in this diagram. Access to the stream lets us make decisions closer to real time, avoiding delays in the batch process.

[11:58](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=718s) **Tim Hopper:** There's nothing particularly novel about our streaming architecture if you're familiar with data lakes or warehouses. A service inserts data into a Postgres database. We capture the changes—change data capture, or CDC—and put them into Kafka queues using Debezium. Other services read those queues, see database changes, and act on them.

[12:34](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=754s) **Tim Hopper:** On the right of this generic diagram, Service B and Service C could be running machine learning models. They can get data from Kafka in real time or near real time, rather than waiting for it to reach the data lake. Before I continue, are there questions about what I've covered so far?

### Offline feature retrieval and historical state

[13:14](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=794s) **Tim Hopper:** That sets the stage for making data available for machine learning. We use what's become known over the last seven or eight years as a feature store. We want a unified platform that takes batch and streaming data and generates features for offline and online retrieval. We've covered the batch and streaming inputs. Our data lake uses AWS infrastructure: the data lives in S3 with a Hive metastore and can be accessed through Athena, for those interested.

[14:22](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=862s) **Tim Hopper:** We can also access it through Spark or anything else that understands a Hive metastore. Alongside it, we have real-time data in Kafka queues. We want to transform that data, perhaps with joins and computations, and make it available for offline and online retrieval by models. What do we mean by offline retrieval? For each entity—typically something like a user—we ask what the value of a feature would have been at time X in the past.

[15:08](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=908s) **Tim Hopper:** Suppose I want to train a model to predict fraud using past fraudulent activity. I might have 5,000 customers flagged for fraud, each at a different time. What would their features, or our description of each customer, have looked like at the moment they were flagged? We want to know that so we can make predictions about a new customer in the future.

[15:58](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=958s) **Tim Hopper:** If we know the state of a customer now, can we predict whether they're fraudulent? We start by asking what each entity's features would have been at a particular past time. An entity could be an account or something else, but for us it's predominantly a user. The relevant time can differ by user. Their features form a numerical description in many dimensions, not just one number. We use that to train models on historical data. We also use the same retrieval for batch predictions, often daily: as of now, or the last batch update—perhaps midnight—what were the features for all active users? Then we run the model to make predictions, or what machine learning people call inference.

[17:21](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=1041s) **Tim Hopper:** That's the offline feature store. Yes?

[17:23](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=1043s) **Audience member:** When you say the state of the users, referring to features, does that mean you push out an update? What's the definition of a feature?

[17:33](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=1053s) **Tim Hopper:** A feature is a description of the user, typically numerical, based on data. It could be their current account balance or their rolling average balance over a window of time.

[17:52](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=1072s) **Tim Hopper:** Sometimes it can be third-party data as well.

[17:56](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=1076s) **Audience member:** You'll create the feature definition, effectively?

[17:59](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=1079s) **Tim Hopper:** Right. We'll discuss that more, but we can define a transformation to create those features.

[18:11](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=1091s) **Tim Hopper:** That's the offline feature store.

### Online retrieval and SQL feature definitions

[18:15](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=1095s) **Tim Hopper:** For the online feature store, we ask a slightly different question. Given entities such as users, what are their current feature values? Instead of looking historically, we want the most up-to-date features. For account balance, we might want the balance right this second rather than at some point in the past.

[18:51](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=1131s) **Tim Hopper:** We use that for real-time machine learning inference. To make a decision in real time, you need the most up-to-date information available. Returning to the slide, we want one platform that takes batch and streaming data and produces offline and online features consistently.

[19:27](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=1167s) **Tim Hopper:** For us, though this isn't universal, we also want to define features in SQL. We have data lake sources that you can think of as SQL tables, plus Kafka queues, and want to define features with SQL instead of another programming language or data-manipulation tool. One major reason is to open feature creation to more people. In our older platform, real-time prediction required Java or JVM code to interact with Kafka, limiting who could do it. At our bank, analysts and some business people know SQL, alongside engineers and data scientists. Using a familiar language lets more people create features and brings in perspectives and knowledge that engineers alone would struggle to supply.

### Tecton and the machine learning lifecycle

[21:21](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=1281s) **Tim Hopper:** Companies have tried several ways to solve this common machine learning problem. We adopted Tecton, a third-party platform to build on. Its founders came from Uber, which helped pioneer the feature store ecosystem with Michelangelo. Uber's blog posts seven or eight years ago inspired others. Tecton offers a unified way to do this, sparing companies the work of building it in-house—or, unfortunately, doing it ad hoc for different applications.

[22:21](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=1341s) **Tim Hopper:** We've been integrating with Tecton for nearly three years. This diagram shows how they approach it. On the left are the batch and streaming sources. You combine and transform them through feature views, which for us are SQL queries. Those are materialized into the online store, which is kind of the data at rest, and the offline store, which is essentially a key-value store for rapid retrieval. [The online and offline labels appear reversed in this sentence; the preceding sections explain the two retrieval modes.] You can combine feature views to make other views, then publish data by defining a feature service: a selection of the features you want.

[23:41](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=1421s) **Tim Hopper:** An application doesn't need every feature in the store, only the relevant ones. Tecton lets you programmatically define that selection, essentially publishing it within the company. It can be consumed by a service training a model or by a production service doing inference. I won't go into Tecton much further now, but I'm happy to talk about it.

[24:24](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=1464s) **Tim Hopper:** It's an interesting product for any company with these challenges, not just fintechs. It's very good in many ways, and we've had challenges with it too. I'll be around if people want to discuss it. The feature store is the backbone of the machine learning lifecycle: training, evaluation, production predictions, and monitoring to ensure the model continues to perform well. On the left, the diagram shows a data engineer, data scientist, or ML engineer defining and iterating on a new feature.

[25:14](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=1514s) **Tim Hopper:** We're opening that up to people who might be considered less technical: anyone who understands SQL can do it. Banking analysts in different product areas are defining features too. You define features, load data for training and testing, then compute values for inference in production. You log the feature values used so you can debug later if necessary.

[25:53](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=1553s) **Tim Hopper:** You also track feature statistics to monitor things like drift. A feature might trend in a direction over time, or the underlying product might change. If a bank starts by offering one savings account per customer and later allows multiple accounts, statistics about savings accounts could change and unintentionally affect models. You have to be aware of those changes. For a machine learning team in 2024, organizing and providing features throughout the lifecycle is essential. That's my job.

[26:52](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=1612s) **Tim Hopper:** That's what my sub-team within the machine learning platform seeks to provide for the company.

### Business rules engines need the same data

[27:02](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=1622s) **Tim Hopper:** That brings us to the end of the machine learning component. Talks at this conference are structured around a roadblock and a solution. Our company faced an interesting roadblock: largely through my boss's work, we identified that other teams needed real-time business metrics eerily similar to our machine learning features. Risk and lending, for example, use decision engines or rules engines. In a sense, you could think of a human-created rules engine as a model trained by human expertise. However, from a business and technology perspective, we treat them very differently.

[28:18](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=1698s) **Tim Hopper:** We use a couple of rules-engine vendor products. They take data from various sources and apply analysts' rules to make decisions about customer risk or lending. We also need real-time metrics in our customer app. As a neobank, we don't have branches; we have a website but focus heavily on the app, which suits our target customers. We want parts of that app to be rich in data, but those teams didn't have an internal service supplying the real-time metrics they needed. They realized we had the data and started asking whether they could use it in the customer-facing app.

[29:25](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=1765s) **Tim Hopper:** As an example of the rules-engine process, we implemented Zelle several years ago—or perhaps last year. Starting on the right, a customer sends or receives a Zelle transaction. It goes through something called the NOW Network, which some of you may know about, though I don't know what it's for, and the payment hub. We have to decide whether the transaction is fraudulent. The decision service backend, one of these rules engines, predominantly makes that decision. It applies human-crafted rules to approve or reject the transaction. That requires data about the customer and potentially the transaction itself.

### Reusing the online feature service

[30:23](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=1823s) **Tim Hopper:** That's where our team comes in: supplying data to the decision service or rules engine. The solution is to think of business metrics and machine learning features as interchangeable in many ways. A machine learning feature is, in a sense, a fancy name for data. The transformations are ETL processes like those in other data engineering infrastructure.

[31:04](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=1864s) **Tim Hopper:** We realized the data served by our online feature store for real-time model decisions could populate other systems too. Here's a simplified Tecton diagram: Kafka streams and the data lake feed SQL transformations. In our application, online feature data goes into DynamoDB, a fancy key-value store. We built a gRPC API on top, using the same protocol our microservices already use internally. Our rules-engine SaaS tools could call that API, immediately giving them access to real-time data.

[32:16](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=1936s) **Tim Hopper:** Returning to the diagram with that addition, the decision service backend or rules engines communicate with the feature service to get real-time metrics. This has worked remarkably well. The engineering challenge was quite small: essentially a simple gRPC wrapper around a REST service.

[32:50](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=1970s) **Tim Hopper:** The engineering challenge was small, but the payoff for the company was really big.

### Shared features, data quality, and safe changes

[32:59](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=1979s) **Tim Hopper:** Some lessons and pitfalls: the online feature service architecture is reusable with minimal additions. Another enormous payoff is sharing metrics and features across teams. In our Tecton organization, metrics defined for rules engines or other non-ML purposes become available as inputs for future machine learning models. That captures domain expertise from lending or risk analysts. Most of our data scientists don't come from banking or finance backgrounds, so sharing that knowledge, encoded in SQL definitions, is valuable.

[34:12](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2052s) **Tim Hopper:** I should perhaps have anticipated that better, but it's been a powerful benefit I didn't fully foresee at the beginning.

[34:27](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2067s) **Tim Hopper:** The reverse is true too: analysts use features defined by data scientists. When defining a Tecton feature service, you can pull in whichever combination of data you need. Teams are connected through these shared SQL queries. However, that requires diligence about data quality. We have to be careful.

[35:04](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2104s) **Tim Hopper:** There are several ways this can go wrong. SQL queries can be nondeterministic, and transformations can be complicated. Recently I've been sorting out older queries that assumed sorting within SQL window functions was stable when it wasn't. If you repeatedly take a maximum based on another key, an unstable sort might give different values each time. We also have concerns particularly relevant to machine learning, such as data leakage. When training a model, you must ensure it only knows what would have been known at that point in the past. Using information from the future makes prediction easy during training but doesn't produce a model that performs well in practice.

[36:25](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2185s) **Tim Hopper:** Other applications don't necessarily need to worry about that as rigorously. Part of my job is ensuring people understand that even features defined for a non-ML application must meet the standards for use in models. Another point, to tell on myself: this is a production system, and we have to make it hard to delete data accidentally. Early on, I pushed for batching updates. Instead of applying changes incrementally, we'd collect several days of changes and apply them together. In hindsight, I'm not entirely sure why I pushed for that, but I thought we'd be more careful when applying them.

[37:30](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2250s) **Tim Hopper:** In practice, I think were less careful. Some changes require dropping data. When batching changes, we'd miss that something added several days earlier would drop data. A couple of times, entirely my fault, we dropped data the company needed. We restructured CI so we now apply changes incrementally, one at a time, examining each carefully and using alerts.

[38:19](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2299s) **Tim Hopper:** If a change could be destructive, an alert tells us to look extra carefully. As the number of users grows, the system becomes more valuable to the company. We have to ensure the data is good quality and actually there.

[38:42](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2322s) **Tim Hopper:** Go ahead.

### Questions: training data and idempotency

[38:43](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2323s) **Audience member:** At what point did you have enough user data to start thinking about applying machine learning?

[38:51](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2331s) **Tim Hopper:** That happened before I joined, fairly early on when were getting our bank charter. We addressed some risk matters the OCC would consider in approving us as a federally chartered bank through internally built machine learning models. Other banks might handle them without machine learning or with vendor tools. Machine learning has been an essential part of Varo for as long as we've been a bank.

[39:34](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2374s) **Tim Hopper:** That's my understanding of the history from before my time.

[39:40](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2380s) **Tim Hopper:** Yes?

[39:41](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2381s) **Audience member:** [Question unclear in the transcription; the answer addresses idempotency and splitting data for model training.]

[39:57](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2397s) **Tim Hopper:** There are two questions: one about idempotency and the other about how we slice data for model training. Idempotency is essentially built into our ETL processes. Almost all our ETL jobs are defined so they can run multiple times without duplicating data.

[40:39](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2439s) **Audience member:** Do you create keys for that? Do you have to build special keys to handle the sequencing?

[40:45](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2445s) **Tim Hopper:** For our data lake process, upstream from what I'm discussing, most ETL runs daily and is keyed on the date. Rerunning a day's data doesn't duplicate it.

[41:16](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2476s) **Tim Hopper:** Within Tecton, most of that is built in. They guarantee idempotency for most supported operations, so we don't have to handle it ourselves. On training-data splits, this isn't my area of expertise, but most of our models are trained on historical data and validated on later historical data, after the training date. That typically works for us. For the most part, we also run models in shadow mode to check they're doing what we expect before allowing them to act within the banking system.

### Style guides, validation data, and code review

[42:22](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2542s) **Tim Hopper:** I don't do that work, so I don't want to speak further to cross-validation and preventing overfitting. A few more comments on ensuring data quality: I tried this talk out last week and got questions about that, so I added a slide and thought through what we've done. We have a feature creation style guide, though documentation is only as valuable as your ability to get people to read it.

[43:01](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2581s) **Tim Hopper:** We point people back to the guide. When you create a pull request defining a new feature, a checklist is automatically added to the description. You have to check that you've read and applied the style guide.

[43:20](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2600s) **Tim Hopper:** We take people at their word unless we see evidence to the contrary. We also have a feature naming guide. Naming features is hard, like naming variables. A name may make sense in the creator's context, but they may not appreciate that others don't share that context.

[43:44](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2624s) **Tim Hopper:** Thinking that through is difficult, and I don't think we can automate much of it. We do have basic principles for structuring names. We also have guidelines for missing values. That became an issue: were people imputing missing values?

[44:01](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2641s) **Tim Hopper:** Were they using sentinel values? We've documented common pitfalls we've encountered in Tecton or our internal applications. We also automatically generate validation data. One of the most powerful things we do is simply look at the data.

[44:26](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2666s) **Tim Hopper:** Once you define a transformation, how do you know it's correct? Tests can help, but giving the data to someone with domain expertise and saying, 'Look at this and tell me if it's correct,' is very valuable. We've automated generating that data to make it easy. We also review code across teams.

[44:50](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2690s) **Tim Hopper:** If someone from another team proposes a feature and its SQL definition, I ask them to find a reviewer on their own team. My colleague or I often review it too, and sometimes we bring in a data scientist to check we share an understanding of what it does. It's a lot of work. I'd like it to be more automated, and I think about that often. I'd welcome ideas. Much of it is an art: looking at people's work and helping point it in a better direction. One more thing I've come to love in recent years is a way of thinking about documentation.

### Documentation with Diátaxis

[45:46](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2746s) **Tim Hopper:** It's called the Diátaxis framework. It's a framework for thinking about documentation, rather than a software framework. I try to apply it when writing internal documentation for this and other projects, and it's been effective. It asks you to think about the purpose of a piece of documentation. Once you do that, you realize how often we write things that jumble together what we're trying to accomplish.

[46:20](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2780s) **Tim Hopper:** Diátaxis identifies four forms. Tutorials help people learn. How-to guides help them accomplish a specific goal. Explanations help them understand something. Reference provides information, such as SDK documentation describing functions and their arguments. An explanation might be a long-form description of how something works under the hood.

[46:55](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2815s) **Tim Hopper:** A how-to guide answers a specific question: how do I do X? I've particularly come to appreciate the approach to tutorials. A tutorial makes it easy to follow steps, often when getting started. You lay out the steps without making the learner work or think too hard. For us, a specific example is how to create a feature in this system.

[47:38](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2858s) **Tim Hopper:** I'm not asking learners to think about SQL or the relevant metadata. I give them a SQL query and the exact steps to create that feature and put it into the system. That lets them get started without getting caught up in the intricacies. They accomplish the task, see the end-to-end picture, then fill in gaps through explanations and how-to guides as they want to know more. Diátaxis is a website.

[48:18](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2898s) **Tim Hopper:** I encourage you to read it. I've become a big fan and supporter in recent years, and it's been valuable for this project. I'll stop there. We have a couple of minutes for questions. I need to leave fairly soon today, but I'll be around tomorrow too.

[48:39](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2919s) **Tim Hopper:** If you'd like to talk more now or in the future, you can find me at tdhopper.com and as tdhopper on most social media. I'd be happy to discuss these things. Are there any questions?

### Questions: choosing a feature store

[48:53](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2933s) **Audience member:** Since you mentioned Tecton, were there other feature stores you tested or experimented with?

[48:59](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2939s) **Tim Hopper:** Were there alternatives we considered? My team was looking into that right when I joined. We had an in-house system with several limitations and considered rearchitecting it ourselves.

[49:17](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2957s) **Tim Hopper:** We looked at the AWS offering and found it rough in various ways. We also considered Feast, an open-source project previously maintained by Tecton, though not anymore. Feast is great in its own way, but it didn't provide the breadth of capabilities we used. Tecton is a very good product, but it's a whole package. I think you really need both online and offline stores in this unified form for adopting it to make sense.

[49:59](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=2999s) **Tim Hopper:** If you need that, as I think many people do, it's worth considering. A few other tools have come onto the market, though it's not a huge market. Do you have experience with others?

[50:15](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=3015s) **Audience member:** We've been trying the Databricks feature store.

[50:18](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=3018s) **Tim Hopper:** I'd forgotten Databricks. If you're a Databricks user, that's free with Databricks. I haven't used it, but free is a good thing to try.

[50:30](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=3030s) **Audience member:** Yes.

[50:36](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=3036s) **Tim Hopper:** It's worth exploring what's already in your ecosystem: Databricks, or SageMaker with whatever AWS fees apply. If those don't do everything you need, consider talking to Tecton and looking at other competitors. Any other questions?

[51:01](https://www.youtube.com/watch?v=Y1-Ls5zt1h0&t=3061s) **Tim Hopper:** Thank you all for coming to my talk.

### Resources mentioned

Links to projects and reading discussed in the talk:

- [Tecton feature-platform documentation](https://docs.tecton.ai/)
- [Diátaxis documentation framework](https://diataxis.fr/)
- [Feast: open source feature store](https://feast.dev/)
- [Debezium change data capture documentation](https://debezium.io/documentation/)
