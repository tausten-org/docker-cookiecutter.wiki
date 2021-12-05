The following are notes around using git within a docker container from perspective of credentials / access to private repos (eg. on github). So far, there doesn't seem to be a perfect out-of-the-box solution that checks all boxes for everyone, but below are some options with some of their pros and cons noted.

## The Problem

From within a docker container that has git client installed, try `git clone {your favorite private repo}`. You will be prompted for credentials _every time_. This is OK (but still annoying) once in a while, but presumably you've got a credential helper or some other mechanism set up on your host environment that makes it so you don't have to enter creds on every git operation that involves the private remote repo. For dockerized tools that may wish to execute multiple git operations / fetch multiple repos as part of a script, this gets old pretty fast.

What are ways we can reduce or eliminate this constant prompting for credentials in this case?

### General Test Scenario

Let's use the official [alpine/git](https://hub.docker.com/r/alpine/git) docker image as a test bed:

```sh
% docker run -ti --rm --entrypoint=sh alpine/git
/git $ git --version
git version 2.32.0
```

This gives us an interactive shell within the container as a baseline, and we can iterate over what we have to do to the `docker run` args to get to "happy" in various ways. NOTE: the `--entrypoint=sh` is necessary because the default entrypoint for this image is `git` (i.e. so that you'd be able to use it as a stand-in for the git command at the commandline).

A baseline test for doing a git operation would be a simple clone of a private repo (again, from within the interactive shell within our container):

```sh
/git $ git clone https://github.com/your-organization/some-private-repo.git
```

### Constraints

The following will be considered while weighing options:

* assume 2fa is enabled on Github / other host (this effectively rules out ssh-based strategies)
* avoid "baking" credentials into any layers in docker images!

## Options

The following are various options / approaches that may be suitable for some purposes, may not be for others, and may or may not completely operate within our constraints.

### `alpine/git` Recommended Commandline As-is

```sh
% docker run -ti --rm -v ${HOME}:/root -v $(pwd):/git alpine/git clone git@github.com:your-organization/some-private-repo.git
```

Pros:
- simple and readily aliasable
- should work out-of-the-box if you're using ssh (and no 2FA)
- container's git benefits from your user-level `.gitconfig` settings

Cons:
- blanket-mounting of your home directory
  - container ends up with read and write access to your whole home!
  - any `git config --global ...` and similar commands will impact your host user's `.gitconfig`
- still doesn't work seamlessly in 2FA scenario

### TODO...