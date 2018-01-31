# Cross-Cloud CI project v0.2.0 Release Notes 

### Overview: 

The v0.2.0 release contains a comprehensive pipeline monolith which validates cross-project and cross-cloud interoperability by building any commit from master/stable, provisioning K8s to multiple clouds, deploying projects to the k8s clusters and running e2e tests.

Tests results are visible in the Gitlab pipeline graph view.


### Release Date: 
* August, 2017 

### Cross-Cloud Testing system:

This release uses the v1.0 stable release of the cross-cloud comprehensive pipeline.

Overview of the pipeline:

* Builds projects on commits
* Triggers K8s provisioning
* Deploys a project, e2e tests, and runs those tests

Results are shown in the GitLab Pipeline graph view.

### Projects / Clouds supported:

_Projects_
* Kubernetes
* CoreDNS
* Prometheus

_Clouds_
* AWS
* GCE
* GKE
* Packet

### Try it out:

[How to use cross-cloud](https://github.com/cncf/cross-cloud/blob/master/README.md#how-to-use-cross-cloud)

### Give feedback: 
* Attend CI Working Group meetings on 2nd and 4th Tuesday at 8am Pacific [CNCF Public Calendar](https://calendar.google.com/calendar/embed?src=linuxfoundation.org_o5avjlvt2cae9bq7a95emc4740%40group.calendar.google.com&ctz=America/Chicago) 
* Create issues on GitHub: [https://github.com/cncf/cross-cloud/issues](https://github.com/cncf/cross-cloud/issues)

### What's Next: 
* Clouds/Projects:
  * Azure, Fluentd 
* Stretch goals: 
  * Bluemix, Containerd, rkt 

