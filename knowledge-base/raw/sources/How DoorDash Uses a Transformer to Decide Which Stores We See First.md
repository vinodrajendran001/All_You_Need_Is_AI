---
title: "How DoorDash Uses a Transformer to Decide Which Stores We See First"
source: "https://blog.bytebytego.com/p/how-doordash-uses-a-transformer-to?utm_source=post-email-title&publication_id=817132&post_id=231111754&utm_campaign=email-post-title&isFreemail=true&r=6dm571&triedRedirect=true&utm_medium=email"
author:
  - "[[ByteByteGo]]"
published: 2026-12-31
created: 2026-12-31
description: "In this article, we’re going to look at how DoorDash developed its first Transformer for homepage store ranking."
tags:
  - "clippings"
---
## Build with Gemini in Google Antigravity. (Sponsored)

[![](https://substackcdn.com/image/fetch/$s_!a8rs!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F2e8cce4d-02ee-4077-a006-5d0c2307ac65_1200x1200.png)](https://go.bytebytego.com/antigravity_123036)

Google Antigravity is made for how you actually ship software now. Built with Google’s frontier Gemini models, it lets you direct autonomous agents to plan changes, write code, run terminal commands, and verify their work in a real browser. Review inspectable plans and diffs as you go, from weekend prototypes to production codebases. Get started today. *Rate Limits and Terms apply.*

---

Imagine that you open DoorDash at 9 AM on Saturday. Over the past four weeks, you have ordered tacos eight times and coffee four times. If you go by the number of orders, the taco restaurant looks like the stronger recommendation.

Now let’s say we look at when these orders were placed. All eight taco orders came on weekday evenings. Each of the four coffee orders came on a Saturday morning at almost exactly the time you just opened the app. Suddenly, the coffee shop looks like a much better recommendation.

What makes this problem difficult is that a recommendation system could know how often you order coffee, how often you order tacos, and even how often you use the app on Saturday mornings. If the system stores this data as separate totals, it can still miss the connection between coffee and Saturday mornings.

DoorDash faced this problem across 1000s of its nearby stores, with only milliseconds to decide which ones to recommend. Its existing ML model already knew a great deal about customers, stores, and delivery conditions. The challenge was to give it a better way to understand how a customer’s preferences change from one visit to the next.

In this article, we’re going to look at how DoorDash developed its first Transformer for homepage store ranking. Here’s what we’ll cover:

- How DoorDash puts together a personalized homepage
- How the original score ranker worked
- Why DoorDash needed a better representation of customer history
- How a Transformer understands customer behaviour
- Making the Transformer practical for production
- The business impact of better recommendations

*Disclaimer: This post is based on publicly shared details from various sources. References at the end. Please comment if you notice any inaccuracies.*

[![](https://substackcdn.com/image/fetch/$s_!WOrV!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6f988187-961b-4ffc-9c1c-ec8da9524d8f_2048x1135.png)](https://substackcdn.com/image/fetch/$s_!WOrV!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6f988187-961b-4ffc-9c1c-ec8da9524d8f_2048x1135.png)

## How DoorDash Builds a Personalized Homepage

Think about the two directions in which you can browse a food delivery app. You can swipe sideways through a row of restaurants, or you can scroll down to find another row. Perhaps one featuring grocery stores. DoorDash calls each of these rows a carousel.

The recommendation system has to make two important decisions. It must determine which stores should appear first within a particular carousel and which carousels should appear first on the homepage.

The process of recommending stores can be broken down into five stages:

- **Stage 1 (Store Retriever):** The store retriever starts with the nearby catalog and selects a manageable set of eligible stores for each carousel. Each store on this shortlist is called a candidate.
- **Stage 2 (Store Ranker):** The store ranker checks each candidate for the person who opened the app. It considers the customer’s preferences, the time of the request, and the carousel in which the store might appear. Among other things, it estimates how likely the customer is to click on the store and place an order.
- **Stage 3 (Horizontal Blender):** The horizontal blender combines these predictions with business objectives to determine the order of stores within each carousel. At this point, the system has several completed carousels that need to be arranged on the homepage.
- **Stage 4 (Vertical Ranker):** The vertical ranker compares carousels within related groups. For example, it can evaluate different restaurant carousels to determine their importance.
- **Stage 5 (Vertical Blender):** Finally, the vertical blender brings different carousel groups together. It balances the customer’s likely intent with other considerations, such as offering variety, encouraging discovery, and delivering long-term value.

[![](https://substackcdn.com/image/fetch/$s_!QBJ9!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe4a50076-4807-423a-b049-1a5fe47c0b3f_3294x1964.png)](https://substackcdn.com/image/fetch/$s_!QBJ9!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe4a50076-4807-423a-b049-1a5fe47c0b3f_3294x1964.png)

The focus of DoorDash’s engineering effort was the second stage, the store ranker. Its predictions provide the primary personalization signals that determine which stores appear prominently within each carousel.

## How the Original Store Ranker Worked

Let’s say you regularly open a restaurant’s menu because you like its food. However, on many of those visits, you see a long delivery estimate and decide to order elsewhere. A model that predicts clicks could be quite accurate about our interest in the restaurant while doing a poor job of predicting whether we will actually order.

DoorDash wanted to predict both outcomes.

Earlier versions of its ranking system often needed separate models for different objectives. The team eventually moved to a multi-task deep neural network (DNN) that could learn several related tasks together.

But what information did the model receive?

In ML, each piece of information we provide to a model is called a feature. DoorDash organized its features into several broad categories.

- Customer behavior included historical views, clicks, orders, and conversion rates.
- Contextual features included information such as the time of day and the day of the week.
- Customer-store relationships included previous interactions, purchasing patterns, and similarities between customer and store preferences.
- Store attributes included delivery time, distance, ratings, pricing, availability, and menu quality.
- Behavioral sequences captured the customer’s interaction history. This became particularly important in the transformer-based architecture.

But how did the model make multiple predictions?

The existing ranker relied on two important architectural components. The first was a Deep and Cross Network (DCN). It helped the model understand how different features interact with one another. For example, the effect of a long delivery time might depend on whether the restaurant is a personal favorite. By learning these relationships, the model can make more accurate predictions.

The second component was a Multi-gate Mixture of Experts (MMoE). The experts are smaller neural networks that process the available information. Each prediction task has a gate that learns how much importance to give to each expert’s output. This allows the click prediction and conversion prediction tasks to draw on shared knowledge in different proportions. However, there was a key limitation to what this architecture could learn from. Much of the customer’s historical behavior had already been summarized before reaching the model.

## Why DoorDash Needed a Better Representation of Customer History

Let’s say you have two customers who have each ordered from five restaurants over the past month. Both have placed three pizza orders and two sushi orders.

The first customer ordered pizza at the start of the month and has recently switched to sushi. The second customer started with sushi and has recently switched to pizza. If you simply count their orders, both customers might look identical. However, their recent behavior is an indication that they might be developing different preferences.

DoorDash’s existing ranker relied heavily on aggregated behavioral features, including counts, recency buckets, and combined numerical representations of past interactions. These features were good for understanding general preferences, but they could lose information about the order and timing of individual events.

Before introducing a transformer, DoorDash had to improve the underlying data.

Let’s say a customer sees a restaurant on the homepage, opens its menu, adds an item to the cart, completes the checkout process, and eventually receives the delivery. Each of these events provides information about the customer’s purchasing behavior.

DoorDash rebuilt its attribution system. This connects customer interactions with their subsequent outcomes. The DoorDash engineering team collected information across the entire application, extending its view beyond the activity on the homepage. This also provided richer training labels. For reference, a feature tells the model something it can use to make a prediction. A label tells it what actually happened so that it can learn from the difference.

Then, DoorDash reorganized click and conversion histories into sequences containing information about when each interaction took place. This let the system preserve the relationship between individual actions and their timing.

However, when you retrieve hundreds of historical events, it takes a lot of time while a customer waits for the homepage to load. Therefore, DoorDash limited click histories to 500 interactions.

Conversion histories were a lot smaller, allowing the team to leave them uncapped.

With individual events now available to the model, the next challenge was figuring out which of those events were part of meaningful behavioral patterns.

## How a Transformer Understands Customer Behavior

Transformers are particularly useful when working with sequences of information because they can learn relationships between individual elements, even when those elements are separated by many intermediate steps.

In an LLM, those elements might be words or parts of words. In DoorDash’s recommendation system, they are customer interactions.

[![](https://substackcdn.com/image/fetch/$s_!KzHN!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6a58df34-3cd0-4d04-9c22-3f81e42a382e_3294x3776.png)](https://substackcdn.com/image/fetch/$s_!KzHN!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6a58df34-3cd0-4d04-9c22-3f81e42a382e_3294x3776.png)

Before a transformer can process customer behavior, the system needs to convert each interaction into a numerical representation. This is where embeddings come into the picture.

You can think of an embedding as a collection of numbers that represents something meaningful to an ML model. The model learns useful values for these numbers during training.

DoorDash combines embeddings representing the store, the customer’s action, and the temporal context of that action. Together, these provide a numerical representation of an individual interaction.

Let’s consider a simple example from DoorDash’s perspective in which a customer has performed three actions.

- The customer ordered from Sushi A.
- The customer ordered from Sushi B.
- The customer clicked on Pizza C.

If you looked only at the most recent event, you might conclude that pizza is what interests the customer most. However, looking at all three events shows a recurring interest in sushi.

The transformer uses a mechanism called self-attention to discover such relationships.

As you might know, self-attention allows each interaction to draw information from other interactions within the same history. The model determines how much importance to give to each interaction when updating its understanding of a particular event.

In DoorDash’s example, when updating the representation of the Sushi A order, the attention mechanism can assign the following weights.

- The Sushi A order receives 40% of the weight.
- The Sushi B order receives 50% of the weight.
- The Pizza C click receives 10% of the weight.

These percentages try to represent how much information each event contributes to this particular update. They don’t represent the probability of the customer ordering sushi.

[![](https://substackcdn.com/image/fetch/$s_!aGmw!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fdf9f0903-c090-432c-8821-7874079d659a_3026x2094.png)](https://substackcdn.com/image/fetch/$s_!aGmw!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fdf9f0903-c090-432c-8821-7874079d659a_3026x2094.png)

**Source:**[DoorDash Engineering Blog](https://careersatdoordash.com/blog/homepage-store-ranking-transformer/)

One thing to note here is that the second sushi order changes how the model interprets the first. What could have been a one-time purchase now has support from another purchase at a different sushi restaurant.

The transformer performs similar calculations for other interactions. It can also perform several comparisons in parallel through different attention heads, allowing it to learn different relationships within the same history.

DoorDash introduced the transformer as an additional component within its existing neural network. Once the transformer processes the interaction history, DoorDash combines the resulting representations using a technique called pooling. It calculates average and maximum values across the updated representations while ignoring empty positions.

At this point, you might wonder why DoorDash is summarizing the history again when summarization was one of the original problems. The main difference is when the summarization happens.

Each interaction has already been enriched with information about its relationship to other interactions. Therefore, the summary can retain patterns that ordinary counts and averages would have missed.

The ranker combines this representation with candidate-store features, customer information, and the current request context. The existing MMoE and DCN architecture uses the combined information to make click and conversion predictions.

## Making the Transformer Practical for Production

One of DoorDash’s biggest engineering constraints was that the new transformer had to run on its existing serving infrastructure. This meant that every improvement in recommendation quality had to fit within strict limits on processing time and computational cost.

A surprisingly expensive part of the architecture involved representing individual stores.

DoorDash has millions of distinct store IDs. If you maintain a separate collection of learned numbers for every store, the embedding table can become extremely large.

The team introduced frequency-based hashing, which considers how frequently store IDs occur when mapping them into a smaller collection of embedding entries. It also introduced shared embedding tables.

Together, these changes reduced the model from approximately 160 million parameters to 10 million parameters. This is a reduction of around 94%. For reference, parameters are the numerical values that a model learns during training. Interestingly, the smaller model also performed better in offline evaluations.

DoorDash also modernized some of the internal calculations done by the transformer.

The team adopted SwiGLU, which uses a gating mechanism to control information flow, and RMSNorm, which helps keep numerical values on a consistent scale. It also moved normalization ahead of the main operations within each transformer block. These changes collectively improved offline ranking quality.

Another challenge involved numerical features whose values could behave differently in production compared with training.

DoorDash addressed this through percentile bucketing.

The team divided selected numerical features into approximately 100 ranges based on their distribution. Each range received its own learned embedding. For example, values of 0.018 and 0.020 both fall into bucket 26 and receive the same representation. A value of 0.023 falls into bucket 29 and receives a different representation.

For many engagement features, most customers have a value of zero. Including all those zeros when calculating percentile boundaries would leave little room to distinguish between the remaining values.

[![](https://substackcdn.com/image/fetch/$s_!Ruvv!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F69af6b62-5c98-407e-9e0c-f8110fb164f7_3294x1380.png)](https://substackcdn.com/image/fetch/$s_!Ruvv!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F69af6b62-5c98-407e-9e0c-f8110fb164f7_3294x1380.png)

Therefore, DoorDash calculated percentiles using non-default values. It also applied this technique selectively to the most important features because every additional embedding increased the computational cost.

## The Impact of Better Recommendations

DoorDash first evaluated its new ranker using historical data and a metric called Area Under the Curve (AUC).

You can understand the intuition behind AUC with a simple comparison.

Let’s say you pick one example where a customer clicked on a store and another where a customer did not. How often does the model give the clicked example a higher score?

AUC measures how well the model makes this distinction across pairs of examples.

Before optimizing the store embeddings, the transformer model had improved offline AUC by 0.88% relative to the previous ranker. After those changes, the relative improvement reached 1.15%.

To determine whether better predictions translated into actual business improvements, DoorDash conducted a global A/B test lasting approximately three weeks.

The experiment produced two important results.

First is that the overall order rate increased, with particularly great improvements among less frequent customers. Second, customers became more likely to order from merchants they had never tried before, with improvements in newer categories.

DoorDash didn’t disclose the exact percentage increase in orders or the annualized order value impact. One interesting finding was that customers with limited interaction histories experienced some of the best improvements.

If someone has ordered coffee a hundred times, even a simple count provides a strong indication of their preferences. If they have ordered coffee only twice, knowing that both orders happened on consecutive Saturday mornings can make those two observations much more useful.

## Moving Towards Generative Recommendations

Despite these improvements, DoorDash’s production ranker still has an important limitation.

It evaluates each candidate independently. This is an approach called pointwise ranking. If a promising new restaurant never makes it onto the retriever’s shortlist, the ranker has no opportunity to recommend it.

DoorDash is exploring generative recommendation as a way to address this limitation. The idea is to train a model to predict what a customer will do next based on their previous actions. For example, let’s say a customer browses a store, opens its menu, and adds an item to the cart. They can use the first action to train the model to predict the second, followed by the first two actions to predict the third.

This way, every step in the customer’s journey can become another opportunity for learning.

DoorDash is exploring this approach while preserving the customer-store relationships and other features that already contribute to ranking accuracy.

Another challenge concerns newly added stores that have very little interaction history.

An ordinary store ID tells the model nothing about what the store sells. Therefore, DoorDash has experimented with semantic IDs, which use information about stores to organize them into groups based on their similarities.

These developments are part of DoorDash’s longer-term ambition to build a recommendation system that can understand an entire customer journey, generate relevant store candidates, and eventually assemble the homepage as a whole.

**References:**

- [Shipping DoorDash’s First Production Transformer for Homepage Store Ranking](https://careersatdoordash.com/blog/homepage-store-ranking-transformer/)

---

∙