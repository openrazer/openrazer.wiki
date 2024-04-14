# Only for the maintainer of this software!

## git repo stuff
* `export ver=3.1.0` / `set ver 3.4.0`
* Debian changelog (`dch -v $ver -D jammy -u high`)
* `bumpversion --allow-dirty major/minor/patch`
* `git commit -a -m "Release version $ver"`
* `git tag -s v$ver -m "$ver"`
* `git push`
* `git push origin HEAD:stable`
* `git push --tags`

## github stuff
* Create a release on github with a proper changelog
* Create a xz-compressed archive of the source:
* `git archive v$ver --prefix=openrazer-$ver/ | xz > openrazer-$ver.tar.xz`
* Upload the xz to the binary section

## launchpad stuff
* Import code on Launchpad (as it syncs every few hours)
https://code.launchpad.net/~openrazer/openrazer/+git/openrazer
* "Request builds" for stable
https://code.launchpad.net/~openrazer/+recipe/openrazer-stable

## alpine linux stuff
* update community/openrazer package (e.g. `abump openrazer-$ver` - use `--single` for Luca's script)

## OBS stuff
* `./UPDATE.sh $ver 0`
* `osc addremove`
* `osc commit`

(A copy of the OBS files are stored at https://github.com/openrazer/OBS-packaging)

## Website stuff
* `./scripts/update-device-list.sh`
* (Optional) Run `./scripts/watch.sh` and check http://localhost:4000

## Social media
* Post release announcement on Mastodon.