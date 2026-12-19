## Major vs maintenance releases

A new major release is, on average, made every two months. Note that those two months are not strict: we take an opportunistic approach. The major releases are numbered with v2.10, v2.20, v2.30, and-so-forth.

In case there are urgents things to fix, we make intermediate smaller releases, called a `maintenance release`. For these, only the last digit increases, for example v2.21, v2.22, v2.23. More information about how thats done, is in [venus/README.md](https://github.com/victronenergy/venus/blob/master/README.md#maintenance-releases).

## Version number formatting

Official releases have a clean version number, ie v2.06, or v2.10.

For example, v2.90-beta12 is test version number 12 of version v2.90. The next build will be v2.90-beta13, and so forth. When releasing the final version of v2.90, the tilde and test number are removed, and the firmware is officially released as v2.90.

## Release early in the week

Early in the week (Monday or Tuesday) and in the morning. Note that this requires the building & last verification to be done latest in the prior evening.

## The feeds: develop, testing, candidate and release

The feeds are where Venus OS downloads a new version. You can also manually download the installer as well as update (`.swu`) files there.

#### Develop:

(never use this; unless your name is Jeroen H.)

Once all is in master, the maintainer (Jeroen H.) triggers an automatic build; done on the build server. When successful,
the result is uploaded to [the develop feed](https://updates.victronenergy.com/feeds/venus/develop/).

Immediately after the building, the CI starts automatic tests. Once passed, it pushes the build results to the Testing feed:

#### Testing:

(never use this, unless you've been told to do so)

To be used by other developers that contributed. They must test if their changes are included OK and work OK.

Once completed; they inform the Venus-maintainer, and he then pushes it onward, to the Candidate-feed.

[https://updates.victronenergy.com/feeds/venus/testing/](https://updates.victronenergy.com/feeds/venus/testing/)

#### Candidate:

This is also known as the beta-testing feed. A few hundred customer systems are configured to automatically update to this feed. More information about the beta-testing program is [here](https://www.victronenergy.com/live/ccgx:beta-testing).

[https://updates.victronenergy.com/feeds/venus/candidate/](https://updates.victronenergy.com/feeds/venus/candidate/)

#### Extra beta feeds:

Depending on the phase of the release cycle, getting a new feature into the regular beta can take long. For those situations there are extra beta feeds.

On Beta release, users choose in the "Beta release feed" setting between the regular beta and the other open beta feeds.

The regular beta is built from the master branches. An extra beta feed can be built from any combination of branches.

To make a version available as an extra beta feed:
- Get it built with the CI build method, see [howto use do_ci_build.sh](https://github.com/victronenergy/venus-private/wiki/howto-use-do_ci_build.sh). On a devbox that is set up properly, Claude can take care of configuring the branches and start such a build.
- Give it a version number of its own, in `DISTRO_VERSION` in `meta-venus/conf/distro/venus.conf`, such as `v3.90-beta19-xmas2`: the second xmas build, based on v3.90-beta19. The number after the name counts the builds of this feed. Don't reset it to 1 when you rebase onto a newer regular beta.
- Write its `feed.json`: a name, a description, and optionally a link, such as to a post on Community that announces the feed.
- Ask Matthijs or Jeroen to review the work and to put the build in `feeds/venus/beta-<name>/`.

##### On the server

- A beta feed is a folder `feeds/venus/beta-<name>/` on updates.victronenergy.com, with the same layout as `candidate/` (images, packages, sdk).
- Each beta folder, and `candidate/`, has a `feed.json`:
  ```json
  {
    "name": "Extra beta test 1",
    "description": "Description of extra beta test 1",
    "link": "https://community.victronenergy.com/"
  }
  ```
  `link` is optional. All texts are English only.
- A script on the server joins them into `feeds/venus/feeds.json`, under `"beta-feeds"`, keyed by folder name.
- To close a feed, add `"closed": "<reason>"` to its `feed.json`, or remove the folder.

##### On the GX

- Settings → General → Firmware → Online updates → Update feed → Beta release shows the setting Beta release feed. It lists the regular beta (candidate) and every open beta feed that has an image for this GX, each with its version, description and a More info button when it has a link.
- The choice is stored in `/Settings/System/BetaFeed`; empty means candidate.
- `check-updates.sh` reads `feeds.json` on each update check on Beta release, writes the list for the GUI, and updates from the chosen feed. Which build is newer is decided by build date.
- When the chosen feed is closed, or no longer in `feeds.json`, the GX switches back to candidate and shows a notification with the reason, if one is given. With "Check and update", it then installs the regular beta as soon as there is a newer build.
- `set-feed.sh beta-<name>` also switches the package feed, as for the other feeds.

#### Release:

Finally, when all lights are green, one last small change is made: the version number is shortened to the format for official releases (v2.20~23 -> v2.20). And then a new build is triggered and tested (from the develop feed); and thereafter pushed to testing, candidate and release at the same moment.

[https://updates.victronenergy.com/feeds/venus/release/](https://updates.victronenergy.com/feeds/venus/release/)

## The todo-list

Besides todos, [this list](https://github.com/victronenergy/venus-private/wiki/todo) also shows the status of each change; and holds the detailed change-log of the release under way.

The todo list is not public.

## Merge cycle example

An example to show the full process. Starting with a change in one of the many projects in Venus, up
to a new release of Venus.

1. The fix has been implemented
2. It’s reviewed, and pushed to the master branch of the project. [example](https://github.com/victronenergy/dbus_generator/commit/a905f42096037dfc6b249ee2fe64d2ff82dd6e08)
3. A new version of gps-dbus is released (version no changes in codes, tagged and pushed). [example](https://github.com/victronenergy/dbus_generator/commit/5e23821c32d6cb2f0d5bda8e9e5088ff5afdee4f)
4. The change is listed on the Venus-Todo page for inclusion; List it in the section that holds the queue for the Venus maintainer. Include a link to an issue, if there is one, and a description. When it’s a bugfix, then include the version number at which the bug was introduced.
5. Venus maintainer changes the bitbake recipe to the new version. [example](https://github.com/victronenergy/meta-victronenergy/commit/263557e0b2d6ccfe50847307151881b046aba39b)
6. And possibly also includes other changes.
7. Venus maintainer increases the build number (v2.20\~12 to v2.20\~13 for example); and triggers a build. [example](https://github.com/victronenergy/meta-victronenergy/commit/b98381134bad99a3d12f4cc791e304b5e06a644f)
8. The build is now in the Develop-feed. Maintainer tests it and there after pushes to testing-feed.
9. All contributors test the version in testing for their changes: are they properly included and all OK?
10. When all Ok, maintainer pushes to candidate

Finally, after several of such cycles, the version is made official (for example v2.20\~18 is changed to v2.20) and pushed to the Release feed. Also a blog is made, the todo list wiki page is prepared for the next cycle, developer changelog copied into its own separate page. Also the public changelog, available for customers via https://professional.victronenergy.com, is updated.

Tbd: add git log of example project and git log of meta-victronenergy.