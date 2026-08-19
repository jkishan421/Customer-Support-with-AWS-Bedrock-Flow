# Customer Support Chatbot with Amazon Bedrock Flows

In this project I have built a customer support chatbot using Amazon Bedrock Flows. The chatbot handles customers' questions on a fictional online shop and must route each message to the correct handler based on its type:

* **Bug reports** -- collect details from the customer and create a ticket in a database using a Lambda-backed tool

* **Platform questions** -- answer common questions about orders, shipping, returns, and payments using an embedded FAQ

* **Other requests** -- politely redirect the customer to a human support phone line

## How the Chatbot Should Behave
When a customer sends a message, the chatbot determines what kind of request it is and responds accordingly:

* If the customer is reporting a bug, the chatbot collects the relevant details through conversation and creates a support ticket.
* If the customer has a question about the platform (orders, shipping, returns, payments), the chatbot answers using the FAQ.
* If the request doesn't fit either category, the chatbot politely redirects the customer to a human support line.

I have designed a Bedrock Flow that classifies incoming messages and routes them to the correct handler.