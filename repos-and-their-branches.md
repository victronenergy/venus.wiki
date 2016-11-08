### Repositories
The main repro is venus:
* [venus](https://github.com/victronenergy/venus): checkout, build and convenience scripts. It includes scripts to clone below mentioned repros into ./sources/

Repros that contain Victron conf files, recipes and bbappend files:
* [meta-victronenergy](https://github.com/victronenergy/meta-victronenergy): publicly hosted Victron packages
* [meta-victronenergy-private](https://git.victronenergy.com/ccgx/meta-victronenergy-private): privately hosted Victron packages
* [meta-ccgx](https://git.victronenergy.com/ccgx/meta-ccgx): an old repo, needs to be cleaned out and contents divided over the other repos

Cloned repos. Note that these repos should only contain commits coming from upstream. Only by exception there can be some commits from us because there is no way to put them somewhere in meta-victronenergy.
* [openembedded-core](https://github.com/victronenergy/openembedded-core): clone from openembedded/openembedded-core.
* [meta-openembedded](https://github.com/victronenergy/meta-openembedded): clone from openembedded/meta-openembedded. 
* [meta-fsl-arm](https://github.com/victronenergy/meta-fsl-arm): clone from Freescale/meta-fsl-arm. 

Lists of used repos and their branches is in [meta-venus/configs](https://github.com/victronenergy/venus/tree/master/configs).

### Branches
In most of above repos the main branch is master. Anything you'll find in other branches is either work in progress, abandoned work, or work pending to be included in master. 

Only the cloned repos, like openembedded-core and meta-openembedded, have a branch per Yocto version: danny_venus and jethro_venus. These are now and then rebased onto upstream jethro and then updated with push -f.

### Danny vs Jethro
Danny and Jethro are versions of the Yocto Project. See their [releases page](https://wiki.yoctoproject.org/wiki/Releases) for more info.

Danny is the Yocto version currently used for CCGX builds.

Jethro is the version that is used for the beaglebone builds.

Eventually we'll also move the CCGX over to Jethro. But that will need to be extensively tested first.

Once that's done, it's time to look to newer versions, since also Jethro is almost end of life already.