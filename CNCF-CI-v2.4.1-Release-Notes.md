# CNCF CI Dashboard v2.4.1 Release Notes 

### V2 Goals:

V2 of the CNCF CI status dashboard -- cncf.ci -- will provide a third party validation of builds, deployments and end-to-end testing for CNCF’s Graduated and Incubating projects. The CNCF CI status dashboard continually validates each CNCF project, for any commit on stable and head, running on Kubernetes clusters which are provisioned to a bare metal environment. The results of each testing stage are published to the cncf.ci status dashboard.

Upcoming iterations of the CNCF CI status dashboard will focus on supporting a sustainable and scalable project ecosystem. To accelerate adding & maintaining projects on cncf.ci, the status dashboard will integrate with a project’s existing CI System and accept contributions from CNCF project maintainers. 

### Target Release Date:
* Saturday, June 8, 2019

### What's New in v2.4.1:
* Added Arm support to CNCF Graduated project: Envoy [#134](https://github.com/crosscloudci/crosscloudci/issues/134)

### Known Issues with v.2.4.1: 
* README and FAQ to be updated on all repos
* ONAP head commit is failing builds and deployments [#40](https://github.com/crosscloudci/crosscloudci/issues/40)

### What's Next in v3.0.0+: 
* Resolve disabled git mirroring in Gitlab - caused by expired Enterprise license [#149](https://github.com/crosscloudci/crosscloudci/issues/149)
* [EPIC] Add support to use kubeadm for bootstrapping K8s clusters on Packet [#100](https://github.com/crosscloudci/crosscloudci/issues/100)
* [CI Refactor] Update Provision Hardware Stage [#148](https://github.com/crosscloudci/crosscloudci/issues/148)
* [Task] Update Kubernetes release version to v1.14+ [#138](https://github.com/crosscloudci/crosscloudci/issues/138)
* [Feature] Add sub-headers to display projects by CNCF maturity levels + alpha ordering [#120](https://github.com/crosscloudci/crosscloudci/issues/120)


### Later/In the backlog:
* [Task] Change how release details, build status, deployment status are updated
* [Task] Update project release versions, as needed
* [Task] Start publishing documentation on "How to add new projects to cncf.ci"
* [Task] Resolve ONAP head commit issues
* [Feature] Add Stateful URLs per Test Environment [#142](https://github.com/crosscloudci/crosscloudci/issues/142)
* [Styling] Separate dropdowns for Kubernetes releases and Architecture in Test Environment

### Roadmap:
* https://github.com/crosscloudci/crosscloudci/blob/master/ROADMAP.md

### How to Give Feedback: 
* Attend CI Working Group meetings on 4th Tuesdays at 11am Pacific Time 
[CNCF Public Events Calendar](https://www.cncf.io/community/calendar/)
* Join the #cncf-ci channel on slack.cncf.io 
* Subscribe to the CNCF CI Public Mailing List at https://lists.cncf.io/g/cncf-ci-public
* Create new issues on GitHub: [https://github.com/crosscloudci/crosscloudci/issues](https://github.com/crosscloudci/crosscloudci/issues)
* Follow on Twitter: [https://twitter.com/cncfci](https://twitter.com/cncfci)
