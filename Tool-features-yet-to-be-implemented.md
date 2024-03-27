# Potential features

A list of potential features I thought of but didn't get around to actually implementing.

## Starter workflow/workflow template

See: https://docs.github.com/en/actions/using-workflows/creating-starter-workflows-for-your-organization

## Webhook compat

Set up workflow to be triggerable from a webhook, rather than from inside Github actions panel. In theory it should be possible to trigger an update from say a discord channel command. 

## Webhook output

You can get action runs as is via webhook, but it might be valuable to have a custom message that outputs a release link and/or posts the changelog somewhere, automatically.

## Extra overrides

- Override changelog format to use - probably in file in target mod repo

- Mod folder name

- Ability to override repo name being the same as mod folder name

- Override for descriptor file name
  - Well it has to be named descriptor.mod to work in the first place. More of a future maintenance thing.


## Steam workshop auto uploading

So *in theory* this is possible by using and setting up [SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD) somehow. However, having SteamCMD running conflicts with the normal steam app and there's no way you should be handing your main account over to the cloud for use like this. 

But, since it's now actually possible to update mod files as a contributor, it's in theory possible to make a development account, add it as contributor, save the credentials via the Github secret system (which should properly encrypt them) and then it might work out to have that account get logged in to upload files from one of Githubs runners. Problem is you must own the game to use the workshop for it, so you'd have to buy Stellaris for a test account, just to see if it will even work after all the work of implementing the upload system.

## Paradox mods auto uploading

Paradox doesn't supply a user-facing API so this simply can't be done.

## Mirroring workshop description and github README

Changing over markdown formatting to the closest equivalent Steam BBcode. Wouldn't be perfect and copying formatting and description exactly may be undesirable. 

