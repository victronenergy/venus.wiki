### Repos
Repos we have that contain metas:

* [meta-victronenergy](https://github.com/victronenergy/meta-victronenergy): public Victron packages
* [meta-victronenergy-private](https://github.com/victronenergy/meta-victronenergy): private Victron packages
* [meta-ccgx](https://git.victronenergy.com/ccgx/meta-ccgx): an old repo, needs to be cleaned out and contents divided over the other repos
* [meta-victronenergy-overlay](https://github.com/victronenergy/meta-victronenergy-overlay): bbappends for packages from openembedded-core and meta-openembedded
* [openembedded-core](https://github.com/victronenergy/openembedded-core): clone from openembedded/openembedded-core. Should only contain commits coming from upstream. And, exceptionally!, changes that we require that we can't put in bbappends.
* [meta-openembedded](https://github.com/victronenergy/meta-openembedded): clone from openembedded/meta-openembedded. Same rules as openembedded-core
* [meta-fsl-arm](https://github.com/victronenergy/meta-fsl-arm): clone from Freescale/meta-fsl-arm. Same rules as openembedded-core

Other Venus related repos:
* [venus](https://github.com/victronenergy/venus): checkout, build and convenience scripts
* [install](https://github.com/victronenergy/install): binaries, and some left over scripts

### Branches
Naming is based on Poky/OpenEmbedded releases.

* danny_venus: CCGX builds
* fido_venus: recent and now abandoned attempt of upgrading upwards from danny. Needs to be checked against jethro-venus and then deleted.
* jethro_venus: work in progress
* danny_venus_v1.40 and danny_venus_v1.40_todo: 

To make things simpler, the plan is to no longer maintain multiple branches such as danny_venus and jethro_venus in the repos that contain Victron application recipes: meta-victronenergy, meta-victronenergy-private and meta-ccgx. For those repos it would be nice to just have one branch, master, which works for building using both danny_venus as well as jethro or whatever-venus. And perhaps it is even possible to do the same with meta-victronenergy-overlay