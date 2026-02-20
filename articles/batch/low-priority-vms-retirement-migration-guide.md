---
title: Migrate low-priority VMs to spot VMs in Batch
description: Learn how to migrate Azure Batch low-priority VMs to Spot VMs and plan for feature end of support.
author: padmalathas
ms.author: padmalathas
ms.service: azure-batch
ms.topic: how-to
ms.date: 02/20/2025
# Customer intent: As an Azure Batch user, I want to migrate my low-priority VMs to Spot VMs before the retirement deadline, so that I can continue to benefit from cost-effective compute resources without service disruption.
---

# Migrate Batch low-priority VMs to Spot VMs

The ability to allocate low-priority compute nodes in Azure Batch pools is deprecated as of *September 30, 2025*. 
Starting in March 2026, Spot VMs will replace low-priority VMs in Batch.

## About the feature

Currently, as part of a Batch pool configuration, you can specify a target number of low-priority compute nodes (for Batch-managed Batch accounts) or a target number of Spot nodes (for user subscription Batch accounts).
In both cases, these compute resources are allocated from spare capacity and offered at a discount compared to dedicated, on-demand VMs.

The amount of unused capacity that's available varies depending on factors such as VM family, VM size, region, and time of day.
Unlike dedicated capacity, these low-priority or Spot VMs can be reclaimed at any time by Azure.
Therefore, low-priority and Spot VMs are typically viable for Batch workloads that are amenable to interruption or don't require strict completion timeframes.

## Feature end of support

Only low-priority compute nodes in Batch are being retired.
Spot compute nodes will continue to be supported, as they are a generally-available offering.

Throughout March 2026, existing low-priority compute nodes will be migrated in the background to become Spot compute nodes.
Spot VMs differ from low-priority VMs mainly in their billing behavior.
Low-priority VMs are priced at a fixed discount relative to dedicated VM prices, whereas the discount rate for Spot VMs can change over time.
See the [full breakdown](batch-spot-vms.md) of differences between low-priority VMs and Spot VMs for more details.

## Migration experience for Batch-managed accounts

The migration will occur automatically and no action is required.

Starting in March 2026, new compute nodes allocated using the `TargetLowPriorityNodes` property on a Pool or by setting `$TargetLowPriorityNodes` on an AutoScale formula will be Spot nodes rather than low-priority nodes.
Existing low-priority VMs will turn into Spot VMs in the background and will begin to get billed as Spot VMs.

## Migration experience for user subscription accounts

User subscription Batch accounts are not affected by this deprecation and no action is required.
User subscription Batch accounts have always used Spot VMs instead of low-priority VMs.

## FAQs

- Will there be VM downtime as part of this migration?

  This migration does not require downtime. The migration is primarily a background change in the VM offer type. Spot and low-priority VMs share the same VM eviction behavior.

- What is the pricing and eviction policy of Spot instances? Can I view pricing history and eviction rates?

   Yes. In the Azure portal, you can see historical pricing and eviction rates per size in a region.

   For more information about using Spot VMs, see [Spot Virtual Machines](/azure/virtual-machines/spot-vms).

- Will there be changes in cost as a result of this migration?

  Spot VMs are billed under a different meter than low-priority VMs that has a variable discount, so users of Batch-managed accounts may see changes in billing rates. For user subscription accounts, there will be no impact. This migration aligns Batch-managed VM pricing with user subscription pricing.

- Do I need to change my pool configurations or AutoScale formulas?

  No. In Batch-managed accounts, the `TargetLowPriorityNodes` property that is currently used to allocate low-priority VMs will be used to allocate Spot VMs instead. In user subscription accounts, `TargetLowPriorityNodes` already allocates Spot VMs rather than low-priority VMs.

- Do I need to change my core quotas?

  No. Spot quotas map 1:1 with low-priority quotas and all quotas will automatically carry over. For Batch-managed accounts, core quotas will continue to be a property of the Batch account. For user subscription accounts, core quotas will continue to be part of the subscription.

- Can I transfer my quotas between Batch accounts?

  Currently you can't transfer any quotas between Batch accounts.

- Do I need to migrate to a user subscription Batch account?

  No. After this migration, Batch-managed Batch accounts will use the same Spot offering that user subscription Batch accounts already have access to.

- How do I create a user subscription pool allocation Batch account?

   See the [quickstart](./batch-account-create-portal.md) to create a new Batch account in user subscription pool allocation mode.

- Can I migrate my existing Batch-managed Batch account to a user subscription Batch account?

  This is currently not supported.

## Next steps

See the [Batch Spot compute instance guide](batch-spot-vms.md) for details on further details in the difference between offerings, limitations, and deployment examples.
