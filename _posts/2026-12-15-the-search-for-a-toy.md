---
title: The Search for a Toy
date: 2026-12-15
excerpt: "Spoiler: Miata is always the answer."
author: luis
tags:
  - miata
photo_architecture:
  src: "https://dlt23dunpqfwk.cloudfront.net/antfarm/miata-2006/miata-scout-architecture.jpg"
  alt: "Architecture diagram of the Miata scout: an EventBridge schedule starts a Lambda, which runs an agent harness in a Lambda MicroVM; its tools browse listing sites and write to S3, DynamoDB and SQS; an off-cloud worker reads the queue and posts to a Busy Bar"
  width: 2048
  height: 832
  exif: false
photo_busybar:
  src: "https://dlt23dunpqfwk.cloudfront.net/antfarm/miata-2006/busy-bar-alert.jpg"
  alt: "A Busy Bar on a cluttered desk, its green dot-matrix display reading '99 NB MT, next to an AWS lens cloth"
  width: 2048
  height: 1542
  exif: false
photo_driveway:
  src: "https://dlt23dunpqfwk.cloudfront.net/antfarm/miata-2006-inspection/driveway.jpg"
  alt: "A Copper Red 2006 Miata with the top down, parked in the seller's driveway in low winter sun"
  width: 2048
  height: 952
  exif: false
photo_drive_home:
  src: "https://dlt23dunpqfwk.cloudfront.net/antfarm/miata-2006/drive-home.jpg"
  alt: "Through a car's windshield: the red Miata ahead on a sunny highway with its top down, two heads in winter hats poking over the seats"
  width: 1536
  height: 2048
  exif: false
---
For far more years than I want to admit, I've wanted a toy. A big boy toy, a car that exists only to drive for fun. Since I was a child, that fun dream car has changed, but it always came back to the Porsche 911. I could never rationalize the purchase when I prioritize having no debt and filling my retirement so I don't end up homeless in my old age. But the real prize has been there all along, and it's easier to get.

Miata fans know that Miata is a recursive acronym for **M**iata **i**s **a**lways **t**he **a**nswer. You already know the question.

Searching for the right Miata is an adventure in itself. I remember test driving an NA (first gen, with the pop-up headlights) and it was a blast. I knew I wanted an older one, and had settled on the NB (second gen) because it's small like the original but has some updates. Due to regulations for pedestrian safety, pop-up headlights went away. --I don't fully understand this. I think hitting a pedestrian with your car is 90% of the injury; the pop-up headlights aren't gonna hurt that much more. Just pay attention and don't hit people.--

So, me being in tech and wanting to overdo it, I created a workflow that uses an EventBridge schedule to trigger a Lambda microVM with an open-source agentic harness. The harness has tools to scrape sites including Cars & Bids, Bring a Trailer and more. It uses models on Bedrock to run through my requirements, posts cars to track to DynamoDB, and sends a message to SQS. Then at home I have a container running on an N95 box in my basement that polls the SQS queue and posts a message to the Busy Bar on my desk.

{% include photo.html photo=page.photo_architecture %}

[See the full-size diagram]({{ page.photo_architecture.src }}).

{% include photo.html photo=page.photo_busybar %}

Is it huge overkill? Yes. Did it work? Yes, sorta. Did it find the car I ended up buying? NO. Serendipity did that. I found the car posted on FB Marketplace. It was priced well and looked great. Additionally, it was 20m away. The owners had a great story, and had effectively owned the car from new. You often hear that when buying a car private party, you buy the seller, not the car.

{% include photo.html photo=page.photo_driveway %}

This checked all the boxes, except I'd never driven an NC. I took it for a spin and was sold. A wire transfer and some exchanged stories later, I was one Miata richer and had made some new friends.

We picked up the car the next day, after the wire cleared. It was sunny, with a feels-like temp of 25°F, but this being a Miata, there was only one way to get it home.

{% include photo.html photo=page.photo_drive_home %}

Now, being a 21-year-old car, even with a great maintenance history, it's gonna need something.

<https://www.luiscerezo.org/miata-2006-inspection-request/>

I'll post more stories here in the [Miata section](/miata/).
