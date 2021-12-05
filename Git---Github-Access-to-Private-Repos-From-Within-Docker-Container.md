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

### `alpine/git` Recommended Commandline As-is (just mount your home into the container)

```sh
% docker run -ti --rm -v ${HOME}:/root -v $(pwd):/git alpine/git \
         clone git@github.com:your-organization/some-private-repo.git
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

### Github Personal Access Token - via host user's .gitconfig

Prerequisite - you've generated a personal access token and know it's value. For purposes of this example, we'll pretend it's stored in a `GITHUB_TOKEN` variable (you may or may not want to actually do this for real in your situation).

```sh
# only do this once (per validity period of your token)
% git config --global url."https://$GITHUB_TOKEN:@github.com/".insteadOf "https://github.com"

# now execute your git operation(s)
% docker run -ti --rm -v ${HOME}:/root -v $(pwd):/git alpine/git \
         clone https://github.com/your-organization/some-private-repo.git
```

Pros:
- works in 2FA-enabled scenarios
- can be as granular as you need with the `.insteadOf` (including using different tokens for different organizations, etc...)
- all the pros from the baseline `alpine/git` Recommended Commandline

Cons:
- same con around mounting home dir as in the baseline `alpine/git` Recommended Commandline
- your PAT will be sitting at rest in plaintext in your ${HOME}/.gitconfig file on host machine

#### Variation - just mount the host user's `.gitconfig`

```sh
% git config --global url."https://$GITHUB_TOKEN:@github.com/".insteadOf "https://github.com"

% docker run -ti --rm \
         -u $(id -u):$(id -g) \
         -e HOME=/tmp \
         -v ${HOME}/.gitconfig:/tmp/.gitconfig \
         -v $(pwd):/git alpine/git \
         clone https://github.com/your-organization/some-private-repo.git
```

- `-u $(id -u):$(id -g)` - to make sure that perms + flags are correct w.r.t. filesystem operations
- `-e HOME=/tmp` - makes a guaranteed-writable folder the "home" for our overridden user (i.e. `/root` is no longer accessible)
- `-v ${HOME}/.gitconfig:/tmp/.gitconfig` - mount just the `.gitconfig` instead of the entire host home folder

### Github Personal Access Token - via `-e GITHUB_TOKEN=` on `docker run`

If you don't want an extra copy of your PAT sitting in plaintext at rest on your host machine, and you have the ability to obtain it on demand securely when executing the docker command, you can pass it into the container via an env var..  and then do something within the container to prep the config.

```sh
% docker run -ti --rm \
         -u $(id -u):$(id -g) \
         -e GITHUB_TOKEN=${GITHUB_TOKEN} \
         -e HOME=/tmp \
         --tmpfs /tmp \
         -v $(pwd):/git alpine/git \
         config --global url."https://$GITHUB_TOKEN:@github.com/".insteadOf "https://github.com" \
         && git clone https://github.com/your-organization/some-private-repo.git
```

Pros:
- your PAT's not in any (extra) filesystem files at rest
- can be aliased

Cons:
- not loving passing the env var into the container

#### Variation - use host-centric parameter expansion for the PAT rather than env var

```sh
% docker run -ti --rm \
         -u $(id -u):$(id -g) \
         -e HOME=/tmp \
         --tmpfs /tmp \
         -v $(pwd):/git alpine/git \
         config --global url."https://${GITHUB_TOKEN}:@github.com/".insteadOf "https://github.com" \
         && git clone https://github.com/your-organization/some-private-repo.git
```

### Github Credential Manager - Proxy Host's Credential Manager to Container?

VSCode's devcontainer mechanism includes a magic javascript "credential manager" in combo with VSCode's own host-to-container channel to automatically delegate any in-container credential manager request to the host's credential manager. It may be worth digging in deeper to see if something similar can be accomplished if folks don't like to use the PATs.

TODO: Figure this out...

## References

Some links I'd found while investigating this issue. NOTE: Several of these actually do the unwise thing of effectively baking creds into docker image layers, so read through these with caution.

- https://medium.com/paperchain/fetching-private-github-repos-from-a-docker-container-273f25ec5a74
- https://docs.docker.com/develop/develop-images/build_enhancements/#new-docker-build-secret-information
- https://stackoverflow.com/questions/66589291/github-access-with-2fa-inside-remote-docker-container
- https://newbedev.com/how-to-clone-a-git-repository-from-a-docker-container
- https://docs.docker.com/storage/tmpfs/
