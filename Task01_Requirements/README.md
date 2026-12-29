# Task 1 – Evaluate the Requirements of Each Capability

## 1. Introduction

The proposed telecom customer-service platform handles approximately
2 lakh customer messages per day in English, Hindi, Tamil and Tanglish.

The platform requires five major capabilities:

1. Message Classification
2. FAQ Matching
3. Reply Drafting
4. Complaint Thread Summarisation
5. Customer Chatbot

Each capability has different requirements in terms of accuracy,
latency, cost, language coverage, privacy and explainability.

## 2. Evaluation of Each Capability

### A. Message Classification

Message classification identifies the category of a customer message,
such as billing, network, recharge, porting or complaint.

- Accuracy: High accuracy is required to avoid incorrect routing.
- Latency: Very low latency is important because 2 lakh messages
  must be processed daily.
- Cost: Should be very low because classification is performed
  on every incoming message.
- Language Coverage: Must support English, Hindi, Tamil and Tanglish.
- Privacy: Customer messages must remain within India.
- Explainability: The system should provide understandable reasons
  for assigning a category.

Recommended approach: A small multilingual discriminative
classification model.

### B. FAQ Matching

FAQ matching identifies the most relevant frequently asked question
for a customer's query.

- Accuracy: High semantic matching accuracy is required.
- Latency: Results should be returned quickly.
- Cost: Embedding generation and similarity search should be affordable.
- Language Coverage: Must understand multilingual and code-mixed queries.
- Privacy: Customer queries must be processed securely.
- Explainability: The system should display the matched FAQ and
  similarity score.

Recommended approach: Multilingual sentence embeddings with
cosine similarity.

### C. Reply Drafting

Reply drafting generates a suitable response for customer messages.

- Accuracy: Replies must contain correct and verified information.
- Latency: Replies should be generated quickly.
- Cost: Token generation must be controlled.
- Language Coverage: Replies should support all four languages.
- Privacy: Customer information must remain protected.
- Explainability: Agents should be able to verify the source
  of the information used.

Recommended approach: A small instruction-tuned generative model
connected to an approved FAQ and telecom knowledge base.

### D. Complaint Thread Summarisation

Summarisation converts long complaint conversations into shorter
summaries for supervisors.

- Accuracy: Important details and complaint history must be preserved.
- Latency: Summaries should be generated within a reasonable time.
- Cost: Long conversations require efficient token processing.
- Language Coverage: Multilingual conversations must be supported.
- Privacy: Personal and billing information must be protected.
- Explainability: The summary should retain important complaint details.

Recommended approach: A multilingual generative model with
a controlled summarisation prompt.

### E. Customer Chatbot

The chatbot directly interacts with customers and answers their questions.

- Accuracy: Very high accuracy is essential because customers
  rely on the answers.
- Latency: Responses should be generated quickly.
- Cost: Cost per interaction must remain below Rs. 0.10.
- Language Coverage: All supported languages must be handled.
- Privacy: Customer information must remain within India.
- Explainability: Answers should be based on verified company information.

Recommended approach: A retrieval-augmented generation system
using a multilingual LLM and verified telecom information.

## 3. Ranked Requirement Table

| Capability | 1st Priority | 2nd Priority | 3rd Priority |
|---|---|---|---|
| Classification | Accuracy | Latency | Cost |
| FAQ Matching | Accuracy | Language Coverage | Latency |
| Reply Drafting | Accuracy | Language Coverage | Privacy |
| Summarisation | Accuracy | Privacy | Language Coverage |
| Customer Chatbot | Accuracy | Privacy | Language Coverage |

### Justification

Accuracy is the most important requirement because incorrect
classification, FAQ suggestions or replies can negatively affect
customer trust.

Privacy is especially important for customer-facing services
because billing and personal information must be protected.

Latency and cost become increasingly important when the platform
processes a large number of messages every day.

Language coverage is essential because the platform serves
customers who communicate in different languages.

Explainability helps customer-service agents verify the answers
before sharing them with customers.

## 4. Conflicting Requirements

Some requirements create conflicts:

1. High accuracy vs Low cost:
   Larger models may provide better responses but generally require
   more computational resources.

2. Fast response vs Detailed response:
   Longer generated responses require additional processing time.

3. Fluent generation vs Factual accuracy:
   Generative models may produce fluent but incorrect information.

4. Language coverage vs Model size:
   Supporting several languages may require more capable models.

5. Privacy vs External APIs:
   Sending customer messages to external services may violate
   the data-residency requirement.

A combination of smaller models, embedding search and controlled
generative models provides a better balance.

## 5. Importance of Customer Trust and Compliance

The following requirements are critical:

- Customer data must not leave India.
- Incorrect billing and recharge information must be avoided.
- Customer personal information must be protected.
- Generated answers must use verified company information.
- Customer-service agents should verify important responses.

These requirements are essential to maintain customer trust
and regulatory compliance.

## 6. Lessons from Different AI Approaches

### Rule-Based Systems
Useful for predefined rules such as checking recharge status
or identifying specific keywords.

Limitation: Difficult to handle different sentence structures
and multilingual conversations.

### Classical Machine Learning
Useful for message classification using labelled customer messages.

Limitation: Requires feature extraction and may struggle
with complex language variations.

### Deep Learning
Useful for understanding language patterns and multilingual text.

Limitation: Requires more computational resources and training data.

### Generative AI
Useful for drafting replies, summarising complaints and chatbot
conversations.

Limitation: May generate incorrect information if not properly
controlled.

## 7. Alternative Concept: One Large Generative LLM for Everything

If every capability used one large GPT-style model, the same model
would perform classification, FAQ matching, reply drafting,
summarisation and chatbot responses.

### Evaluation

Cost:
A large model processes input and output tokens for every request.
This makes it expensive when processing 2 lakh messages daily.

Latency:
Generating text for every task increases response time compared
with using a small classification model.

Hallucination:
The model may invent recharge prices, billing details or plan benefits.

Scalability:
Processing 10 lakh transcripts daily would require substantial
computational resources.

### Comparison

| Factor | One Large LLM | Component-Based Approach |
|---|---|---|
| Cost | High | Lower |
| Latency | Higher | Lower for simple tasks |
| Classification | Text generation required | Small classifier |
| FAQ Matching | Prompt-based matching | Embedding search |
| Reply Drafting | Good | Good with knowledge retrieval |
| Hallucination Risk | Higher without grounding | Reduced with verification |
| Scalability | Expensive | More flexible |

## 8. Conclusion

Using one large generative model for all capabilities is not
the most suitable solution for the telecom platform.

A component-based architecture combining a small classification
model, multilingual embeddings and a controlled generative model
is more cost-effective and scalable.

It also provides better control over accuracy, privacy,
response time and customer trust.
