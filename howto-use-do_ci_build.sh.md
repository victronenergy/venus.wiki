(this functionality requires access to the private Victron git server)

Typically Jeroen is the one who makes sure changing something for one machine doesn't break another machine. Everybody doing that themselves would greatly speed up the process of inclusion in master.

We have setup a build server, and one of its primary purposes is to efficiently check if all still builds for all machines and OE version (Danny, Jethro, etc) combinations. Also you’ll have access to the different rootfs.tar.gz files, to check if the right machine specific scripts and changes still end up in the right place. Follow below example to learn how to use it.

Build speed: besides that it makes an almost clean build, the other advantages
of the build server are (a) that its fast, and (b) that it uses the sstate
cache from the latest master build. Which means that usually it completes building
for all machines within 30 minutes or so.

```
# the mirror functionality between github.com/victronenergy/venus and
# git.victronenergy.com/mirrors/venus sucks, therefore the script will
# push directly to the mirror server instead. To make that work, add it
# as a remote:

git remote add builder git@git.victronenergy.com:mirrors/venus.git

# Then, checkout the CONFIG you want to adjust. Switch branches etc. Example:

$ ./repos branch
----------------- git branch -----------------------
sources/bitbake:
* 1.28

sources/meta-ccgx:
* WIP-bbb8

sources/meta-openembedded:
* jethro_venus

sources/meta-qt5:
* jethro_venus

sources/meta-swupdate:
* swupdate

sources/meta-victronenergy:
* WIP-bbe-rtl8723bu

sources/meta-victronenergy-private:
* WIP-bbb9

sources/openembedded-core:
* jethro_venus

# push stuff etc to WIP branches (!upstream). 
...

# Thereafter:
./do-ci-build.sh mva/WIP_bbb

# Note that that command will change all CONFIGs to use your WIP branches,
# so it gets checked for all configs and MACHINES. Then it force pushes to
# the remote named # 'builder'.
#
# NOTE: the script is wip, might do completely other things than advertised!
```

Once pushed, the CI will automatically start a build job; which you can track
here: https://git.victronenergy.com/mirrors/venus/pipelines.

And when the build is completed, its results are available here:
https://build-feeds.victronenergy.com/venus/.

And, after a complete build also the automatic test jobs start automatically,
of which you can track progress and result in the [venus-tests pipelines](https://git.victronenergy.com/venus-ci/venus-tests/pipelines).

To have a reproducible build, normally not required for test work, then don't
use the standard branches, since ofcourse new commits are added to, for example
the varius rocko_venus and master branches as Venus OS progresses. Instead, use
a specific branch for all the repo's:

```
matthijs@matthijs-virt-i686:/media/venusbuilds/venus-bbb$ ./repos checkout -b matthijs/bol5
----------------- git checkout -b matthijs/bol5 -----------------------

sources/bitbake:
Switched to a new branch 'matthijs/bol5'

sources/meta-java:
Switched to a new branch 'matthijs/bol5'

sources/meta-openembedded:
Switched to a new branch 'matthijs/bol5'

sources/meta-qt5:
Switched to a new branch 'matthijs/bol5'

sources/meta-swupdate:
Switched to a new branch 'matthijs/bol5'

sources/meta-victronenergy:
fatal: A branch named 'matthijs/bol5' already exists.

sources/meta-victronenergy-private:
fatal: A branch named 'matthijs/bol5' already exists.

sources/openembedded-core:
Switched to a new branch 'matthijs/bol5'

matthijs@matthijs-virt-i686:/media/venusbuilds/venus-bbb$ ./repos push --set-upstream origin matthijs/bol5
----------------- git push --set-upstream origin matthijs/bol5 -----------------------

sources/bitbake:
Total 0 (delta 0), reused 0 (delta 0)
To git@github.com:victronenergy/bitbake.git
 * [new branch]      matthijs/bol5 -> matthijs/bol5
Branch matthijs/bol5 set up to track remote branch matthijs/bol5 from origin.

sources/meta-java:
Total 0 (delta 0), reused 0 (delta 0)
To git@github.com:victronenergy/meta-java.git
 * [new branch]      matthijs/bol5 -> matthijs/bol5
Branch matthijs/bol5 set up to track remote branch matthijs/bol5 from origin.

sources/meta-openembedded:
Total 0 (delta 0), reused 0 (delta 0)
To git@github.com:victronenergy/meta-openembedded.git
 * [new branch]      matthijs/bol5 -> matthijs/bol5
Branch matthijs/bol5 set up to track remote branch matthijs/bol5 from origin.

sources/meta-qt5:
Total 0 (delta 0), reused 0 (delta 0)
To git@github.com:victronenergy/meta-qt5.git
 * [new branch]      matthijs/bol5 -> matthijs/bol5
Branch matthijs/bol5 set up to track remote branch matthijs/bol5 from origin.

sources/meta-swupdate:
Total 0 (delta 0), reused 0 (delta 0)
To git@github.com:victronenergy/meta-swupdate.git
 * [new branch]      matthijs/bol5 -> matthijs/bol5
Branch matthijs/bol5 set up to track remote branch matthijs/bol5 from origin.

sources/meta-victronenergy:
Branch matthijs/bol5 set up to track remote branch matthijs/bol5 from origin.
Everything up-to-date

sources/meta-victronenergy-private:
Branch matthijs/bol5 set up to track remote branch matthijs/bol5 from origin.
Everything up-to-date

sources/openembedded-core:
Total 0 (delta 0), reused 0 (delta 0)
To git@github.com:victronenergy/openembedded-core.git
 * [new branch]      matthijs/bol5 -> matthijs/bol5
Branch matthijs/bol5 set up to track remote branch matthijs/bol5 from origin.
```
