# How-to
## Releasing
1. Update your master branch
2. Bump the version in Makefile
3. Update the CHANGELOG.md
4. [OPTIONAL] If you added/removed/edited flags, run `./logsearch -h` and update README.md with the output
5. Commit your changes and push to master
6. Run `make release`
7. Go to [Releases](https://github.com/gocardless/logsearch/releases) and Draft a new release - make sure you add the tar files under `release/` when doing your release
8. Go to [GoCardless Taps](https://github.com/gocardless/homebrew-taps), edit [logsearch formula](https://github.com/gocardless/homebrew-taps/blob/master/Formula/logsearch.rb) with the right version and sha256
