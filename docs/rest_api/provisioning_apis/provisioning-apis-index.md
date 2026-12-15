---
title: Provisioning APIs
---

# Provisioning APIs { #provisioning-apis }

## BMCEventSubscription &#91;metal3.io/v1alpha1&#93; { #_bmceventsubscription_metal3_iov1alpha1 }

Description
:   BMCEventSubscription is the Schema for the fast eventing API

Type
:   ```
    `object`
    ```

## BareMetalHost &#91;metal3.io/v1alpha1&#93; { #_baremetalhost_metal3_iov1alpha1 }

Description
:   BareMetalHost is the Schema for the baremetalhosts API

Type
:   ```
    `object`
    ```

## DataImage &#91;metal3.io/v1alpha1&#93; { #_dataimage_metal3_iov1alpha1 }

Description
:   DataImage is the Schema for the dataimages API.

Type
:   ```
    `object`
    ```

## FirmwareSchema &#91;metal3.io/v1alpha1&#93; { #_firmwareschema_metal3_iov1alpha1 }

Description
:   FirmwareSchema is the Schema for the firmwareschemas API.

Type
:   ```
    `object`
    ```

## HardwareData &#91;metal3.io/v1alpha1&#93; { #_hardwaredata_metal3_iov1alpha1 }

Description
:   HardwareData is the Schema for the hardwaredata API.

Type
:   ```
    `object`
    ```

## HostFirmwareComponents &#91;metal3.io/v1alpha1&#93; { #_hostfirmwarecomponents_metal3_iov1alpha1 }

Description
:   HostFirmwareComponents is the Schema for the hostfirmwarecomponents API.

Type
:   ```
    `object`
    ```

## HostFirmwareSettings &#91;metal3.io/v1alpha1&#93; { #_hostfirmwaresettings_metal3_iov1alpha1 }

Description
:   HostFirmwareSettings is the Schema for the hostfirmwaresettings API.

Type
:   ```
    `object`
    ```

## HostUpdatePolicy &#91;metal3.io/v1alpha1&#93; { #_hostupdatepolicy_metal3_iov1alpha1 }

Description
:   HostUpdatePolicy is the Schema for the hostupdatepolicy API.

Type
:   ```
    `object`
    ```

## Metal3Remediation &#91;infrastructure.cluster.x-k8s.io/v1beta1&#93; { #_metal3remediation_infrastructure_cluster_x_k8s_iov1beta1 }

Description
:   Metal3Remediation is the Schema for the metal3remediations API.

Type
:   ```
    `object`
    ```

## Metal3RemediationTemplate &#91;infrastructure.cluster.x-k8s.io/v1beta1&#93; { #_metal3remediationtemplate_infrastructure_cluster_x_k8s_iov1beta1 }

Description
:   Metal3RemediationTemplate is the Schema for the metal3remediationtemplates API.

Type
:   ```
    `object`
    ```

## PreprovisioningImage &#91;metal3.io/v1alpha1&#93; { #_preprovisioningimage_metal3_iov1alpha1 }

Description
:   PreprovisioningImage is the Schema for the preprovisioningimages API.

Type
:   ```
    `object`
    ```

## Provisioning &#91;metal3.io/v1alpha1&#93; { #_provisioning_metal3_iov1alpha1 }

Description
:   Provisioning contains configuration used by the Provisioning service (Ironic) to provision baremetal hosts. Provisioning is created by the OpenShift installer using admin or user provided information about the provisioning network and the NIC on the server that can be used to PXE boot it. This CR is a singleton, created by the installer and currently only consumed by the cluster-baremetal-operator to bring up and update containers in a metal3 cluster.

Type
:   ```
    `object`
    ```
