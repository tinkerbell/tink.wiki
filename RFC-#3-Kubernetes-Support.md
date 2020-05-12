- Date: (2020-05-11)
- Status: [ Ready for Review ]

# Kubernetes Compatability and Support

## Summary

This RFC outlines the high level changes and direction that would be needed to establish the ability to easily deploy the stack on Kubernetes, as well as proposals to transition towards a data model and control loop approach conducive for running on Kubernetes. 

## Motivation

Execution of this work would garner the following benefits:
- Compatability with Kubernetes would provide a wider community / audience for support of the project
- Internally at Packet the stack will be running on Kubernetes, so upstream support aligns with Engineering's long-term direction
- Consumers of the project are given clear directions and examples of how to run it in a real-world scenario rather than needing to figure out their own solutions for running the series of containers already being produced

## Design

The high level design approach falls into three main bodies of work:

1. Data Model
2. Workflow Changes
3. Ecosystem Components

For Kubernetes support there are also elements like helm charts / deployment manifests, but it is implied in supporting Kubernetes that these would be created and therefore aren't explictly defined. 

### Data Model

One of the material changes would need to be within the hardware data model used as well as the component(s) interaction with the data - within Kubernetes it would not be desirable for the hardware data to be persisted in a backend data store managed by the pods themselves and it also puts ownership of validating / managing the data schema onto the applications themselves. Within Kubernetes 1.15 [structural schemas](https://kubernetes.io/docs/tasks/access-kubernetes-api/custom-resources/custom-resource-definitions/#specifying-a-structural-schema) were introdcued for CRD's which would facilitiate creating a full OpenAPI specification for our objects. 

Managing the hardware data model in this way lends itself to:
- Versioning of the API / CRD's for consistency with our down-stream consumers
- Publishing CRD OpenAPI enables client-side validation, schema explanation, server-side validation, pruning, etc.
- Create the ability to [mechanically produce](https://github.com/kubernetes-sigs/controller-tools) CRD validation schemas from golang types with tags
- Suite of ecyosystem benefits around the consistency of use and interaction with the data / data model

Packet already has an existing [Machine](https://github.com/packethost/cluster-api-provider-packet/blob/master/config/crds/packetprovider_v1alpha1_packetmachineproviderspec.yaml) CRD that is in-use by the cluster-API project, so a possible approach would be to unify and/or expand on this definition so that could suite both needs. While the overarching Tinkerbell project has many fields that may not be explictly required by the Cluster API project, the primitives and updates to the underlying objects are similar. 

Alternatively, the [Metal3](https://metal3.io/) project established a CRD for [BareMetalHost](https://github.com/metal3-io/baremetal-operator/blob/master/docs/api.md) that could almost be consumed directly from the upstream CRD as it contains all the required fields / specifications for PXE booting. 

### Workflow

In order to leverage the Kubernetes object(s) created via CRD and to leverage their statuses to perform a similar "workflow" as the current Tinkerbell project is setup for, a controller/operator would need to be implemented around the CRD's. The controller itself does not have to be able to perform individual tasks itself necessairly, but would be the main driver for mananging the status of an object, such that all of the relative components within the stack would interact excluively with the controller and/or CRD object. 

An example control loop flow for this use case may look something like this (this is not intended to be comprehensive, just an example):
![machine controller](machinecontroller.svg)

In the above example, the "workflow" is embedded within the loops the controller is managing via state / status of an object, e.g. `BareMetalHost`, and the associated consumers are watching or listening for objects that match the status associated with their discreet functions. 

### Ecosystem Components

As a part of the packaged Tinkerbell deployment, there are included components such as [fluentbit](https://github.com/tinkerbell/tink/blob/42d525549c794c38d1e0d516547344b05a1a12a6/deploy/docker-compose.yml#L181) that are used very commonly in Kubernetes deployments and would conflict directly if packaged / deployed on an existing cluster, as well as would introduce complexity / nuance if continue to be packaged directly with Tinkerbell. The suggestion would be to simply reference the upstream charts / deployment manifests for these components and provide sample configurations and documentation to support their use if it was desirable to the user to deploy them all together. All of the components like fluentbit provide [upstream installation manifests](https://docs.fluentbit.io/manual/installation/kubernetes#installation). 