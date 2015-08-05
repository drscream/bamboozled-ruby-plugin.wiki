## Overview

Remote agents work with the bamboozled-ruby-plugin.   This plugin adds both the `ruby` and `xvfb-run` capability types.  While auto-detection of these capabilities is the default on the remote agent, you may choose to setup shared capabilities manually as well.

## Installation
This guide assumes the installer jar to be retrieved to `/apps/bamboo-agent/bin` with the bamboo agent home directory to be `/apps/bamboo-agent` and the master server url to be `http://bamboo.acme.com/agentServer/`

1. Get the jar from the URL on the _install remote agent_ page

```bash
mkdir -p /apps/bamboo-agent/bin
cd /apps/bamboo-agent/bin
wget http://bamboo.acme.com/agentServer/agentInstaller/atlassian-bamboo-agent-installer-5.9.3.jar
```

2. Run the installer with arguments

```bash
java -Dbamboo.home=/apps/bamboo-agent -jar /apps/bamboo-agent/bin/atlassian-bamboo-agent-installer-5.9.3.jar http://bamboo.acme.com/agentServer/ 
# allow to start
# CTRL-C
```

3. Setup as a service

```bash
sudo ln -s /apps/bamboo-agent/bin/bamboo-agent.sh /etc/init.d/bamboo-agent
sudo update-rc.d bamboo-agent defaults
```

## FAQ and Gotchas

### Environment variable bug
As of 5.9.3, the remote agent's `bamboo-agent.sh` has a bug in the shell script (which was fixed by the original vendor over 3 years ago).  This will usually manifest with a complaint about a missing environment variable such as `HOME` in rspec:

```bash
WARNING: Unable to find ~/.rspec because the HOME environment variable is not set.
```

This has been [reported as BAM-16205](https://jira.atlassian.com/browse/BAM-16205). The workaround is to edit the `bamboo-agent.sh` and change `su -m $RUN_AS_USER` to `su - $RUN_AS_USER`.

### Auto-detection of agent server capabilities

I've found that if I add a new RVM gemset, capabilities will only show up if I restart the bamboo agent.  It may have a re-detection time, but it is quick and easy to restart with `sudo service bamboo-agent restart`