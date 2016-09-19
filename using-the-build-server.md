(requires access to Victron's private git server)

Typically Jeroen is the one who makes sure changing something for one machine doesn't break the other. Everybody doing that themselves a bit more would greatly speed up the process of inclusion in master.

We have setup a build server, and one of its primary purposes is to efficiently check if all still builds on the other machines. Also you’ll have access to the different rootfs.tar.gz files, to check if the right machine specific scripts and changes still end up in the right place. Follow below example to learn how to use it.


As an example, I several changes, in WIP branches and other branches.
```
$ ./repos branch
----------------- git branch -----------------------

sources/bitbake:
* 1.28
  danny_venus

sources/meta-ccgx:
* WIP-bbb8
  master
  swupdate-bbb

sources/meta-openembedded:
  danny_venus
* jethro_venus

sources/meta-qt5:
* jethro_venus
  master

sources/meta-swupdate:
  master
* swupdate

sources/meta-victronenergy:
  WIP-add-accesspoint
  WIP-bbb9
* WIP-bbe-rtl8723bu
  WIP-use-eeprom-on-cape
  master
  swupdate-bbb

sources/meta-victronenergy-private:
  WIP-bbb8
* WIP-bbb9
  master

sources/openembedded-core:
  danny_venus
* jethro_venus
  master
```

To make the build server use those, they need to be stored in the /configs/[machine]/repos.conf file. So, do that, and check the differences:
```
$ make update-repos.conf 
----------------- git-show-remote.sh $repo >> /media/venusbuilds/wipbbbjethro/conf/repos.conf -----------------------

sources/bitbake:

sources/meta-ccgx:

sources/meta-openembedded:

sources/meta-qt5:

sources/meta-swupdate:

sources/meta-victronenergy:

sources/meta-victronenergy-private:

sources/openembedded-core:

$ git diff
diff --git a/configs/jethro/repos.conf b/configs/jethro/repos.conf
index 672ae2c..16c530b 100644
--- a/configs/jethro/repos.conf
+++ b/configs/jethro/repos.conf
@@ -1,8 +1,8 @@
 sources/bitbake https://github.com/victronenergy/bitbake.git git@github.com:victronenergy/bitbake.git https://github.com/openembedded/bitbake 1.28 upstream/1.28
-sources/meta-ccgx git@git.victronenergy.com:ccgx/meta-ccgx.git git@git.victronenergy.com:ccgx/meta-ccgx.git - master origin/master
+sources/meta-ccgx git@git.victronenergy.com:ccgx/meta-ccgx.git git@git.victronenergy.com:ccgx/meta-ccgx.git - WIP-bbb8 origin/WIP-bbb8
 sources/meta-openembedded https://github.com/victronenergy/meta-openembedded.git git@github.com:victronenergy/meta-openembedded.git https://github.com/openembedded/meta-openembedded.git jethro_venus origin/jethro
 sources/meta-qt5 https://github.com/victronenergy/meta-qt5.git git@github.com:victronenergy/meta-qt5.git https://github.com/meta-qt5/meta-qt5.git jethro_venus upstream/jethro
-sources/meta-swupdate https://github.com/victronenergy/meta-swupdate.git git@github.com:victronenergy/meta-swupdate.git https://github.com/sbabic/meta-swupdate.git master origin/master
-sources/meta-victronenergy https://github.com/victronenergy/meta-victronenergy.git git@github.com:victronenergy/meta-victronenergy.git - master origin/master
-sources/meta-victronenergy-private git@git.victronenergy.com:ccgx/meta-victronenergy-private.git git@git.victronenergy.com:ccgx/meta-victronenergy-private.git - master origin/master
-sources/openembedded-core https://github.com/victronenergy/openembedded-core.git git@github.com:victronenergy/openembedded-core.git https://github.com/openembedded/openembedded-core.git jethro_venus origin/jethro
+sources/meta-swupdate https://github.com/victronenergy/meta-swupdate.git git@github.com:victronenergy/meta-swupdate.git https://github.com/sbabic/meta-swupdate.git swupdate origin/swupdate
+sources/meta-victronenergy https://github.com/victronenergy/meta-victronenergy.git git@github.com:victronenergy/meta-victronenergy.git - WIP-bbe-rtl8723bu origin/WIP-bbe-rtl8723bu
+sources/meta-victronenergy-private git@git.victronenergy.com:ccgx/meta-victronenergy-private.git git@git.victronenergy.com:ccgx/meta-victronenergy-private.git - WIP-bbb9 origin/WIP-bbb9
+sources/openembedded-core https://github.com/victronenergy/openembedded-core.git git@github.com:victronenergy/openembedded-core.git https://github.com/openembedded/openembedded-core.git jethro_venus origin/jethro_venus
```

To have the build server use these branches, make a branch of the venus repo, and push it to a clone of git.victronenergy.com/mirrors/venus.

This /mirrors/venus/ repo automatically syncs itself with github.com/victronenergy/venus. Which is a nice feature, but the sync runs on an interval. And I don't have enough patience to wait an hour before the build starts. So, that's why I cloned it into /mvader/venus/.
```
$ git checkout -b WIP-rtl8723bu
M	configs/jethro/repos.conf
Switched to a new branch 'WIP-rtl8723bu'

$ git commit -a -m "WIP use rtl8723bu branches for jethro builds"
[WIP-rtl8723bu ac66dd8] WIP use rtl8723bu branches for jethro builds
 1 file changed, 5 insertions(+), 5 deletions(-)

$ git push gitlab/mvader/venus 
Counting objects: 5, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (5/5), done.
Writing objects: 100% (5/5), 515 bytes | 0 bytes/s, done.
Total 5 (delta 4), reused 0 (delta 0)
remote: 
remote: Create merge request for WIP-rtl8723bu:
remote:   https://git.victronenergy.com/mvader/venus/merge_requests/new?merge_request%5Bsource_branch%5D=WIP-rtl8723bu
remote: 
To git@git.victronenergy.com:mvader/venus.git
   c043b75..ac66dd8  WIP-rtl8723bu -> WIP-rtl8723bu
```

Now, the build server will have started to execute its ci scripts against the last commit which was pushed.

To follow the progress, navigate to the pipelines page of that repo, `https://git.victronenergy.com/mvader/venus/pipelines` in my case, and click the last commit. You'll see this:

![image](https://cloud.githubusercontent.com/assets/5200296/18631933/122fa330-7e75-11e6-8c8a-9e9f56680b77.png)

Then, click the running button to see the progress:

![image](https://cloud.githubusercontent.com/assets/5200296/18631955/3a7beeac-7e75-11e6-9a7e-6f26289780ab.png)

And from there on wards, you can click on the builds to see the full build output, and also download the end results, etc.

Now just be patient, go do something else, and check back later to see the results of the build.

To see the details of what it executes, look at .gitlab-ci in the venus-root folder.