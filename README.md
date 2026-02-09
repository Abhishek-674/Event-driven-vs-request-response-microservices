# 📦 Amazon Product Page: Request–Response vs Event-Driven Architecture


# Traditional Request–Response Architecture

Modern Event-Driven Architecture

📌 Use Case

When a user opens an Amazon product page, the system needs to show:

- Product details

- Price

- Stock availability

- Reviews

- Recommendations

# 1️⃣ Request–Response Architecture (Traditional)
## 🔹 What It Is

In request–response architecture, one service directly calls other services and waits for their responses before replying to the user.

## 🔹 Flow
```json
User Browser
     |
     | GET /product/iphone-15
     v
Product Service
     |
     |--> Price Service (wait)
     |--> Inventory Service (wait)
     |--> Review Service (wait)
     |--> Recommendation Service (wait)
     |
     v
User gets response
```
## 🔹 Step-by-Step

- User opens product page

- Product Service receives request

- Product Service calls:

Price Service

Inventory Service

Review Service

Recommendation Service

- Product Service waits for all responses

- Combines data

- Sends final response to user

### ❌ Problems

- Slow page load (blocking calls)

- If any service fails, whole request fails

- High coupling between services

- Hard to scale

- One slow service slows everything

# 2️⃣ Event-Driven Architecture (EDA)
## 🔹 What It Is

In event-driven architecture, services do not call each other directly.
They communicate using events.

## 🔹 Core Idea

“Something happened” → publish an event → interested services react.

## 🔹 Flow
## Step 1️⃣ User Opens Product Page

- Browser → GET /product/iphone-15


Product Service immediately returns basic product data.

## Step 2️⃣ Event Is Published
- Event:
```json
 ProductViewed
{
  productId: "iphone-15",
  userId: "123"
}
```

Event is sent to a message broker (Kafka / RabbitMQ).

## Step 3️⃣ Other Services React Independently

- Inventory Service

    Updates stock cache

- Recommendation Service

   Generates similar products

- Analytics Service

   Tracks product views

- Pricing Service

   Adjusts dynamic pricing

## 🔹 Architecture Diagram
```json
Product Service
      |
      | ProductViewed Event
      v
Message Broker (Kafka)
   |       |        |        |
Inventory Analytics Recommendation Pricing
```
## ✅ Benefits

- Faster response to user

- No blocking calls

- Loose coupling

- Services scale independently

Failure in one service does NOT affect others

Easy to add new services later
