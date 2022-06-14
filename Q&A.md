### Does CCA for Splunk cover Universal Forwarder management?  
**Answer:** Splunk Universal Forwarder management depends is still best managed via a deployment server that hosts a serverclass.conf and related apps for data inputs and configuration. CCA for Splunk can easily manage all deployment-apps and the serverclass.conf. 
Normally the Splunk operational team has no reach to servers or workstations to manage Splunk UF's directly which are a good security practise.  
  
### Can I contribute to the cca_for_splunk github project?  
**Answer:** We treat this repo as a critical infrastructure project and will accept contribution but not through pull request, a process similar to the one used for the linux kernel is being reviewed where contributions would be through git patch files. 
  
### Can I opt-out from CCA for Splunk after initialized?  
**Answer:** While cca_for_splunk does solve many of your Splunk operational challenges it leaves no dependencies behind. Apps are stored on correct locations on the individual servers, cluster mangers, search head deployers and deployment servers. Conf files can be left as is and managed separately.
  
### How do I report a bug?  
**Answer:** Contact us at datatribe (at) se.orangecyberdefense.com
If you can, provide us with full output of the execution of the automation_readiness_cca_manager.yml
Take time and write up a good description of the problem, what you think the problem can be and how you can help testing a correction.
  
### Can I submit feature requests?  
**Answer:** Contact us at datatribe (at) se.orangecyberdefense.com and we will review it and provide feedback to your request.
  