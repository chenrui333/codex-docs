---
source_type: 'learn'
source_area: 'learn_environments'
source_url: 'https://learn.chatgpt.com/docs/environments/dev-box'
source_kind: 'learn_markdown'
---

# Set up a dev box

Source: https://learn.chatgpt.com/docs/environments/dev-box

> For the complete documentation index, see [llms.txt](https://learn.chatgpt.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

Run Codex on a remote Linux development host while you use the desktop app on
your computer. A dev box provides a persistent environment for your repository,
dependencies, and tests. Codex's remote app server and tools run on the host;
your configured model service handles inference.

Use a dev box when your project needs dedicated compute, a Linux environment,
or access to resources in your private network. Choose host resources for your
builds and tests. With remotely hosted inference, the host doesn't need a GPU
to run the model.

For OpenAI-hosted execution, see
[Codex Cloud environments](https://learn.chatgpt.com/docs/environments/cloud-environments).

## Example: Amazon EC2

This example sets up a private Amazon EC2 instance with outbound internet access
through a NAT gateway and SSH over AWS Systems Manager Session Manager. You
manage the instance and its operating costs. The provisioning and network
settings in this example are specific to AWS.

### Before you start

Prepare the following:

- An AWS account and Region approved for the dev box.
- A private subnet with DNS resolution and an approved outbound HTTPS path.
  For this guide, the subnet routes outbound IPv4 traffic through a public NAT
  gateway in a separate egress subnet. If you need a new network, follow the [AWS NAT gateway setup guidance](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-scenarios.html) first.
- Codex access through an approved authentication method, such as ChatGPT
  sign-in, an OpenAI API key, or a supported model provider.
- The AWS CLI and Session Manager plugin on the computer running the desktop
  app, with an AWS identity authorized to connect to the instance.
- A current desktop app and the tools your project needs on Linux.

Configure both the developer's AWS identity and the instance role:

| Identity                   | Required access                                                                                                          |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Developer on your computer | Start and manage Session Manager connections to the intended instance, including the `AWS-StartSSHSession` document.     |
| EC2 instance role          | Systems Manager connectivity. Add other AWS permissions only when the selected workload or model provider requires them. |

Use an instance role with `AmazonSSMManagedInstanceCore`. Add permissions only for
AWS resources your workload needs. This instance role is separate from Codex
authentication. If you choose Amazon Bedrock for inference, follow its
[setup guide](https://learn.chatgpt.com/docs/amazon-bedrock) for the AWS permissions it needs.

### Architecture

> Illustration: In this Amazon EC2 example, the desktop app on your computer connects through AWS Systems Manager Session Manager. The SSM agent on the private EC2 host connects outward through a NAT gateway and internet gateway to the regional Session Manager service, which is outside the VPC. The EC2 host stores the repository and runs Codex tools, with no public address and encrypted EBS storage. Its private route table points to the NAT gateway in a separate egress subnet; that subnet's route table points to the internet gateway. The same outbound path carries task context over TLS to the configured model service. The NAT gateway's public Elastic IP is never assigned to EC2, and no EC2 dev box runs in the egress subnet.

The desktop app provides the interface. Codex's remote app server and tools run
on EC2. Repository files remain on the instance, and Codex sends task context to
the configured model service for inference.

The dev box has no public IP address. The NAT gateway's Elastic IP provides the
outbound IPv4 path; it isn't assigned to EC2. Session Manager carries SSH traffic
over outbound connections, so the dev box doesn't need an inbound SSH rule.
"Private" describes the host's network exposure: this design still accesses
public service endpoints through NAT. Data handling and inference location
follow the selected model service and account configuration.

### Launch the instance

In the EC2 console, launch an instance in the approved private subnet. These
settings provide a starting point; size the instance and storage for your project.

| Setting           | Configuration                                                                                                                                       |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Operating system  | Amazon Linux 2023, `x86_64`.                                                                                                                        |
| Instance type     | On-Demand `t3.xlarge`; review CPU credit settings for sustained builds.                                                                             |
| Root volume       | 50 GiB gp3 with encryption enabled.                                                                                                                 |
| Public addresses  | Disable public IPv4 assignment. Don't assign public IPv6 or an Elastic IP.                                                                          |
| Security group    | No inbound rules; permit the outbound HTTPS required by Systems Manager, Codex authentication, the configured model service, and development tools. |
| Instance profile  | The reviewed Systems Manager role, with more workload permissions only when needed.                                                                 |
| Instance metadata | Require IMDSv2.                                                                                                                                     |
| Shutdown behavior | Stop.                                                                                                                                               |

Select an SSH key pair and keep its private key on your computer. Choose
termination protection and the root volume's delete-on-termination behavior
according to your retention requirements. Keep credentials out of instance user
data.

The default Amazon Linux `ec2-user` account can use `sudo`. Processes on the host
may also get instance-role credentials through metadata, even with IMDSv2. Use a
restricted execution account and narrower permissions when your workload
requires stronger isolation, and verify the connection with that account.

### Verify the saved configuration

Open the launched instance's details and inspect the saved resources:

1. Confirm the intended VPC and private subnet. Inspect the subnet's effective
   route table, including a main-table association when no explicit association
   exists. Its default IPv4 route must point to the approved NAT gateway.
2. Confirm that the instance has no public IPv4, public IPv6, or Elastic IP.
3. Inspect every attached security group. Rules from another attached group can
   permit inbound access even if your dev box group has no inbound rules. Recheck
   after organizational provisioning completes and before connecting; automation
   can attach groups after the initial launch checks.
4. Confirm the instance profile, IMDSv2 setting, and encrypted root volume.
5. Confirm that Systems Manager reports the instance as online and that the SSH
   service, `sshd`, is active.

If organizational automation attaches a managed security group with inbound
rules, review its sources and protocols with the network owner before using the
host. Don't change a shared group or route table to resolve a setup mismatch
without its owner's authorization.

For connection requirements, see [Session Manager prerequisites](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-prerequisites.html).

### Configure SSH over Session Manager

On your computer, verify the tools and the AWS profile you will use for Session
Manager:

```bash snippet=setup reason="Check local tools and the AWS identity used by the SSH proxy"
aws --version
session-manager-plugin --version
aws sts get-caller-identity --profile devbox-admin --region us-east-1
```

Confirm that the returned account is the approved AWS account. Signing in to the
AWS console in a browser does not authenticate a separate CLI environment. Use
the same configured profile in the SSH configuration; it can differ from the
identity used for inference on EC2.

Add a concrete alias to `~/.ssh/config`. In this example, `devbox-admin` is the
local AWS profile and the private key is at `~/.ssh/codex-devbox.pem`. Get the
instance ID and Region from the verified EC2 instance details.

```ssh-config snippet=configuration reason="OpenSSH host configuration for SSH over Session Manager"
Host codex-devbox
    HostName i-0123456789abcdef0
    User ec2-user
    IdentityFile ~/.ssh/codex-devbox.pem
    IdentitiesOnly yes
    ProxyCommand aws ssm start-session --profile devbox-admin --region us-east-1 --target %h --document-name AWS-StartSSHSession --parameters portNumber=%p
```

Restrict the private key to its owner with
`chmod 400 ~/.ssh/codex-devbox.pem` and the configuration with
`chmod 600 ~/.ssh/config`. Inspect the resolved settings with
`ssh -G codex-devbox`.

If the desktop app can't find the AWS CLI or Session Manager plugin, use the
absolute AWS CLI path in `ProxyCommand` and provide a `PATH` containing the plugin
directory. Keep credentials out of the SSH configuration.

Before accepting the first SSH host key, open a trusted Session Manager shell
and run `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`. Compare the SHA256
fingerprint with the prompt from `ssh codex-devbox` on your computer. Stop if
they differ.

After connecting, run `whoami`. Expect `ec2-user` for this configuration. A
browser Session Manager shell may use `ssm-user`, which is a separate account.
Follow the [AWS SSH over Session Manager guide](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-getting-started-enable-ssh-connections.html) for transport and IAM details.

### Install and configure Codex on EC2

On EC2, install Git and the Codex CLI:

```bash snippet=setup reason="Install Git and the official Codex CLI on the EC2 host"
sudo dnf install -y git
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

Run the Codex installer as `ec2-user`, without `sudo`. Install your project's
language runtimes and build tools as needed. In a fresh login shell, verify the
installation:

```bash snippet=setup reason="Verify that a fresh remote login shell can find the installed tools"
command -v codex
codex --version
git --version
```

The desktop app uses the remote user's login shell to start the app server.

Authenticate Codex on EC2 using your approved method. For ChatGPT sign-in on a
headless host, run:

```bash snippet=setup reason="Start user-operated device-code authentication on the remote host"
codex login --device-auth
```

Your account or workspace must allow device-code authentication. If its policy
blocks device codes, use regular browser sign-in with an SSH-forwarded localhost
callback. On the computer with your browser, open a new SSH session:

```bash snippet=setup reason="Forward the remote browser sign-in callback over a loopback-only SSH tunnel"
ssh -L 127.0.0.1:1455:localhost:1455 codex-devbox
```

In that SSH session, run `codex login` and open the printed sign-in address in
your local browser. The callback travels through SSH, so EC2 needs no public listener or
inbound rule. See the [authentication guide](https://learn.chatgpt.com/docs/auth) for
API key sign-in and other supported methods.

Keep credentials in the intended remote user's credential store or approved
environment, and don't copy another host's Codex authentication cache. If you
choose Amazon Bedrock, follow the [Bedrock setup guide](https://learn.chatgpt.com/docs/amazon-bedrock)
for AWS credentials, model access, and Region settings. Bedrock isn't required
to use an EC2 dev box.

Start a new CLI session, open `/status`, and confirm the intended authentication
method, model provider, and model. Send a short test prompt. A successful reply
alone doesn't establish which account or provider handled it; check the client
status as well.

### Connect the desktop app and verify execution

In the desktop app, open **Settings > Connections > SSH**, add or enable
`codex-devbox`, and select a project folder on the remote host. For the first
check, create an empty folder such as `/home/ec2-user/codex-smoke`.

Start a new chat for that folder:

```text snippet=reference reason="A prompt for a scoped read-only remote connection check"
Run a read-only connection check using only:
pwd
id -un
codex --version
git --version

Report the outputs. Do not change files, make network requests,
or inspect credentials or instance metadata.
```

Expect the selected remote directory, `ec2-user`, and the installed Codex and Git
versions. Confirm the remote session's provider and model. Then select or clone
your real repository using its approved authentication method, complete a scoped
change, run the relevant tests, and review the diff.

For general remote-project behavior, see
[Connect to an SSH host](https://learn.chatgpt.com/docs/remote-connections#connect-to-an-ssh-host).

### Troubleshooting

| Symptom                                                | Check                                                                                                                                                                                                            |
| ------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Session Manager can't connect.                         | Verify the instance role, SSM Agent status, DNS, NAT route, outbound HTTPS, and the developer's session permissions.                                                                                             |
| Terminal SSH works, but the desktop app can't connect. | Check the concrete host alias, AWS profile, absolute executable paths, plugin `PATH`, and whether `codex` is available in the remote login shell.                                                                |
| The session reports `ssm-user`.                        | Confirm that you're in the SSH session and that the alias resolves to the intended Linux user.                                                                                                                   |
| Codex authentication or model requests fail.           | Check the selected authentication method, account access, model provider, model, credential availability on the remote host, and outbound connectivity. Follow the authentication guide for your sign-in method. |
| Builds or dependency downloads fail.                   | Check installed tools, storage, DNS, registry access, and approved egress controls before broadening permissions.                                                                                                |

### Stop or remove the dev box

Stop the instance when you don't need its compute. Stopping retains EBS volumes;
it doesn't remove the NAT gateway or its public IPv4 address. Budget for retained
storage, NAT availability and data processing, public IPv4, data transfer, and
any usage charges from your selected model service. See [NAT gateway pricing](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-pricing.html).

Before terminating the instance, preserve required repository changes and data,
and review which volumes termination will delete. Remove dedicated networking
only after confirming that no other workload uses it. Coordinate cleanup of
shared resources with their owner.

## Optional follow-up: Computer Use and the EC2 setup skill

After the manual connection works, [Computer Use](https://learn.chatgpt.com/docs/computer-use) can help
inspect the AWS console during a future setup if your desktop client supports
it. Complete sign-in and MFA yourself, and keep private keys on your computer.

Download the [EC2 setup skill bundle](https://cdn.openai.com/devhub/docs/codex/ec2-private-codex-devbox.zip)
and extract it under `~/.agents/skills/`. Keep the `references` folder beside
`private-ec2-development-host/SKILL.md`. Start a new Codex chat and invoke
`$private-ec2-development-host` to guide the setup of a later instance. See
[Build skills](https://learn.chatgpt.com/docs/build-skills) for discovery and customization.

You can use SSH and a Codex desktop project without Computer Use or the skill.
