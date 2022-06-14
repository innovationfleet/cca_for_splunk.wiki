For technical documentation, please refer to [README.md](https://github.com/innovationfleet/cca_for_splunk/blob/main/README.md)  
# Introduction to CCA for Splunk
**cca_for_splunk** - CCA (Continuous Configuration Automation) framework for Splunk - is built up by a set of well organized Ansible playbooks and roles that together covers common management tasks to support you throughout the whole lifecycle of your Splunk journey. Find the power in managing your environment with ease, giving you full control over all Splunk configuration settings, upgrades and app deployment!

If you already have or are planning to implement any of the [Splunks Validated Architectures](https://www.splunk.com/pdfs/technical-briefs/splunk-validated-architectures.pdf), which we strongly recommend that you read up on, we cover the required configuration for them out-of-the-box. They also serve as baselines to be used as a starting point for configuring custom architectures as well. 

Regardless if you have a single Splunk instance with just a couple of GB's of data or running several dedicated multisite Splunk Index and Search Head Clusters, each handling 10's of TB of data, CCA for Splunk scales with your needs. Finding yourself with requirements to handle multiple environments e.g. development, production, emea, apac or americas? There are no limits in the framework - create as many as you like, each of them will keep your Ansible inventory and settings separated in structured way. A split architecture of this automation framework stores all custom settings outside the cca_for_splunk repo. It will make it possible for you to track your own settings and apps in private repos.  


# Why CCA for Splunk?
Every organization that invest in Splunk do so to satisfy different needs with the objective of putting data to good use and create business value - in one way or another. Independent of what those objectives are, everyone working directly or indirectly with Splunk in the supportive organization to achieve those objective can benefit from implementing the CCA for Splunk Automation framework as a cornerstone of the Splunk operations. There is really something for everyone.

**Splunk Admins** have a great responsibility to keep the platform running and delivery a performant service. In practice this require to find and efficient way to manage all types of configurations while also keeping the Splunk Infrastructure secure and that the things like getting data in doesn´t become a bottleneck for the users of the platform. The ideas behind CCA for Splunk is very much derived from solving this equation in an efficient but secure and scalable way with our own experience from managing Splunk in large corporations. We know how hard it can be to keep up with all tasks in the day to day, follow all internal policies and external pressures while also keeping up with implementing new features that keeps coming from the Splunk ecosystem. With this framework in your hands, you can configure, upgrade, scale out, install and fully control all servers and apps in your Splunk Infrastructure in a standardized and automated way so the focus is on how to best create business value instead of looking for where to apply what setting.  

**Splunk Service Owners** have the responsibility to provide Splunk services that serves the every changing needs of your business. It can make a big difference having a Splunk infrastructures fully automated compared with one that is managed manually by many resources in your ability to meet the business demands. Many Service Owners find themselves fighting with long queues for data onboarding requests, incompatibility between apps and Splunk versions or issues scaling the platform to meet capacity and performance demands as they appear. Speed in adjusting to needs and quality of the services consumed both play a major factor in your ability is often Put this framework in the hands of your Splunk Admins to resolve bottlenecks and put your focus on adoption throughout the organization  

**Splunk Business owners** owning a business that utilizes Splunk to achieve data goals - and who may never ever directly work with the technology - do however have huge benefits of having your business incorporate CCA for Splunk. The theoretical benefits of any technology is limited by the practical operational efficiency of it. With this framework comes several clear advantages that can aid to fulfil business goals around Splunk due to the inherent benefits of standardization in terms of predictability by replacing manual labor with automation orchestration. All technologies effectiveness is a combination of it´s inherent potential and the trust in it where the former often is capped by the latter and speed, reliability and performance is the best way to build and keep trust of the long-run.

**Splunk App Developers** abilities to develop and create business value out of data requires not only deep understand in the target area of development and extensive SPL know-how - none of that matter without a performant data platform to work towards with access to the right data. With CCA for Splunk, the time to value development can be reduced significantly and works as a bases for self-services around both commission of new infrastructure for development instances and CI/CD pipe integration to push apps you´ve developed with full version control to deploy it with ease between instances in just seconds. Even if you never directly work with CCA for Splunk having it in the background of your organization will directly influence you Splunk experience and let your skills shine by producing more business value.

**Splunk Consultants** whole business idea is to help Splunk customers, and the best way to do that is to make the customers succeed. Doing manual administration of tedious tasks is at best dealing with the symptoms of inefficient operations an a short-term strategy. It comes with limited long-term value and carries obvious risks as it´s easily just viewed as a cost - not to mention it is boring. Do yourself and your customers a favor and invest in fully automated Splunk platform from the start. Any Splunk implementation is there to serve a set of business goals and administration of the technology itself serves no real business value - what does is to onboard more users use cases and invest your time and efforts in building solutions that turn data to real business value. 

# Features overview
The CCA for Splunk framework comes with an extensive set of Ansible playbooks and roles that helps administration of Splunk on multiple levels.

* **Change verification** - with the use of Ansible check-mode, all proposed changes to deployment can be verified before actually implemented.
* **Splunk Installation** - easy and controlled way to install Splunk with security enabled from the start.
* **Splunk Upgrade** - plan and perform upgrades methodically, efficiently and predictable with full control.
* **OS Configuration** - enable secure and optimized setting for host OS to compliment Splunk best practices.
* **Splunk Certificates** - distribute and control your own certificates for all Splunk services.
* **Splunk Security Enablement** - implement Splunk recommendations and best practices by default.
* **Splunk Data Onboarding** - control all sorts of data onboarding, from deployer configuration to HTTP Event Token management to add-ons like DB Connect fully configured after deployment.
* **Centralized App repository** - version controlled to handle the right app version for the right Splunk version, enable multi stage environment test and deploy schemes and easy knowledge bundle distribution. 
* **Centralized Configuration repository** - create and work towards an abstraction of the configuration of your Splunk environments. This enables modern software development approach.
* **Extension support**- extend CCA with new capabilities to cover niche or custom use cases further CCA for Splunk features set.


# Requirements
CCA for Splunk have pre-requirements in terms of Splunk version, OS version, Ansible version and certain supporting technologies.
For a full set of requirements, see [README.md](https://github.com/innovationfleet/cca_for_splunk/blob/main/README.md)  


# Setup
To setup CCA for Splunk, we have developed an Automation Readiness playbook that calculates a score of how well prepared the environment is to initiate CCA for Splunk in. This also provide a step-by-step installation schedule. For more information, see [automation_readiness.md](https://github.com/innovationfleet/cca_for_splunk/blob/main/automation_readiness.md)  


# Contact
For any technical questions we refer to the [README.md](https://github.com/innovationfleet/cca_for_splunk/blob/main/README.md), subsequent README's linked from it and the well commented code. 

If you find something like a bug in the code, feel free to explore [Issues](https://github.com/innovationfleet/cca_for_splunk/issues) and see if it is already acknowledged. Feel free to contribute your findings and any feature requests by contacting us at datatribe (at) se.orangecyberdefense.com and we will review it and provide feedback to your request. 

If you are interested in a commercial contact with the team behind the project, please visit [CCA for Splunk contact page here.](https://www.orangecyberdefense.com/se/cca-for-splunk)
 

  
