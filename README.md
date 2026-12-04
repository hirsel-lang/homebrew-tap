# Hirsel Homebrew tap

```sh
brew install hirsel-lang/tap/hirsel
brew test hirsel-lang/tap/hirsel
```

The formula installs the complete Hirsel release under `libexec`. The
`hirsel` symlink uses that directory to find the bundled packages and tools.

Linux x86-64 and arm64 are supported. The refresh workflow enables Apple
Silicon on macOS 26 or later after Hirsel publishes its signed archive and
the tap passes a native install test.

The tap checks for new GitHub releases hourly and can also refresh on demand.
It uses the highest published `vX.Y.Z` or `vX.Y.Z-pre` tag and checks the
archive digests against GitHub and `SHA256SUMS`. For a macOS attachment it also
reads `SHA256SUMS-macos` when present. The workflow tests the candidate on
every supported host before updating the formula. Once macOS is enabled, a
Linux-first release waits for its macOS attachment before advancing the tap.

To preview the formula locally:

```sh
python3 tools/refresh.py --output /tmp/hirsel.rb
diff -u Formula/hirsel.rb /tmp/hirsel.rb
```
