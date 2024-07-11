This page contains various details on how to handle npm and nodejs recipes.

### Example log of making a new npm-shrinkwrap

```
git clone https://github.com/SignalK/signalk-server.git
cd ./signalk-server
wget https://raw.githubusercontent.com/victronenergy/meta-victronenergy/master/meta-third-party/recipes-extended/signalk-server/signalk-server/add-venus-os-preinstalled-plugins.patch
git apply ./add-venus-os-preinstalled-plugins.patch
npm install --production
npm shrinkwrap
```
Now there will be a npm-shrinkwrap.json file, that can be copied into the recipe.

A nice tool to check the up to dateness of all is:

```
npm outdated
```

### how does Venus OS build an npm package?

The npm class in OE was so slow, that we made a new implementation, see here:
https://github.com/victronenergy/meta-victronenergy/blob/master/meta-third-party/classes/npm-online-install.bbclass

So, any recipe using that class, is built using the code in that file.

Most important to know, is that this is how its installed:

`npm install --arch=xxx --target_arg=xxx --production`

That excludes any dev dependencies, and also excludes any optional dependencies.

### npm-shrinkwrap.json

Each recipe should contain an npm-shrinkwrap.json.

The purpose of having that is having installable builds. Instead of whenever doing a Venus OS build, having the npm installer take the latest versions of all packages according to limitations defined in the package.json file.

If a recipe doesn't have a npm-shrinkwrap.json file, the Venus OS build will fail with a warning about it being missing.

Some work was done to make that work right, see:
- https://github.com/victronenergy/meta-victronenergy/commit/ae19f3d12abe9e330ac8feea3cd825c50b07699e
- https://github.com/victronenergy/venus/issues/1129
