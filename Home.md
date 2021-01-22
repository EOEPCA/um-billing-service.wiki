# Getting started ⚡️

* ▶️ [Getting Started (this page)](#bis-getting-started)
* ⏬ [Deploy and Configure the Billing Service](Deploy-And-Configure-the-BIS)
* ⏬ [Billing Event Check](Billing-Check)
* ⏬ [Billing Report Generation](Billing-Report)

# BIS Preparation

## Container

The BIS Service is packaged and delivered as a [Docker](https://docker.com) container.

You can either

👷‍♀️ [Build and deploy your own BIS Service](Deploy-And-Configure-the-BIS)

or

🚢 Use the [latest release version](https://github.com/EOEPCA/um-billing-service/releases) available on Docker Hub as [eoepca/um-billing-service:latest](https://hub.docker.com/r/eoepca/um-bis-engine)

In this guide, we assume using a locally packaged Billing Service (BIS) so we will refer to `um-billing-service:latest` as the docker image. Please substitute with your image tag.

## Pre-Requirements

The BIS service is a Platform-wide component that allows for the verification of Billing Events, to ensure that an entity can access a resource, and also for the generation of Billing Reports. This means the component can work in tandem with the [PDP](https://github.com/EOEPCA/um-pdp-engine/releases) component as an authoritative source for policy decisions.

It is possible to provide configuration parameters pointing it towards:

* OIDC Endpoints (exposed by a Login Service), enabling authenticated and authorized access to a protected SCIM Endpoint. 
* SCIM Endpoints (exposed by a Login Service or End-User database component), enabling access to the End-User back-end of the Platform.

If you do not have these endpoints available, please follow the Login Service wiki to setup a dedicated instance.

> ⏭️ Next step: [Deploy and Configure the BIS](Deploy-And-Configure-the-BIS)
