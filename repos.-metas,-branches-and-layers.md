# Repos, metas, branches and layers

Repos we have that contain metas:
* meta-victronenergy: public Victron packages
* meta-victronenergy-private: private Victron packages
* meta-ccgx: an old repo, needs to be cleaned out and contents divided over the other repos
* meta-victronenergy-overlay: bbappends for packages from openembedded-core and meta-openembedded
* openembedded-core: clone from openembedded/openembedded-core. Should only contain commits coming from upstream. And, exceptionally!, changes that we require that we can't put in bbappends.
* meta-openembedded: clone from openembedded/meta-openembedded. Same rules as openembedded-core
* meta-fsl-arm: clone from Freescale/meta-fsl-arm. Same rules as openembedded-core

Other Venus related repos:
* venus: checkout, build and convenience scripts
* install: binaries, and some left over scripts
