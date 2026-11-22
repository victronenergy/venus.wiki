
### Repositories

The main repo is [venus](https://github.com/victronenergy/venus): checkout, build and convenience scripts. `make fetch-all` clones the repos below into `./sources`.

Table is a snapshot per 2026-11-24. See below where to find the actuals.

| Repo | What it holds | Upstream | Branch for master | Branch for v3.8x |
|-|-|-|-|-|
| [venus](https://github.com/victronenergy/venus) | Build scripts and the configs | - | master | b3.80 |
| [meta-victronenergy](https://github.com/victronenergy/meta-victronenergy) | Victron conf files, recipes and bbappends; public | - | master | b3.80 |
| [meta-victronenergy-private](https://github.com/victronenergy/meta-victronenergy-private) | The same, for the packages that are not public | - | master | b3.80 |
| [meta-venus-backports](https://github.com/victronenergy/meta-venus-backports) | Newer versions of certain recipes than the OE version has, such as Node.js | - | scarthgap | b3.80 |
| [openembedded-core](https://github.com/victronenergy/openembedded-core) | Fork of OpenEmbedded-Core | openembedded/openembedded-core, scarthgap | scarthgap_venus_6 | b3.80 |
| [meta-openembedded](https://github.com/victronenergy/meta-openembedded) | Fork of meta-openembedded | openembedded/meta-openembedded, scarthgap | scarthgap_venus_6 | b3.80 |
| [bitbake](https://github.com/victronenergy/bitbake) | Fork of bitbake | openembedded/bitbake, 2.8 | scarthgap_venus2 | b3.80 |
| [meta-qt6](https://github.com/victronenergy/meta-qt6) | Qt 6 | code.qt.io/yocto/meta-qt6, 6.8.3 | 6.8.3-venus | b3.80 |
| [meta-swupdate](https://github.com/victronenergy/meta-swupdate) | Fork of meta-swupdate | sbabic/meta-swupdate, scarthgap | scarthgap_venus | b3.80 |
| [meta-lts-mixins-go](https://github.com/victronenergy/meta-lts-mixins-go) | Newer Go compiler; cloned as `sources/meta-lts-mixin-go` | git.yoctoproject.org/meta-lts-mixins, scarthgap/go | scarthgap/go | b3.80 |
| [meta-lts-mixins-rust](https://github.com/victronenergy/meta-lts-mixins-rust) | Newer Rust compiler; cloned as `sources/meta-lts-mixin-rust` | git.yoctoproject.org/meta-lts-mixins, scarthgap/rust | scarthgap/rust | b3.80 |

### Branches

* In venus, meta-victronenergy and meta-victronenergy-private the main branch is master. Other branches there are work in progress, abandoned work, or work waiting to go into master.
* Every repo in the table has a maintenance branch per major release, named `b<major.minor>`, such as `b3.80` for v3.81, v3.82 and so on. A fix goes into master first and is then backported to the maintenance branch. See [Maintenance releases](https://github.com/victronenergy/venus/blob/master/README.md#maintenance-releases) in the README of venus.
* The forks of upstream repos (openembedded-core, meta-openembedded, bitbake, meta-swupdate, meta-qt6 and the two mixins) should only contain commits from upstream. Only by exception do they carry a commit of ours, when there is no way to put the change in meta-victronenergy. Their Venus branches are named after the OE version, such as `scarthgap_venus_6`, and are updated from upstream regularly, also with `push -f`.
* The default branch that GitHub shows for some of these repos is not the one Venus builds from. Go by `repos.conf`.

### Where to find the actuals

The repos and branches that a build uses are listed in one file in the venus repo, `repos.conf`. That file is always right; the table below is a copy for reading, made on 22 November 2026.

* master: [configs/scarthgap/repos.conf](https://github.com/victronenergy/venus/blob/master/configs/scarthgap/repos.conf)
* a maintenance branch, such as v3.8x: [the same file on b3.80](https://github.com/victronenergy/venus/blob/b3.80/configs/scarthgap/repos.conf)

Each line has: the folder in `./sources`, the URL to fetch from, the URL to push to, the upstream URL (or `-`), the branch that is checked out, and the upstream branch. Which layers inside those repos are used is in [metas.whitelist](https://github.com/victronenergy/venus/blob/master/configs/scarthgap/metas.whitelist), next to it.


### The OE versions

Danny, Jethro, Rocko, Zeus, Dunfell and Scarthgap are versions of the Yocto Project; see their [releases page](https://wiki.yoctoproject.org/wiki/Releases). Venus OS used them in that order:

* Danny: the first CCGX builds.
* Jethro: from 2016.
* Rocko: default from March 2018.
* Zeus: default from January 2021.
* Dunfell: default from December 2021.
* Scarthgap: default from February 2025, and the version used now.

The version in use is the `CONFIG` default at the top of the [Makefile](https://github.com/victronenergy/venus/blob/master/Makefile) of venus.
