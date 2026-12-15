---
title: OperatorHub APIs
---

# OperatorHub APIs { #operatorhub-apis }

## CatalogSource &#91;operators.coreos.com/v1alpha1&#93; { #_catalogsource_operators_coreos_comv1alpha1 }

Description
:   CatalogSource is a repository of CSVs, CRDs, and operator packages.

Type
:   ```
    `object`
    ```

## ClusterCatalog &#91;olm.operatorframework.io/v1&#93; { #_clustercatalog_olm_operatorframework_iov1 }

Description
:   ClusterCatalog makes File-Based Catalog (FBC) data available to your cluster. For more information on FBC, see https://olm.operatorframework.io/docs/reference/file-based-catalogs/#docs

Type
:   ```
    `object`
    ```

## ClusterExtension &#91;olm.operatorframework.io/v1&#93; { #_clusterextension_olm_operatorframework_iov1 }

Description
:   ClusterExtension is the Schema for the clusterextensions API

Type
:   ```
    `object`
    ```

## ClusterServiceVersion &#91;operators.coreos.com/v1alpha1&#93; { #_clusterserviceversion_operators_coreos_comv1alpha1 }

Description
:   ClusterServiceVersion is a Custom Resource of type `ClusterServiceVersionSpec`.

Type
:   ```
    `object`
    ```

## InstallPlan &#91;operators.coreos.com/v1alpha1&#93; { #_installplan_operators_coreos_comv1alpha1 }

Description
:   InstallPlan defines the installation of a set of operators.

Type
:   ```
    `object`
    ```

## OLM &#91;operator.openshift.io/v1&#93; { #_olm_operator_openshift_iov1 }

Description
:   OLM provides information to configure an operator to manage the OLM controllers

    Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).

Type
:   ```
    `object`
    ```

## OLMConfig &#91;operators.coreos.com/v1&#93; { #_olmconfig_operators_coreos_comv1 }

Description
:   OLMConfig is a resource responsible for configuring OLM.

Type
:   ```
    `object`
    ```

## Operator &#91;operators.coreos.com/v1&#93; { #_operator_operators_coreos_comv1 }

Description
:   Operator represents a cluster operator.

Type
:   ```
    `object`
    ```

## OperatorCondition &#91;operators.coreos.com/v2&#93; { #_operatorcondition_operators_coreos_comv2 }

Description
:   OperatorCondition is a Custom Resource of type `OperatorCondition` which is used to convey information to OLM about the state of an operator.

Type
:   ```
    `object`
    ```

## OperatorGroup &#91;operators.coreos.com/v1&#93; { #_operatorgroup_operators_coreos_comv1 }

Description
:   OperatorGroup is the unit of multitenancy for OLM managed operators. It constrains the installation of operators in its namespace to a specified set of target namespaces.

Type
:   ```
    `object`
    ```

## PackageManifest &#91;packages.operators.coreos.com/v1&#93; { #_packagemanifest_packages_operators_coreos_comv1 }

Description
:   PackageManifest holds information about a package, which is a reference to one (or more) channels under a single package.

Type
:   ```
    `object`
    ```

## Subscription &#91;operators.coreos.com/v1alpha1&#93; { #_subscription_operators_coreos_comv1alpha1 }

Description
:   Subscription keeps operators up to date by tracking changes to Catalogs.

Type
:   ```
    `object`
    ```
