![Delivery](https://cdn-images.tryhackme.com/user-uploads/5f04259cf9bf5b57aed2c476/room-content/5f04259cf9bf5b57aed2c476-1745943858065.svg)  

In the previous stage, the attacker prepared a tailored payload, and now, they need to find a suitable way to transmit it to the target environment. They can pick an appropriate delivery method using the information gathered from reconnaissance.

## Delivery: Examples

Attackers keep getting creative for the successful delivery of their exploit payload.

- **Phishing emails**: These emails usually contain malicious attachments but might use links to malicious downloads. File names play a significant role in this attack; `invoice.pdf.exe` might trick the target user, unlike `program.exe`.
- **Spear phishing emails** refer to a targeted attack where the emails are crafted to resemble legitimate communication from a source known or trusted by the recipient. For example, the sender’s name and email address are spoofed to appear as the recipient’s manager.
- **Malicious web links**: The attacker might host the exploit kits on public websites. Domain spoofing and URL shortening are also used to make the links appear less suspicious.
- **File-sharing platforms**: Attackers might upload malicious files to file-sharing web services, relying on people’s familiarity with the providers.
- **Malvertising**: The attackers show advertisements on legitimate websites to redirect users to the malicious page.
- **SMS Phishing (Smishing)**: The attacker sends text messages with malicious links or instructions to download malware.
- **Social engineering**: The attacker might convince an unsuspecting user to download and run a malicious program.
- **Physical means of delivery**: The malicious code might be saved on a USB flash memory and left in an accessible location. Another example is mailing an innocuous-looking DVD containing the malicious program. The attacker must always provide a convincing context, such as the DVD containing a catalogue of interest to the target personnel.

Many other tactics exist, and new ones are expected to emerge as new technologies become available and attackers become more sophisticated with time.

## Countermeasures Against Delivery: Examples

It is like a cyber arms race where the defence team must work against every delivery method they are aware of. The list starts with user training in cyber security awareness. The users are educated about safe browsing practices, phishing, and social engineering attacks. Going beyond user training, email and web filtering are the standard in many organisations. Web application firewalls (WAFs) are indispensable in blocking malicious files available via the web. Moreover, network monitoring and patch management become increasingly vital in large corporations. Many other defence tactics exist to break the attack chain and prevent the successful delivery of the malicious payload.