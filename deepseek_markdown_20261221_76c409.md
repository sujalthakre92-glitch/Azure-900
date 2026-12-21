<div align="center">

# ☁️ Explore the Azure Resource Hierarchy

### AZ-900 · Microsoft Azure Fundamentals · Practical 02

**Management Groups · Subscriptions · Resource Groups · Azure Resources**

![Azure](https://img.shields.io/badge/Platform-Microsoft%20Azure-0078D4?logo=microsoftazure&logoColor=white)
![AZ-900](https://img.shields.io/badge/Certification-AZ--900-2563EB)
![Practical](https://img.shields.io/badge/Practical-02-16A34A)
![Status](https://img.shields.io/badge/Submission-Ready-orange)

</div>

---

## 👨‍🎓 Student Details

| Detail | Information |
|:--|:--|
| **Student Name** | **Sujal Thakre** |
| **Roll Number** | `RU-26-03393` |
| **University** | Rungta International Skills University |
| **Programme** | B.Tech CSE (AI/ML) with Microsoft |
| **Semester** | I |
| **Subject** | Microsoft Azure Fundamentals (AZ-900) |
| **Practical Number** | **02** |
| **Practical Topic** | **Explore the Azure Resource Hierarchy** |
| **Syllabus Link** | Unit 2 |
| **Last Date of Submission** | **22 December 2026** |
| **Submission Mode** | One PDF with description, detailed steps and screenshots; upload report in GitHub |

> [!IMPORTANT]
> This practical is an **exploration exercise**. Viewing existing management groups, subscriptions, resource groups and resources is sufficient. Do not create paid resources or modify/delete existing resources just to complete the report. What appears in the portal depends on your account permissions.

> [!NOTE]
> **Screenshot handling:** Local screenshot placeholders have been removed from this Markdown file so that no broken images appear. The final PDF must still include your own Azure portal screenshots as required by the assignment. A screenshot-evidence table is provided later in this document.

---

## 📑 Table of Contents

1. [Aim](#-aim)
2. [Learning Objectives](#-learning-objectives)
3. [Prerequisites and Scope](#-prerequisites-and-scope)
4. [Theory: Azure Resource Hierarchy](#-theory-azure-resource-hierarchy)
5. [Main Components Explained](#-main-components-explained)
6. [Governance, Inheritance and ARM](#-governance-inheritance-and-arm)
7. [My Custom Resource Hierarchy Diagram](#-my-custom-resource-hierarchy-diagram)
8. [Practical: Explore the Hierarchy in Azure Portal](#-practical-explore-the-hierarchy-in-azure-portal)
9. [Practical Observations](#-practical-observations)
10. [Screenshot Evidence to Capture for PDF](#-screenshot-evidence-to-capture-for-pdf)
11. [Important Points and Exam Traps](#-important-points-and-exam-traps)
12. [Learning Outcomes](#-learning-outcomes)
13. [Conclusion](#-conclusion)
14. [References](#-references)
15. [Submission Checklist](#-submission-checklist)

---

## 🎯 Aim

To explore and understand the **Azure resource hierarchy**, including **Management Groups, Subscriptions, Resource Groups and Resources**, and to learn how Azure uses these levels to organize cloud infrastructure, manage access and apply governance.

---

## 📌 Learning Objectives

By completing this practical, I aim to:

- Understand the purpose of each level in the Azure resource hierarchy.
- Identify how management groups, subscriptions, resource groups and resources are related.
- Explore these management scopes in the Azure portal.
- Understand how **Azure Policy** and **Role-Based Access Control (RBAC)** can be applied at different scopes.
- Learn the role of **Azure Resource Manager (ARM)** in managing Azure resources.
- Prepare a clear, evidence-based report with screenshots and observations.

---

## 🧭 Prerequisites and Scope

### Requirements

- A Microsoft Azure account.
- Access to the [Azure portal](https://portal.azure.com/).
- Permission to view the relevant management groups, subscriptions and resource groups.

### Scope

This practical covers:

- Management Groups
- Subscriptions
- Resource Groups
- Azure Resources
- Resource hierarchy and inheritance
- Azure Policy and RBAC at different scopes
- Azure Resource Manager as the management layer

This practical **does not** require creating, modifying or deleting Azure resources.

---

## 🏗️ Theory: Azure Resource Hierarchy

Azure organizes resources into a strict hierarchy. Settings applied at a higher scope can be inherited by supported child scopes.

```mermaid
flowchart TD
    A["Microsoft Entra ID Tenant"] --> B["Root Management Group"]
    B --> C["Management Groups<br/>(can be nested)"]
    C --> D["Subscriptions"]
    D --> E["Resource Groups"]
    E --> F["Resources<br/>(VM, Storage, Database, VNet, etc.)"]

    style A fill:#e8f2ff,stroke:#2563eb,color:#172554
    style B fill:#dbeafe,stroke:#2563eb,color:#172554
    style C fill:#e0e7ff,stroke:#4f46e5,color:#1e1b4b
    style D fill:#dcfce7,stroke:#16a34a,color:#14532d
    style E fill:#fef3c7,stroke:#d97706,color:#78350f
    style F fill:#fce7f3,stroke:#db2777,color:#831843