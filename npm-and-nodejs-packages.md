This page contains various details on how the Venus OS build system handles npm and nodejs recipes, and especially the shrinkwrap file.

Everything described here applies to all recipes using the [npm-online-install.bbclass](https://github.com/victronenergy/meta-victronenergy/blob/master/meta-third-party/classes/npm-online-install.bbclass). At this moment, these are:

- node-red
- node-red-contrib-victron
- signalk-server
- victron-vrm-api

A complete list can always be updated by a simple grep over a Venus OS build system tree.

### How to update npm-shrinkwrap

There is a special bitbake task for it, its used like this:
```
bitbake -c update_shrinkwrap node-red
```

This was added [here](https://github.com/victronenergy/meta-victronenergy/commit/0168a5b63adaf145b16ef97b60ddbb93be294d5a)

Note that for signalk-server, because there are patches in the recipe, a small work-around is (or was) needed. To know if its no longer needed, just try without building it before running update_shrinkwrap:

```
[first update the recipe, patches, whatever]
bitbake -c cleanall
bitbake signalk-server    <- this one likely errors out, but is here for purpose of applying patches that are in the recipe 
bitbake -c update_shrinkwrap signalk-server
bitbake signalk-server
[now double check installed versions]
```

### Caveats about npm and shrinkwrap and such

1) Don't clone from github to make npm-shrinkwraps!

Beware that cloning the signalk repo from github and then installing and making the npm-shrinkwrap doesn't work and results in issues when building Venus in OE and or only thereafter: signalk-server doesn't run, complaining of missing `server-api` package and more.

Cloning from github and npm installing results in symlinking to the modules under packages because it uses npm workspaces - mechanism for monorepo = multiple different modules that are interconnected to facilitate developing features that span the sk server proper and the modules it uses

For further info, see also this issue: https://github.com/victronenergy/venus/issues/1298.

2) When making shrinkwraps by hand, do it in the OE build.

Why? Because for example, different versions of npm result in different layouts of npm-shrinkwrap.json

### how does Venus OS build an npm package?

The npm class in OE was so slow, that we made a new implementation, see here:
https://github.com/victronenergy/meta-victronenergy/blob/master/meta-third-party/classes/npm-online-install.bbclass

So, any recipe using that class, is built using the code in that file.


### npm-shrinkwrap.json and package.json

Each recipe should contain an npm-shrinkwrap.json.

The purpose of having that is having installable builds. Instead of whenever doing a Venus OS build, having the npm installer take the latest versions of all packages according to limitations defined in the package.json file.

If a recipe doesn't have a npm-shrinkwrap.json file, the Venus OS build will fail with a warning about it being missing.

Some work was done to make that work right, see:
- https://github.com/victronenergy/meta-victronenergy/commit/ae19f3d12abe9e330ac8feea3cd825c50b07699e
- https://github.com/victronenergy/venus/issues/1129
