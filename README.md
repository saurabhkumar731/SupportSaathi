# SupportSaathi

## 🎥 Project Demo

[![SupportSaathi Demo](https://img.youtube.com/vi/gyy17DV3iQw/hqdefault.jpg)](https://youtu.be/gyy17DV3iQw)

▶️ **[Watch the Full Project Demo on YouTube](https://youtu.be/gyy17DV3iQw)**

**Multilingual WhatsApp support for online orders**  
Kipps.AI Agentic AI Hackathon · Season 2 · Customer Support  
Built by Saurabh Kumar

A shopper wants to return a cricket bat that is still in transit. SupportSaathi checks the order, explains when a return is possible and offers a human agent. If the shopper asks for help, the agent receives the order number, issue description and ticket reference in the support workflow.

The customer stays in WhatsApp. **Kipps.AI** manages the conversation and contact history, **n8n** applies the store’s rules, **Google Sheets** stores operational records and **Google Gemini** answers open-ended questions.

[Demo walkthrough](#demo-walkthrough) · [How I used Kipps.AI](#how-i-used-kippsai) · [Architecture](#architecture) · [Setup](#setup)

## The problem

Order details often live in a spreadsheet while the customer’s explanation stays in a chat. When a case changes hands, the shopper may have to repeat the same information. SupportSaathi links the conversation to a ticket and gives customers a choice of **English, हिंदी or Hinglish**.

## Demo walkthrough

Follow the return journey in the connected WhatsApp demo using a sample order and its matching demo phone number.

1. Send **Hi**, enter the registered mobile number and choose a language.
2. Select **Return Product**, enter order `1001` and give a reason.
3. For a shipped order, the assistant explains that a return can be requested after delivery.
4. Choose **Talk to Human** and describe the issue, for example “I need help returning my cricket bat.”
5. The customer receives a ticket ID. The conversation moves to **Manual** in the Kipps Inbox so a person can reply.
6. Open the corresponding contact in Kipps and find the same ticket ID in the **Tickets** sheet to see the order context and assignment.

**Example from the demo** · WhatsApp displayed `ESC-132`. The matching ticket row contained order `1001`, the customer name from the order, issue type `Return Product`, priority `High` and status `Escalated`. The assignment was `MGR001` at level 3. Each new escalation gets its own reference.

## How I used Kipps.AI

I built the customer journey in **Kipps.AI Flow Builder**. The WhatsApp Agent handles each conversation, while Kipps Contacts (CMS) keeps information the support team can use after the chat changes hands.

| Stage | WhatsApp Agent | Contacts / CMS |
| --- | --- | --- |
| **Save** | Text Input collects a 10-digit mobile number. Reply Buttons offer three languages. | Tag Contact adds `Support Customer` and `WhatsApp Support`. Update Contact saves `Preferred Language`. |
| **Action** | List / Menu and Form nodes collect details. API / Webhook calls n8n. Conditions use the response to choose the next message. | Update Contact records relevant fields such as `Issue Type`, `Last Order ID` and `Return Reason`. |
| **Follow-up** | Reply Buttons let the customer confirm resolution, return to the menu or ask for a person. Human Handoff transfers the chat to the Inbox. | The flow records feedback or an open case, stores `Last Ticket ID` on successful escalation and applies tags such as `Human Required` and `Escalated`. |

### How the language choice travels

Each language button leads to its own contact update and `set_language` webhook. That call sends one language value. Kipps saves the response as the flow variable `language` and sends it with later requests. The stored contact preference remains available to the team.

For the same undelivered order, the return check can respond in three ways.

| Selection | Response |
| --- | --- |
| English | 🚚 Please request a return after delivery. |
| हिंदी | 🚚 कृपया डिलीवरी के बाद रिटर्न का अनुरोध करें। |
| Hinglish | 🚚 Delivery ke baad return request karein. |

Some shared prompts, including the request for an issue description, show multiple languages together.

## Architecture
![SupportSaathi Architecture](./architecture.svg)


A single authenticated webhook receives requests from Kipps. The n8n **Request Router** reads `action`. For order operations, n8n looks up the order and compares the submitted phone number with the order record before routing the operation. A failed match leads to a verification message.

### Seven customer options

| WhatsApp menu | n8n action | What happens |
| --- | --- | --- |
| Track Order | `track_order` | Returns the order status, delivery estimate and tracking link when available. |
| Return Product | `check_return` → `confirm_return` | Checks eligibility first. A confirmed, valid request creates a return ticket and updates the order. |
| Refund Status | `refund_status` | Reads the refund information for the matched order. |
| Cancel Order | `cancel_order` | Checks whether cancellation is allowed, creates a ticket, updates the order and checks the saved status. |
| Raise Complaint | `raise_complaint` | Validates the complaint details and records a ticket. |
| Ask AI Assistant | `ai_assistant` | Sends a valid question to Gemini. The customer can ask again or request help from a person. |
| Talk to Human | `human_escalation` | Creates a support ticket, returns a reference and starts assignment. |

### Return decisions

The return check evaluates these rules in order. Gemini does not decide whether an order qualifies.

| First matching condition | Outcome |
| --- | --- |
| Return already requested, approved, processing or completed | Explain that a return already exists. |
| Order cancelled | Explain that the order was cancelled. |
| Pending, processing, shipped or out for delivery | Ask the shopper to request a return after delivery. |
| `return_eligible` is `No` | Explain the store policy restriction. |
| Delivered, `return_eligible` is `Yes` and `return_status` is `Not Requested` | Offer return confirmation. |
| Any other combination | Flag the case for manual review. |

### What happens during a handoff

1. Kipps collects the issue description. The return branch also sends the order ID and `Return Product` as the issue type. General support can proceed without an order ID.
2. n8n validates the request. When an order ID is present, it looks up the order and uses matching order and phone details to fill in the ticket.
3. After the ticket is saved, n8n returns a reference. Kipps checks `escalation_success` before showing the confirmation. A failed request follows a separate message path.
4. Kipps hands the chat to a person. In parallel with the customer follow-up, n8n reads the support roster and routes the ticket to an employee, manager review or the waiting queue.

**A ticket confirmation means the request was recorded.** Staff assignment happens afterward. The Kipps Inbox owner and the ticket assignee in Sheets are managed separately.

## Setup

This is a hosted workflow built in Kipps.AI and n8n. This repository documents the configuration and architecture. Recreating it requires access to those services, Google Sheets and Gemini.

1. **Prepare the data.** Create a Google workbook with the three tabs below. Populate it with sample orders and a support roster.
2. **Configure n8n.** Connect Google Sheets and Gemini credentials. Create a `POST` Webhook at `/webhook/supportsaathi` with Header Auth using `X-Support-Key`. Choose **Using Respond to Webhook Node** and route requests by `body.action` using the actions above, `set_language` and an invalid-request fallback.
3. **Build the Kipps flow.** Start with the welcome message, contact tags, mobile input and invalid-input retry. Connect each language button to its contact update, language webhook and localized menu.
4. **Connect the services.** Use the published n8n webhook URL in Kipps API / Webhook nodes. Send JSON with the matching header credential. Set `action` as a static value and map collected values such as `phone`, `order_id` and `language` as variables.
5. **Map responses.** Save returned JSON fields into Kipps variables, connect conditions to success and failure messages, and configure the Inbox owner for Human Handoff.

| Sheet | Main fields |
| --- | --- |
| `Order` | Order ID, customer name, phone, product, delivery, order status, return eligibility, return status and refund details |
| `Tickets` | Ticket ID, order ID, customer, phone, language, issue, priority, status, assignee, acknowledgement, escalation level and timestamps |
| `Support_Team` | Staff IDs, roles, availability, capacity, language and specialization used for routing |

<details>
<summary><strong>Example webhook mapping for a return escalation</strong></summary>

The example uses a fictional phone number. The header credential is omitted.

```json
{
  "action": "human_escalation",
  "issue_type": "Return Product",
  "order_id": "1001",
  "phone": "9000000000",
  "language": "English",
  "issue_description": "I need help returning my cricket bat."
}
```

In **Save response to variables**, map the five JSON fields to Kipps variables with the same names.

| Response field | Use in Kipps |
| --- | --- |
| `escalation_success` | Choose the success or failure branch. |
| `escalation_ticket_id` | Save the reference as Last Ticket ID. |
| `escalation_message` | Display the customer-facing confirmation. |
| `escalation_status` | Carry the initial ticket status. |
| `escalation_priority` | Carry the ticket priority. |

</details>

## Scope and safeguards

- The demo uses sample records. A typed mobile number can match an order record without proving who controls the number. Verify ownership through a trusted sender identity or a one-time code before using real customer data.
- Keep credentials, private workflow URLs, customer records and unredacted inbox screenshots out of the public repository.
- The current return check relies on the eligibility flag in the order record. A date-based return window would need an additional rule.
- A future improvement is to synchronize Inbox ownership with ticket assignments and notify staff when a waiting ticket becomes available.
