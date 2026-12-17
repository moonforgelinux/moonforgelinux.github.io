---
title: "Announcing the Moonforge CLI tool"
date: 2026-12-17
tags: ["tooling", "announcements"]
categories: ["development"]
authors: ["Emmanuele Bassi"]
description: >
  Making it easy to create and manage Moonforge-based projects with a command line tool.
---

Moonforge is meant to be easy to set up, thanks to its reliable and
well-defined set of layers. Still, it should be possible to create and
manage a Moonforge project without having to create the same directories and
files every time. It would be great to have a tool that generates the
project structure, and sets up the project metadata, leaving you to only
care about adding layers and recipes.

Well, we now have that tool:
[moonforge-cli](https://github.com/moonforgelinux/moonforge-cli).

The `moonforge` utility simplifies the process of creating a Moonforge
project, by providing an `init` command that does all you need:

- creates the directory structure for all the kas files
- adds the various includes depending on the specified features and the
  target machine
- sets up the derivative distribution that you can use for your
  customizations

This utility can also be used to add multiple images, each with different
features or target machine, if your Moonforge project requires them.

Finally, you can use the `build` command to run the build of an image inside
a container, thus removing the need to use `kas-container` directly.

You can use `moonforge` locally on your machine, or even in your CI/CD
pipelines.

The `moonforge` utility can be run straight from the Git repository, or it
can be installed with `pip`.

You can find the documentation for every command on the Moonforge website,
as well as using `moonforge help` on the command line.
