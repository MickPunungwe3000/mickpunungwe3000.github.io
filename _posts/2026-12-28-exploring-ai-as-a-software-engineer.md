---
published: false
layout: single
author_profile: true
read_time: true
share: true
related: true
series: "Engineering Intelligence"
episode: 1
editorial_status: shelved
youtube_url: null
source_code_url: "https://github.com/MickPunungwe3000/engineering-intelligence"
publication_blockers:
  - "Episode 01 YouTube video must be published and its URL verified."
  - "Author must approve final article and publication."
description: "Why I am starting Engineering Intelligence, and a small experiment in how software can handle requests from an AI model."
title: "Exploring AI as a Software Engineer"
excerpt: "Why I am starting Engineering Intelligence, and a small experiment in how software can handle requests from an AI model."
categories:
  - Architecture
tags:
  - AI
  - Software Engineering
  - System Design
  - Engineering Intelligence
---

I'm approaching nine years in engineering. I started in electronic engineering, working with embedded and industrial systems, and my career has gradually taken me into commercial products and enterprise software.

Over the past year I've found myself thinking more about artificial intelligence. Not just about how it helps me write software, but about what happens when a model becomes a component of the software itself.

In September 2025, I wrote about [how I was using AI responsibly in my day-to-day engineering work](/architecture/AI-10X/). That article was largely about using AI as a development tool. I'm now interested in the other side of that relationship.

When I'm working with a database, a messaging system or an external service, I want to understand how it behaves, what its limitations are, and how it fits into the larger architecture. I see no reason to take a different approach to AI.

I'm therefore starting a series called **Engineering Intelligence**, primarily to deepen my own understanding of AI engineering, and to share what I learn as I go.

## Using AI and building with AI

There is a distinction between using a model to help write software and incorporating a model into the software we build.

In the second case, the model becomes one part of a system. That raises familiar engineering questions. How do we provide it with the information it needs? How do we validate what comes back? What operations is it allowed to request? How do we test the overall application?

Those questions will be a recurring theme throughout the series.

## A small example from equipment monitoring

Consider an application that monitors industrial equipment. It has access to temperature and vibration readings from several pumps.

A traditional application might implement an explicit rule that identifies readings above a configured threshold. That is perfectly adequate if the requirement is known. Machine learning might be useful for a different problem, such as learning patterns from historical readings, but the two approaches aren't the same.

Suppose we eventually want a user to ask a question in natural language:

> Which pumps have a temperature alert?

A language model could propose an operation that retrieves the relevant information. The application, rather than the model, should decide whether that operation is available, validate its arguments and return the actual data.

For this first experiment I've deliberately left the model out. I use a manually constructed request to demonstrate the interface a model could interact with later.

```python
request = {
    "tool": "get_device_reading",
    "arguments": {"device_id": "PUMP-02"}
}
```

The application has a small registry of supported operations:

```python
TOOLS = {
    "get_device_reading": (get_device_reading, {"device_id": str}),
    "list_temperature_alerts": (list_temperature_alerts, {}),
}
```

The executor checks the requested tool and its arguments against that registry before calling the associated function. In Python, a dictionary of arguments can be unpacked into named parameters:

```python
result = function(**arguments)
```

The result is returned in a structured response. For the fictional pump data in this example:

```json
{
  "status": "success",
  "tool": "get_device_reading",
  "result": {
    "device_id": "PUMP-02",
    "temperature_c": 81,
    "vibration_mm_s": 3.7
  }
}
```

A request to restart a device is rejected, because I haven't exposed an operation with that name. The application also rejects an invalid device identifier type.

The example uses made-up readings and a fictional temperature threshold. It does not monitor real equipment, use a model, predict failures or execute changes. A tool registry alone is not comprehensive authorisation: a real system would require additional controls, including identity, permissions, audit records and appropriate safety measures.

The source includes unit tests for both the successful requests and the rejected requests.

## Why start here?

This small program illustrates a point I expect to revisit as the series develops: the skills we already use as software engineers remain relevant when a system incorporates AI. The interfaces, validation and business rules do not disappear.

Before integrating models, I also want to understand how they learn and how their behaviour can be evaluated. I'll work through the mathematics, machine learning and neural networks, language models, retrieval and agents, with practical implementations along the way. Eventually I want to return to the physical world and explore what these techniques mean for sensing, computer vision and embedded systems.

I'm not approaching this as someone who has already figured it all out. I am approaching it as an engineer interested in understanding another area of engineering properly.

If that sounds interesting to you, you're welcome to follow along.

**Episode 01:** [REPLACE WITH VERIFIED YOUTUBE URL]

**Source code:** [Engineering Intelligence on GitHub](https://github.com/MickPunungwe3000/engineering-intelligence)

**Next:** The mathematics behind machine learning.
