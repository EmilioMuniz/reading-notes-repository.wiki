The Capital One data breach from almost a year ago was one of the most devastating
data breaches of all time. A trusted financial services brand, Capital One has been a
leader in digital transformation within the banking industry and a sophisticated user
of cloud infrastructure. This major cloud data breach serves as a valuable lesson for
any organization storing confidential information in the cloud.
Soon after the breach was reported, unwarranted speculation spread on the internet,
including suggestions that a single product or a set of professional services could
have prevented such an attack. Taking advantage of information that has since
become available, Cloudneeti has updated this research note with a technical
illustration of the attack and possible ways to prevent such data breaches.
On July 29, 2019, the FBI arrested Paige A. Thompson (also known by the alias
“erratic”) for allegedly hacking into Capital One databases and stealing the data1
. CapitalOne disclosed the estimated the data loss at approximately 1 million Social
Insurance Numbers of Canadian credit card customers, about 140,000 Social Security
numbers and 80,000 linked bank account numbers of the credit card customers2
. AWS provided their assessment of the incident: "As Capital One outlined in their
public announcement, the attack occurred due to a misconfiguration error at the
application layer of a firewall installed by Capital One, exacerbated by permissions set
by Capital One that were likely broader than intended. After gaining access through
the misconfigured firewall and having broader permission to access resources, we
believe a SSRF attack was used (which is one of several ways an attacker could have
potentially gotten access to data once they got in through the misconfigured
firewall.