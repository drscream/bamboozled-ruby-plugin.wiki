1. [Install the SDK](https://developer.atlassian.com/display/DOCS/Install+the+Atlassian+SDK+on+a+Linux+or+Mac+System)
2. Download and run bamboo the first time `atlas-run-standalone --product`.  (this takes a bit of time)
3. Open a browser to http://localhost:6990/bamboo to double check that you are running an instance successfully
4. `Ctrl+C` to stop it
5. Clone the repo
6. `cd bamboozled-ruby-plugin`
6. `atlas-mvn eclipse:eclipse` to [download/link dependencies to your eclipse](https://developer.atlassian.com/display/DOCS/Put+the+Final+Polish+on+the+Project+in+Eclipse#PuttheFinalPolishontheProjectinEclipse-Step2:GenerateEclipseconfigurationfiles) project.  See [full instructions for eclipse](https://developer.atlassian.com/display/DOCS/Set+Up+the+Eclipse+IDE+for+Linux) or [idea](https://developer.atlassian.com/display/DOCS/Configure+IDEA+to+use+the+SDK).
7. Setup your eclipse or idea maven installation directory (check the output of `atlas-version` for path)
7. `atlas-run` to startup bamboo with the plugin installed

...

PROFIT (more to come)
