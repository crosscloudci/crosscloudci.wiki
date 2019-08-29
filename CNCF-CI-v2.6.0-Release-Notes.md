DRAFT - current status: in QA
---

# CNCF CI Dashboard v2.6.0 Release Notes 

### V2 Goals:

V2 of the CNCF CI status dashboard -- cncf.ci -- will provide a third party validation of builds, deployments and end-to-end testing for CNCF’s Graduated and Incubating projects. The CNCF CI status dashboard continually validates each CNCF project, for any commit on stable and head, running on Kubernetes clusters which are provisioned to a bare metal environment. The results of each testing stage are published to the cncf.ci status dashboard.

Upcoming iterations of the CNCF CI status dashboard will focus on supporting a sustainable and scalable project ecosystem. To accelerate adding & maintaining projects on cncf.ci, the status dashboard will integrate with a project’s existing CI System and accept contributions from CNCF project maintainers. 

### Release Date:
* Thursday, August 29, 2019

### What's New in v2.6.0:
* [External Contributions] EPIC - Create Integrations w/ external systems to retrieve build details for cncf.ci [#104](https://github.com/crosscloudci/crosscloudci/issues/104)
* EPIC - Add "Linkerd 2.x" to cncf.ci [#151](https://github.com/crosscloudci/crosscloudci/issues/151)
* [Adding new project] add Linkerd 2.x Project & Release details [#172](https://github.com/crosscloudci/crosscloudci/issues/172)
* [Adding new project] add Linkerd 2.x release details [#173](https://github.com/crosscloudci/crosscloudci/issues/173)
* [Adding new project] EPIC: add Linkerd 2.x build details [#174](https://github.com/crosscloudci/crosscloudci/issues/174)
* [Adding new project] External builds: Initial CI Proxy with end point returning mock build status for a commit ref or tag  [#176](https://github.com/crosscloudci/crosscloudci/issues/176)
* [Adding new projects] External builds: Create an external Plugin for Travis CI [#177](https://github.com/crosscloudci/crosscloudci/issues/177)
* [Adding new project] External builds: Create Integration with Linkerd2 Travis CI system [#178](https://github.com/crosscloudci/crosscloudci/issues/178)
* [Documentation] Create a functional block diagram of cncf.ci [#180](https://github.com/crosscloudci/crosscloudci/issues/180)
* [CI Refactor] Update Provision Hardware Stage [#148](https://github.com/crosscloudci/crosscloudci/issues/148)
* [CI Refactor] Initial K8s Infrastructure provisioning stage [#160](https://github.com/crosscloudci/crosscloudci/issues/160)
* [CI Refactor] Add Arm support to kubespray [#157](https://github.com/crosscloudci/crosscloudci/issues/157)
* [Software updates] Update Ruby on Frontend https://github.com/crosscloudci/ci-dashboard [#161](https://github.com/crosscloudci/crosscloudci/issues/161)

### Known Issues with v.2.6.0: 
* README and FAQ to be updated on all repos
* ONAP head commit is failing builds and deployments [#40](https://github.com/crosscloudci/crosscloudci/issues/40)
* Resolve disabled git mirroring in Gitlab - caused by expired Enterprise license [#149](https://github.com/crosscloudci/crosscloudci/issues/149)

### What's Next in v3.0.0+: 
* [EPIC] CI Refactor: Add support to use kubeadm for bootstrapping K8s clusters on Packet [#100](https://github.com/crosscloudci/crosscloudci/issues/100)
* [CI Refactor] Create a cncf.ci K8s-infra provisioning CLI tool [#154](https://github.com/crosscloudci/crosscloudci/issues/154)
* [CI Refactor] Create a kubespray plugin for the cncf.ci K8s provisioning wrapper [#155](https://github.com/crosscloudci/crosscloudci/issues/155)
* [Task] Update Kubernetes release version to latest Stable [#138](https://github.com/crosscloudci/crosscloudci/issues/138)
* [CI Refactor] Enable new Test Environment provisioning (and disable [cross-cloud K8s provisioner](https://github.com/crosscloudci/cross-cloud)) [#181](https://github.com/crosscloudci/crosscloudci/issues/181)

* [Adding new project] add Linkerd 2.x app deploy details [#175](https://github.com/crosscloudci/crosscloudci/issues/175)

### Later/In the backlog:
* [CI Refactor] Create a kind plugin for the cncf.ci K8s provisioning wrapper (secondary) [#158](https://github.com/crosscloudci/crosscloudci/issues/158)
* [External Contributions] Change how app deployment status is updated on cncf.ci [#105](https://github.com/crosscloudci/crosscloudci/issues/105)
* [External Contributions] Continue publishing documentation on "How to add new projects to cncf.ci"
* [Task] Resolve ONAP head commit issues
* [Feature] Add Stateful URLs per Test Environment [#142](https://github.com/crosscloudci/crosscloudci/issues/142)
* [Enhancement] select Test Environment configuration using radio button controls on cncf.ci [#186](https://github.com/crosscloudci/crosscloudci/issues/186)
* [Enhancement] clicking on Build Status badge should redirect user to Build job on Travis CI [#182](https://github.com/crosscloudci/crosscloudci/issues/182)

### Roadmap:
* https://github.com/crosscloudci/crosscloudci/blob/master/ROADMAP.md

### How to Give Feedback: 
* Attend CI Working Group meetings on 4th Tuesdays at 11am Pacific Time 
[CNCF Public Events Calendar](https://www.cncf.io/community/calendar/)
* Join the #cncf-ci channel on slack.cncf.io 
* Subscribe to the CNCF CI Public Mailing List at https://lists.cncf.io/g/cncf-ci-public
* Create new issues on GitHub: [https://github.com/crosscloudci/crosscloudci/issues](https://github.com/crosscloudci/crosscloudci/issues)
* Follow on Twitter: [https://twitter.com/cncfci](https://twitter.com/cncfci)
