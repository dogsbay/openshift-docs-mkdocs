---
title: Policy APIs
---

# Policy APIs { #policy-apis }

## Eviction &#91;policy/v1&#93; { #_eviction_policyv1 }

Description
:   Eviction evicts a pod from its node subject to certain policies and safety constraints. This is a subresource of Pod.  A request to cause such an eviction is created by POSTing to …​/pods/&lt;pod name>/evictions.

Type
:   ```
    `object`
    ```

## PodDisruptionBudget &#91;policy/v1&#93; { #_poddisruptionbudget_policyv1 }

Description
:   PodDisruptionBudget is an object to define the max disruption that can be caused to a collection of pods

Type
:   ```
    `object`
    ```
