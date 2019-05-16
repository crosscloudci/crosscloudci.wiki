# CNCF CI Dashboard v2.4.0 Release Notes 

### V2 Goals:

V2 of the CNCF CI status dashboard -- cncf.ci -- will provide a third party validation of builds, deployments and end-to-end testing for CNCF’s Graduated and Incubating projects. The CNCF CI status dashboard continually validates each CNCF project, for any commit on stable and head, running on Kubernetes clusters which are provisioned to a bare metal environment. The results of each testing stage are published to the cncf.ci status dashboard.

Upcoming iterations of the CNCF CI status dashboard will focus on supporting a sustainable and scalable project ecosystem. To accelerate adding & maintaining projects on cncf.ci, the status dashboard will integrate with a project’s existing CI System and accept contributions from CNCF project maintainers. 

### Release Date:
* Tuesday, May 14, 2019

### What's New in v2.4.0:
* [Feature] Add Arm support to CNCF Graduated project: CoreDNS [#133](https://github.com/crosscloudci/crosscloudci/issues/133)
* [Feature] Add Arm support to CNCF Graduated project: Prometheus [#135](https://github.com/crosscloudci/crosscloudci/issues/135)
* [Feature] Add Arm support to CNCF Graduated project: Fluentd [#136](https://github.com/crosscloudci/crosscloudci/issues/136)
* [Styling] Update DESKTOP Test Environment dropdown to include a label, checkmark, and light grey hover [#139](https://github.com/crosscloudci/crosscloudci/issues/139)
* [Styling] Adjust height of footer [#139](https://github.com/crosscloudci/crosscloudci/issues/139)

### Known Issues with v.2.4.0: 
* Kubernetes Stable release version needs updated *after* kubeadm is implemented [#138](https://github.com/crosscloudci/crosscloudci/issues/138)
* README and FAQ to be updated on all repos
* ONAP head commit is failing builds and deployments [#40](https://github.com/crosscloudci/crosscloudci/issues/40)

### What's Next in v2.4.1+: 
* [Feature] Add Arm support to CNCF Graduated project: Envoy [#134](https://github.com/crosscloudci/crosscloudci/issues/134)
* [Feature] Add support to use kubeadm for bootstrapping K8s clusters on Packet [#100](https://github.com/crosscloudci/crosscloudci/issues/100)
* [Task] Update Kubernetes release version to v1.14 [#138](https://github.com/crosscloudci/crosscloudci/issues/138)
* [Presentations] KubeCon+CloudNativeCon EU [Intro to CNCF CI](https://sched.co/MPhL) and [Deep Dive on How to add a new project to CNCF CI](https://sched.co/MPj8)

### Later/In the backlog:
* [EPIC] Add support for external contributions to cncf.ci to accelerate adding + maintaining projects
  * [Task] Change how release details, build status, deployment status are updated
  * [Task] Add support for external contributions of end-to-end tests
  * [Task] Start publishing documentation on "How to add new projects to cncf.ci"
* [Task] Add + maintain Graduated and Incubating projects
* [Task] Update project release versions, as needed
* [Task] Resolve ONAP head commit issues
* [Feature] Add sub-headers to display projects by CNCF maturity levels + alpha ordering [#120](https://github.com/crosscloudci/crosscloudci/issues/120)
* [Feature] Add Stateful URLs per Test Environment [#142](https://github.com/crosscloudci/crosscloudci/issues/142)

### Roadmap:
* https://github.com/crosscloudci/crosscloudci/blob/master/ROADMAP.md

### How to Give Feedback: 
* Attend CI Working Group meetings on 4th Tuesdays at 11am Pacific Time 
[CNCF Public Events Calendar](https://www.cncf.io/community/calendar/)
* Join the #cncf-ci channel on slack.cncf.io 
* Subscribe to the CNCF CI Public Mailing List at https://lists.cncf.io/g/cncf-ci-public
* Create new issues on GitHub: [https://github.com/crosscloudci/crosscloudci/issues](https://github.com/crosscloudci/crosscloudci/issues)
* Follow on Twitter: [https://twitter.com/cncfci](https://twitter.com/cncfci)
* Connect at [KubeCon+CloudNativeCon EU](https://events.linuxfoundation.org/events/kubecon-cloudnativecon-europe-2019/)
