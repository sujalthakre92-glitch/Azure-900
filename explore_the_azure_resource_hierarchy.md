<div align="center">

# ☁️ Explore the Azure Resource Hierarchy

### AZ-900 · Microsoft Azure Fundamentals · Practical 02

**A practical guide to Management Groups, Subscriptions, Resource Groups and Azure Resources**

![Azure](https://img.shields.io/badge/Platform-Microsoft%20Azure-0078D4?logo=microsoftazure&logoColor=white)
![AZ-900](https://img.shields.io/badge/Certification-AZ--900-2563EB)
![Documentation](https://img.shields.io/badge/Type-Practical%20Documentation-16A34A)

</div>

---

## 👨‍🎓 Student Details

| Detail | Information |
|:--|:--|
| **Student Name** | Sujal Thakre |
| **Roll Number** | `RU-26-03393` |
| **University** | Rungta International Skills University |
| **Programme** | B.Tech CSE (AI/ML) |
| **Semester** | I |
| **Subject** | Microsoft Azure Fundamentals (AZ-900) |
| **Practical Number** | 02 |
| **Practical Topic** | Explore the Azure Resource Hierarchy |

---

## 🎯 Aim

To explore and understand the Azure resource hierarchy, including **Management Groups, Subscriptions, Resource Groups, and Resources**, and learn how Azure uses these levels to organize cloud infrastructure, manage access, and apply governance.

## 📌 Learning Objectives

By completing this practical, I aim to:

- Understand the purpose of each level in the Azure resource hierarchy.
- Identify how management groups, subscriptions, and resource groups are related.
- Explore these management scopes in the Azure portal.
- Understand how Azure Policy and Role-Based Access Control (RBAC) can be applied at different scopes.
- Learn the role of Azure Resource Manager (ARM) in managing Azure resources.

---

## 🏗️ 1. Understanding Azure Resource Hierarchy

Microsoft Azure provides a structured way to organize cloud resources. This structure makes it easier to manage access, apply organizational rules, track costs, and maintain resources as an organization grows.

The hierarchy is arranged from the broadest management scope to the individual service:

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

> **Hierarchy to remember:** Root Management Group → Management Groups → Subscriptions → Resource Groups → Resources.

A tenant's root management group is the top management-group scope. Management groups can be nested, and subscriptions are organized beneath management groups. Each resource group belongs to one subscription, and each resource belongs to one resource group.

### 1.1 Quick Overview

| Level | Main purpose | What it contains |
|---|---|---|
| **Management Group** | Organizes subscriptions and supports governance across them | Child management groups and subscriptions |
| **Subscription** | Provides a billing and resource-management boundary | Resource groups and subscription-scoped resources |
| **Resource Group** | Groups related resources for management and lifecycle purposes | Azure resources |
| **Resource** | An individual Azure service or instance | For example, a VM, storage account or database |

---

## 🧩 2. Main Components Explained

### 2.1 Management Groups

A **Management Group** is a container that helps an organization manage multiple Azure subscriptions together. Administrators can apply governance rules, Azure Policy assignments, and access permissions at this level.

**Key points**

- A management group can contain multiple subscriptions.
- Management groups can be nested under other management groups.
- The tenant has a top-level **Root Management Group**.
- Supported policy and RBAC assignments at this scope can flow down to child scopes.
- They are especially useful for large organizations with several departments or environments.

**Example:** A university could create a `Production` management group and place several production subscriptions beneath it. An administrator could assign a policy at the management-group level to restrict deployments to approved Azure regions across those subscriptions.

### 2.2 Subscriptions

An Azure **Subscription** is a logical boundary used to provision and manage Azure resources. It is also an important boundary for billing, cost tracking, and service quotas.

**Key points**

- A subscription is associated with a Microsoft Entra tenant.
- Resource groups are created within a subscription.
- A resource group cannot span multiple subscriptions.
- Organizations may use separate subscriptions for development, testing, production, or different departments.
- Subscription-level quotas and limits may apply.

**Example:** An organization may maintain separate `Development` and `Production` subscriptions. This helps separate costs, permissions, and resource limits between the two environments.

### 2.3 Resource Groups

A **Resource Group** is a logical container used to organize related Azure resources that are managed together.

**Key points**

- Every resource belongs to exactly one resource group.
- A resource group belongs to one subscription.
- Resources inside a resource group can be deployed in different Azure regions.
- A resource group's location stores metadata about the group; it does not force every contained resource to use that same region.
- RBAC permissions can be assigned at resource-group scope.
- Deleting a resource group deletes the resources contained in it, so this operation must be handled carefully.
- Resource groups are primarily an organizational and lifecycle-management scope, not a separate pricing tier.

**Example:** A web application may use a resource group named `WebApp-Prod` containing a virtual machine, a storage account, and a virtual network. The related resources can then be managed as a group.

### 2.4 Resources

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

## 🔐 3. Governance and Inheritance

One of the most important benefits of Azure's hierarchy is that administrators can manage rules and permissions at different scopes instead of configuring every resource separately.

### 3.1 Azure Policy

**Azure Policy** helps organizations enforce standards and assess compliance. For example, an organization can create a policy that allows resources to be deployed only in approved Azure regions.

A policy assignment made at a management-group scope can apply to eligible child subscriptions, resource groups, and resources.

### 3.2 Role-Based Access Control (RBAC)

**Azure RBAC** controls who can access Azure resources and what actions they can perform.

For example, an administrator can assign a role at the subscription scope or resource-group scope. The assignment can be inherited by supported child resources.

### 3.3 How Inheritance Works

```mermaid
flowchart TD
    A["Management Group<br/>Policy / RBAC assignment"] --> B["Subscription"]
    B --> C["Resource Group"]
    C --> D["Resource"]
    A -. "Inherited scope" .-> D

    style A fill:#dbeafe,stroke:#2563eb,color:#172554
    style B fill:#dcfce7,stroke:#16a34a,color:#14532d
    style C fill:#fef3c7,stroke:#d97706,color:#78350f
    style D fill:#fce7f3,stroke:#db2777,color:#831843
```

**Important:** Policy and RBAC assignments can inherit down the hierarchy. Not every Azure setting automatically inherits. For example, tags are not automatically inherited by child resources unless an appropriate policy is used.

---

## ⚙️ 4. Azure Resource Manager (ARM)

**Azure Resource Manager (ARM)** is the deployment and management layer used by Azure. Requests made through the Azure portal, Azure CLI, Azure PowerShell, or REST APIs are handled through Azure Resource Manager.

**Why ARM matters**

- Provides a consistent management interface for Azure resources.
- Processes resource creation, updates, and deletion requests.
- Enforces access checks and Azure Policy during applicable operations.
- Supports repeatable deployments using ARM templates.
- Works with Azure's management scopes, including subscriptions and resource groups.

**Example:** Whether an administrator creates a virtual machine through the Azure portal or Azure CLI, the request is handled through the Azure Resource Manager interface. This provides consistent management and governance behavior.

---

## 🧪 5. Practical: Explore the Hierarchy in Azure Portal

### Requirements

- A Microsoft Azure account.
- Access to the [Azure portal](https://portal.azure.com/).
- Permission to view the relevant management groups, subscriptions, and resource groups.

> **Safety note:** This practical is an exploration exercise. Viewing existing resources is sufficient; do not create paid resources or modify/delete existing resources just to complete it. What appears in the portal depends on your account permissions.

### Step 1 — Sign in to Azure Portal

1. Open a browser and visit [https://portal.azure.com/](https://portal.azure.com/).
2. Sign in using your Microsoft Azure account.
3. Wait for the Azure portal home page to load.

**Screenshot 1 — Azure Portal Home Page**

![Azure Portal Home Page](screenshots/01-azure-portal.png)

<sub>Azure Portal home page showing quick access to Management groups, Subscriptions, Resource groups, and recent resources.</sub>

### Step 2 — Explore Management Groups

1. Use the portal search bar and search for **Management groups**.
2. Open the Management Groups service.
3. Review the hierarchy displayed.
4. Identify the root management group, if it is visible.
5. Check whether child management groups and subscriptions are listed.
6. Open a management group to inspect its details if your account has permission.

**What to observe:** Management groups organize subscriptions and provide a scope for governance and policy management.

**Screenshot 2 — Management Groups**

![Management Groups Hierarchy](screenshots/02-management-groups.png)

<sub>Management Groups hierarchy showing Tenant Root Group, academic-mg, admin-mg, and the Azure for Students subscription.</sub>

### Step 3 — Explore Subscriptions

1. Search for **Subscriptions** in the Azure portal.
2. Open the Subscriptions service.
3. Review the subscriptions visible to your account.
4. Select a subscription, if permitted.
5. Observe its name, status, and other available properties.

**What to observe:** A subscription is a resource-management and billing boundary that contains resource groups.

**Screenshot 3 — Subscriptions**

![Subscriptions Blade](screenshots/03-subscriptions.png)

<sub>Subscriptions blade showing the active "Azure for Students" subscription, role, status, and parent management group.</sub>

### Step 4 — Explore Resource Groups

1. Search for **Resource groups** in the portal.
2. Open the Resource Groups service.
3. Review the resource groups available in the selected subscription.
4. Select a resource group.
5. Observe its name, subscription, location, and tags, if available.
6. Review the resources listed inside it.

**What to observe:** A resource group contains related Azure resources that can be managed together.

**Screenshot 4 — Resource Groups List**

![Resource Groups List](screenshots/04-resource-groups.png)

<sub>List of resource groups under the Azure for Students subscription, including rg-az900-practical02.</sub>

**Screenshot 5 — Resource Group Overview**

![Resource Group Overview](screenshots/05-resource-overview.png)

<sub>Overview of rg-az900-practical02 displaying essentials, tags, and contained Azure resources (VM, storage account, VNet, IP, NIC).</sub>

### Step 5 — Review the Complete Hierarchy

1. Compare the management groups, subscriptions, and resource groups you explored.
2. Identify how each level is connected to the next.
3. Review how policy and access assignments can apply at different scopes.
4. Use the hierarchy diagram in this document to summarize the relationship.

**Screenshot 6 — Hierarchy View or Final Observation**

![Resource Visualizer Hierarchy](screenshots/06-resource-hierarchy.png)

<sub>Resource Visualizer showing the complete hierarchy from Tenant Root Group down to individual resources.</sub>

---

## 📊 6. Practical Observations

Complete this table after exploring your own Azure account. Do not invent names or assume that a level is empty if you do not have permission to view it.

| Component | What I checked | My observation |
|---|---|---|
| Management Groups | Root and child management groups | _Add your observation_ |
| Subscriptions | Visible subscription details | _Add your observation_ |
| Resource Groups | Resource groups in a subscription | _Add your observation_ |
| Resources | Resources inside a resource group | _Add your observation_ |
| Governance | Policy and RBAC scope/inheritance | _Add your observation, if accessible_ |

## 💡 7. Real-World Example

Consider a university that uses Azure for teaching, administration, and research.

```mermaid
flowchart TD
    A["University Tenant"] --> B["Root Management Group"]
    B --> C["Academic Management Group"]
    B --> D["Administration Management Group"]
    C --> E["Student Projects Subscription"]
    C --> F["Research Subscription"]
    D --> G["IT Administration Subscription"]
    E --> H["Web Application Resource Group"]
    H --> I["Virtual Machine"]
    H --> J["Storage Account"]
    H --> K["Virtual Network"]

    style A fill:#e8f2ff,stroke:#2563eb,color:#172554
    style B fill:#dbeafe,stroke:#2563eb,color:#172554
    style C fill:#e0e7ff,stroke:#4f46e5,color:#1e1b4b
    style D fill:#e0e7ff,stroke:#4f46e5,color:#1e1b4b
    style E fill:#dcfce7,stroke:#16a34a,color:#14532d
    style F fill:#dcfce7,stroke:#16a34a,color:#14532d
    style G fill:#dcfce7,stroke:#16a34a,color:#14532d
```

In this example:

- The tenant is the organization's identity boundary.
- Management groups separate academic and administrative subscriptions.
- Subscriptions provide separate management and billing boundaries.
- Resource groups organize the resources used by a project.
- Administrators can apply suitable governance rules at higher scopes.

---

## ⚠️ 8. Important Points to Remember

- Management groups are above subscriptions in the Azure hierarchy.
- Management groups can be nested.
- A subscription can contain multiple resource groups.
- A resource group belongs to only one subscription.
- Every resource belongs to exactly one resource group.
- Resources within a resource group can be in different regions.
- Deleting a resource group deletes its contained resources.
- Azure Policy and RBAC assignments can be inherited by child scopes.
- Tags do not automatically inherit to child resources without an appropriate policy.
- Azure Resource Manager provides the common management layer for Azure.

## ✅ 9. Learning Outcomes

After completing this practical, I understood:

1. How Azure organizes resources through management groups, subscriptions, and resource groups.
2. The difference between billing boundaries and organizational containers.
3. How resource groups help manage related services through their lifecycle.
4. How Azure Policy and RBAC can support centralized governance and access management.
5. The role of Azure Resource Manager in deploying and managing cloud resources.

## 📝 10. Conclusion

In this practical, I explored the Azure resource hierarchy and studied the roles of Management Groups, Subscriptions, Resource Groups, and Resources. I learned that management groups help organize and govern multiple subscriptions, subscriptions provide important billing and resource-management boundaries, and resource groups organize related Azure resources.

I also learned how Azure Policy and Role-Based Access Control (RBAC) can be applied at different scopes and inherited by supported child scopes. The role of Azure Resource Manager (ARM) in providing a consistent management layer was also understood.

This practical helped me build a foundation for organizing, governing, and managing cloud infrastructure in Microsoft Azure.

## 📚 11. References

1. [Microsoft Learn — Azure Resource Manager overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)
2. [Microsoft Learn — Management Groups](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview)
3. [Microsoft Learn — Organize your Azure resources](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-setup-guide/organize-resources)
4. [Microsoft Learn — Azure role-based access control (Azure RBAC)](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)
5. [Microsoft Azure Portal](https://portal.azure.com/)

---

<div align="center">

**AZ-900 Practical 02 · Explore the Azure Resource Hierarchy**

*Prepared by Sujal Thakre · RU-26-03393*

</div>