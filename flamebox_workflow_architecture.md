# FlameBox — n8n Workflow Architecture & User Manual
**Topic 04: Cloud Kitchen & Delivery | Alpha Education Final Project**

---

## PART 1 — n8n WORKFLOW ARCHITECTURE

### Overview

The FlameBox automation system contains **three separate n8n workflows** that together cover all 5 core tasks. Each workflow has its own trigger and connects 4+ external services, exceeding the project minimum.

---

## WORKFLOW A: Order Processing Pipeline (Tasks 1 + 3)
*Triggered by: Website Webhook OR Telegram Bot message*

### Node-by-Node Breakdown

```
[Node 1] Webhook Trigger
    ↓
[Node 2] Validate & Parse Order
    ↓
[Node 3] Google Sheets — Stock Check
    ↓
[Node 4] IF: Item In Stock?
   ├── YES → [Node 5] Google Sheets — Update Stock
   │              ↓
   │          [Node 6] Telegram — Alert Kitchen Channel
   │              ↓
   │          [Node 7] Airtable — Create Order Record
   │              ↓
   │          [Node 8] Schedule — 10-min WhatsApp loop trigger
   └── NO  → [Node 9] Telegram — Notify Customer: Out of Stock
                  ↓
              [Node 10] Error Logger (Google Sheets)
```

#### Detailed Node Descriptions

**Node 1 — Webhook Trigger**
- **Type:** n8n Webhook node (HTTP POST)
- **URL:** `/webhook/flamebox-order`
- **Receives:** JSON payload from the FlameBox website form **(Bonus 1)**
- **Also accepts:** Telegram Bot incoming message (via Node 1b — Telegram Trigger node set to listen on your bot)
- **Error Handling:** Set "Response Mode" to `Last Node` so the user gets an immediate HTTP 200 acknowledgement

**Node 2 — Code (Validate & Parse Order)**
- **Type:** Code node (JavaScript)
- **Purpose:** Normalizes input from both the website form and Telegram into a single consistent object
- **Logic:**
```javascript
const input = $input.all()[0].json;
const order = {
  orderId: `FB-${Date.now()}`,
  source: input.source || 'telegram',
  customerName: input.customer?.name || input.message?.from?.first_name,
  customerPhone: input.customer?.phone || 'N/A',
  customerAddress: input.customer?.address || input.text?.replace('/order ', ''),
  dish: input.order?.dish || input.text,
  quantity: input.order?.quantity || 1,
  notes: input.order?.notes || '',
  timestamp: new Date().toISOString(),
};
return [{ json: order }];
```

**Node 3 — Google Sheets (Stock Check)**
- **Type:** Google Sheets node — `Read Rows`
- **Sheet ID:** `1HJCwlQb7UB3cg2h4cribCOUKe4l6yjNknOCDGq1rLJ4`
- **Sheet Tab:** `Inventory`
- **Filter:** Column `dish_name` equals `{{ $json.dish }}`
- **Returns:** Current stock quantity for that dish

**Node 4 — IF (Stock Validation)**
- **Type:** IF node
- **Condition:** `{{ $json.stock_quantity }}` ≥ `{{ $json.quantity }}`
- **TRUE branch:** Proceed to kitchen alert
- **FALSE branch:** Send out-of-stock notification

**Node 5 — Google Sheets (Update Stock)**
- **Type:** Google Sheets node — `Update Row`
- **Action:** Decrements `stock_quantity` by the order quantity
- **Also writes:** Order ID, timestamp, customer name to the `Orders` tab

**Node 6 — Telegram (Kitchen Alert)**
- **Type:** Telegram node — `Send Message`
- **Chat ID:** Your kitchen Telegram group chat ID
- **Message:**
```
🔥 NEW ORDER — {{ $json.orderId }}
📋 Dish: {{ $json.dish }} × {{ $json.quantity }}
📍 Address: {{ $json.customerAddress }}
📝 Notes: {{ $json.notes }}
⏰ Received: {{ $json.timestamp }}
```
- **Error Handling:** Add a `Try/Catch` wrapper — if Telegram fails, fall through to Email node (Gmail) as backup

**Node 7 — Airtable (Create Order Record)**
- **Type:** Airtable node — `Create Record`
- **Base:** FlameBox Orders
- **Table:** `Orders`
- **Fields:** `OrderID`, `CustomerName`, `Phone`, `Address`, `Dish`, `Qty`, `Status` (set to `Received`), `Timestamp`

**Node 8 — Wait + WhatsApp Loop**
- **Type:** Wait node (10 minutes) → then Twilio/WhatsApp API HTTP Request
- **Message:**
```
Hi {{ $json.customerName }}! 🍽️
Your {{ $json.dish }} is on its way.
Driver: [Name]. ETA: ~{{ $json.eta }} min.
Reply STOP to unsubscribe from updates.
```
- **Loop Logic:** Use a `Loop Over Items` node or a second workflow triggered by a Schedule node that reads active orders from Airtable and sends updates at 10-min intervals until status = `Delivered`

**Node 9 — Telegram (Out of Stock Notification)**
- **Type:** Telegram node or HTTP Request (WhatsApp)
- **Message:** `Sorry {{ $json.customerName }}, {{ $json.dish }} is currently out of stock. Our team will contact you shortly.`

**Node 10 — Google Sheets (Error Log)**
- **Type:** Google Sheets — `Append Row`
- **Tab:** `Error_Log`
- **Writes:** Timestamp, Order ID, Error type, Node name

---

## WORKFLOW B: Driver Assignment + Live Status Updates (Task 2)

```
[Node 1] Airtable Trigger (Order status → "Driver Assigned")
    ↓
[Node 2] HTTP Request — Google Maps Distance Matrix API
    ↓
[Node 3] Code — Calculate ETA
    ↓
[Node 4] WhatsApp API — Notify Customer (Update 1)
    ↓
[Node 5] Schedule Trigger (every 10 min)
    ↓
[Node 6] Airtable — Check Delivery Status
    ↓
[Node 7] IF: Status = "Delivered"?
   ├── YES → [Node 8] WhatsApp — "Your order arrived!" + Review Request
   │              ↓
   │          [Node 9] Airtable — Update Status to "Delivered"
   └── NO  → [Node 10] WhatsApp — Progress Update → LOOP back to Node 5
```

**Node 2 — Google Maps API (ETA Calculation)**
- **URL:** `https://maps.googleapis.com/maps/api/distancematrix/json`
- **Params:** `origins={{ kitchenAddress }}&destinations={{ $json.customerAddress }}&key={{ googleMapsKey }}`
- **Extracts:** `duration.text` and `distance.text` from response

---

## WORKFLOW C: Inventory + AI Daily Analysis (Tasks 3, 4, 5)

### Task 3 — Auto Inventory Reorder

```
[Node 1] Schedule Trigger (every 2 hours)
    ↓
[Node 2] Google Sheets — Read Inventory Tab
    ↓
[Node 3] Code — Filter items where stock < threshold
    ↓
[Node 4] IF: Low stock items exist?
   └── YES → [Node 5] Gmail — Send supplier reorder email
                  ↓
              [Node 6] Telegram — Alert manager about reorder
```

**Node 5 — Gmail (Supplier Reorder)**
- **To:** supplier@example.com
- **Subject:** `[URGENT] FlameBox Restock Request — {{ $json.date }}`
- **Body:**
```
Dear Supplier,

The following items need immediate restock:

{{ $json.lowStockItems.map(i => `- ${i.name}: Current ${i.stock}, Order ${i.reorder_qty}`).join('\n') }}

Please confirm delivery within 24 hours.
— FlameBox Operations
```

### Task 4 — Post-Delivery Review + Manager Alert

```
[Node 1] Wait 30 min after delivery confirmation
    ↓
[Node 2] WhatsApp / Telegram — Send review request to customer
    ↓
[Node 3] Webhook — Listen for review response (or Typeform)
    ↓
[Node 4] IF: Rating < 3?
   └── YES → [Node 5] Telegram — Instant manager alert
                  ↓
              [Node 6] Airtable — Log complaint
```

**Manager Alert Message:**
```
⚠️ NEGATIVE REVIEW ALERT
Order: {{ $json.orderId }}
Customer: {{ $json.customerName }}
Rating: {{ $json.rating }}/5
Comment: "{{ $json.comment }}"
Action required immediately.
```

### Task 5 — AI Daily Menu Analysis (OpenRouter)

```
[Node 1] Schedule Trigger (Daily at 11:00 PM)
    ↓
[Node 2] Google Sheets — Read today's sales data (Orders tab)
    ↓
[Node 3] Code — Aggregate: orders per dish, revenue, avg rating
    ↓
[Node 4] HTTP Request → OpenRouter API (OpenAI GPT-4)
    ↓
[Node 5] Code — Parse AI response
    ↓
[Node 6] Telegram — Send analysis report to owner
    ↓
[Node 7] Google Sheets — Log analysis results
```

**Node 4 — OpenRouter API Call**

- **URL:** `https://openrouter.ai/api/v1/chat/completions`
- **Method:** POST
- **Headers:**
  - `Authorization: Bearer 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`
  - `Content-Type: application/json`
  - `HTTP-Referer: https://flamebox.kz`
- **Body:**
```json
{
  "model": "openai/gpt-4o-mini",
  "messages": [
    {
      "role": "system",
      "content": "You are a restaurant revenue analyst. Respond in JSON format only."
    },
    {
      "role": "user",
      "content": "Analyze today's sales data for FlameBox cloud kitchen:\n\n{{ $json.salesSummary }}\n\nProvide: 1) Top 3 dishes ranked by orders + revenue, 2) Bottom 2 underperformers, 3) Price adjustment suggestions (% change) for each dish based on demand, 4) One operational recommendation. Return as JSON with keys: top_dishes, bottom_dishes, price_suggestions, recommendation."
    }
  ],
  "temperature": 0.3
}
```

**Node 6 — Telegram Report Message (example):**
```
📊 FLAMEBOX DAILY ANALYSIS — {{ $json.date }}

🏆 TOP PERFORMERS:
1. Spicy Wagyu Burger — 34 orders, ₸142,800
2. Truffle Ramen Bowl — 28 orders, ₸106,400
3. Miso Salmon Box — 21 orders, ₸73,500

⚠️ UNDERPERFORMERS:
• Burrata Flatbread — 6 orders (consider -10% promo)

💡 AI RECOMMENDATION:
Increase Wagyu Burger price by 8% — demand is inelastic.
Consider removing Burrata or running a 2-for-1 this week.

🤖 Powered by GPT-4 via OpenRouter
```

---

## PART 2 — ERROR HANDLING STRATEGY

### Critical Triggers & Their Fallbacks

| Node | Risk | Error Handling |
|------|------|----------------|
| Webhook (Node 1) | Invalid JSON payload | Code node validates required fields; returns 400 with error message if missing |
| Google Sheets Stock Check | Sheet unreachable / API quota | Wrap in Try/Catch → fallback: assume in-stock, flag order as "Needs Manual Check" in Airtable |
| Telegram Kitchen Alert | Telegram API down | Fallback to Gmail: send email to kitchen@flamebox.kz with same order details |
| WhatsApp Status Update | Twilio API error | Log failed send to Google Sheets `Error_Log` tab; retry on next 10-min cycle |
| OpenRouter API (AI Analysis) | Rate limit / timeout | Set `retryOnFail: 3` in HTTP node settings; if all fail, send raw data report without AI narrative |
| Airtable | Record creation fails | Duplicate check before insert; log error to Google Sheets |

### Implementation in n8n:
1. On every critical HTTP Request node → enable **"Continue On Fail"** option
2. Add an **Error Trigger** workflow that catches all failed executions and logs them to Google Sheets `Error_Log` tab
3. On Webhook node → set **Response Code** to `200` immediately; process async so customer never waits

---

## PART 3 — DATA STRUCTURE (Google Sheets)

### Sheet: `Inventory`
| dish_name | stock_quantity | threshold | unit | supplier_email |
|-----------|---------------|-----------|------|----------------|
| Spicy Wagyu Burger | 45 | 10 | portions | supplier@meat.kz |
| Truffle Ramen Bowl | 32 | 8 | portions | supplier@asian.kz |

### Sheet: `Orders`
| order_id | timestamp | customer_name | phone | address | dish | qty | status | driver | rating |
|----------|-----------|--------------|-------|---------|------|-----|--------|--------|--------|
| FB-001 | 2025-07-01 | Aibek | +7701... | Mangilik... | Wagyu | 2 | Delivered | Daniyar | 5 |

### Sheet: `Error_Log`
| timestamp | order_id | node_name | error_type | resolved |
|-----------|----------|-----------|------------|---------|

### Sheet: `Daily_Analysis`
| date | top_dish | bottom_dish | ai_recommendation | price_changes |

---

## PART 4 — USER MANUAL (Demo Guide)

### Pre-Demo Checklist (do the night before)
- [ ] n8n is running and all workflows are **Active**
- [ ] Webhook URL is copied into `cloud_kitchen_landing.html` (replace `YOUR_N8N_INSTANCE`)
- [ ] Google Sheets has test data in Inventory tab (stock > 0 for all dishes)
- [ ] Telegram bot is connected and kitchen group chat ID is set
- [ ] Airtable base is connected with correct credentials
- [ ] OpenRouter API key is in the HTTP Request node headers
- [ ] Test the webhook manually with Postman once before the demo

---

### 5-Minute Demo Script

**[0:00 – 0:30] Open n8n — Show the Workflows**
> "We built 3 automation workflows. Let me show you Workflow A — the order processing pipeline."
- Click into Workflow A, walk through nodes left to right
- Point out: "Node 3 checks Google Sheets for stock, Node 6 alerts the kitchen Telegram, Node 8 sends WhatsApp updates every 10 minutes"

**[0:30 – 1:30] Show the Website**
> "This is our FlameBox landing page — built with Claude AI. It's mobile-responsive."
- Show hero section, services section, menu section
- Navigate to the order form
- Say: "This form is wired directly to our n8n webhook. Watch what happens when I submit."

**[1:30 – 2:30] LIVE TRIGGER (Bonus 1)**
> "I'm filling in a test order now."
- Fill form: Name = "Demo Customer", Phone = your number, Address = any address, Dish = Spicy Wagyu Burger
- Click "Place Order Now"
- Switch to n8n — show the **Executions** tab lighting up
> "You can see the execution appeared instantly. Let me click on it."
- Walk through the execution: "Node 3 read the Google Sheet, stock was valid, Node 6 sent the Telegram alert, Node 7 logged to Airtable."

**[2:30 – 3:30] Show Integrations**
> "We're using 5+ integrations:"
- Open Telegram — show the kitchen alert that just arrived
- Open Google Sheets — show the order logged in the Orders tab
- Open Airtable — show the record created
- Say: "And every 10 minutes, the customer gets a WhatsApp update via Twilio"

**[3:30 – 4:15] Show AI Analysis (Task 5)**
> "Every night at 11 PM, this workflow fires."
- Open Workflow C, show the OpenRouter HTTP Request node
- Open the node, show the prompt and the OpenRouter API key
- Show a pre-run example of the Telegram AI analysis report
> "GPT-4 reads today's sales from Google Sheets and tells us which dishes to reprice."

**[4:15 – 5:00] Wrap Up**
> "To summarize: 3 workflows, 8+ nodes each, 5 core tasks all live. Integrations: Google Sheets, Telegram, WhatsApp/Twilio, OpenRouter GPT-4, Airtable, Google Maps, Gmail."
- Show website is live on a URL or localhost

---

### Anticipated Evaluator Questions & Answers

**Q: What happens if Google Sheets is down?**
> "Node 3 is wrapped in Try/Catch. If Sheets is unreachable, the order is flagged as 'Needs Manual Check' in Airtable and the kitchen gets a Telegram alert to handle it manually. We also have an Error_Log tab that captures every failure with a timestamp."

**Q: How does the AI analysis actually work?**
> "At 11 PM, a Schedule node fires. A Code node aggregates orders from the Google Sheet — total orders per dish, revenue, and average rating. That data is sent as a structured prompt to GPT-4o-mini via OpenRouter's API. The model returns JSON with ranked dishes and price suggestions, which we parse and send as a formatted Telegram report to the owner."

---

## PART 5 — INTEGRATION SUMMARY (for grading)

| Service | How Used | Task |
|---------|----------|------|
| **n8n Webhook** | Receives orders from website | 1 + Bonus 1 |
| **Telegram Bot** | Kitchen alerts, customer updates, manager alerts, daily AI report | 1, 4, 5 |
| **Google Sheets** | Inventory, orders, error log, daily analysis storage | 1, 2, 3, 5 |
| **Airtable** | Order records, driver tracking, complaints | 1, 2, 4 |
| **OpenRouter (GPT-4)** | Daily dish ranking & price suggestions | 5 |
| **WhatsApp (Twilio)** | Live delivery status every 10 min | 2 |
| **Gmail** | Supplier reorder emails, kitchen fallback | 3 |
| **Google Maps API** | Driver ETA calculation | 2 |

**Total distinct integrations: 8** ✅ (minimum requirement: 4)
**Total nodes per workflow: 8–10** ✅ (minimum: 8)
**AI usage: OpenRouter GPT-4o-mini** ✅
**All 5 tasks implemented** ✅
**Error handling on all critical triggers** ✅

---

*FlameBox · Alpha Education AI & Automation Final Project · Topic 04*
