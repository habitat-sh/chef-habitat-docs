+++
title = "About Chef Habitat Studio"
description = "About Chef Habitat Studio"
draft = false

[menu.studio]
  title = "Habitat Studio"
  identifier = "Habitat Studio"
  weight = 10
+++

<!-- ## Scotts goals:
There are two goals I have with this document, the second being a component of the first, but is a major sticking point to selling Habitat right now.

I frequently see questions posed about the Studio that (feel like) there is an assumption that the Studio is providing certain capabilities, when it's often the underlying tools a particular implementation uses that provide those capabilities. In the case of troubleshooting, knowing which implementation you are using leads you to the correct set of tools to diagnose and fix the issue.

The desire to build Habitat packages in CI leads to the question of why we require elevated privileges in order to build.

In order to explain why that is, so that there is a common starting point, my goal is to break down the studio conceptually, and give a brief overview of the differing implementations before talking about the elevated privileges conundrum. -->

{{< readfile file="content/reusable/md/habitat_studio_overview.md" >}}

## Preserve environment variables with sudo

On Linux and macOS, the `hab` command attempts to use `sudo` to elevate your privileges when Habitat Studio requires root access. You need permission to run Habitat through sudo and may receive a password prompt.

Habitat uses `sudo --preserve-env=<names>` instead of `sudo -E` to request preservation of selected [environment variables](/reference/environment_variables/). When present before elevation, these include all variables whose names begin with uppercase `HAB_`, including Studio secrets, executable overrides, and values loaded from CLI configuration.

Habitat also requests `ARTIFACT_PATH`, `CERT_PATH`, and `SSL_CERT_FILE` for artifact and certificate settings. Build and Studio settings include `BUILD_PKG_TARGET`, `DO_CHECK`, `NO_INSTALL_DEPS`, and `STUDIO_TYPE`. Mount settings include `NO_ARTIFACT_PATH`, `NO_CERT_PATH`, `NO_SRC_PATH`, `SRC_PATH`, and `NO_MOUNT`. Output settings include `DEBUG`, `QUIET`, `VERBOSE`, `RUST_LOG`, and `TERM`.

Habitat requests the proxy settings `http_proxy`, `https_proxy`, `no_proxy`, and `all_proxy` and their uppercase equivalents. Docker client settings include `DOCKER_HOST`, `DOCKER_CONTEXT`, `DOCKER_CONFIG`, `DOCKER_CERT_PATH`, `DOCKER_TLS_VERIFY`, `DOCKER_API_VERSION`, `DOCKER_DEFAULT_PLATFORM`, and `SSH_AUTH_SOCK`.

Habitat requests `PATH` for native builds (`-N`). Other Studio modes use sudo's `PATH` policy.

Habitat passes variable names to sudo without adding their values, including secrets, to command arguments. Names must contain only ASCII letters, digits, and underscores. Preserving variables through sudo doesn't change which variables are passed into a Studio.

Sudo controls authorization and environment filtering, and may deny the request if your sudoers policy doesn't permit preserving the selected variables. Habitat doesn't edit sudoers or bypass that policy. Variables retained separately by administrator policy remain available, and Habitat passes the original command and arguments to sudo so existing argument restrictions still apply.

{{< note >}}

Your sudo installation must support `--preserve-env=<names>`. Commands that don't require elevation retain their existing environment. This behavior applies to Habitat's own elevation and doesn't change separate sudo calls in CI scripts.

{{< /note >}}

## Customize Habitat Studio

You can customize Chef Habitat Studio's environment by defining [environment variables](/reference/environment_variables/) in a Habitat Studio profile file. This file is similar to `~/.bashrc` or `$PROFILE`.
When you enter Habitat Studio, Habitat attempts to locate this file and source it.

To use this feature, place a `.studiorc` (Linux) or `studio_profile.ps1` (Windows) in the current working directory where you run `hab studio enter`, then define any [environment variables](/reference/environment_variables/) and any other shell customizations to help you develop your plans from within the Studio.

{{< note >}}

Chef Habitat will only source `.studiorc` or `studio_profile.ps1` when you run `hab studio enter`---it isn't sourced when calling `hab studio run`, `hab studio build`, or `hab pkg build`.

{{< /note >}}

### Why do we need it (Linux)

The primary purpose of the Studio on Linux is to provide environment and filesystem isolation from the build host during the build process. Many common environment variables can influence the build process, such as `PATH` putting user-installed tools ahead of the desired tool versions. Filesystem isolation is important because many tools use common system paths to autodiscover libraries, putting them ahead of the desired Habitat libraries. The result is a known, minimal environment that's portable and consistent across hosts (from laptop to build farm) and forces you to be explicit about how you build and package software.

### Why do we need it (Windows)

The purpose of the Studio on Windows is fundamentally the same as on Linux. However, Windows can't achieve filesystem isolation with the "native" studio in the same way Linux can, but this is also less important on Windows. It does provide similar environment isolation, though Windows imposes unique constraints that require certain system paths to be available. For instance, removing system32 libraries and tools would be unnatural at best and would completely break Windows at worst, but the Studio strips all other `PATH` entries (your ProgramFiles applications, for example) to provide a more isolated environment. Registry isolation is also a concern that's different from Linux, but the native studio doesn't provide this isolation. Note that the Docker Windows Studio mentioned below provides much more thorough isolation.

One other purpose of the Studio on Windows is to provide a known and common PowerShell environment that the Habitat build program is compatible with. The Windows Studio includes a packaged version of PowerShell that's different from the version that ships with the OS. Entering an interactive Windows Studio makes troubleshooting builds easier because it puts you in the same version of PowerShell that builds packages and the same version used by the Habitat Supervisor at runtime.

### Why do we need it (macOS)

The purpose of Studio on macOS is fundamentally the same as on Linux. However, on macOS, we can't provide the filesystem isolation using `chroot` as the newer versions of macOS have a very basic `chroot` support that's insufficient. On macOS, Habitat uses a `sandbox-exec`-based mechanism to provide the isolation with the host.

## What kinds of Habitat Studios are there?

The Habitat Studio, as an abstract concept, is an environment that provides the required guarantees for builds. The `hab studio` command is the interface that performs the required setup before handing control over to a studio implementation. `pkg build` uses the same setup, but instead of creating an interactive process, it invokes `build` directly in a non-interactive environment.

The Habitat Studio implementations are built upon common utilities, such as chroot or Docker containers, thus constraints on the studio behaviors, where it can run, what kinds of packages it can build, and in many cases what kinds of errors you can expect, are imposed by those tools. In the case of errors, it's often a case of understanding and troubleshooting the underlying tool used to implement the studio rather than troubleshooting the studio itself.

### Linux "native" - aka `core/hab-studio`

Built using chroot and bind mounts to provide access to required paths from the host. This is the default studio on Linux and only functions on Linux-based systems. This requires root privileges to invoke, and the `hab studio` command attempts to use `sudo` to elevate the user's privileges if they aren't already root. In addition, installing this package requires root privileges, as `/hab/pkgs` is owned by the root user. Specifically, chroot requires `CAP_SYS_CHROOT` and mounts require `CAP_SYS_ADMIN`. In addition to the bind mounts, `/proc` must be mounted for builds to function.

### Linux "Docker Studio"

The Linux Docker Studio is a completely separate implementation from the native studio, sharing no code aside from the common `hab studio` entrypoint. This difference in implementation includes available subcommands and help documentation, often leading to confusion. `hab studio -D` provides the necessary conversion to required Docker CLI arguments, such as mounting volumes from the host into the container and setting the image to run. You can invoke this studio using only Docker commands, but it requires additional effort to set all the correct options.

This studio was built to not require elevated permissions to run, to be able to provide studio builds inside CI systems or orchestration engines such as Kubernetes where elevated privileges are typically verboten. However, you still need to be able to communicate with the container engine in order to start the container.

### Windows "native" - aka `core/hab-studio`

The Windows studio uses Junction mounts to provide a consistent filesystem view and a similar experience to Linux studios. Windows has no concept of "chroot" or jailed filesystems, so it provides no isolation from host paths, the registry, and other machine-scoped APIs (such as Windows features).

### Windows "Docker Studio"

The Windows Docker studio doesn't exist as a component like `core/hab-studio` or `rootless_studio` in the Habitat codebase. Instead, it's created in the release pipeline, using a minimal Windows container as the base and layering in the Windows implementation of `core/hab-studio` to build a Docker image. Like the rootless studio, it can be invoked using only the Docker CLI, with the same additional setup required to set the correct options.

### macOS "native" - aka `core/hab-studio`

The macOS studio uses `sandbox-exec` to provide isolation and fine-grained access control.
However, since this isn't a full `chroot` environment, the Habitat filesystem path `/opt/hab` is shared with the host.
Progress Chef recommends running the macOS native studio inside a virtual machine (for example, UTM or Parallels on Apple Silicon) to avoid affecting your host Habitat environment.

{{< note >}}

Apple deprecated `sandbox-exec` in recent macOS releases.
Habitat's macOS studio currently depends on this mechanism.
Progress Chef is tracking this deprecation and will address it in a future release.

{{< /note >}}

## Studio platform support

Habitat Studio is implemented in four environments and can be invoked from three different operating systems. This matrix shows which studios can be run on the various operating systems.

| Studio         | Linux | macOS | Windows |
| -------------- | ----- | ----- | ------- |
| Linux Native   | Yes   | No    | No      |
| Linux Docker   | Yes   | Yes   | Yes     |
| Windows Native | No    | No    | Yes     |
| Windows Docker | No    | No    | Yes     |
| macOS Native   | No    | Yes   | No      |

### Why do we need privileged containers to build (on Linux)?

Users who want to build Habitat packages in containers typically have their CI agent invoke `hab pkg build*`. This agent runs in a non-privileged container, or it might create a non-privileged container to invoke `hab pkg build`.

At this point, the `hab` command tries to create the studio to run the command in. In the case of the native studio, this fails because the container it's running in doesn't have the `CAP_SYS_CHROOT` or `CAP_SYS_ADMIN` capabilities. The Docker studio also fails, as the environment the build is executing in won't have permissions to run containers and also won't have access to the Docker socket (or Docker in Docker).

It's possible that if users can provide credentials to access a remote Docker host, builds could run, though in secured environments this is probably unlikely. Also, volume mapping across the network may not work. Even if it does, any I/O operations, such as reading source files, would be slow.

You also need to be careful about exposing build functionality directly to CI agents without requiring the studio boundary. For example, this can lead to support questions about package quality when user software segfaults, even though the underlying issue is that the package was built on an Ubuntu host and linked against the wrong libraries.

Today, users can configure agents to run the Docker studio image directly, but that requires them to perform all the setup `hab pkg build` would normally do, creating a point of friction.

## Building packages cross-platform

One question often asked is how to build Windows packages on non-Windows systems. This is often spurred by the ability to build Linux packages on Windows or macOS. However, this isn't a capability provided by the Studio, but by Docker. Docker runs a minimal Linux VM (using Hyper-V on Windows and Hyperkit on macOS) to provide the ability to run Linux containers.

### The "Mac Docker Studio"

Habitat Docker Studio on macOS (invoked with `-D` CLI option) relies on Docker Desktop creating and running a Docker host inside a headless virtual machine. This gives you the capability to develop and build Linux packages on macOS. macOS itself provides no OS virtualization primitives beyond chroot. Because `hab studio` manages setup and execution of the Docker CLI command, this can create the impression that Studio itself provides Linux package builds on macOS.

### How the Studio is used

Studios are used in interactive modes to develop packages, and they're often used interactively to build the resulting packages. While this is fine, any time you invoke a build from an interactive process that has had additional commands run before the build starts, such as creating binlinks or invoking other builds, you run the risk of creating a "tainted" build. In other words, you lose some of the guarantees provided by the studio, leading to scenarios where builds between developers or CI are different.

Studios are also used to develop software, though this is a less-than-ideal experience today because it requires additional setup from the user. This is because traditional developer tools make assumptions about their environment and have no knowledge of the Habitat package structure. This creates friction for developers who want to develop against the same set of libraries that their software will ultimately be deployed with, allowing teams to shift left.
