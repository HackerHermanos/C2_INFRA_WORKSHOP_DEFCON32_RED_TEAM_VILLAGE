# C2 Infrastructure Automation

DEF CON 32 | Red Team Village

This repository contains the Terraform and Ansible code from the DEF CON 32 Red Team Village workshop *New Skill Unlocked: C2 Infrastructure Automation*.

The four exercises show how an AWS command-and-control (C2) environment is represented in infrastructure as code.

[Workshop exercises](#workshop-exercises) · [Slides](https://docs.google.com/presentation/d/16QZhyyeSVlAqNl6Lin2Es68pUtSRrxMj/edit?usp=drive_link&ouid=113544216782604326804&rtpof=true&sd=true) · [Further reading](#further-reading) · [Hacker Hermanos](https://hackerhermanos.com/?utm_source=github&utm_medium=readme&utm_campaign=dc32-workshop)

<picture>
  <source media="(max-width: 600px)" srcset="./DC32_C2_Infrastructure_mobile.webp">
  <img src="./DC32_C2_Infrastructure.webp" alt="Workshop architecture. On the left, the target environment: a workstation behind a corporate VPN or proxy and three datacenter servers, all running the C2 implant, with lateral movement between the servers. The workstation and one server reach the public internet over HTTPS, which reaches CloudFront (Exercise 4) in the AWS red team account. CloudFront forwards over TLS to the redirector EC2 instance, which links over TLS to the C2 team server EC2 instance; both have Elastic IPs inside a VPC. On the right, red team operators on the operator VPN reach the team server over TLS and SSH and the redirector over SSH. Ingress is limited to target and operator IP addresses." width="880">
</picture>

## What you can learn

The workshop separates infrastructure provisioning from host configuration.

After reviewing the exercises, you should be able to:

- Explain which resources Terraform manages and which settings Ansible manages.
- Identify the AWS resources that incur charges.
- Identify network access controls that need independent verification.
- Recognize where credentials and infrastructure state require protection.

Defenders can also use the examples to study how infrastructure definitions relate to the cloud resources they investigate.

## Authorized use only

This repository contains offensive security training materials.

Use them only in an isolated lab or within the written scope of an authorized assessment. Confirm that your cloud provider permits the intended activity.

The workshop demonstrates network access controls. Review the security groups, authentication settings and resulting network exposure independently. The examples have no production-security guarantee.

## Workshop exercises

| Directory | Workshop material |
| --- | --- |
| [Exercise_1](./Exercise_1/) | Terraform definitions for an AWS VPC, security groups, SSH keys, one C2 team server and one redirector |
| [Exercise_2](./Exercise_2/) | Ansible configuration for the team server |
| [Exercise_3](./Exercise_3/) | Ansible configuration for the redirector |
| [Exercise_4](./Exercise_4/) | An AWS CloudFront distribution example |
| [Ansible_Roles](./Ansible_Roles/) | Shared Ansible roles |

The repository includes roles for Mythic, Sliver, Cobalt Strike, an Apache redirector with Let's Encrypt, Tailscale, Oh My Zsh and Oh My Tmux.

The presence of a role does not establish that its software is installed by default. Third-party software remains subject to its own license terms.

## Requirements

You can read the examples without an AWS account.

The workshop materials use Terraform, Ansible and AWS. Individual exercises may require additional software, service accounts or licenses; each exercise folder has its own README.

Keep credentials, private keys and Terraform state out of version control. Use separate lab credentials and protect any files that contain sensitive configuration.

## AWS costs and cleanup

AWS resources can incur charges while they exist. Set a budget alert before starting. A budget alert does not cap spending.

When you finish:

- Remove the resources created for the workshop.
- Verify that no unexpected billable resources remain.
- Revoke temporary credentials and service authorizations.
- Check your AWS billing dashboard for unexpected charges.

## Further reading

I write about red team infrastructure and the evidence it leaves behind at [Hacker Hermanos](https://hackerhermanos.com/?utm_source=github&utm_medium=readme&utm_campaign=dc32-workshop).

- [Traffic Filtering for C2 Redirectors](https://hackerhermanos.com/posts/traffic-filtering-c2-redirectors/?utm_source=github&utm_medium=readme&utm_campaign=dc32-workshop)
- [AWS IoT Core MQTT: A C2 Credential Measured in Years](https://hackerhermanos.com/posts/aws-iot-mqtt-red-teamer/?utm_source=github&utm_medium=readme&utm_campaign=dc32-workshop#detection-engineering-challenges) covers detection engineering and credential lifetime.

## Course

I'm developing **Red Team Infrastructure Specialist**, a paid, self-paced course that builds on this workshop. It does not award a certification or credential. I'll publish the syllabus and pricing on [Hacker Hermanos](https://hackerhermanos.com/?utm_source=github&utm_medium=readme&utm_campaign=dc32-workshop&utm_content=course) when they're ready.

## License

This repository is released under the [MIT License](./LICENSE). Third-party software is covered by its respective licenses.

## Author

Robert Pimentel, [Hacker Hermanos](https://hackerhermanos.com/?utm_source=github&utm_medium=readme&utm_campaign=dc32-workshop).

Originally presented at the DEF CON 32 Red Team Village.
