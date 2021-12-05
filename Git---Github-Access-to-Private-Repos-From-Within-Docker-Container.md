The following are notes around using git within a docker container from perspective of credentials / access to private repos (eg. on github). So far, there doesn't seem to be a perfect out-of-the-box solution that checks all boxes for everyone, but below are some options with some of their pros and cons noted.

## The Problem

From within a docker container that has git client installed, try `git clone {your favorite private repo}`. You will be prompted for credentials _every time_. This is OK (but still annoying) once in a while, but presumably you've got a credential helper or some other mechanism set up on your host environment that makes it so you don't have to enter creds on every git operation that involves the private remote repo. For dockerized tools that may wish to execute multiple git operations / fetch multiple repos as part of a script, this gets old pretty fast.

What are ways we can reduce or eliminate this constant prompting for credentials in this case?

### General Test Scenario

Let's use the official [alpine/git](https://hub.docker.com/r/alpine/git) docker image as a test bed:

```shell
% docker run -ti --rm --entrypoint=sh alpine/git
/git # git --version
git version 2.32.0
```

This gives us an interactive shell within the container as a baseline, and we can iterate over what we have to do to the `docker run` args to get to "happy" in various ways. NOTE: the `--entrypoint=sh` is necessary because the default entrypoint for this image is `git` (i.e. so that you'd be able to use it as a stand-in for the git command at the commandline).

A baseline test for doing a git operation would be a simple clone of a private repo (again, from within the interactive shell within our container):

```shell
/git # git clone https://github.com/your-organization/some-private-repo.git
```

## Options


