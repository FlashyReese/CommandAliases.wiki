# Command Custom

## Prerequisites
- Read [Command Custom (0.4.0-0.6.0)](https://github.com/FlashyReese/CommandAliases/wiki/Command-Custom-(0.4.0-0.5.0))

## Introduction

With the new release of `0.7.0` and later, we can finally store values and this will allow us to create a lot of new custom commands.

Let's take a look at what new features were included.
- New [database commands and compute commands](https://github.com/FlashyReese/CommandAliases/wiki/Command-Aliases-Commands)
- New [function processor](https://github.com/FlashyReese/CommandAliases/blob/1.19.x/dev/src/main/java/me/flashyreese/mods/commandaliases/command/impl/FunctionProcessor.java#L40)
- A simple implementation of the Permission API that you can use alongside LuckPerms
- The child component now has a list of `unsuccessfulActions` which allows running those actions if the command fails
- The child component also has 2 new fields for `successfulMessage` and `unsuccessfulMessage` which allows for messages depending on if the command failed or not