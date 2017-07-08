* Update contributor list in `AUTHORS`: `git log --all --pretty="format:%an <%aE>" | sort -u`
* Update version in `meson.build`, `configure.ac` and `ChangeLog`
* Update `configure` script: `autoreconf -i`
* Build tarball, `./configure && make dist`
* Extract tarball in temporary directory and test build
* Tag release, `git commit --all -m "Released x.y" && git tag -s sshfs-x.y -m "Tagged release"`
* Sign tarball, `gpg -sb --armor sshfs-x.y.tar.gz`
* Upload to GitHub
