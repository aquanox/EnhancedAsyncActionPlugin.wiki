# Enhanced Async Action Plugin

Welcome to the Enhanced Async Action Plugin wiki! Check navigation on right side.

## Overview & Features

This plugin tries to solve lack of context data when using blueprint async nodes by implementing context capturing functionality.

## Blueprint Graph

Blueprints have two primary async node types - `Async Actions` and `Latent Actions`. Both currently supported by plugin.

### Blueprint Async Actions

Any node inheriting `UBlueprintAsyncActionBase` can use custom graph node if it satisfies following conditions:

- Delegate has a mandatory `const UObject*` parameter
- Class has metadata `HasAsyncContext` set to context parameter
- Delegate invocation will pass `this` to context parameter

Refer to examples in [EAADemoAsyncAction.h](https://github.com/aquanox/EnhancedAsyncActionPlugin/blob/main/Source/EnhancedAsyncActionTests/EAADemoAsyncAction.h) and [EAADemoAsyncAction.cpp](https://github.com/aquanox/EnhancedAsyncActionPlugin/blob/main/Source/EnhancedAsyncActionTests/EAADemoAsyncAction.cpp)

### Blueprint Latent Actions

Any latent function can use custom graph node if it satisfies following conditions:

- Has mandatory `HasLatentContext=HandlePropertyName` metadata in declaration
- Has mandatory parameter of type `const FEnhancedLatentActionContextHandle& HandlePropertyName` 
- Latent action decorated with one of provided `TEnhancedLatentActionBase` decorators.

Refer to examples in [EAALatentDemo.h](https://github.com/aquanox/EnhancedAsyncActionPlugin/blob/main/Source/EnhancedAsyncActionTests/EAADemoLatent.h) and [EAALatentDemo.cpp](https://github.com/aquanox/EnhancedAsyncActionPlugin/blob/main/Source/EnhancedAsyncActionTests/EAADemoLatent.cpp)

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
