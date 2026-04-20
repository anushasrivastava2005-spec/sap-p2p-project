# 📋 Project Overview — SAP Procure-to-Pay (P2P)

---

## 👤 Student Details

| Field | Details |
| --- | --- |
| **Name** | Anusha Srivastava |
| **Roll Number** | 23052784 |
| **Programme** | B.Tech |
| **Specialization** | Computer Science and Engineering (CSE) |
| **Course** | SAP Data Analytics Engineering |
| **University** | Kalinga Institute of Industrial Technology (KIIT) |

---

## 🏢 Business Context

**Company Name:** TechNova Industries Pvt. Ltd.
**Industry:** Electronics Manufacturing
**Size:** Mid-sized (fictional company used for academic purposes)
**Headquarters:** Bangalore, India (fictional)

TechNova Industries manufactures printed circuit boards (PCBs) and electronic assemblies for the consumer electronics market. The company sources raw materials — such as IC chips, resistors, capacitors, and connectors — from a network of domestic and international vendors.

Before this SAP implementation, TechNova's procurement team was managing all purchasing activities manually using spreadsheets and email. The objective of this project is to demonstrate how SAP's Procure-to-Pay cycle would be implemented for TechNova to streamline their operations.

---

## 🎯 Project Scope

This project covers the **complete end-to-end Procure-to-Pay process** within SAP MM (Materials Management) and SAP FI (Financial Accounting). The scope includes:

✅ **In Scope:**
- Purchase Requisition (PR) creation and approval
- Request for Quotation (RFQ) to multiple vendors
- Vendor quotation comparison and selection
- Purchase Order (PO) creation and release
- Goods Receipt (GR) posting
- Logistics Invoice Verification (LIV)
- Automatic Vendor Payment via F110

❌ **Out of Scope:**
- SAP HR / Payroll integration
- Customer-facing processes (Order-to-Cash)
- Physical warehouse management (SAP WM/EWM)
- Real vendor or bank system connections

---

## 🗂️ Project Structure

```
sap-p2p-project/
│
├── README.md                          ← Project summary and quick reference
│
├── docs/
│   ├── project_overview.md            ← THIS FILE — Business context and scope
│   └── p2p_process.md                 ← Detailed step-by-step process guide
│
├── screenshots/
│   ├── SCREENSHOT_GUIDE.md            ← Screenshot naming convention and checklist
│   ├── 01_ME51N_PR_creation.png
│   ├── 02_ME41_RFQ_creation.png
│   ├── 03_ME49_vendor_comparison.png
│   ├── 04_ME21N_PO_creation.png
│   ├── 05_MIGO_goods_receipt.png
│   ├── 06_MIRO_invoice_verification.png
│   ├── 07_F110_payment_run.png
│   └── 08_document_flow.png
│
└── report/
    └── final_report.md                ← Full academic report (submitted for evaluation)
```

---

## 🔄 High-Level Process Flow

```
BUSINESS NEED IDENTIFIED
         ↓
[Step 1] Purchase Requisition (PR)
         Internal request created by department
         T-Code: ME51N
         ↓
[Step 2] Request for Quotation (RFQ)
         Sent to shortlisted vendors for pricing
         T-Code: ME41
         ↓
[Step 3] Vendor Comparison
         Quotes evaluated, best vendor selected
         T-Code: ME49
         ↓
[Step 4] Purchase Order (PO)
         Formal order raised with selected vendor
         T-Code: ME21N
         ↓
[Step 5] Goods Receipt (GR)
         Delivery confirmed, inventory updated
         T-Code: MIGO
         ↓
[Step 6] Invoice Verification
         Vendor invoice matched via 3-way match
         T-Code: MIRO
         ↓
[Step 7] Vendor Payment
         Automatic payment processed and posted
         T-Code: F110
         ↓
PROCESS COMPLETE ✅
```

---

## 🧑‍💼 Key Stakeholders (Fictional)

| Role | Name | Responsibility in P2P |
| --- | --- | --- |
| Purchase Manager | Rajesh Kumar | Approves PRs and releases POs |
| Procurement Officer | Priya Sharma | Creates RFQs and manages vendor communication |
| Warehouse Manager | Anil Mehta | Posts Goods Receipts in MIGO |
| Finance Controller | Sneha Iyer | Verifies invoices and runs payment in F110 |
| Vendor (Selected) | Alpha Electronics Pvt. Ltd. | Supplies IC Chips as per PO |

---

## 💡 Key SAP Concepts Used

| Concept | Explanation |
| --- | --- |
| **Vendor Master** | Central record of all vendor information (bank details, address, payment terms) |
| **Material Master** | Record holding all data about a material (price, unit, storage info) |
| **Plant** | Operational unit in SAP where goods are received and stored |
| **Storage Location** | Physical location within a plant where materials are stored |
| **Document Flow** | SAP feature that links all related documents (PR → PO → GR → Invoice → Payment) |
| **3-Way Match** | Validation that PO, GR, and Invoice quantities/values match before payment |
| **GR/IR Account** | Goods Receipt / Invoice Receipt clearing account used to reconcile MM and FI |
| **Movement Type 101** | SAP code for posting a Goods Receipt against a Purchase Order in MIGO |

---

## 📅 Project Timeline

| Phase | Activity | Status |
| --- | --- | --- |
| Week 1 | Study P2P process theory, SAP module overview | ✅ Completed |
| Week 2 | Configure vendor master, material master in SAP | ✅ Completed |
| Week 3 | Execute Steps 1–4 (PR, RFQ, Comparison, PO) | ✅ Completed |
| Week 4 | Execute Steps 5–7 (GR, Invoice, Payment) | ✅ Completed |
| Week 5 | Document flow verification, screenshot capture | ✅ Completed |
| Week 6 | Write final report, organize repository | ✅ Completed |

---

## 🏫 Academic Disclaimer

This project has been created purely for academic purposes as part of the **SAP Data Analytics Engineering** course at **Kalinga Institute of Industrial Technology (KIIT)**. All company names, vendor names, financial figures, and employee names used in this project are entirely fictional. No real SAP production system or real financial data has been used.

---

*Prepared by: **Anusha Srivastava** | Roll No: 23052784 | B.Tech CSE | KIIT University | 2025–26*
