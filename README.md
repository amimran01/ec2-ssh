# ec2-ssh

A command-line tool to easily SSH into AWS EC2 instances.

## Features

- Lists running EC2 instances
- Interactive interface with keyboard navigation
- Automatic SSH username detection based on OS (ec2-user, ubuntu, admin, etc.)
- Automatic security group update to allow your IP if needed
- AWS profiles and regions support

## Prerequisites

- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) configured
- [jq](https://stedolan.github.io/jq/download/)
- Valid AWS credentials

## Installation

```bash
# Clone the repo
git clone <repo-url>
cd aws-shell

# Make executable
chmod +x ec2-ssh

# (Optional) Install globally
sudo ln -s $(pwd)/ec2-ssh /usr/local/bin/ec2-ssh
```

## Usage

```bash
# Basic usage
./ec2-ssh

# Specify a region
./ec2-ssh -r eu-west-1

# Use an AWS profile
./ec2-ssh -p production

# Specify an SSH key
./ec2-ssh -k ~/.ssh/my-key.pem
```

## Navigation

| Key | Action |
|-----|--------|
| `↑` / `k` | Move up |
| `↓` / `j` | Move down |
| `Enter` | Connect |
| `q` | Quit |

## Options

| Option | Description |
|--------|-------------|
| `-h, --help` | Show help |
| `-r, --region` | AWS region |
| `-p, --profile` | AWS profile |
| `-k, --key` | SSH key path |
| `-v, --version` | Show version |

## Security Groups

If your public IP is not allowed in the instance's security group, the tool will offer to add it automatically (port 22, TCP).

## License

MIT
