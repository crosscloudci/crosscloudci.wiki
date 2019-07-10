# CNCF CI Dashboard v2.5.0 Release Notes 

### V2 Goals:

V2 of the CNCF CI status dashboard -- cncf.ci -- will provide a third party validation of builds, deployments and end-to-end testing for CNCF’s Graduated and Incubating projects. The CNCF CI status dashboard continually validates each CNCF project, for any commit on stable and head, running on Kubernetes clusters which are provisioned to a bare metal environment. The results of each testing stage are published to the cncf.ci status dashboard.

Upcoming iterations of the CNCF CI status dashboard will focus on supporting a sustainable and scalable project ecosystem. To accelerate adding & maintaining projects on cncf.ci, the status dashboard will integrate with a project’s existing CI System and accept contributions from CNCF project maintainers. 

### Release Date:
* Tuesday, July 9, 2019

### What's New in v2.5.0:
* [External Contributions] Change where existing release details (stable release/head commit) are retrieved for cncf.ci [#103](https://github.com/crosscloudci/crosscloudci/issues/103)
* [CI Refactor] Support different cncf.ci environments for each project configuration [#159](https://github.com/crosscloudci/crosscloudci/issues/159)
* [Feature] Add sub-headers to display projects by CNCF maturity levels + alpha ordering [#120](https://github.com/crosscloudci/crosscloudci/issues/120)

### Known Issues with v.2.5.0: 
* README and FAQ to be updated on all repos
* ONAP head commit is failing builds and deployments [#40](https://github.com/crosscloudci/crosscloudci/issues/40)

### What's Next in v3.0.0+: 
* Resolve disabled git mirroring in Gitlab - caused by expired Enterprise license [#149](https://github.com/crosscloudci/crosscloudci/issues/149)
* [External Contributions] EPIC - Create Integrations w/ external systems to retrieve build details for cncf.ci [#104](https://github.com/crosscloudci/crosscloudci/issues/104)
* [EPIC] CI Refactor: Add support to use kubeadm for bootstrapping K8s clusters on Packet [#100](https://github.com/crosscloudci/crosscloudci/issues/100)
* [CI Refactor] Update Provision Hardware Stage [#148](https://github.com/crosscloudci/crosscloudci/issues/148)
* [CI Refactor] Initial K8s Infrastructure provisioning stage [#160](https://github.com/crosscloudci/crosscloudci/issues/160)
* [CI Refactor] Add Arm support to kubespray [#157](https://github.com/crosscloudci/crosscloudci/issues/157)
* [Task] Update Kubernetes release version to v1.14+ [#138](https://github.com/crosscloudci/crosscloudci/issues/138)
* Deprecate [cross-cloud K8s provisioner](https://github.com/crosscloudci/cross-cloud)


### Later/In the backlog:
* [External Contributions] Change how app deployment status is updated on cncf.ci [#105](https://github.com/crosscloudci/crosscloudci/issues/105)
* [External Contributions] Continue publishing documentation on "How to add new projects to cncf.ci"
* [Task] Resolve ONAP head commit issues
* [Feature] Add Stateful URLs per Test Environment [#142](https://github.com/crosscloudci/crosscloudci/issues/142)
* [Feature] Separate dropdowns for Kubernetes releases and Architecture in Test Environment

### Roadmap:
* https://github.com/crosscloudci/crosscloudci/blob/master/ROADMAP.md

### How to Give Feedback: 
* Attend CI Working Group meetings on 4th Tuesdays at 11am Pacific Time 
[CNCF Public Events Calendar](https://www.cncf.io/community/calendar/)
* Join the #cncf-ci channel on slack.cncf.io 
* Subscribe to the CNCF CI Public Mailing List at https://lists.cncf.io/g/cncf-ci-public
* Create new issues on GitHub: [https://github.com/crosscloudci/crosscloudci/issues](https://github.com/crosscloudci/crosscloudci/issues)
* Follow on Twitter: [https://twitter.com/cncfci](https://twitter.com/cncfci)
