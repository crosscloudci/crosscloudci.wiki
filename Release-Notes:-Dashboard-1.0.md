# CI Status Dashboard v1.0.0 Release Notes 

### Overview: 
The CI Status Dashboard (cncf.ci) displays the interoperability of active CNCF projects, for any commit on stable and HEAD, for all supported cloud providers.

### Release Date: 
* Friday, January 26th, 2018 

### Status Dashboard Features:
* Shows status of 3 stages of Cross-cloud CI System: Build, Provision (cross-cloud) and App Deployments (cross-project)
* Refreshes at 3:00 am Eastern every day
* Supports dynamically adding/removing active clouds and projects  
* Displays status of 4 active CNCF projects
* Displays status of 5 active clouds
* Frontend uses Vue.js
* Backend API uses Elixir / Erlang

### Added: 
* v2.1.0 CI System update - Build, Cloud Provisioning (Cross-cloud), App Deployment (Cross-project) pipelines
* Dashboard Backend API integration with v2.1.0 CI System
* Integration tests
* Support for CNCF Projects
1.       * Kubernetes
1.       * Prometheus
1.       * CoreDNS
1.       * Linkerd
* Support for Cloud/Bare-Metal Providers
1.       * AWS
1.       * Azure
1.       * GCE
1.       * GKE
1.       * Packet

### Changes:
* Updated Linkerd logo and display name

### Try it out:
* Click on Project name/logo to open project repo URL
* Click on Build status badge to open CI system build job URL
vClick on Release Name to open project’s GitHub commit URL
* Click on Deployment status badge to open “provisioning/app-deploy” job URL

### Give feedback: 
* Attend CI Working Group meetings on 2nd and 4th Tuesday at 8am Pacific https://calendar.google.com/calendar/embed?src=linuxfoundation.org_o5avjlvt2cae9bq7a95emc4740%40group.calendar.google.com&ctz=America/Chicago 
* Create issues on GitHub: https://github.com/crosscloudci/crosscloudci/issues
* Follow the team on Twitter: https://twitter.com/crosscloudci

### Known Issues with v.1.0.0: 
* Google GCE network resources exceeded for Jan 30th 3am refresh
* CoreDNS upstream breaking change in commit 449bb1a
* Kubernetes master provisioning to GKE has been running after more than 7 hours

### Roadmap: 
* CI Dashboard v1.0.1
1.       * Release v2.1.1 of CI System
1.       * Start supporting ONAP on K8s running on AWS, Azure, GCE, GKE, Packet
1.       * Display ONAP on Dashboard Overview screen
1.       * Prepare demo for Mobile World Congress before Feb. 23
* Stretch goals: 
1.       * Support IBM Cloud
1.       * Support OpenStack

### Release Notes Prepared by:                
* Denver Williams denver@debian.nz
* Lucina Stricko lucina@vulk.coop
* Taylor Carpenter taylor@vulk.coop
