# Invoice & Receipt Generator Agent — Concept Note

## Overview
An AI agent that generates professional invoices, receipts, quotations, and delivery notes through natural conversation on WhatsApp/Telegram or web. Input sale details in plain language, get a branded PDF back instantly.

## Problem
Most East African SMEs create invoices manually in Word, Excel, or on paper. They look unprofessional, lack consistent branding, and are hard to track. Paid invoicing software (QuickBooks, FreshBooks) is expensive and overkill. Many businesses skip invoicing altogether, losing track of payments and looking unserious to clients.

## Solution
A configurable invoice/receipt agent that:
- Generates invoices, receipts, quotations, proformas, delivery notes via chat
- Professional PDF output with business branding (logo, colors, details)
- Tracks payment status (paid, pending, overdue)
- Sends payment reminders automatically
- Supports UGX, KES, TZS, USD with tax calculations (VAT 18%)
- Sequential invoice numbering
- Customer database (remembers repeat clients)
- Mobile money payment integration (pay via invoice link)

## Architecture
```
┌─────────────────────────────────────────────┐
│        Invoice & Receipt Generator Agent      │
├─────────────────────────────────────────────┤
│  Channels        │  Core Engine              │
│  ├─ WhatsApp     │  ├─ LLM Provider (any)    │
│  ├─ Telegram     │  ├─ Invoice Engine         │
│  └─ Web App      │  ├─ PDF Renderer           │
│                  │  ├─ Payment Tracker        │
│  Config          │  └─ Reminder Scheduler    │
│  ├─ config.yaml  │                           │
│  ├─ branding/    │  Integrations             │
│  └─ templates/   │  ├─ Mobile Money           │
│                  │  └─ Email delivery          │
└─────────────────────────────────────────────┘
```

## Tech Stack
- **Runtime:** Node.js
- **LLM:** Any provider (for parsing natural language into invoice items)
- **PDF:** Puppeteer or PDFKit (branded PDF generation)
- **Channels:** Baileys (WhatsApp), Telegraf (Telegram), Express (Web)
- **Database:** SQLite (invoices, customers, payments)
- **Payments:** MTN MoMo / Airtel Money (optional)

## Configuration
```bash
git clone https://github.com/AiStudioUg/invoice-receipt-generator.git
cd invoice-receipt-generator
cp .env.example .env
nano config/business.yaml
npm install && npm start
```

### config/business.yaml
```yaml
business:
  name: "TechServe Solutions Ltd"
  tagline: "IT Solutions for East Africa"
  address: "Plot 45, Buganda Road, Kampala"
  phone: "+256700000000"
  email: "info@techserve.ug"
  tin: "1234567890"  # Tax Identification Number
  logo: "./branding/logo.png"

branding:
  primary_color: "#1a56db"
  accent_color: "#f59e0b"
  font: "Inter"

invoicing:
  currency: "UGX"
  tax_rate: 18  # VAT percentage (0 for non-VAT registered)
  prefix: "INV"
  next_number: 1001
  payment_terms: 30  # days
  bank_details:
    bank: "Stanbic Bank Uganda"
    account: "9030012345678"
    branch: "Kampala Main"
  mobile_money:
    enabled: true
    mtn: "0770000000"
    airtel: "0750000000"

documents:
  invoice: true
  receipt: true
  quotation: true
  proforma: true
  delivery_note: true
  credit_note: true

reminders:
  enabled: true
  schedule:
    - days_before_due: 3
      message: "Friendly reminder: Invoice {number} for UGX {amount} is due in 3 days."
    - days_after_due: 1
      message: "Invoice {number} for UGX {amount} was due yesterday. Please arrange payment."
    - days_after_due: 7
      message: "Invoice {number} for UGX {amount} is now 7 days overdue."

llm:
  provider: "openai"
  model: "gpt-4o-mini"
  api_key: "${OPENAI_API_KEY}"
```

## Conversation Examples

### Creating an Invoice
```
User: Invoice for Mukasa Enterprises: 5 hours web development at 200k per hour, and domain registration 150k
Agent: 📄 Invoice #INV-1001 created!
       
       To: Mukasa Enterprises
       
       1. Web Development (5 hrs)    UGX 1,000,000
       2. Domain Registration         UGX   150,000
       ─────────────────────────────────────────
       Subtotal:                      UGX 1,150,000
       VAT (18%):                     UGX   207,000
       Total:                         UGX 1,357,000
       
       Due: April 17, 2026 (30 days)
       
       📎 [Download PDF]
       
       Shall I send this to the client?
```

### Quick Receipt
```
User: Receipt: Kato paid 500k for laptop repair
Agent: 🧾 Receipt #RCT-0045 generated!
       
       Received from: Kato
       For: Laptop Repair
       Amount: UGX 500,000
       Payment: Cash
       Date: March 18, 2026
       
       📎 [Download PDF]
```

### Quotation
```
User: Quote for 10 CCTV cameras installation at Mega Supermarket, cameras 150k each, installation 500k, cabling 300k
Agent: 📋 Quotation #QUO-0023 ready!
       
       To: Mega Supermarket
       
       1. CCTV Cameras x10          UGX 1,500,000
       2. Installation               UGX   500,000
       3. Cabling & Accessories      UGX   300,000
       ─────────────────────────────────────────
       Subtotal:                     UGX 2,300,000
       VAT (18%):                    UGX   414,000
       Total:                        UGX 2,714,000
       
       Valid for: 30 days
       
       📎 [Download PDF]
       Convert to invoice when approved?
```

## Browser Extension
- Quick invoice form — fill and generate
- Invoice dashboard (all invoices, payment status)
- Customer directory
- Revenue charts and reports
- Send invoices via email from browser

## File Structure
```
invoice-receipt-generator/
├── README.md
├── LICENSE
├── .env.example
├── package.json
├── config/
│   ├── business.yaml.example
│   └── branding/
│       └── logo.png.example
├── templates/
│   ├── invoice.hbs
│   ├── receipt.hbs
│   ├── quotation.hbs
│   ├── proforma.hbs
│   ├── delivery-note.hbs
│   └── credit-note.hbs
├── src/
│   ├── index.js
│   ├── agent/
│   │   ├── core.js
│   │   ├── parser.js          # Parse natural language → line items
│   │   └── customers.js       # Customer database
│   ├── documents/
│   │   ├── invoice.js
│   │   ├── receipt.js
│   │   ├── quotation.js
│   │   ├── renderer.js        # PDF generation
│   │   └── numbering.js       # Sequential numbering
│   ├── payments/
│   │   ├── tracker.js         # Payment status
│   │   ├── reminders.js       # Auto-reminders
│   │   └── mobile-money.js    # MTN/Airtel integration
│   ├── channels/
│   │   ├── whatsapp.js
│   │   ├── telegram.js
│   │   └── web.js
│   ├── db/
│   │   └── sqlite.js
│   └── utils/
├── extension/
├── docs/
│   ├── setup.md
│   ├── branding.md
│   ├── document-types.md
│   ├── payment-tracking.md
│   └── mobile-money.md
└── tests/
```

## Success Metrics
- Invoice generation in < 30 seconds
- Professional output that matches paid software quality
- 40% reduction in late payments (via reminders)
- Setup time < 15 minutes

## Target Users
- Freelancers and consultants
- IT service providers
- Construction contractors
- Auto mechanics and service shops
- Any business that bills clients
