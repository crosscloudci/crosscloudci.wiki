# CNCF CI Dashboard v2.6.2 Release Notes 

### V2 Goals:

V2 of the CNCF CI status dashboard -- cncf.ci -- will provide a third party validation of builds, deployments and end-to-end testing for CNCF’s Graduated and Incubating projects. The CNCF CI status dashboard continually validates each CNCF project, for any commit on stable and head, running on Kubernetes clusters which are provisioned to a bare metal environment. The results of each testing stage are published to the cncf.ci status dashboard.

Upcoming iterations of the CNCF CI status dashboard will focus on supporting a sustainable and scalable project ecosystem. To accelerate adding & maintaining projects on cncf.ci, the status dashboard will integrate with a project’s existing CI System and accept contributions from CNCF project maintainers. 

### Release Date:
* Wednesday, October 9, 2019

### What's New in v2.6.2:
* [Enhancement] Radio button ordering on cncf.ci [#186](https://github.com/crosscloudci/crosscloudci/issues/186)
* [Software update] Update Vue.js on https://github.com/crosscloudci/ci-dashboard [#167](https://github.com/crosscloudci/crosscloudci/issues/167)
* [Software update] update node on https://github.com/crosscloudci/ci-dashboard and ci-status-repository [#171](https://github.com/crosscloudci/crosscloudci/issues/171)
* [Hardware update] arm64 ci failing due to c1.large.arm inventory in NRT1 [#198](https://github.com/crosscloudci/crosscloudci/issues/198)
* [CI Refactor] Create a cncf.ci K8s-infra provisioning CLI tool [#154](https://github.com/crosscloudci/crosscloudci/issues/154)
* [CI Refactor] Create a kubespray plugin for the cncf.ci K8s provisioning wrapper [#155](https://github.com/crosscloudci/crosscloudci/issues/155)

### Known Issues with v2.6.2:
* README and FAQ to be updated on all repos
* ONAP head commit is failing builds and deployments [#40](https://github.com/crosscloudci/crosscloudci/issues/40)
* Resolve disabled git mirroring in Gitlab - caused by expired Enterprise license [#149](https://github.com/crosscloudci/crosscloudci/issues/149)

### What's Next in v3.0.0+: 
* [EPIC] CI Refactor: Add support to use kubeadm for bootstrapping K8s clusters on Packet [#100](https://github.com/crosscloudci/crosscloudci/issues/100)
* [CI Refactor] Enable new Test Environment provisioning (and disable [cross-cloud K8s provisioner](https://github.com/crosscloudci/cross-cloud)) [#181](https://github.com/crosscloudci/crosscloudci/issues/181)
* [CI Refactor] Update Kubernetes release version to latest Stable [#138](https://github.com/crosscloudci/crosscloudci/issues/138)


### Later/In the backlog:
* [Adding new project] add Linkerd 2.x app deploy details from Travis CI [#175](https://github.com/crosscloudci/crosscloudci/issues/175)
* [CI Refactor] Create a kind plugin for the cncf.ci K8s provisioning wrapper (secondary) [#158](https://github.com/crosscloudci/crosscloudci/issues/158)
* [Adding new Project] Create project-configuration and GitLab project for Jaeger [#185](https://github.com/crosscloudci/crosscloudci/issues/185)
* [Adding new Project] Create project-configuration and GitLab project for Vitess [#184](https://github.com/crosscloudci/crosscloudci/issues/184)
* [Adding new Project] Create project-configuration and GitLab project for NATS [#183](https://github.com/crosscloudci/crosscloudci/issues/183)
* [Adding new project] Continue publishing documentation on "How to add new projects to cncf.ci"
* [Adding new project] Add end-to-end tests
* [Enhancement] clicking on Build Status badge should redirect user to Build job on Travis CI [#182](https://github.com/crosscloudci/crosscloudci/issues/182)
* [Feature] Add Stateful URLs per Test Environment [#142](https://github.com/crosscloudci/crosscloudci/issues/142)
* [Task] Resolve ONAP head commit issues

### Roadmap:
* https://github.com/crosscloudci/crosscloudci/blob/master/ROADMAP.md

### How to Give Feedback: 
* Attend CI Working Group meetings on 4th Tuesdays at 12pm Pacific Time 
[CNCF Public Events Calendar](https://www.cncf.io/community/calendar/)
* Join the #cncf-ci channel on slack.cncf.io 
* Subscribe to the CNCF CI Public Mailing List at https://lists.cncf.io/g/cncf-ci-public
* Create new issues on GitHub: [https://github.com/crosscloudci/crosscloudci/issues](https://github.com/crosscloudci/crosscloudci/issues)
* Follow on Twitter: [https://twitter.com/cncfci](https://twitter.com/cncfci)
