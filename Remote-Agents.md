## FAQ and Gotchas

### Environment variable bug
As of 5.9.3, the remote agent's `bamboo-agent.sh` has a bug in the shell script (which was fixed by the original vendor over 3 years ago).  This will usually manifest with a complaint about a missing environment variable such as `HOME` in rspec:

```bash
WARNING: Unable to find ~/.rspec because the HOME environment variable is not set.
```

This has been [reported as BAM-16205](https://jira.atlassian.com/browse/BAM-16205). The workaround is to edit the `bamboo-agent.sh` and change `su -m $RUN_AS_USER` to `su - $RUN_AS_USER`.