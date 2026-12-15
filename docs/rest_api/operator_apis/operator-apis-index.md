---
title: Operator APIs
---

# Operator APIs { #operator-apis }

## Authentication &#91;operator.openshift.io/v1&#93; { #_authentication_operator_openshift_iov1 }

Description
:   Authentication provides information to configure an operator to manage authentication.

    Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).

Type
:   ```
    `object`
    ```

## CloudCredential &#91;operator.openshift.io/v1&#93; { #_cloudcredential_operator_openshift_iov1 }

Description
:   CloudCredential provides a means to configure an operator to manage CredentialsRequests.

    Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).

Type
:   ```
    `object`
    ```

## ClusterCSIDriver &#91;operator.openshift.io/v1&#93; { #_clustercsidriver_operator_openshift_iov1 }

Description
:   ClusterCSIDriver object allows management and configuration of a CSI driver operator installed by default in OpenShift. Name of the object must be name of the CSI driver it operates. See CSIDriverName type for list of allowed values.

    Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).

Type
:   ```
    `object`
    ```

## Console &#91;operator.openshift.io/v1&#93; { #_console_operator_openshift_iov1 }

Description
:   Console provides a means to configure an operator to manage the console.

    Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).

Type
:   ```
    `object`
    ```

## Config &#91;operator.openshift.io/v1&#93; { #_config_operator_openshift_iov1 }

Description
:   Config specifies the behavior of the config operator which is responsible for creating the initial configuration of other components on the cluster.  The operator also handles installation, migration or synchronization of cloud configurations for AWS and Azure cloud based clusters

    Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).

Type
:   ```
    `object`
    ```

## Config &#91;imageregistry.operator.openshift.io/v1&#93; { #_config_imageregistry_operator_openshift_iov1 }

Description
:   Config is the configuration object for a registry instance managed by the registry operator

    Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).

Type
:   ```
    `object`
    ```

## Config &#91;samples.operator.openshift.io/v1&#93; { #_config_samples_operator_openshift_iov1 }

Description
:   Config contains the configuration and detailed condition status for the Samples Operator.

    Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).

Type
:   ```
    `object`
    ```

## CSISnapshotController &#91;operator.openshift.io/v1&#93; { #_csisnapshotcontroller_operator_openshift_iov1 }

Description
:   CSISnapshotController provides a means to configure an operator to manage the CSI snapshots. `cluster` is the canonical name.

    Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).

Type
:   ```
    `object`
    ```

## DNS &#91;operator.openshift.io/v1&#93; { #_dns_operator_openshift_iov1 }

Description
:   DNS manages the CoreDNS component to provide a name resolution service for pods and services in the cluster.

    This supports the DNS-based service discovery specification: https://github.com/kubernetes/dns/blob/master/docs/specification.md

    More details: https://kubernetes.io/docs/tasks/administer-cluster/coredns

    Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).

Type
:   ```
    `object`
    ```

## DNSRecord &#91;ingress.operator.openshift.io/v1&#93; { #_dnsrecord_ingress_operator_openshift_iov1 }

Description
:   DNSRecord is a DNS record managed in the zones defined by dns.config.openshift.io/cluster .spec.publicZone and .spec.privateZone.

    Cluster admin manipulation of this resource is not supported. This resource is only for internal communication of OpenShift operators.

    If DNSManagementPolicy is "Unmanaged", the operator will not be responsible for managing the DNS records on the cloud provider.

    Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).

Type
:   ```
    `object`
    ```

## Etcd &#91;operator.openshift.io/v1&#93; { #_etcd_operator_openshift_iov1 }

Description
:   Etcd provides information to configure an operator to manage etcd.

    Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).

Type
:   ```
    `object`
    ```

## ImageContentSourcePolicy &#91;operator.openshift.io/v1alpha1&#93; { #_imagecontentsourcepolicy_operator_openshift_iov1alpha1 }

Description
:   ImageContentSourcePolicy holds cluster-wide information about how to handle registry mirror rules. When multiple policies are defined, the outcome of the behavior is defined on each field.

    Compatibility level 4: No compatibility is provided, the API can change at any point for any reason. These capabilities should not be used by applications needing long term support.

Type
:   ```
    `object`
    ```

## ImagePruner &#91;imageregistry.operator.openshift.io/v1&#93; { #_imagepruner_imageregistry_operator_openshift_iov1 }

Description
:   ImagePruner is the configuration object for an image registry pruner managed by the registry operator.

    Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).

Type
:   ```
    `object`
    ```

## IngressController &#91;operator.openshift.io/v1&#93; { #_ingresscontroller_operator_openshift_iov1 }

Description
:   IngressController describes a managed ingress controller for the cluster. The controller can service OpenShift Route and Kubernetes Ingress resources.

    When an IngressController is created, a new ingress controller deployment is created to allow external traffic to reach the services that expose Ingress or Route resources. Updating this resource may lead to disruption for public facing network connections as a new ingress controller revision may be rolled out.

    https://kubernetes.io/docs/concepts/services-networking/ingress-controllers

    Whenever possible, sensible defaults for the platform are used. See each field for more details.

    Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).

Type
:   ```
    `object`
    ```

## InsightsOperator &#91;operator.openshift.io/v1&#93; { #_insightsoperator_operator_openshift_iov1 }

Description
:   InsightsOperator holds cluster-wide information about the Insights Operator. Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).

Type
:   ```
    `object`
    ```

## KubeAPIServer &#91;operator.openshift.io/v1&#93; { #_kubeapiserver_operator_openshift_iov1 }

Description
:   KubeAPIServer provides information to configure an operator to manage kube-apiserver.

    Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).

Type
:   ```
    `object`
    ```

## KubeControllerManager &#91;operator.openshift.io/v1&#93; { #_kubecontrollermanager_operator_openshift_iov1 }

Description
:   KubeControllerManager provides information to configure an operator to manage kube-controller-manager.

    Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).

Type
:   ```
    `object`
    ```

## KubeScheduler &#91;operator.openshift.io/v1&#93; { #_kubescheduler_operator_openshift_iov1 }

Description
:   KubeScheduler provides information to configure an operator to manage scheduler.

    Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).

Type
:   ```
    `object`
    ```

## KubeStorageVersionMigrator &#91;operator.openshift.io/v1&#93; { #_kubestorageversionmigrator_operator_openshift_iov1 }

Description
:   KubeStorageVersionMigrator provides information to configure an operator to manage kube-storage-version-migrator.

    Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).

Type
:   ```
    `object`
    ```

## MachineConfiguration &#91;operator.openshift.io/v1&#93; { #_machineconfiguration_operator_openshift_iov1 }

Description
:   MachineConfiguration provides information to configure an operator to manage Machine Configuration.

    Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).

Type
:   ```
    `object`
    ```

## Network &#91;operator.openshift.io/v1&#93; { #_network_operator_openshift_iov1 }

Description
:   Network describes the cluster’s desired network configuration. It is consumed by the cluster-network-operator.

    Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).

Type
:   ```
    `object`
    ```

## OpenShiftAPIServer &#91;operator.openshift.io/v1&#93; { #_openshiftapiserver_operator_openshift_iov1 }

Description
:   OpenShiftAPIServer provides information to configure an operator to manage openshift-apiserver.

    Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).

Type
:   ```
    `object`
    ```

## OpenShiftControllerManager &#91;operator.openshift.io/v1&#93; { #_openshiftcontrollermanager_operator_openshift_iov1 }

Description
:   OpenShiftControllerManager provides information to configure an operator to manage openshift-controller-manager.

    Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).

Type
:   ```
    `object`
    ```

## OperatorPKI &#91;network.operator.openshift.io/v1&#93; { #_operatorpki_network_operator_openshift_iov1 }

Description
:   OperatorPKI is a simple certificate authority. It is not intended for external use - rather, it is internal to the network operator. The CNO creates a CA and a certificate signed by that CA. The certificate has both ClientAuth and ServerAuth extended usages enabled.

    ```
      More specifically, given an OperatorPKI with &lt;name>, the CNO will manage:
    ```

    - A Secret called &lt;name>-ca with two data keys:
    - tls.key - the private key
    - tls.crt - the CA certificate
    - A ConfigMap called &lt;name>-ca with a single data key:
    - cabundle.crt - the CA certificate(s)
    - A Secret called &lt;name>-cert with two data keys:
    - tls.key - the private key
    - tls.crt - the certificate, signed by the CA

    The CA certificate will have a validity of 10 years, rotated after 9. The target certificate will have a validity of 6 months, rotated after 3

    The CA certificate will have a CommonName of "&lt;namespace>\_&lt;name>-ca@&lt;timestamp>", where &lt;timestamp> is the last rotation time.

Type
:   ```
    `object`
    ```

## ServiceCA &#91;operator.openshift.io/v1&#93; { #_serviceca_operator_openshift_iov1 }

Description
:   ServiceCA provides information to configure an operator to manage the service cert controllers

    Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).

Type
:   ```
    `object`
    ```

## Storage &#91;operator.openshift.io/v1&#93; { #_storage_operator_openshift_iov1 }

Description
:   Storage provides a means to configure an operator to manage the cluster storage operator. `cluster` is the canonical name.

    Compatibility level 1: Stable within a major release for a minimum of 12 months or 3 minor releases (whichever is longer).

Type
:   ```
    `object`
    ```
