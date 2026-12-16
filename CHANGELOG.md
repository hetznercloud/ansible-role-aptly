# For the next release
  * **Markus Schade**
     * cast `aptly__api_enable` and `aptly__add_repo` to bool, as ansible-core 2.19+ fails on the string from e.g. `-e aptly__api_enable=true`

# Minor release v1.2.0 (2026-12-16)
  * **Johannes Starosta**
     * Reuse variables instead reloading values from configuration in publish_mirror function in aptly-mirror-update.py
  * **Jonas Keidel**
     * Use specified architectures

       Aptly seems to have issues determining the architecture if all packages
       are `all`. We can now specify the architectures.
  * **Markus Schade**
     * aptly-mirror-update: fail with the error message of the aptly API instead of a `KeyError`
     * aptly-mirror-update: delete a leftover `-old` snapshot before renaming, so an interrupted run does not make the mirror fail on that weekday from then on
     * aptly-mirror-update: force the deletion of a leftover `-old` snapshot, as a leftover of a child mirror can still be the source of a merged snapshot
     * aptly-mirror-update: look up a single snapshot instead of listing all snapshots, which fails while another mirror update deletes a snapshot
     * install: add the aptly repository as deb822 `/etc/apt/sources.list.d/aptly.sources` and remove the old `aptly.list`, requires ansible-core 2.15
     * install: read the distribution release from `ansible_facts`, as ansible-core 2.24 no longer injects facts as top-level variables
     * install: install `python3-requests` and `python3-yaml`, which the mirror update script needs
     * mirror: retry `aptly mirror edit` only while the mirror is locked, so other errors fail at once instead of after 100 retries
     * meta: add Ubuntu noble and Debian trixie to the platforms
     * ci: run the molecule tests with molecule 26 and ansible-core 2.22

*Released by Markus Schade*

# Patch Release v1.1.2 (2026-01-28)
  * **Johannes Starosta**
    * Use keyring file instead of apt-key due to deprecation/removal of apt-key in recent Debian and Ubuntu releases

*Released by Tan Siewert*

# Patch Release v1.1.1 (2025-12-05)
  * **Tan Siewert**
    * install: use new release repo

*Released by Tan Siewert*

# Minor Release v1.1.0 (2025-10-02)
  * **Tan Siewert**
    * mirror: skip "invalid" jinja on specific tasks
    * role: add support for ansible 12 / 2.19
  * **haelekuin**
    * install: add support for upstream debian/ubuntu repositories.

*Released by Tan Siewert*

# Patch Release v1.0.3 (2025-03-07)
  * **Tan Siewert**
    * repository: add missing publish_prefix option

*Released by Tan Siewert*

# Patch Release v1.0.2 (2025-01-13)
  * **jonas.keidel**
    * mirror: use curl instead of ansible.builtin.url
      
      Some keys are only available as binary and the echo lookup pipe does not
      work properly. Use curl instead.

*Released by Tan Siewert*

# Patch Release v1.0.1 (2023-12-18)
  * **Tom Siewert**
    * tasks: add missing tag for repository tasks

*Released by Tom Siewert*

# Major Release v1.0.0 (2023-07-13)
  * **Tom Siewert**
    * Import project from internal for OSS

*Released by Tom Siewert*
