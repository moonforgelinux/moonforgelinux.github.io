---
title: "Moonforge CLI"
linkTitle: "Moonforge CLI"
weight: 30
description: >
  Tool for developing and maintaining a Moonforge project.
---

The Moonforge CLI is a tool for managing Moonforge projects. It allows you
to quickly set up a derivative distribution that can be easily extended.

## Installation

### From PyPI

Moonforge is available on [PyPI](https://pypi.org/project/moonforge-cli/),
and you can install it with `pip`:

```sh
$ pip install moonforge-cli
```

### From GitHub

Clone the [moonforge-cli](https://github.com/moonforgelinux/moonforge-cli) repository:

```sh
$ git clone https://github.com/moonforgelinux/moonforge-cli.git
```

Enter the cloned directory and create a [virtual environment](https://docs.python.org/3/library/venv.html):

```sh
$ cd moonforge-cli
$ python3 -m venv .venv
```

Activate the virtual environment:

```sh
$ source .venv/bin/activate
```

Install using `pip`:

```sh
$ pip install -e .
```

## Commands

### `init`

Initialize a Moonforge project.

#### Usage

```
moonforge init [-h] [-q] [--fatal-warnings] [--name NAME]
               [--machine MACHINE] [--feature FEATURE]
               [--variable KEY=VALUE] [--vcs VCS] [--bare]
               PATH
```

#### Arguments

- `-h`, `--help`: Show the help message and exit.

- `-q`, `--quiet`: Suppress messages except warnings and errors.

- `--fatal-warnings`: Turn warnings into errors.

- `--name=NAME`: The project name.

- `--machine=MACHINE`: The target machine. See the `machine` command for
  how to obtain a list of available machines. You can only specify a single
  target machine per image.

- `--feature=FEATURE`: A feature to enable. See the `feature` command for
  how to obtain a list of available features. You can specify multiple
  features per image.

- `--variable=KEY=VALUE`: Set a feature variable `KEY` to a given `VALUE`.

- `--vcs=VCS`: Initializes the project directory using the given VCS. The
  available VCS are: `git` and `none`. By default, the project is
  initialized as a `git` repository.

- `--bare`: Initializes the project directory without creating a derivative
  distribution.

- `PATH`: The path of the project to initialize. If unspecified, it will use
  the current directory.

#### Description

The `init` command initializes a Moonforge project at the given `PATH`, and
creates a default image definition for it.

You can specify the target machine and the features for the default image in
the project at initialization time; the `init` command will take care of
defining the various kas files and the necessary repositories, as well as
creating the distro layer for your Moonforge project, unless the `--bare`
option is specified.

#### Examples

- Initialize a new project called "derivative" in the `meta-derivative`
  directory:

```
moonforge init --name=derivative meta-derivative
```

- Initialize a new project for Raspberry Pi 5 in the current directory:

```
moonforge init --machine=raspberrypi5 --name=derivative
```

- Initialize a new project with RAUC simple updates and Podman support:

```
moonforge init \
  --name derivative \
  --feature rauc-simple \
  --feature podman \
  meta-derivative
```

- Initialize the current directory as project with Docker support,
  and WPE support, pointing to the Moonforge website:

```
moonforge init \
  --name derivative \
  --feature docker \
  --feature graphics-wpe \
  --variable WAYLAND_COG_LAUNCH_URL=https://moonforgelinux.org \
  meta-derivative
```

### `image`

Manage image files

#### Usage

```
moonforge image [-h] [-q] [--fatal-warnings]
                --name NAME
		ACTION
                [--machine MACHINE] [--feature FEATURE]
                [--variable KEY=VALUE]
		[PATH]
```

#### Arguments

- `-h`, `--help`: Show the help message and exit.

- `-q`, `--quiet`: Suppress messages except warnings and errors.

- `--fatal-warnings`: Turn warnings into errors.

- `ACTION`: The action to perform.

- `--name=NAME`: The image name.

- `--machine=MACHINE`: The target machine. See the `machine` command for
  how to obtain a list of available machines. You can only specify a single
  target machine per image.

- `--feature=FEATURE`: A feature to enable. See the `feature` command for
  how to obtain a list of available features. You can specify multiple
  features per image.

- `--variable=KEY=VALUE`: Set a feature variable `KEY` to a given `VALUE`.

#### Description

The image command manages the image files for a Moonforge project.

Each image can have a machine target and a set of features.

#### Examples

- Add a new image called 'variant':

```
moonforge image add --name=variant
```

- Add a new image for RaspberryPi 5 called 'devboard':

```
moonforge image add --name=devboard --machine raspberrypi5
```

- Add a new image for using the simple RAUC updater:

```
moonforge image add --name=updater --feature rauc-simple
```

- Remove the 'variant' image:

```
moonforge image remove --name=variant
```

- List all project images:

```
moonforge image list
```

### `config`

Configure the Moonforge CLI tool

#### Usage

```
moonforge config [-h] [-q] [--fatal-warnings] [--project] [--user]
          ACTION [KEY] [VALUE]
```

#### Arguments

- `-h`, `--help`: Show the help message and exit.

- `-q`, `--quiet`: Suppress messages except warnings and errors.

- `--fatal-warnings`: Turn warnings into errors.

- `--project`: Use the project's local configuration file.

- `--user`: Use the user's global configuration file.

- `ACTION`: The action to perform: `list`, `get`, `set`

- `KEY`: The configuration key to use.

- `VALUE`: The value of the configuration key.

#### Description

The config command queries, sets, and lists the configuration options for the Moonforge CLI tool.

Each configuration key is composed of a section and a name, separated by a dot.

The config command supports the following actions:

- `list`: Lists all the keys set in the configuration files, along with their value
- `get`: Prints the value of the given key
- `set`: Sets the value of the given key

Moonforge uses different configuration files; they are, in order of precendence from least important to most important:

- user configuration, stored under `XDG_CONFIG_HOME/moonforge/config.toml`
- project configuration, stored in `.moonforge/config.toml` under the project's root

Unless specified differently, the config command will query all the configuration files in the same order.

#### Examples

- Read from all scopes:

```
moonforge config list
```

- Query the value of the `container.engine` key from project scope:

```
moonforge config --project get container.engine
```

- Set the value of the `container.engine` key in the user scope:

```
moonforge config --user set container.engine podman
```

- Set the value of the key in the current scope:

```
moonforge config set container.engine podman
```

### `build`

Build a Moonforge project.

#### Usage

```
moonforge build [-h] [-q] [--fatal-warnings]
                [--image NAME] [--fragment FILE]
		[--runtime-args ARGS]
		[PATH]
```

#### Arguments

- `-h`, `--help`: Show this help message and exit.

- `-q`, `--quiet`: Suppress messages except warnings and errors.

- `--fatal-warnings`: Turn warnings into errors.

- `--image`: The name of the image to build.

- `--fragment`: Additional kas fragment files.

- `--runtime-args`: Additional arguments for the container runtime

- `PATH`: the path of the project to build.

#### Description

The build command sets up a containerized environment to build the Moonforge project at the given `PATH`.

The container engine is defined by the `container.engine` configuration key.

The container image is defined by the `container.image_path`, `container.image_name`, and `container.image_version` configuration keys.

The cached sstate directory is defined by the `build.sstate_dir` configuration key.

The cached downloads directory is defined by the `build.download_dir` configuration key.

The values of `build.sstate_dir` and `build.download_dir` can contain these placeholders:

- `@XDG_CACHE_HOME@`: expands to the `XDG_CACHE_HOME` environment variable
- `@XDG_CONFIG_HOME@`: expands to the `XDG_CONFIG_HOME` environment variable
- `@HOME@`: expands to the `HOME` environment variable
- `@PROJECT_NAME@`: expands to the project's name
- `@MACHINE_NAME@`: expands to the project's machine name

The build artefacts are stored in the `build` directory.

#### Examples

- Build the default image of the project in the current directory:

```
moonforge build
```

- Build the default image of the project in the `Project/derivative` directory:

```
moonforge build Project/derivative
```

- Build the "test" image of the project in the current directory:

```
moonforge build --image=test
```

- Build the default image of the project in the current directory, with an additional fragment:

```
moonforge build --fragment kas/common/debug.yml
```

### `shell`

Run a shell in the build environment of a Moonforge project.

#### Usage

```
moonforge shell [-h] [-q] [--fatal-warnings]
                [--image NAME] [--fragment FILE]
		[--runtime-args RUNTIME_ARGS]
		[PATH]
```

#### Arguments

- `-h`, `--help`: Show this help message and exit.

- `-q`, `--quiet`: Suppress messages except warnings and errors.

- `--fatal-warnings`: Turn warnings into errors.

- `--fragment`: Additional kas fragment files.

- `--image`: The name of the image to use.

- `--runtime-args`: Additional arguments for the container runtime.

- `PATH`: the path of the project.

#### Description

The shell command sets up a containerized environment and runs a shell inside it for the Moonforge project at the given `PATH`.

The container engine is defined by the `container.engine` configuration key.

The container image is defined by the `container.image_path`, `container.image_name`, and `container.image_version` configuration keys.

The cached sstate directory is defined by the `build.sstate_dir` configuration key.

The cached downloads directory is defined by the `build.download_dir` configuration key.

The values of `build.sstate_dir` and `build.download_dir` can contain these placeholders:

- `@XDG_CACHE_HOME@`: expands to the `XDG_CACHE_HOME` environment variable
- `@XDG_CONFIG_HOME@`: expands to the `XDG_CONFIG_HOME` environment variable
- `@HOME@`: expands to the `HOME` environment variable
- `@PROJECT_NAME@`: expands to the project's name
- `@MACHINE_NAME@`: expands to the project's machine name

The build artefacts are stored in the `build` directory.

#### Examples

- Run a shell for the default image of the project in the current directory:

```
moonforge shell
```

- Run a shell for the default image of the project in the Project/derivative directory:

```
moonforge shell Project/derivative
```

- Run a shell for the "test" image of the project the current directory:

```
moonforge shell --image=test
```

- Run a shell for the default image of the project in the current directory, with an additional fragment:

```
moonforge shell --fragment kas/common/debug.yml
```

### `feature`

Manage project features.

#### Usage

```
moonforge feature [-h] [-q] [--fatal-warnings] ACTION [OPTION ...]
```

#### Arguments

- `-h`, `--help`: Show the help message and exit.

- `-q`, `--quiet`: Suppress messages except warnings and errors.

- `--fatal-warnings`: Turn warnings into errors.

- `ACTION`: The action to perform.

- `OPTION ...`: The options for the given action.

#### Description

The `feature` command manages Moonforge features.

It can show the list of available features, as well as the details of each feature.

It also can add and remove features to and from an image.

#### Examples

- List the available features:

```
moonforge feature list
```

- Show the details of the rauc-simple feature:

```
moonforge feature info rauc-simple
```

- Add the podman feature to the default image:

```
moonforge feature add podman
```

- Remove the docker feature from the test image:

```
moonforge feature remove --image=test docker
```

- Update the `RAUC_FORCE_REBOOT_ON_UPDATE` variable of the `rauc-simple` feature:

```
moonforge feature update rauc-simple --variable=RAUC_FORCE_REBOOT_ON_UPDATE=0
```

### `machine`

Show machine information.

#### Usage

```
moonforge machine [-h] [-q] [--fatal-warnings] ACTION [OPTION ...]
```

#### Arguments

- `-h`, `--help`: Show the help message and exit.

- `-q`, `--quiet`: Suppress messages except warnings and errors.

- `--fatal-warnings`: Turn warnings into errors.

- `ACTION`: The action to perform.

- `OPTION ...`: The options for the given action.

#### Description

The `machine` command shows the information related to a target machine.

Each machine can be enabled when creating a derivative distribution.

#### Examples

- List the available machines:

```
moonforge machine list
```

- Show the details of the raspberrypi5 machine:

```
moonforge machine info raspberrypi5
```
