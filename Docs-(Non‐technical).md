# SRID (Shared Root Identifier)

Welcome! This guide is for product managers, business leads, and anyone who wants to understand **SRID** (Shared Root Identifier) without diving into code.

---

## 🧠 What is SRID?
**SRID** is a system that helps create **unique, trackable IDs** for users, wallets, and transactions in a financial platform. Think of it as a digital fingerprint that links everything a customer does — sending money, opening a wallet, or making payments.

---

## 🔗 Why It Matters
In any fintech or remittance app, it's important to:
- Know **which user** made a transaction
- Trace **all actions** related to a user
- Make audits and support much easier

SRID makes this easy by linking every action to a **common root ID**.

---

## 🧱 How It Works (Simple Terms)
When a new user joins the platform:
1. SRID creates a **shared ID** (e.g. `KE250327-A7K2Z9`)
2. This shared ID is used to generate:
   - A **User ID** → e.g. `USR-KE250327-A7K2Z9`
   - A **Wallet ID** → e.g. `WLT-KE250327-A7K2Z9`
   - A **Transaction ID** → e.g. `TXN-KE250327-A7K2Z9-001`

All of these are connected through the same root — so no matter what the user does, you can always track back to them.

---

## 🌍 What Do the Codes Mean?
Example ID: `KE250327-A7K2Z9`

- `KE` = Country (Kenya)
- `250327` = Date (March 27, 2025)
- `A7K2Z9` = Unique code for that user

Add prefixes like:
- `USR-` for users
- `WLT-` for wallets
- `TXN-` for transactions

---

## 📈 Benefits for Business
- **Traceability**: Every action is linkable to one person
- **Auditing**: Easy to find patterns, track behavior, and investigate fraud
- **Support**: Customer care can quickly find all related actions from one ID
- **Scaling**: As your app grows, the IDs remain consistent and conflict-free

---

## 🛠 Use Case Examples
| Use Case                     | What SRID Helps With                             |
|-----------------------------|--------------------------------------------------|
| Sending money               | Trace sender & receiver history                  |
| Digital wallets             | Link wallet activity back to the user            |
| Customer support            | Find all transactions for a specific customer    |
| Regulatory audits           | Prove transaction origins and customer linkage   |

---

## 👩‍💼 Final Thoughts
You don’t need to know how to code to understand SRID.
Just remember:
> SRID connects the dots between **who**, **what**, and **when** — automatically.

It’s the invisible thread that ties together your platform’s activity.

For technical setup and integration, your engineering team can refer to the [Developer README](./README.md).

---

🔗 Built with care for modern fintech platforms.
