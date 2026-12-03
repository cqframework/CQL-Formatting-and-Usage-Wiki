This topic introduces the CQF Skills and CQF Skills Demo repositories.

## CQF Skills

The [CQF Skills](https://github.com/cqframework/cqf-skills) repository is an open source set of agent skills for working with CQL, FHIR, FHIR Clinical Reasoning, and FHIR content implementation guides.

The skills have been developed over the last year or so as part of supporting CMS measure developers in the FHIR dQM transition and annual update process.

The README in the repository has instructions for installing these skills in your project.

## CQF Skills Demo

The [CQF Skills Demo](https://github.com/cqframework/cqf-skills-demo) is a demonstration content IG that shows how to use the CQF Skills to support development and maintenance of a content IG generally. There is a [Getting Started](https://build.fhir.org/ig/cqframework/cqf-skills-demo/en/getting-started.html) that provides a simple walkthrough for installing the skills, building, and testing a simple measure.

> NOTE: This demonstration project is universal realm and FHIR-only, so it does not install several skills related specifically to measure development in the US Realm, namely, the US Core, US CQL, US Quality Core, and MADiE skills. When using these skills for measure development in the US Realm, be sure to install those skills in your environment.