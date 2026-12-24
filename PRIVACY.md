# Privacy

Keep personal data out of this repository: real names and email addresses, machine and
host names, home-directory paths, tokens, and your own arkd config file.

CI scans every push and pull request with `tools/privacy_scan.py` and
[Betterleaks](https://github.com/betterleaks/betterleaks). Commit with your GitHub noreply
address, or the scan fails.

To run the scans before each commit, turn on the hooks once per clone:

```sh
brew install betterleaks
git config core.hooksPath .githooks
```

The pre-push hook accepts only this repository as the remote. In a fork, leave the hooks off
and let CI do the scan.
