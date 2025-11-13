# Enhanced Async Action Plugin

Welcome to the Enhanced Async Action Plugin wiki! Check navigation on right side.

## Overview & Features

The plugin implements lambda-like capture feature for Blueprint Async Actions in Blueprint Graph.

Any node inheriting `UBlueprintAsyncActionBase` can use custom graph node if it satisfies following conditions:

- Delegate has a mandatory `const UObject*` parameter that will be used to access proxy from generated Custom Event
- Class has metadata `HasAsyncContext` set to context parameter
- Delegate invocation will pass `this` to context parameter


## Installation

1. Download source code archive from main page `Clone -> Download ZIP` menu.
2. Unpack the contents into "YourProjectFolder/Plugins/"
3. Activate plugin in editor `Plugins` menu

## Unreal Engine Support

This plugin currently in development, based on UE 5.5 and forward-compatible (can use in newer than 5.5 engines).

It is possible to backport to older 5.x engine with following changes:
- Adding StructUtils plugin dependency
- Update includes of StructUtils headers
- Comment or remove functions unsupported by `FInstancedPropertyBag`
- Backport `Misc/DefinePrivateMemberPtr.h` of UE 5.5 required for accessing private variables

## Contacts 

You can find me on twitter @AquanoxTV or `Unreal Source` Discord #cpp or #programmers-hangout channel.
