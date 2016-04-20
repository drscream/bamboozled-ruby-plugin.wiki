1. [Install the SDK](https://developer.atlassian.com/display/DOCS/Install+the+Atlassian+SDK+on+a+Linux+or+Mac+System)
1. Download and run bamboo the first time `atlas-run-standalone --product bamboo`.  (this takes a bit of time)
1. Open a browser to [http://localhost:6990/bamboo](http://localhost:6990/bamboo) to double check that you are running an instance successfully
1. `Ctrl+C` to stop it
1. Clone the repo `git clone https://github.com/alienfast/bamboozled-ruby-plugin.wiki.git`
1. `cd bamboozled-ruby-plugin`
1. Setup your eclipse or idea maven installation directory (check the output of `atlas-version` for path)
1. `atlas-mvn eclipse:eclipse` to [download/link dependencies to your eclipse](https://developer.atlassian.com/display/DOCS/Put+the+Final+Polish+on+the+Project+in+Eclipse#PuttheFinalPolishontheProjectinEclipse-Step2:GenerateEclipseconfigurationfiles) project.  See [full instructions for eclipse](https://developer.atlassian.com/display/DOCS/Set+Up+the+Eclipse+IDE+for+Linux) or [idea](https://developer.atlassian.com/display/DOCS/Configure+IDEA+to+use+the+SDK).  This takes a while but is primarily a one time thing.
1. `atlas-run` to startup bamboo with the plugin installed
1. [Use `fastdev` to avoid rebuilding the jar](https://developer.atlassian.com/display/DOCS/Put+the+Final+Polish+on+the+Project+in+Eclipse#PuttheFinalPolishontheProjectinEclipse-Step7:UsetheFastDev(fastdevelopment)feature) after changes?  [http://localhost:6990/bamboo/plugins/servlet/fastdev](http://localhost:6990/bamboo/plugins/servlet/fastdev)
1. Import the `formatting-standard.xml` into eclipse for a consistent formatting standard.  This will make diffs far easier to understand, instead of looking at formatting differences for spaces.
