* Update contributor list in `AUTHORS`: `git log --all --pretty="format:%an <%aE>" | sort -u`
* Update version in `meson.build` and `ChangeLog`
* Tag release, `git commit --all -m "Released x.y.z" && git tag -s sshfs-x.y.z -m "Tagged release"`
* Build tarball, `./make_release_tarball.sh`
* Test build:
  * `md build && (cd build && meson .. && ninja)`
  * `(cd build; python3 -m pytest test/)`
* Push to GitHub (don't forget tags!) and create release
* Write announcement to mailing list. Mention contributors.
