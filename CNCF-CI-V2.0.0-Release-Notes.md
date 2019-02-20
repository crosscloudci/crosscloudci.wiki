DRAFT: 
---

# CNCF CI Dashboard v2.0.0 Release Notes 

V2 of the CNCF CI status dashboard -- cncf.ci -- will provide a third party validation of builds, deployments and end-to-end testing for CNCF’s Graduated and Incubating projects. The CNCF CI status dashboard continually validates each CNCF project, for any commit on stable and head, running on Kubernetes clusters which are provisioned to a bare metal environment. The results of each testing stage are published to the cncf.ci status dashboard.

Upcoming iterations of the CNCF CI status dashboard will focus on supporting a sustainable and scalable project ecosystem. To accelerate adding & maintaining projects on cncf.ci, the status dashboard will integrate with a project’s existing CI System and accept contributions from CNCF project maintainers. 

### Release Date: 
* Monday, February 25, 2019

### What's New in v2.0.0:
* New UI 
* New focus on CNCF projects running on Bare Metal (Packet)
* Started effort to rebrand from "Cross-cloud CI" to "cncf.ci"
* Started effort to support contributions from CNCF project maintainers

### Updates:
* Updated release for K8s to v1.13.3
* Updated releases for CNCF projects

### How to Give Feedback: 
* Attend CI Working Group meetings on 4th Tuesdays at 11am Pacific Time 
[CNCF Public Calendar](https://calendar.google.com/calendar/embed?src=linuxfoundation.org_o5avjlvt2cae9bq7a95emc4740%40group.calendar.google.com&ctz=America/Chicago)
* Join the #cncf-ci channel on slack.cncf.io 
* Subscribe to the CNCF CI Public Mailing List at https://lists.cncf.io/g/cncf-ci-public
* Create new issues on GitHub: [https://github.com/crosscloudci/crosscloudci/issues](https://github.com/crosscloudci/crosscloudci/issues)
* Follow on Twitter: [https://twitter.com/crosscloudci](https://twitter.com/crosscloudci)
* Connect at [Open Networking Summit NA](https://events.linuxfoundation.org/events/open-networking-summit-north-america-2019/) 
* Connect at [KubeCon+CloudNativeCon EU](https://events.linuxfoundation.org/events/kubecon-cloudnativecon-europe-2019/)

### Known Issues with v.2.0.0: 
* README and FAQ to be updated on all repos
* Footer cuts off in landscape mode
* [ONAP head commit is failing builds and deployments](https://github.com/crosscloudci/crosscloudci/issues/40)

### What's Next: 
* [Feature] Add Kubernetes Release selector with Head Release in Test Environment
* [Feature] Sort Projects by CNCF Maturity Levels + Alpha ordering
* [Task] Start publishing documentation on "How to add new projects to cncf.ci"
* [Task] Update Kubernetes release version, as needed
* [Task] Update project release versions, as needed
* [Task] Resolve ONAP head commit issues
* [Presentations] KubeCon+CloudNativeCon EU [Intro to CNCF CI] and [Deep Dive on How to add a new project to CNCF CI]

### Roadmap:
* https://github.com/crosscloudci/crosscloudci/blob/master/ROADMAP.md




