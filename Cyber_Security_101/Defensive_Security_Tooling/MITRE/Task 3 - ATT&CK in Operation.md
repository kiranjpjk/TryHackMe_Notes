Now that you know what ATT&CK is and the kind of intelligence it contains, let’s take a closer look at how and why it’s used. With so much data available, how do organizations actually make sense of it all? Let’s explore how defenders, researchers, and red teams implement ATT&CK.

## Why ATT&CK Matters

ATT&CK provides cyber security professionals and organizations with a standard and consistent language for describing adversary behavior. In your cyber learning journey, you’ve probably seen the same action or technique referred to by several different names. By providing standard terminology and unique IDs, the framework makes it easier to compare data and incidents, enabling effective communication across the security community.

**Threat Intelligence and Defense**

Beyond improving communication, ATT&CK also helps bridge the gap between threat intelligence and defensive operations. A threat report might describe what an attacker did, but not how to turn that information into usable detection measures. Through mapping threat activity to TTPs, defenders can translate intelligence into real detection logic, queries, and playbooks. Later in the room, we will discuss some of the tools that MITRE has made available to support these efforts.

**Who Uses ATT&CK?**

ATT&CK is used across the cyber security industry. The table below highlights how various teams and professionals apply it in their daily work and how it supports offensive and defensive operations.

|Who|Their Goal|How They Use ATT&CK|
|---|---|---|
|Cyber Threat Intelligence (CTI) Teams|Collect and analyze threat information to improve an organization's security posture|Map observed threat actor behavior to ATT&CK TTPs to create profiles that are actionable across the industry|
|SOC Analysts|Investigate and triage security alerts|Link activity to tactics and techniques to provide detailed context for alerts and prioritize incidents|
|Detection Engineers|Design and improve detection systems|Map SIEM/EDR and other rules to ATT&CK to ensure better detection efforts|
|Incident Responders|Respond to and investigate security incidents|Map incident timelines to MITRE tactics and techniques to better visualize the attack.|
|Red & Purple Teams|Emulate adversary behavior to test and improve defenses|Build emulation plans and exercises aligned with techniques and known group operations|

## Mapping in Action

Let's say your organization has been the victim of an attack. In a post-incident scenario, it is crucial to analyze how the attack unfolded and map each stage in a structured format. This will allow your team to better prepare for future campaigns targeting your organization.

The group [Mustang Panda](https://attack.mitre.org/groups/G0129/) (G0129) has been mapped to a variety of ATT&CK techniques based on its years of attacking government entities, non-profits, and NGOs. Below, you can see that Mustang Panda prefers phishing techniques for initial access, persists via scheduled tasks, obfuscates files to evade defenses, and uses an ingress tool transfer for command and control. For the questions in this task, you will analyze Mustang Panda's dedicated page and associated [matrix](https://mitre-attack.github.io/attack-navigator//#layerURL=https%3A%2F%2Fattack.mitre.org%2Fgroups%2FG0129%2FG0129-enterprise-layer.json) using the ATT&CK Navigator.

![The MITRE ATT&CK matrix for the threat group Mustang Panda G0129.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1760615949921.svg)