# IAM with AWS

## Notes on IAM and AWS
[reading on IAM](https://www.zscaler.com/resources/white-papers/capital-one-data-breach.pdf)
- Get Credentials: this command obtains whatever credentials are available to the user. in the attack the user was able to get a better security credential and elevate their role.
- List Buckets: this command lists files and folders in your directory. for the attack they were able to see all the files and folders after get credentials elevated their role.
- Download Files: this command does exactly what it says in its name. In the attack they were able to use the elevated role to download the company's files.
- the Web Application Firewall(WAF) was misconfigured allowing a server-side request to pass through so that the attacker can access an EC2 instance.
- scope permissions and havingg each EC2 instance have its own IAM role are a couple of the governance practices that would have helped prevent the attack. they would have been able to limit permissions and privatize all their files a bit more.

## things I want to know more about.
I would like to know if they found the guy and how. finding out who attackers are are probably the biggest interest I have right now.