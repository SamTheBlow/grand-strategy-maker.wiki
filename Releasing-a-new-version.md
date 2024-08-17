### Releasing a new version
This page is mostly for the devs.

Right before release:
- Does everything actually work? Playtest a lot.
- Check for and document any broken compatibility with previous version.
- Network play is not compatible with the previous version? Change the port.
- Check and update all documentation, both in the code and on this wiki.
- Bump the game's version in the project settings.
- Update the readme if needed.
- Create the builds. (Do the builds work? Try them.)
- Create the new release on GitHub. The new version is now released.

Right after release:
- Close the version's milestone.
- Create new milestones if needed.
- Look back at all the issues to close obsolete issues and to move issues to new milestones.
- Bump the project's version in the files (currently only found in the Godot project settings).
- Create a new devlog/announcement thread in the discussions.
- Determine what's planned for the next version.