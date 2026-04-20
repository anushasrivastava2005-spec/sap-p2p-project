# 📄 SAP Procure-to-Pay (P2P) — Final Academic Report

---

## 🧾 Student Information

| Field | Details |
| --- | --- |
| **Name** | Anusha Srivastava |
| **Roll Number** | 23052784 |
| **Programme** | B.Tech |
| **Specialization** | Computer Science and Engineering (CSE) |
| **Course** | SAP Data Analytics Engineering |
| **University** | Kalinga Institute of Industrial Technology (KIIT) |
| **Academic Year** | 2025–26 |

---

## 1. 📌 Introduction

### 1.1 Background

Enterprise Resource Planning (ERP) systems are the backbone of modern business operations. Among all ERP providers, SAP SE stands as the global leader, powering procurement, finance, logistics, and human resources for thousands of organizations worldwide. One of the most critical end-to-end workflows in SAP is the **Procure-to-Pay (P2P)** cycle — a process that spans from the moment a business identifies a need for goods or services all the way through to the final payment to the vendor.

This report documents a complete, step-by-step implementation of the SAP P2P cycle using the SAP Materials Management (MM) and Financial Accounting (FI) modules. The work has been carried out as part of the **SAP Data Analytics Engineering** course at **Kalinga Institute of Industrial Technology (KIIT)**.

### 1.2 Project Context

For the purposes of this project, a fictional mid-sized electronics manufacturing company — **TechNova Industries Pvt. Ltd.** — has been used as the business case. All vendor names, material descriptions, and financial figures referenced throughout this report are entirely fictional and used solely for academic demonstration.

---

## 2. 🧩 Problem Statement

TechNova Industries Pvt. Ltd. was relying on a combination of spreadsheets, email chains, and manual approvals to manage its procurement activities. This approach resulted in the following operational challenges:

- **Lack of real-time visibility:** The procurement team had no live view of open purchase orders, delivery status, or pending approvals.
- **Duplicate payments:** Without automated 3-way matching, the finance team occasionally processed the same vendor invoice more than once.
- **Approval bottlenecks:** Purchase requisitions were routed through email, causing delays when approvers were unavailable.
- **No centralized vendor master:** Vendor information was scattered across multiple spreadsheets, making comparison and selection error-prone.
- **Audit gaps:** There was no system-generated document trail connecting a purchase request all the way to its final payment.

**Solution Proposed:** Implement SAP MM's Procure-to-Pay cycle to automate and digitize the entire purchasing workflow, eliminate manual errors, and generate a complete document flow for audit and compliance purposes.

---

## 3. 🎯 Objectives

The following objectives were defined for this project:

1. Study and understand the theoretical framework of the SAP P2P cycle.
2. Configure and execute each of the seven P2P steps using the correct SAP Transaction Codes (T-Codes).
3. Demonstrate full document flow linkage — from Purchase Requisition (PR) to Vendor Payment.
4. Show how SAP MM and SAP FI modules are integrated within the P2P process.
5. Analyze the role of 3-way matching in preventing financial discrepancies.
6. Document all steps with supporting screenshots and process explanations.

---

## 4. 🔧 SAP Modules & Tools Used

| Module | Full Name | Purpose in P2P |
| --- | --- | --- |
| **MM** | Materials Management | Manages procurement, vendor master, goods receipt, inventory |
| **FI** | Financial Accounting | Handles invoice verification, accounts payable, and vendor payment |

**SAP Environment:** SAP ECC 6.0 / SAP S/4HANA (sandbox / training system)

**Key T-Codes Used:**

| T-Code | Transaction Name | Step |
| --- | --- | --- |
| ME51N | Create Purchase Requisition | Step 1 |
| ME41 | Create Request for Quotation | Step 2 |
| ME49 | Price Comparison / Quotation Comparison | Step 3 |
| ME21N | Create Purchase Order | Step 4 |
| MIGO | Goods Receipt | Step 5 |
| MIRO | Invoice Verification (Logistics Invoice Verification) | Step 6 |
| F110 | Automatic Payment Run | Step 7 |

---

## 5. 🔄 Process Implementation

### Step 1 — Purchase Requisition (PR) | T-Code: ME51N

A Purchase Requisition is an **internal document** used by a department to formally notify the procurement team that goods or services are required. It is not sent to any vendor; it is purely an internal trigger.

**What was done:**
- Opened T-Code `ME51N` in SAP
- Entered the material number, required quantity, delivery date, and the requesting plant/storage location
- Saved the PR — SAP auto-generated a unique **PR Number**

**Key fields filled:**
- Material: Electronic Components (IC Chips)
- Quantity: 500 units
- Delivery Date: As per project timeline
- Plant: TechNova Industries – Plant 1001

**Outcome:** A Purchase Requisition document was created and internally released for further processing.

---

### Step 2 — Request for Quotation (RFQ) | T-Code: ME41

Once the PR was approved, a **Request for Quotation (RFQ)** was created and sent to multiple vendors to collect pricing and delivery terms.

**What was done:**
- Used T-Code `ME41` to create RFQs referencing the PR
- Assigned three vendors from the Vendor Master to the RFQ
- Set submission deadline for quotations

**Vendors invited:**
| Vendor Code | Vendor Name |
| --- | --- |
| V1001 | Alpha Electronics Pvt. Ltd. |
| V1002 | Bharat Components Ltd. |
| V1003 | NovaTech Supplies |

**Outcome:** RFQs dispatched to three vendors via SAP's output management (print/email simulation).

---

### Step 3 — Vendor Comparison | T-Code: ME49

Vendor quotations were entered into SAP and compared using the **Price Comparison List**.

**What was done:**
- Entered each vendor's quoted price using `ME47` (Maintain Quotation)
- Ran `ME49` to generate a comparison sheet ranking vendors by price and delivery terms

**Result:**

| Vendor | Unit Price (INR) | Delivery Time | Recommended |
| --- | --- | --- | --- |
| Alpha Electronics | ₹ 450 | 7 days | ✅ Selected |
| Bharat Components | ₹ 480 | 10 days | ❌ |
| NovaTech Supplies | ₹ 510 | 5 days | ❌ |

**Outcome:** Alpha Electronics Pvt. Ltd. was selected based on best price. The other quotes were marked as **rejected** in SAP.

---

### Step 4 — Purchase Order (PO) | T-Code: ME21N

A **Purchase Order** is the formal, legally binding document sent to the selected vendor confirming the order details.

**What was done:**
- Used T-Code `ME21N` to create a PO referencing the PR and the accepted quotation
- Entered line items, pricing conditions, payment terms, and delivery address
- Released/approved the PO within SAP

**PO Details:**
- Vendor: Alpha Electronics Pvt. Ltd. (V1001)
- Material: IC Chips
- Quantity: 500 units @ ₹450 each
- Total PO Value: ₹ 2,25,000
- Payment Terms: Net 30 days

**Outcome:** PO document created and dispatched to vendor. SAP auto-generated a **PO Number** for tracking.

---

### Step 5 — Goods Receipt (GR) | T-Code: MIGO

When the vendor delivers the ordered goods, the warehouse/stores team records the receipt in SAP using a **Goods Receipt (GR)**.

**What was done:**
- Used T-Code `MIGO` with movement type **101** (GR for PO)
- Referenced the PO number
- Verified delivered quantity against ordered quantity
- Posted the GR — stock and accounting entries updated automatically

**GR Details:**
- Delivered Quantity: 500 units (full delivery)
- Storage Location: SL01 – Main Warehouse
- GR Slip Number: Auto-generated by SAP
- Accounting Impact: Inventory account debited, GR/IR clearing account credited

**Outcome:** Goods receipt posted successfully. Inventory updated in real time.

---

### Step 6 — Invoice Verification | T-Code: MIRO

The vendor sends an invoice after delivery. SAP performs **3-way matching** to validate the invoice against the PO and GR before any payment is approved.

**What was done:**
- Used T-Code `MIRO` to post the vendor invoice
- Entered vendor invoice number, date, and amount
- SAP automatically compared: PO amount vs. GR amount vs. Invoice amount

**3-Way Match Result:**

| Document | Amount (INR) |
| --- | --- |
| Purchase Order | ₹ 2,25,000 |
| Goods Receipt | ₹ 2,25,000 |
| Vendor Invoice | ₹ 2,25,000 |
| **Match Status** | ✅ **Matched** |

**Outcome:** Invoice posted successfully. A **Financial Accounting document** was auto-generated, creating a liability (accounts payable) entry.

---

### Step 7 — Vendor Payment | T-Code: F110

The final step is releasing the payment to the vendor through SAP's **Automatic Payment Program**.

**What was done:**
- Configured payment run parameters in T-Code `F110`
- Set payment date, company code, and vendor account
- Executed the payment proposal
- Released the payment run

**Payment Details:**
- Vendor: Alpha Electronics Pvt. Ltd.
- Payment Amount: ₹ 2,25,000
- Payment Method: Bank Transfer (NEFT)
- Payment Date: As per Net 30 terms

**Outcome:** Payment processed and posted. Vendor account cleared. The full P2P cycle was completed.

---

## 6. 📊 Document Flow Summary

The complete document flow chain generated in SAP:

```
Purchase Requisition (ME51N)
        ↓
Request for Quotation (ME41)
        ↓
Vendor Quotation Comparison (ME49)
        ↓
Purchase Order (ME21N)
        ↓
Goods Receipt (MIGO)
        ↓
Invoice Verification (MIRO)
        ↓
Vendor Payment (F110)
```

All documents are linked in SAP and can be traced end-to-end using the **Document Flow** view in the Purchase Order.

---

## 7. 🔗 MM–FI Integration

A key strength of SAP ERP is seamless integration between modules. In this P2P cycle:

| Event | MM Impact | FI Impact |
| --- | --- | --- |
| Goods Receipt posted | Stock quantity increases | GR/IR account credited, Inventory debited |
| Invoice verified | PO history updated | Vendor liability created in AP |
| Payment released | — | Vendor account cleared, Bank account debited |

This integration ensures that procurement and finance data are always in sync — there is no need for manual journal entries or reconciliation.

---

## 8. 📚 Learning Outcomes

Through this project, I was able to achieve the following:

1. **Understood the full P2P lifecycle** from purchase requisition to vendor payment in an ERP context.
2. **Gained hands-on experience** with SAP MM and FI T-Codes (ME51N, ME41, ME49, ME21N, MIGO, MIRO, F110).
3. **Learned the significance of 3-way matching** as a financial control mechanism to prevent duplicate or incorrect payments.
4. **Understood MM–FI module integration** and how posting a GR or invoice automatically generates accounting documents.
5. **Appreciated the audit trail** that SAP creates through linked document flow — crucial for compliance and transparency.
6. **Connected ERP theory to practice** by simulating a real-world procurement scenario for a fictional company.

---

## 9. 🚀 Recommendations & Future Scope

Based on the project experience, the following enhancements are recommended for a more advanced implementation:

- **SAP SRM (Supplier Relationship Management):** Enable a vendor self-service portal for submitting quotations and invoices directly into SAP.
- **SAP Fiori Apps:** Replace traditional SAP GUI screens with modern, mobile-friendly Fiori apps for approval workflows.
- **Workflow Automation:** Configure SAP Business Workflow to auto-route PRs and POs to the right approvers based on value thresholds.
- **SAP Analytics Cloud (SAC):** Build dashboards for procurement KPIs — PO cycle time, vendor on-time delivery rate, spend by category.
- **EDI Integration:** Implement Electronic Data Interchange (EDI) for automated PO transmission and invoice receipt from key vendors.
- **S/4HANA Migration:** Transition from SAP ECC to SAP S/4HANA to leverage real-time analytics and the Universal Journal in FI.

---

## 10. 🏁 Conclusion

This project successfully demonstrated the complete Procure-to-Pay cycle in SAP, covering all seven key steps from Purchase Requisition to Vendor Payment. The implementation used a realistic business scenario (TechNova Industries Pvt. Ltd.) and applied correct SAP T-Codes at each stage.

The project highlighted how SAP ERP digitizes and automates what would otherwise be a fragmented, error-prone manual process. The 3-way match mechanism, automatic accounting postings, and end-to-end document flow are key features that make SAP the industry standard for enterprise procurement management.

This project has significantly strengthened my understanding of SAP MM, SAP FI, and the integration between them — skills that are directly applicable in roles such as SAP Functional Consultant, Business Analyst, or ERP Data Analyst.

---

## 11. 📖 References

1. SAP Help Portal — Materials Management (MM) Documentation: https://help.sap.com
2. SAP Learning Hub — Procure-to-Pay Process Overview
3. Taulia, "What is Procure-to-Pay?" — Industry Reference
4. KIIT University — SAP Data Analytics Engineering Course Material (2025–26)
5. SAP Press — *Configuring Materials Management in SAP ERP* (Reference Text)

---

*Report submitted by: **Anusha Srivastava** | Roll No: 23052784 | B.Tech CSE | KIIT University | 2025–26*
