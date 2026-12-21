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
```

> **Hierarchy to remember:**  
> **Root Management Group → Management Groups → Subscriptions → Resource Groups → Resources**

### Quick Overview

| Level | Main Purpose | What It Contains |
|---|---|---|
| **Management Group** | Organizes subscriptions and supports governance across them | Child management groups and subscriptions |
| **Subscription** | Provides a billing and resource-management boundary | Resource groups and subscription-scoped resources |
| **Resource Group** | Groups related resources for management and lifecycle purposes | Azure resources |
| **Resource** | An individual Azure service or instance | VM, storage account, database, VNet, etc. |

---

## 🧩 Main Components Explained

### 1. Management Groups

A **Management Group** is a container that helps an organization manage multiple Azure subscriptions together.

**Key points:**

- A management group can contain multiple subscriptions.
- Management groups can be nested under other management groups.
- The tenant has a top-level **Root Management Group**.
- Supported Azure Policy and RBAC assignments at this scope can flow down to child scopes.
- They are useful for large organizations with departments, environments or business units.

**Example:**  
A university could create a `Production` management group and place several production subscriptions beneath it. An administrator could assign a policy at the management-group level to restrict deployments to approved Azure regions across those subscriptions.

### 2. Subscriptions

An Azure **Subscription** is a logical boundary used to provision and manage Azure resources. It is also a billing, cost-tracking and quota boundary.

**Key points:**

- A subscription is associated with a Microsoft Entra tenant.
- Resource groups are created within a subscription.
- A resource group cannot span multiple subscriptions.
- Organizations may use separate subscriptions for development, testing, production or different departments.
- Subscription-level quotas and limits may apply.

**Example:**  
An organization may maintain separate `Development` and `Production` subscriptions. This helps separate costs, permissions and resource limits between the two environments.

### 3. Resource Groups

A **Resource Group** is a logical container used to organize related Azure resources that are managed together.

**Key points:**

- Every resource belongs to exactly **one** resource group.
- A resource group belongs to one subscription.
- Resources inside a resource group can be deployed in different Azure regions.
- A resource group’s location stores metadata about the group; it does not force every contained resource to use that same region.
- RBAC permissions can be assigned at resource-group scope.
- Deleting a resource group deletes the resources contained in it.
- Resource groups are primarily an organizational and lifecycle-management scope, not a separate pricing tier.

**Example:**  
A web application may use a resource group named `WebApp-Prod` containing a virtual machine, a storage account and a virtual network.

### 4. Resources

A **Resource** is an individual service or item created in Azure.

Examples:

- Virtual Machine
- Storage Account
- Virtual Network
- Azure SQL Database
- App Service
- Key Vault

Resources are the actual cloud services that an organization deploys and uses.

---

## 🔐 Governance, Inheritance and ARM

### Azure Policy

**Azure Policy** helps organizations enforce standards and assess compliance. For example, a policy can allow resources to be deployed only in approved Azure regions.

A policy assignment made at a management-group scope can apply to eligible child subscriptions, resource groups and resources.

### Role-Based Access Control (RBAC)

**Azure RBAC** controls who can access Azure resources and what actions they can perform.

For example, an administrator can assign a role at the subscription scope or resource-group scope. The assignment can be inherited by supported child resources.

### How Inheritance Works

```mermaid
flowchart TD
    A["Management Group<br/>Policy / RBAC assignment"] --> B["Subscription"]
    B --> C["Resource Group"]
    C --> D["Resource"]

    style A fill:#dbeafe,stroke:#2563eb,color:#172554
    style B fill:#dcfce7,stroke:#16a34a,color:#14532d
    style C fill:#fef3c7,stroke:#d97706,color:#78350f
    style D fill:#fce7f3,stroke:#db2777,color:#831843
```

> [!NOTE]
> Policy and RBAC assignments can inherit down the hierarchy. Not every Azure setting automatically inherits. For example, **tags are not automatically inherited** by child resources unless an appropriate policy is used.

### Azure Resource Manager (ARM)

**Azure Resource Manager (ARM)** is the deployment and management layer used by Azure. Requests made through the Azure portal, Azure CLI, Azure PowerShell or REST APIs are handled through Azure Resource Manager.

**Why ARM matters:**

- Provides a consistent management interface for Azure resources.
- Processes resource creation, updates and deletion requests.
- Enforces access checks and Azure Policy during applicable operations.
- Supports repeatable deployments using ARM templates.
- Works with Azure’s management scopes, including subscriptions and resource groups.

**Example:**  
Whether an administrator creates a virtual machine through the Azure portal or Azure CLI, the request is handled through the Azure Resource Manager interface.

---

## 🖼️ My Custom Resource Hierarchy Diagram

The diagram below represents my understanding of a sample Azure resource hierarchy using **Entra ID tenant → Root Management Group → child management groups → subscription → resource groups → resources**.

```mermaid
flowchart TD
    A["Microsoft Entra ID<br/>Tenant"] --> B["Root Management Group"]
    B --> C["HR<br/>Management Group"]
    B --> D["IT<br/>Management Group"]
    B --> E["DEV<br/>Management Group"]
    B --> F["QA<br/>Management Group"]

    C --> G["HR Subscription"]
    G --> H["Training<br/>Resource Group"]
    G --> I["Hiring<br/>Resource Group"]

    H --> J["Virtual Machine"]
    H --> K["Database"]
    I --> L["Virtual Machine"]
    I --> M["Database"]

    style A fill:#e8f2ff,stroke:#2563eb,color:#172554
    style B fill:#dbeafe,stroke:#2563eb,color:#172554
    style C fill:#e0e7ff,stroke:#4f46e5,color:#1e1b4b
    style D fill:#e0e7ff,stroke:#4f46e5,color:#1e1b4b
    style E fill:#e0e7ff,stroke:#4f46e5,color:#1e1b4b
    style F fill:#e0e7ff,stroke:#4f46e5,color:#1e1b4b
    style G fill:#dcfce7,stroke:#16a34a,color:#14532d
    style H fill:#fef3c7,stroke:#d97706,color:#78350f
    style I fill:#fef3c7,stroke:#d97706,color:#78350f
    style J fill:#fce7f3,stroke:#db2777,color:#831843
    style K fill:#fce7f3,stroke:#db2777,color:#831843
    style L fill:#fce7f3,stroke:#db2777,color:#831843
    style M fill:#fce7f3,stroke:#db2777,color:#831843
```

**What this diagram shows:**

- **Microsoft Entra ID tenant** is the identity boundary.
- The **Root Management Group** is the top management-group scope.
- Child management groups such as **HR, IT, DEV and QA** organize subscriptions and governance.
- The **HR subscription** is a billing and resource-management boundary.
- **Training** and **Hiring** are resource groups inside the subscription.
- **Virtual Machines and Databases** are resources inside those resource groups.

---

## 🧪 Practical: Explore the Hierarchy in Azure Portal

### Step 1 — Sign in to Azure Portal

1. Open a browser and visit [https://portal.azure.com/](https://portal.azure.com/).
2. Sign in using your Microsoft Azure account.
3. Wait for the Azure portal home page to load.

**What to observe:** The Azure portal home page is the standard landing page after sign-in. It provides search, favourites, recent resources and navigation to all Azure services.

**Screenshot to capture:** Azure portal home page after sign-in.

### Step 2 — Explore Management Groups

1. Use the portal search bar and search for **Management groups**.
2. Open the Management Groups service.
3. Review the hierarchy displayed.
4. Identify the root management group, if it is visible.
5. Check whether child management groups and subscriptions are listed.
6. Open a management group to inspect its details if your account has permission.

**What to observe:** Management groups organize subscriptions and provide a scope for governance and policy management.

**Screenshot to capture:** Management Groups blade showing the hierarchy or the visible management groups.

### Step 3 — Explore Subscriptions

1. Search for **Subscriptions** in the Azure portal.
2. Open the Subscriptions service.
3. Review the subscriptions visible to your account.
4. Select a subscription, if permitted.
5. Observe its name, status and other available properties.

**What to observe:** A subscription is a resource-management and billing boundary that contains resource groups.

**Screenshot to capture:** Subscriptions blade showing visible subscription names and status.

### Step 4 — Explore Resource Groups

1. Search for **Resource groups** in the portal.
2. Open the Resource Groups service.
3. Review the resource groups available in the selected subscription.
4. Select a resource group.
5. Observe its name, subscription, location and tags, if available.
6. Review the resources listed inside it.

**What to observe:** A resource group contains related Azure resources that can be managed together.

**Screenshot to capture:** Resource Groups list and one Resource Group overview blade.

### Step 5 — Explore Resources Inside a Resource Group

1. Open a resource group.
2. Review the list of resources inside it.
3. Select a resource, if permitted.
4. Observe its type, location and parent resource group.

**What to observe:** Resources are the individual Azure services that belong to exactly one resource group.

**Screenshot to capture:** Resource list inside a resource group.

### Step 6 — Review the Complete Hierarchy

1. Compare the management groups, subscriptions, resource groups and resources you explored.
2. Identify how each level is connected to the next.
3. Review how policy and access assignments can apply at different scopes.
4. Use the hierarchy diagram in this document to summarize the relationship.

**What to observe:** The complete hierarchy flows from tenant and root management group down to subscriptions, resource groups and individual resources. Policy and RBAC can be applied at higher scopes and inherited by supported child scopes.

**Screenshot to capture:** A final view or your own labelled hierarchy diagram.

> [!TIP]
> In the final PDF, place the custom hierarchy diagram near the beginning and the portal screenshots after the detailed steps. This makes the report easier for the examiner to follow.

---

## 📊 Practical Observations

Complete this table after exploring your own Azure account. Do not invent names or assume that a level is empty if you do not have permission to view it.

| Component | What I Checked | My Observation |
|---|---|---|
| Management Groups | Root and child management groups | _Add your observation after checking the portal_ |
| Subscriptions | Visible subscription details | _Add your observation after checking the portal_ |
| Resource Groups | Resource groups in a subscription | _Add your observation after checking the portal_ |
| Resources | Resources inside a resource group | _Add your observation after checking the portal_ |
| Governance | Policy and RBAC scope/inheritance | _Add your observation, if accessible_ |
| My Diagram | HR / IT / DEV / QA example hierarchy | _Explain how the diagram maps to the portal, if visible_ |

---

## 📸 Screenshot Evidence to Capture for PDF

| # | Screenshot to Capture | What It Proves | Suggested File Name |
|---|---|---|---|
| 1 | Azure Portal home page | Account and portal access | `01-azure-portal.png` |
| 2 | Management Groups blade | Management-group hierarchy | `02-management-groups.png` |
| 3 | Subscriptions blade | Subscription boundary | `03-subscriptions.png` |
| 4 | Resource Groups list | Resource-group organization | `04-resource-groups.png` |
| 5 | Resource Group overview | Resources inside a group | `05-resource-overview.png` |
| 6 | Resource list or final hierarchy view | Resource-level understanding | `06-resource-hierarchy.png` |

> [!WARNING]
> Do not submit placeholder images in the final PDF. Replace every screenshot with your own Azure portal screenshot before generating the PDF.

---

## ⚠️ Important Points and Exam Traps

| Point | Remember |
|---|---|
| Management groups | Sit above subscriptions and can be nested |
| Root management group | Top management-group scope in a tenant |
| Subscription | Billing and resource-management boundary |
| Resource group | Belongs to exactly one subscription |
| Resource | Belongs to exactly one resource group |
| Resource group deletion | Deletes contained resources |
| Resource group region | Stores metadata; contained resources can be in different regions |
| Policy and RBAC | Can inherit down to supported child scopes |
| Tags | Do not automatically inherit without an appropriate policy |
| ARM | Common management/deployment layer for Azure |

---

## ✅ Learning Outcomes

After completing this practical, I understood:

1. How Azure organizes resources through management groups, subscriptions, resource groups and resources.
2. The difference between billing boundaries and organizational containers.
3. How resource groups help manage related services through their lifecycle.
4. How Azure Policy and RBAC support centralized governance and access management.
5. The role of Azure Resource Manager in deploying and managing cloud resources.
6. How to represent an Azure hierarchy visually using a custom diagram.

---

## 📝 Conclusion

In this practical, I explored the Azure resource hierarchy and studied the roles of **Management Groups, Subscriptions, Resource Groups and Resources**. I learned that management groups help organize and govern multiple subscriptions, subscriptions provide important billing and resource-management boundaries, and resource groups organize related Azure resources.

I also learned how **Azure Policy** and **Role-Based Access Control (RBAC)** can be applied at different scopes and inherited by supported child scopes. The role of **Azure Resource Manager (ARM)** in providing a consistent management layer was also understood.

This practical helped me build a foundation for organizing, governing and managing cloud infrastructure in Microsoft Azure.

---

## 📚 References

1. [Microsoft Learn — Azure Resource Manager overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)
2. [Microsoft Learn — Management Groups](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview)
3. [Microsoft Learn — Organize your Azure resources](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-setup-guide/organize-resources)
4. [Microsoft Learn — Azure role-based access control (Azure RBAC)](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)
5. [Microsoft Azure Portal](https://portal.azure.com/)
6. [Microsoft Learn — Quickstart: Create a management group](https://learn.microsoft.com/en-us/azure/governance/management-groups/create-management-group-portal)
7. [Microsoft Learn — Describe Microsoft Azure resources and management](https://learn.microsoft.com/en-us/training/modules/describe-microsoft-azure-resources-management/)
8. [Microsoft Learn — Azure Policy overview](https://learn.microsoft.com/en-us/azure/governance/policy/overview)

---

## 📦 Submission Checklist

- [ ] Capture my own Azure portal screenshots for the final PDF.
- [ ] Add my own observations in the Practical Observations table.
- [ ] Confirm student details are correct: **Sujal Thakre · RU-26-03393 · Practical 02**.
- [ ] Confirm the hierarchy diagram is visible in the document.
- [ ] Export the report as a single PDF with description, detailed steps and screenshots.
- [ ] Upload the report to GitHub.
- [ ] Submit before **22 December 2026**.

### Suggested GitHub Repository Structure

```text
AZ-900-Practical-02/
├── README.md
└── images/
    └── resource-hierarchy-sujal-thakre.png   (optional, if you upload your diagram image)
```

> **Note:** The Markdown file intentionally contains no local screenshot placeholders. The final PDF may include screenshots stored separately or embedded during PDF export.

---

<div align="center">

**AZ-900 Practical 02 · Explore the Azure Resource Hierarchy**

*Prepared by Sujal Thakre · RU-26-03393*

</div>