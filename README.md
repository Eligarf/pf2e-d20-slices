[![License](https://img.shields.io/github/license/eligarf/pf2e-d20-slices?label=License)](LICENSE)
[![Latest Version](https://img.shields.io/github/v/release/eligarf/pf2e-d20-slices?display_name=tag&sort=semver&label=Latest%20Version)](https://github.com/eligarf/pf2e-d20-slices/releases/latest)
![Foundry Version](https://img.shields.io/endpoint?url=https://foundryshields.com/version?url=https%3A%2F%2Fraw.github.com%2Feligarf%2Fpf2e-d20-slices%2Frelease%2Fmodule.json)

![Latest Downloads](https://img.shields.io/github/downloads/eligarf/pf2e-d20-slices/latest/total?color=blue&label=latest%20downloads)
![Forge Installs](https://img.shields.io/badge/dynamic/json?label=Forge%20Installs&query=package.installs&suffix=%25&url=https%3A%2F%2Fforge-vtt.com%2Fapi%2Fbazaar%2Fpackage%2Fpf2e-pf2e-d20-slices&colorB=4aa94a)

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/rule671908)

# PF2e d20 Slices

Do your d20's love you, or are they odious little orbs of hate? Now, inspired by real science, you can have the empirical correlations to finally justify your anthropomorphizations! This module logs the selectors associated with your PF2e d20 rolls in addition to action type, DC, target, and success level, and provides analysis modes to truly show the quality of the spite that d20s bear for their rollers/targets. (Analyses not guaranteed to contain actual science)

## Why would you write a piece of statistical nonsense like this?

This is self-therapy for an extended run of bad luck with my characters. Either I get "proof" of the "unfairness" of disadvantage that my characters labor under, or I make the problem go away by shining the _Spotlight of Truth_ upon the baleful spheroids and they start behaving with a more uniform distribution. There are other dice loggers out there that I could use, but they don't capture the greater context and bile of the rolls nor the GMs special vindicitive dice when rolling vs my characters.

## But as a GM, I have to build mystery by obfuscating feedback and impairing player agency - my rolls must remain sacred and secret for all time!

Well, don't use this then. The module doesn't update its accessible roll data until after a session ends, but the natural d20 numbers rolled by the GM will be in the database at that time. While not visible to the player on the chat card, the selectors, DC, and die roll data you are hoarding are available in the HTML regardless of your desires about the precious, and those are essential for truly evaluating the malevolence within the d20s. It is an unrelenting and irrevocable war between the player's dice and the GM's, so one also needs the know if the GMs dice only get hot against them - poor player rolling seems to excite the GM's dice as they smell fear. This conspiracy needs unmasking.

## How it works

Once a client unlocks the module in the _PF2e d20 Slices_ game settings, it enables a new control where logging sessions can be started, paused, and stopped. When logging is started, the module will scrape d20 rolls out of certain chat cards and log the context. This applies to all chat cards equally, GM and other players included (remember, though not visible to the player, the data is still there). So there isn't any need to have multiple clients unlock the module - they will each end up with the same data.

The Analyze button in the control brings up a sheet where roll analyses are displayed based on various filters selected by the viewer.

## Supported Modules

- PF2e Toolbelt
- PF2e Utility buttons
