# 🛒 Amazon E-Commerce Platform — UML Design

A **UML system design project** modelling the core architecture of the Amazon e-commerce platform. The project analyses Amazon's key user flows — account signup and product ordering — and models them through class diagrams and sequence diagrams using Visual Paradigm. Includes user stories, use case descriptions, and Amazon platform screenshots for reference.

---

## 📋 Project Overview

Amazon is the world's largest online retailer, processing millions of orders daily. This project reverse-engineers and models the underlying software design of Amazon's core customer-facing system — focusing on the object relationships and interaction flows that power user registration and product purchasing.

---

## 📖 User Stories

| Story | Description |
|-------|-------------|
| **Signup** | As an online buyer, I want to sign up to an Amazon account so that I can order products |
| **Order Product** | As an online buyer, I want to order kitchen groceries so that I can cook food for the evening |

---

## 🏗️ System Design

### Class Diagram
Seven core classes modelling Amazon's e-commerce data layer:

| Class | Description |
|-------|-------------|
| `Customer` | Registered user with account credentials and order history |
| `Account` | Manages customer authentication, profile, and session |
| `Product` | Item listed for sale — name, price, stock, category |
| `Category` | Product classification hierarchy |
| `ShoppingCart` | Temporary container for selected items before checkout |
| `Order` | Confirmed purchase — links customer, products, payment, and delivery |
| `Payment` | Payment processing — method, amount, and transaction status |

### Sequence Diagrams

| Diagram | File | Description |
|---------|------|-------------|
| **Signup Flow** | `sequence-signup.svg` | Customer registration: enter details → validate → create account → confirm |
| **Order Product Flow** | `sequence-order-product.svg` | Browse → add to cart → checkout → payment → order confirmation |

---

## 📁 Project Structure

```
amazon-ecommerce-uml/
├── README.md
├── .gitignore
└── docs/
    ├── diagrams/
    │   ├── class-diagram.svg           # Class diagram (open in browser)
    │   ├── sequence-signup.svg         # Sequence: account signup (open in browser)
    │   ├── sequence-order-product.svg  # Sequence: order product (open in browser)
    │   └── amazon-uml.vpp             # Visual Paradigm source file
    └── screenshots/
        ├── screenshot-01.png           # Amazon platform reference screenshot
        ├── screenshot-02.png           # Amazon platform reference screenshot
        ├── screenshot-03.png           # Amazon platform reference screenshot
        └── screenshot-04.png           # Amazon platform reference screenshot
```

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| [Visual Paradigm](https://www.visual-paradigm.com/) | UML diagram design |
| UML 2.x | Industry-standard modelling language |
| SVG | Exported diagrams — viewable in any browser |

---

## 🚀 How to View

- **SVG diagrams** — open directly in any web browser, no software needed
- **VPP source** — open `amazon-uml.vpp` in [Visual Paradigm](https://www.visual-paradigm.com/) (free Community Edition)

---

## 💡 Key Design Notes

- `ShoppingCart` acts as a bridge between browsing and ordering — it holds a temporary snapshot of selected items
- `Order` is immutable once confirmed — it stores a copy of product data at time of purchase
- `Account` is separated from `Customer` to support multiple accounts per household
- `Category` supports hierarchical nesting for Amazon's deep product taxonomy
- `Payment` is decoupled from `Order` to allow for partial payments and refund processing

---

## 👤 Author

**Hashir Tariq** — Software Engineering / System Design  
*Created: March 2022*

---

## 📄 License

MIT License — Open for educational and portfolio reference.
