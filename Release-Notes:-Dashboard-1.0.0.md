# CI Status Dashboard v1.0.0 Release Notes 

### Overview: 
The [CNCF Cross-cloud Dashboard](http://cncf.ci/#/) displays the interoperability of active CNCF projects, for the latest commit on Stable and Head, for all supported cloud providers. The Dashboard is updated daily at 3AM Eastern Time.

### Release Date: 
* Friday, January 26th, 2018 

### Status Dashboard Features:
* Shows status of 3 stages of Cross-cloud CI System: Build, [Cloud Provisioning (cross-cloud)](https://github.com/crosscloudci/cross-cloud) and [App Deployments (cross-project)](https://github.com/crosscloudci/cross-project)
* Refreshes at 3:00 am Eastern every day
* Supports dynamically adding/removing active clouds and projects  
* Displays status of 4 active CNCF projects
* Displays status of 5 active clouds
* Frontend uses Vue.js
* Backend API uses Elixir / Erlang

### Added: 
* v2.1.0 CI System update - Build, [Cloud Provisioning (cross-cloud)](https://github.com/crosscloudci/cross-cloud), [App Deployments (cross-project)](https://github.com/crosscloudci/cross-project) pipelines
* Dashboard Backend API integration with v2.1.0 CI System
* Integration tests
* Support for CNCF Projects
  * Kubernetes
  * Prometheus
  * CoreDNS
  * Linkerd
* Support for Cloud/Bare-Metal Providers
  * AWS
  * Azure
  * GCE
  * GKE
  * Packet

### Changes:
* Updated Linkerd logo and display name

### Try it out:
* Click on Project name/logo to open project repo URL
* Click on Build status badge to open CI system build job URL
* Click on Release Name to open project’s GitHub commit URL
* Click on Deployment status badge to open “provisioning/app-deploy” job URL

### Give feedback: 
* Attend CI Working Group meetings on 2nd and 4th Tuesday at 8am Pacific [CNCF Public Calendar](https://calendar.google.com/calendar/embed?src=linuxfoundation.org_o5avjlvt2cae9bq7a95emc4740%40group.calendar.google.com&ctz=America/Chicago) 
* Create issues on GitHub: [https://github.com/crosscloudci/crosscloudci/issues](https://github.com/crosscloudci/crosscloudci/issues)
* Follow the team on Twitter: [https://twitter.com/crosscloudci](https://twitter.com/crosscloudci)

### Known Issues with v.1.0.0: 
* Google GCE network resources exceeded for Jan 30th 3am refresh
* CoreDNS upstream breaking change in commit 449bb1a
* Kubernetes master provisioning to GKE has been running after more than 7 hours
* README and FAQ to be updated
* Enable https on [cncf.ci](http://cncf.ci/#/)
* Transfer ownership of domain name [cncf.ci](http://cncf.ci/#/) to LF
* Add link to [GitHub repo](https://github.com/crosscloudci/crosscloudci) on [cncf.ci](http://cncf.ci/#/)

### Roadmap: 
* CI Dashboard v1.0.1
  * Release v2.1.1 of CI System
  * Start supporting ONAP on K8s running on AWS, Azure, GCE, GKE, Packet
  * Display ONAP on Dashboard Overview screen
  * Prepare demo for Mobile World Congress before Feb. 23
* Stretch goals: 
  * Support IBM Cloud
  * Support OpenStack

### Release Notes Prepared by:                
* Denver Williams [denver@debian.nz](mailto:denver@debian.nz)
* Lucina Stricko [lucina@vulk.coop](mailto:lucina@vulk.coop)
* Taylor Carpenter [taylor@vulk.coop](mailto:taylor@vulk.coop)
