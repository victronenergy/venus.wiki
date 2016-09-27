(draft! / work in progress!)

This functionality requires access to the private Victron git server.

Typically Jeroen is the one who makes sure changing something for one machine doesn't break the other. Everybody doing that themselves would greatly speed up the process of inclusion in master.

We have setup a build server, and one of its primary purposes is to efficiently check if all still builds on the other machines and OE version (Danny, Jethro, etc) combinations. Also you’ll have access to the different rootfs.tar.gz files, to check if the right machine specific scripts and changes still end up in the right place. Follow below example to learn how to use it.

```
# the mirror functionality between github.com/victronenergy/venus and
# git.victronenergy.com/mirrors/venus sucks, push directly to the mirror
# instead ;)

git remote add builder git@git.victronenergy.com:mirrors/venus.git

# checkout the CONFIG you want to adjust. Switch branches etc. Example:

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

# It will change all CONFIGs to use your WIP branches, so it gets checked
# for all configs and MACHINES. Then it force pushes to the remote named
# 'builder'.
#
# NOTE: the script is wip, might do completely other things than advertised!
```

After a successful build, all artifacts are available at:

https://build-feeds.victronenergy.com/venus/mva/WIP_bbb

See for example this one:

https://git.victronenergy.com/mirrors/venus/pipelines/805