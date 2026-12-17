### Repositories and main branch

The main repo is [venus](https://github.com/victronenergy/venus): checkout, build and convenience scripts. `make fetch-all` clones the repos below into `./sources`.

Table is a snapshot per 2026-11-24. See below where to find the actuals.

| Repo | What it holds | Upstream | Branch for master |
|-|-|-|-|
| [venus](https://github.com/victronenergy/venus) | Build scripts and the configs | - | master |
| [meta-victronenergy](https://github.com/victronenergy/meta-victronenergy) | Victron conf files, recipes and bbappends; public | - | master |
| [meta-victronenergy-private](https://github.com/victronenergy/meta-victronenergy-private) | The same, for the packages that are not public | - | master |
| [meta-venus-backports](https://github.com/victronenergy/meta-venus-backports) | Recipes backported from newer OE branches | - | scarthgap |
| [openembedded-core](https://github.com/victronenergy/openembedded-core) | Fork | openembedded, scarthgap | scarthgap_venus_6 |
| [meta-openembedded](https://github.com/victronenergy/meta-openembedded) | Fork | openembedded, scarthgap | scarthgap_venus_6 |
| [bitbake](https://github.com/victronenergy/bitbake) | Fork | openembedded, 2.8 | scarthgap_venus2 |
| [meta-qt6](https://github.com/victronenergy/meta-qt6) | Qt 6 | code.qt.io, 6.8.3 | 6.8.3-venus |
| [meta-swupdate](https://github.com/victronenergy/meta-swupdate) | Fork | sbabic, scarthgap | scarthgap_venus |
| [meta-lts-mixins-go](https://github.com/victronenergy/meta-lts-mixins-go) | Newer Go compiler | meta-lts-mixins, scarthgap/go | scarthgap/go |
| [meta-lts-mixins-rust](https://github.com/victronenergy/meta-lts-mixins-rust) | Newer Rust compiler | meta-lts-mixins, scarthgap/rust | scarthgap/rust |

### Branches

* Every repo in the table has a maintenance branch per major release, named `b<major.minor>`, such as `b3.80` for v3.81, v3.82 and so on. A fix goes into master first and is then backported to the maintenance branch. See [Maintenance releases](https://github.com/victronenergy/venus/blob/master/README.md#maintenance-releases) in the README of venus.
* The forks of upstream repos (openembedded-core, meta-openembedded, bitbake, meta-swupdate, meta-qt6 and the two mixins) should only contain commits from upstream. Only by exception do they carry a commit of ours, when there is no way to put the change in meta-victronenergy (bbappends) or meta-venus-backports (changes we need that are only in newer OE branches). For example, when we want to change a class, it ends up being a commit of ours in these repos (openembedded-core or similar) because we can’t bbappend on-, nor override a class. The Venus branches of these upstream repos are named after the upstream version with a number: `scarthgap_venus_6`. These are updated from upstream regularly. And in case there are commits by us, we make a new branch, like _7, to prevent having to force push.
* The default branch that GitHub shows for some of these repos is not the one Venus builds from. Go by `repos.conf`.

### meta-venus-backports

Backports of recipes from newer versions of OE.

* Only versions that a branch of openembedded-core or meta-openembedded has. Any other version, such as a newer release of a line that OE has left, goes in `meta-alternatives` of meta-victronenergy. For example, the Node.js 24 recipe moved there when meta-oe master moved to 26, whilst we wanted the newest v24.
* Note that when Venus OS moves to a newer OE version, the layer gets a new branch, named after that version, such as `scarthgap`. Check then which backports to keep: only those that are newer than what that new OE version has.
* When the next LTS lacks a fix that Venus OS needs, send the fix upstream where possible.
* A backport is a cherry-pick of the upstream commit, with its hash in an `Upstream-Hash` line. `./backport.py <recipe>` in the venus repo makes them.

### Where to find the branches now in use

The repos and branches that a build uses are listed in one file in the venus repo, `repos.conf`. 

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
