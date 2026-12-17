109a8f0be896
================
2026-12-17 12:59:24 UTC

- [Image info](#image-info)
- [Dev Container info](#dev-container-info)
  - [The `devcontainer-info` command's
    output](#the-devcontainer-info-commands-output)
  - [Dev Container metadata](#dev-container-metadata)
- [Installed packages](#installed-packages)
  - [apt packages](#apt-packages)
  - [R packages](#r-packages)

*This report was generated from
[`e3f5f98`](https://github.com/rocker-org/devcontainer-images/tree/e3f5f98207c900bc4be2c316285bc241128d2ce7),
and based on the amd64 architecture image.*

## Image info

| name | value |
|:---|:---|
| ImageID | `sha256:109a8f0be896034d6f3237f6fe02cf029f0b2baf56fa7a2f462d5c866d6d7a05` |
| RepoTags | `ghcr.io/rocker-org/devcontainer/tidyverse:4`, `ghcr.io/rocker-org/devcontainer/tidyverse:4.6` |
| RepoDigests | `ghcr.io/rocker-org/devcontainer/tidyverse@sha256:109a8f0be896034d6f3237f6fe02cf029f0b2baf56fa7a2f462d5c866d6d7a05` |
| CreatedTime | 2026-12-17T12:55:05.445664011Z |
| Size | 1,248MB |
| Env | PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin, R_VERSION=4.6.2, R_HOME=/usr/local/lib/R, TZ=Etc/UTC, CRAN=<https://p3m.dev/cran/__linux__/resolute/latest>, LANG=en_US.UTF-8, S6_VERSION=v2.1.0.2, RSTUDIO_VERSION=2026.12.0+298, DEFAULT_USER=rstudio |
| ExposedPorts | 8787/tcp |
| Entrypoint |  |
| Cmd | \["/init"\] |

## Dev Container info

### The `devcontainer-info` command's output

    Development container image information

    - Definition ID: tidyverse
    - Variant: 4.6
    - Source code repository: https://github.com/rocker-org/devcontainer-images
    - Source code revision: e3f5f98207c900bc4be2c316285bc241128d2ce7
    - Timestamp: Thu Dec 17 12:52:38 UTC 2026

### Dev Container metadata

``` json
[
    {
        "id": "ghcr.io/devcontainers/features/common-utils:2"
    },
    {
        "id": "ghcr.io/rocker-org/devcontainer-features/pandoc:1"
    },
    {
        "id": "ghcr.io/rocker-org/devcontainer-features/r-rig:2",
        "customizations": {
            "vscode": {
                "extensions": [
                    "REditorSupport.r"
                ],
                "settings": {
                    "[r]": {
                        "editor.wordSeparators": "`~!@#%$^&*()-=+[{]}\\|;:'\",<>/?"
                    }
                }
            }
        }
    },
    {
        "id": "ghcr.io/rocker-org/devcontainer-features/r-packages:2"
    },
    {
        "customizations": {
            "vscode": {
                "settings": {
                    "r.consolePath": "arf",
                    "r.bracketedPaste": true
                }
            }
        },
        "remoteUser": "rstudio"
    }
]
 
```

## Installed packages

### apt packages

| package                      | version                            |
|:-----------------------------|:-----------------------------------|
| adduser                      | 3.153ubuntu1                       |
| apt                          | 3.2.2ubuntu0.1                     |
| apt-transport-https          | 3.2.2ubuntu0.1                     |
| apt-utils                    | 3.2.2ubuntu0.1                     |
| base-files                   | 14ubuntu6.3                        |
| base-passwd                  | 3.6.8                              |
| bash                         | 5.3-2ubuntu1                       |
| bash-completion              | 1:2.16.0-8build1                   |
| binutils                     | 2.46-3ubuntu2.2                    |
| binutils-common              | 2.46-3ubuntu2.2                    |
| binutils-x86-64-linux-gnu    | 2.46-3ubuntu2.2                    |
| bsdextrautils                | 2.41.3-3ubuntu2.4                  |
| bsdutils                     | 1:2.41.3-3ubuntu2.4                |
| bubblewrap                   | 0.11.1-1ubuntu0.3                  |
| bzip2                        | 1.0.8-6ubuntu0.1                   |
| ca-certificates              | 20261130ubuntu0.26.04.1            |
| cmake                        | 4.2.3-2ubuntu2                     |
| cmake-data                   | 4.2.3-2ubuntu2                     |
| comerr-dev                   | 2.1-1.47.2-3ubuntu4                |
| coreutils                    | 9.5-1ubuntu2+0.0.0\~ubuntu25       |
| coreutils-from-uutils        | 0.0.0\~ubuntu25                    |
| cpp                          | 4:15.2.0-5ubuntu1                  |
| cpp-15                       | 15.2.0-16ubuntu1                   |
| cpp-15-x86-64-linux-gnu      | 15.2.0-16ubuntu1                   |
| cpp-x86-64-linux-gnu         | 4:15.2.0-5ubuntu1                  |
| curl                         | 8.18.0-1ubuntu2.8                  |
| dash                         | 0.5.12-12ubuntu3                   |
| dbus                         | 1.16.2-2ubuntu4.1                  |
| dbus-bin                     | 1.16.2-2ubuntu4.1                  |
| dbus-daemon                  | 1.16.2-2ubuntu4.1                  |
| dbus-session-bus-common      | 1.16.2-2ubuntu4.1                  |
| dbus-system-bus-common       | 1.16.2-2ubuntu4.1                  |
| dbus-user-session            | 1.16.2-2ubuntu4.1                  |
| debconf                      | 1.5.92                             |
| debianutils                  | 5.23.2build1                       |
| default-libmysqlclient-dev   | 1.1.1ubuntu2                       |
| dialog                       | 1.3-20260107-1                     |
| diffutils                    | 1:3.12-1ubuntu0.1                  |
| dirmngr                      | 2.4.8-4ubuntu3.2                   |
| distro-info-data             | 2026.10.12-0ubuntu0.26.04.1        |
| dpkg                         | 1.23.7ubuntu1.1                    |
| e2fsprogs                    | 1.47.2-3ubuntu4                    |
| file                         | 1:5.46-5build2                     |
| findutils                    | 4.10.0-3build2                     |
| fontconfig                   | 2.17.1-3ubuntu1                    |
| fontconfig-config            | 2.17.1-3ubuntu1                    |
| fonts-texgyre                | 20180621-7                         |
| fonts-urw-base35             | 20200910-8build1                   |
| g++                          | 4:15.2.0-5ubuntu1                  |
| g++-15                       | 15.2.0-16ubuntu1                   |
| g++-15-x86-64-linux-gnu      | 15.2.0-16ubuntu1                   |
| g++-x86-64-linux-gnu         | 4:15.2.0-5ubuntu1                  |
| gcc                          | 4:15.2.0-5ubuntu1                  |
| gcc-15                       | 15.2.0-16ubuntu1                   |
| gcc-15-base                  | 15.2.0-16ubuntu1                   |
| gcc-15-x86-64-linux-gnu      | 15.2.0-16ubuntu1                   |
| gcc-16-base                  | 16-20260322-1ubuntu1.1             |
| gcc-x86-64-linux-gnu         | 4:15.2.0-5ubuntu1                  |
| gdebi-core                   | 0.9.5.8                            |
| gfortran                     | 4:15.2.0-5ubuntu1                  |
| gfortran-15                  | 15.2.0-16ubuntu1                   |
| gfortran-15-x86-64-linux-gnu | 15.2.0-16ubuntu1                   |
| gfortran-x86-64-linux-gnu    | 4:15.2.0-5ubuntu1                  |
| gir1.2-freedesktop           | 1.86.0-6build1                     |
| gir1.2-freedesktop-dev       | 1.86.0-6build1                     |
| gir1.2-glib-2.0              | 2.88.0-1ubuntu0.1                  |
| gir1.2-glib-2.0-dev          | 2.88.0-1ubuntu0.1                  |
| gir1.2-harfbuzz-0.0          | 12.3.2-2                           |
| girepository-tools           | 2.88.0-1ubuntu0.1                  |
| git                          | 1:2.53.0-1ubuntu1.2                |
| git-man                      | 1:2.53.0-1ubuntu1.2                |
| gnu-coreutils                | 9.7-3ubuntu2.1                     |
| gnupg                        | 2.4.8-4ubuntu3.2                   |
| gnupg2                       | 2.4.8-4ubuntu3.2                   |
| gpg                          | 2.4.8-4ubuntu3.2                   |
| gpg-agent                    | 2.4.8-4ubuntu3.2                   |
| gpgconf                      | 2.4.8-4ubuntu3.2                   |
| gpgsm                        | 2.4.8-4ubuntu3.2                   |
| gpgv                         | 2.4.8-4ubuntu3.2                   |
| grep                         | 3.12-1                             |
| groff-base                   | 1.23.0-10                          |
| gsfonts                      | 2:20200910-8build1                 |
| gzip                         | 1.14-1\~exp2ubuntu1.1              |
| hostname                     | 3.25build1                         |
| htop                         | 3.4.1-5build2                      |
| icu-devtools                 | 78.2-2ubuntu1.1                    |
| init-system-helpers          | 1.69                               |
| iproute2                     | 6.19.0-1ubuntu1.1                  |
| iptables                     | 1.8.11-2ubuntu3                    |
| jq                           | 1.8.1-4ubuntu2.2                   |
| krb5-multidev                | 1.22.1-2ubuntu4.3                  |
| less                         | 668-1build1                        |
| libacl1                      | 2.3.2-2                            |
| libapparmor1                 | 5.0.2-0ubuntu1\~26.04.1            |
| libapt-pkg7.0                | 3.2.2ubuntu0.1                     |
| libarchive13t64              | 3.8.5-1ubuntu2.4                   |
| libasan8                     | 16-20260322-1ubuntu1.1             |
| libassuan9                   | 3.0.2-2build1                      |
| libatomic1                   | 16-20260322-1ubuntu1.1             |
| libattr1                     | 1:2.5.2-4ubuntu0.1                 |
| libaudit-common              | 1:4.1.2-1ubuntu0.1                 |
| libaudit1                    | 1:4.1.2-1ubuntu0.1                 |
| libbinutils                  | 2.46-3ubuntu2.2                    |
| libblas-dev                  | 3.12.1-7ubuntu1                    |
| libblas3                     | 3.12.1-7ubuntu1                    |
| libblkid-dev                 | 2.41.3-3ubuntu2.4                  |
| libblkid1                    | 2.41.3-3ubuntu2.4                  |
| libbpf1                      | 1:1.6.3-1ubuntu1                   |
| libbrotli-dev                | 1.2.0-3ubuntu0.1                   |
| libbrotli1                   | 1.2.0-3ubuntu0.1                   |
| libbsd0                      | 0.12.2-2build2                     |
| libbz2-1.0                   | 1.0.8-6ubuntu0.1                   |
| libbz2-dev                   | 1.0.8-6ubuntu0.1                   |
| libbz2-ocaml                 | 0.8.0-3build1                      |
| libc-bin                     | 2.43-2ubuntu2.8                    |
| libc-dev-bin                 | 2.43-2ubuntu2.8                    |
| libc-gconv-modules-extra     | 2.43-2ubuntu2.8                    |
| libc6                        | 2.43-2ubuntu2.8                    |
| libc6-dev                    | 2.43-2ubuntu2.8                    |
| libcairo-gobject2            | 1.18.4-3                           |
| libcairo-script-interpreter2 | 1.18.4-3                           |
| libcairo2                    | 1.18.4-3                           |
| libcairo2-dev                | 1.18.4-3                           |
| libcap-ng0                   | 0.8.5-4build5                      |
| libcap2                      | 1:2.75-10ubuntu2                   |
| libcap2-bin                  | 1:2.75-10ubuntu2                   |
| libcbor0.10                  | 0.10.2-2ubuntu3                    |
| libcc1-0                     | 16-20260322-1ubuntu1.1             |
| libclang-21-dev              | 1:21.1.8-6ubuntu1                  |
| libclang-common-21-dev       | 1:21.1.8-6ubuntu1                  |
| libclang-dev                 | 1:21.1.6-71                        |
| libclang1-21                 | 1:21.1.8-6ubuntu1                  |
| libcom-err2                  | 1.47.2-3ubuntu4                    |
| libcrypt1                    | 1:4.5.1-1                          |
| libctf-nobfd0                | 2.46-3ubuntu2.2                    |
| libctf0                      | 2.46-3ubuntu2.2                    |
| libcurl3t64-gnutls           | 8.18.0-1ubuntu2.8                  |
| libcurl4-openssl-dev         | 8.18.0-1ubuntu2.8                  |
| libcurl4t64                  | 8.18.0-1ubuntu2.8                  |
| libdatrie1                   | 0.2.14-1                           |
| libdb5.3t64                  | 5.3.28+dfsg2-10ubuntu1             |
| libdbus-1-3                  | 1.16.2-2ubuntu4.1                  |
| libdebconfclient0            | 0.280ubuntu1                       |
| libdeflate-dev               | 1.23-2ubuntu1                      |
| libdeflate0                  | 1.23-2ubuntu1                      |
| libdialog15                  | 1.3-20260107-1                     |
| libdrm-amdgpu1               | 2.4.134-3\~ubuntu0.26.04.1         |
| libdrm-common                | 2.4.134-3\~ubuntu0.26.04.1         |
| libdrm-intel1                | 2.4.134-3\~ubuntu0.26.04.1         |
| libdrm2                      | 2.4.134-3\~ubuntu0.26.04.1         |
| libedit2                     | 3.1-20251016-1                     |
| libelf1t64                   | 0.194-4                            |
| liberror-perl                | 0.17030-1                          |
| libevent-2.1-7t64            | 2.1.12-stable-10ubuntu0.3          |
| libexpat1                    | 2.7.4-1ubuntu0.5                   |
| libexpat1-dev                | 2.7.4-1ubuntu0.5                   |
| libext2fs2t64                | 1.47.2-3ubuntu4                    |
| libffi-dev                   | 3.5.2-4                            |
| libffi8                      | 3.5.2-4                            |
| libfido2-1                   | 1.16.0-2build1                     |
| libfontconfig-dev            | 2.17.1-3ubuntu1                    |
| libfontconfig1               | 2.17.1-3ubuntu1                    |
| libfontconfig1-dev           | 2.17.1-3ubuntu1                    |
| libfontenc1                  | 1:1.1.8-1build2                    |
| libfreetype-dev              | 2.14.2+dfsg-1ubuntu0.2             |
| libfreetype6                 | 2.14.2+dfsg-1ubuntu0.2             |
| libfribidi-dev               | 1.0.16-5                           |
| libfribidi0                  | 1.0.16-5                           |
| libgbm1                      | 26.2.4-1ubuntu1\~26.04.1           |
| libgc1                       | 1:8.2.12-1                         |
| libgcc-15-dev                | 15.2.0-16ubuntu1                   |
| libgcc-s1                    | 16-20260322-1ubuntu1.1             |
| libgcrypt20                  | 1.12.0-2ubuntu1.1                  |
| libgdbm-compat4t64           | 1.26-1build1                       |
| libgdbm6t64                  | 1.26-1build1                       |
| libgfortran-15-dev           | 15.2.0-16ubuntu1                   |
| libgfortran5                 | 16-20260322-1ubuntu1.1             |
| libgio-2.0-dev               | 2.88.0-1ubuntu0.1                  |
| libgio-2.0-dev-bin           | 2.88.0-1ubuntu0.1                  |
| libgirepository-2.0-0        | 2.88.0-1ubuntu0.1                  |
| libgit2-1.9                  | 1.9.1+ds-1ubuntu1.3                |
| libgit2-dev                  | 1.9.1+ds-1ubuntu1.3                |
| libgl1                       | 1.7.0-3                            |
| libgl1-mesa-dri              | 26.2.4-1ubuntu1\~26.04.1           |
| libglib2.0-0t64              | 2.88.0-1ubuntu0.1                  |
| libglib2.0-bin               | 2.88.0-1ubuntu0.1                  |
| libglib2.0-data              | 2.88.0-1ubuntu0.1                  |
| libglib2.0-dev               | 2.88.0-1ubuntu0.1                  |
| libglib2.0-dev-bin           | 2.88.0-1ubuntu0.1                  |
| libglut3.12                  | 3.4.0-6                            |
| libglvnd0                    | 1.7.0-3                            |
| libglx-mesa0                 | 26.2.4-1ubuntu1\~26.04.1           |
| libglx0                      | 1.7.0-3                            |
| libgmp-dev                   | 2:6.3.0+dfsg-5ubuntu2              |
| libgmp10                     | 2:6.3.0+dfsg-5ubuntu2              |
| libgmpxx4ldbl                | 2:6.3.0+dfsg-5ubuntu2              |
| libgnutls-dane0t64           | 3.8.12-2ubuntu1.1                  |
| libgnutls-openssl27t64       | 3.8.12-2ubuntu1.1                  |
| libgnutls28-dev              | 3.8.12-2ubuntu1.1                  |
| libgnutls30t64               | 3.8.12-2ubuntu1.1                  |
| libgomp1                     | 16-20260322-1ubuntu1.1             |
| libgpg-error0                | 1.58-2                             |
| libgprofng0                  | 2.46-3ubuntu2.2                    |
| libgraphite2-3               | 1.3.14-11ubuntu1.1                 |
| libgraphite2-dev             | 1.3.14-11ubuntu1.1                 |
| libgssapi-krb5-2             | 1.22.1-2ubuntu4.3                  |
| libgssrpc4t64                | 1.22.1-2ubuntu4.3                  |
| libharfbuzz-cairo0           | 12.3.2-2                           |
| libharfbuzz-dev              | 12.3.2-2                           |
| libharfbuzz-gobject0         | 12.3.2-2                           |
| libharfbuzz-icu0             | 12.3.2-2                           |
| libharfbuzz-subset0          | 12.3.2-2                           |
| libharfbuzz0b                | 12.3.2-2                           |
| libhogweed6t64               | 3.10.2-1                           |
| libhttp-parser-dev           | 2.9.4-6build2                      |
| libhttp-parser2.9            | 2.9.4-6build2                      |
| libhwasan0                   | 16-20260322-1ubuntu1.1             |
| libice-dev                   | 2:1.1.1-1build1                    |
| libice6                      | 2:1.1.1-1build1                    |
| libicu-dev                   | 78.2-2ubuntu1.1                    |
| libicu78                     | 78.2-2ubuntu1.1                    |
| libidn2-0                    | 2.3.8-4build1                      |
| libidn2-dev                  | 2.3.8-4build1                      |
| libip4tc2                    | 1.8.11-2ubuntu3                    |
| libip6tc2                    | 1.8.11-2ubuntu3                    |
| libisl23                     | 0.27-1build1                       |
| libitm1                      | 16-20260322-1ubuntu1.1             |
| libjansson4                  | 2.14-2build4                       |
| libjbig-dev                  | 2.1-6.1ubuntu3                     |
| libjbig0                     | 2.1-6.1ubuntu3                     |
| libjpeg-dev                  | 8c-2ubuntu12                       |
| libjpeg-turbo-progs          | 2.1.5-4ubuntu4                     |
| libjpeg-turbo8               | 2.1.5-4ubuntu4                     |
| libjpeg-turbo8-dev           | 2.1.5-4ubuntu4                     |
| libjpeg8                     | 8c-2ubuntu12                       |
| libjpeg8-dev                 | 8c-2ubuntu12                       |
| libjq1                       | 1.8.1-4ubuntu2.2                   |
| libjs-jquery                 | 3.7.1+dfsg+\~3.5.33-1build1        |
| libjs-sphinxdoc              | 8.2.3-12                           |
| libjs-underscore             | 1.13.8<sub>dfsg+</sub>1.13.0-1     |
| libjsoncpp26                 | 1.9.6-5                            |
| libk5crypto3                 | 1.22.1-2ubuntu4.3                  |
| libkadm5clnt-mit12           | 1.22.1-2ubuntu4.3                  |
| libkadm5srv-mit12            | 1.22.1-2ubuntu4.3                  |
| libkdb5-10t64                | 1.22.1-2ubuntu4.3                  |
| libkeyutils1                 | 1.6.3-6ubuntu3                     |
| libkrb5-3                    | 1.22.1-2ubuntu4.3                  |
| libkrb5-dev                  | 1.22.1-2ubuntu4.3                  |
| libkrb5support0              | 1.22.1-2ubuntu4.3                  |
| libksba8                     | 1.6.7-2build1                      |
| liblapack-dev                | 3.12.1-7ubuntu1                    |
| liblapack3                   | 3.12.1-7ubuntu1                    |
| libldap-common               | 2.6.13+dfsg-0ubuntu0.26.04.1       |
| libldap-dev                  | 2.6.13+dfsg-0ubuntu0.26.04.1       |
| libldap2                     | 2.6.13+dfsg-0ubuntu0.26.04.1       |
| liblerc-dev                  | 4.0.0+ds-5ubuntu2                  |
| liblerc4                     | 4.0.0+ds-5ubuntu2                  |
| libllvm21                    | 1:21.1.8-6ubuntu1                  |
| libllvm22                    | 1:22.1.2-1ubuntu1                  |
| liblsan0                     | 16-20260322-1ubuntu1.1             |
| liblsof0                     | 4.99.4+dfsg-2build2                |
| libltdl7                     | 2.5.4-9                            |
| liblttng-ust-common1t64      | 2.14.0-1.1                         |
| liblttng-ust-ctl6            | 2.14.0-1.1                         |
| liblttng-ust1t64             | 2.14.0-1.1                         |
| liblz4-1                     | 1.10.0-8                           |
| liblzma-dev                  | 5.8.3-1ubuntu0.1                   |
| liblzma-doc                  | 5.8.3-1ubuntu0.1                   |
| liblzma5                     | 5.8.3-1ubuntu0.1                   |
| liblzo2-2                    | 2.10-3build2                       |
| libmagic-mgc                 | 1:5.46-5build2                     |
| libmagic1t64                 | 1:5.46-5build2                     |
| libmd0                       | 1.1.0-2build4                      |
| libmnl0                      | 1.0.5-3build1                      |
| libmount-dev                 | 2.41.3-3ubuntu2.4                  |
| libmount1                    | 2.41.3-3ubuntu2.4                  |
| libmpc3                      | 1.3.1-3                            |
| libmpfr6                     | 4.2.2-3                            |
| libmysqlclient-dev           | 8.4.13.1-0ubuntu0.26.04.1          |
| libmysqlclient24             | 8.4.13.1-0ubuntu0.26.04.1          |
| libncursesw6                 | 6.6+20251231-1                     |
| libnetfilter-conntrack3      | 1.1.1-1                            |
| libnettle8t64                | 3.10.2-1                           |
| libnfnetlink0                | 1.0.2-3build1                      |
| libnftnl11                   | 1.3.1-1                            |
| libnghttp2-14                | 1.68.0-2ubuntu0.3                  |
| libnghttp2-dev               | 1.68.0-2ubuntu0.3                  |
| libnpth0t64                  | 1.8-3build1                        |
| libnuma1                     | 2.0.19-1build1                     |
| libobjc-15-dev               | 15.2.0-16ubuntu1                   |
| libobjc4                     | 16-20260322-1ubuntu1.1             |
| libodbc2                     | 2.3.14-1                           |
| libodbccr2                   | 2.3.14-1                           |
| libodbcinst2                 | 2.3.14-1                           |
| libonig5                     | 6.9.10-1build1                     |
| libopenblas-dev              | 0.3.32+ds-5                        |
| libopenblas-pthread-dev      | 0.3.32+ds-5                        |
| libopenblas0                 | 0.3.32+ds-5                        |
| libopenblas0-pthread         | 0.3.32+ds-5                        |
| libp11-kit-dev               | 0.26.2-2                           |
| libp11-kit0                  | 0.26.2-2                           |
| libpam-modules               | 1.7.0-5ubuntu3.2                   |
| libpam-modules-bin           | 1.7.0-5ubuntu3.2                   |
| libpam-runtime               | 1.7.0-5ubuntu3.2                   |
| libpam-systemd               | 259.9-0ubuntu0.1                   |
| libpam0g                     | 1.7.0-5ubuntu3.2                   |
| libpango-1.0-0               | 1.57.0-1ubuntu0.1                  |
| libpangocairo-1.0-0          | 1.57.0-1ubuntu0.1                  |
| libpangoft2-1.0-0            | 1.57.0-1ubuntu0.1                  |
| libpciaccess0                | 0.18.1-1ubuntu4.1                  |
| libpcre2-16-0                | 10.46-1ubuntu0.1                   |
| libpcre2-32-0                | 10.46-1ubuntu0.1                   |
| libpcre2-8-0                 | 10.46-1ubuntu0.1                   |
| libpcre2-dev                 | 10.46-1ubuntu0.1                   |
| libpcre2-ocaml               | 8.0.4-1build2                      |
| libpcre2-posix3              | 10.46-1ubuntu0.1                   |
| libperl5.40                  | 5.40.1-7ubuntu0.6                  |
| libpipeline1                 | 1.5.8-2                            |
| libpixman-1-0                | 0.46.4-1                           |
| libpixman-1-dev              | 0.46.4-1                           |
| libpkgconf7                  | 2.5.1-4                            |
| libpng-dev                   | 1.6.57-1ubuntu0.1                  |
| libpng16-16t64               | 1.6.57-1ubuntu0.1                  |
| libpopt0                     | 1.19+dfsg-2ubuntu0.26.04.1         |
| libpq-dev                    | 18.7-0ubuntu0.26.04.1              |
| libpq5                       | 18.7-0ubuntu0.26.04.1              |
| libproc2-0                   | 2:4.0.4-9ubuntu1                   |
| libpsl-dev                   | 0.21.2-1.1build2                   |
| libpsl5t64                   | 0.21.2-1.1build2                   |
| libpython3-stdlib            | 3.14.3-0ubuntu2                    |
| libpython3.14-minimal        | 3.14.4-1ubuntu0.2                  |
| libpython3.14-stdlib         | 3.14.4-1ubuntu0.2                  |
| libquadmath0                 | 16-20260322-1ubuntu1.1             |
| libreadline8t64              | 8.3-4                              |
| librhash1                    | 1.4.6-1.1                          |
| librtmp-dev                  | 2.4+20151223.gitfa8646d.1-3        |
| librtmp1                     | 2.4+20151223.gitfa8646d.1-3        |
| libsasl2-2                   | 2.1.28+dfsg1-9ubuntu3.1            |
| libsasl2-dev                 | 2.1.28+dfsg1-9ubuntu3.1            |
| libsasl2-modules-db          | 2.1.28+dfsg1-9ubuntu3.1            |
| libseccomp2                  | 2.6.0-2ubuntu5                     |
| libselinux-dev               | 3.9-4build1                        |
| libselinux1                  | 3.9-4build1                        |
| libsemanage-common           | 3.9-1build1                        |
| libsemanage2                 | 3.9-1build1                        |
| libsensors-config            | 1:3.6.2-2build1                    |
| libsensors5                  | 1:3.6.2-2build1                    |
| libsepol-dev                 | 3.9-2                              |
| libsepol2                    | 3.9-2                              |
| libsframe3                   | 2.46-3ubuntu2.2                    |
| libsharpyuv-dev              | 1.5.0-0.1build1                    |
| libsharpyuv0                 | 1.5.0-0.1build1                    |
| libslirp0                    | 4.9.1-1ubuntu1.1                   |
| libsm-dev                    | 2:1.2.6-1build1                    |
| libsm6                       | 2:1.2.6-1build1                    |
| libsmartcols1                | 2.41.3-3ubuntu2.4                  |
| libsqlite3-0                 | 3.46.1-9ubuntu0.5                  |
| libsqlite3-dev               | 3.46.1-9ubuntu0.5                  |
| libss2                       | 1.47.2-3ubuntu4                    |
| libssh2-1-dev                | 1.11.1-1ubuntu0.26.04.4            |
| libssh2-1t64                 | 1.11.1-1ubuntu0.26.04.4            |
| libssl-dev                   | 3.5.5-1ubuntu3.8                   |
| libssl3t64                   | 3.5.5-1ubuntu3.8                   |
| libstdc++-15-dev             | 15.2.0-16ubuntu1                   |
| libstdc++6                   | 16-20260322-1ubuntu1.1             |
| libstdlib-ocaml              | 5.4.0-3ubuntu1                     |
| libsysprof-capture-4-dev     | 50.0-1                             |
| libsystemd-shared            | 259.9-0ubuntu0.1                   |
| libsystemd0                  | 259.9-0ubuntu0.1                   |
| libtasn1-6                   | 4.21.0-2                           |
| libtasn1-6-dev               | 4.21.0-2                           |
| libthai-data                 | 0.1.30-1                           |
| libthai0                     | 0.1.30-1                           |
| libtiff-dev                  | 4.7.0-3ubuntu5.2                   |
| libtiff-doc                  | 4.7.0-3ubuntu5.2                   |
| libtiff-opengl               | 4.7.0-3ubuntu5.2                   |
| libtiff-tools                | 4.7.0-3ubuntu5.2                   |
| libtiff5-dev                 | 4.7.0-3ubuntu5.2                   |
| libtiff6                     | 4.7.0-3ubuntu5.2                   |
| libtiffxx6                   | 4.7.0-3ubuntu5.2                   |
| libtinfo6                    | 6.6+20251231-1                     |
| libtirpc-common              | 1.3.7-0.1                          |
| libtirpc3t64                 | 1.3.7-0.1                          |
| libtsan2                     | 16-20260322-1ubuntu1.1             |
| libturbojpeg0                | 1:2.1.5-4ubuntu4                   |
| libubsan1                    | 16-20260322-1ubuntu1.1             |
| libuchardet0                 | 0.0.8-2                            |
| libudev1                     | 259.9-0ubuntu0.1                   |
| libunbound8                  | 1.24.2-1ubuntu2.4                  |
| libunistring5                | 1.3-2build1                        |
| libunwind8                   | 1.8.3-0ubuntu1                     |
| libuuid1                     | 2.41.3-3ubuntu2.4                  |
| libuv1-dev                   | 1.51.0-2ubuntu1                    |
| libuv1t64                    | 1.51.0-2ubuntu1                    |
| libvulkan1                   | 1.4.341.0-1                        |
| libwebp-dev                  | 1.5.0-0.1build1                    |
| libwebp7                     | 1.5.0-0.1build1                    |
| libwebpdecoder3              | 1.5.0-0.1build1                    |
| libwebpdemux2                | 1.5.0-0.1build1                    |
| libwebpmux3                  | 1.5.0-0.1build1                    |
| libwrap0                     | 7.6.q-36build2                     |
| libx11-6                     | 2:1.8.13-1ubuntu0.1                |
| libx11-data                  | 2:1.8.13-1ubuntu0.1                |
| libx11-dev                   | 2:1.8.13-1ubuntu0.1                |
| libx11-xcb1                  | 2:1.8.13-1ubuntu0.1                |
| libxau-dev                   | 1:1.0.11-1build2                   |
| libxau6                      | 1:1.0.11-1build2                   |
| libxcb-dri3-0                | 1.17.0-2ubuntu1                    |
| libxcb-glx0                  | 1.17.0-2ubuntu1                    |
| libxcb-present0              | 1.17.0-2ubuntu1                    |
| libxcb-randr0                | 1.17.0-2ubuntu1                    |
| libxcb-render0               | 1.17.0-2ubuntu1                    |
| libxcb-render0-dev           | 1.17.0-2ubuntu1                    |
| libxcb-shm0                  | 1.17.0-2ubuntu1                    |
| libxcb-shm0-dev              | 1.17.0-2ubuntu1                    |
| libxcb-sync1                 | 1.17.0-2ubuntu1                    |
| libxcb-xfixes0               | 1.17.0-2ubuntu1                    |
| libxcb1                      | 1.17.0-2ubuntu1                    |
| libxcb1-dev                  | 1.17.0-2ubuntu1                    |
| libxdmcp-dev                 | 1:1.1.5-2                          |
| libxdmcp6                    | 1:1.1.5-2                          |
| libxext-dev                  | 2:1.3.4-1build3                    |
| libxext6                     | 2:1.3.4-1build3                    |
| libxi6                       | 2:1.8.2-2ubuntu0.26.04.2           |
| libxml2-16                   | 2.15.2+dfsg-0.1ubuntu0.3           |
| libxml2-dev                  | 2.15.2+dfsg-0.1ubuntu0.3           |
| libxrender-dev               | 1:0.9.12-1ubuntu0.26.04.1          |
| libxrender1                  | 1:0.9.12-1ubuntu0.26.04.1          |
| libxshmfence1                | 1.3.3-1build1                      |
| libxt6t64                    | 1:1.2.1-1.3build1                  |
| libxtables12                 | 1.8.11-2ubuntu3                    |
| libxtst6                     | 2:1.2.5-1ubuntu0.1                 |
| libxxf86vm1                  | 1:1.1.4-2                          |
| libxxhash0                   | 0.8.3-2build1                      |
| libz3-4                      | 4.13.3-1build1                     |
| libzstd-dev                  | 1.5.7+dfsg-3ubuntu0.1              |
| libzstd1                     | 1.5.7+dfsg-3ubuntu0.1              |
| linux-libc-dev               | 7.0.0-48.48                        |
| locales                      | 2.43-2ubuntu2.8                    |
| login                        | 1:4.16.0-2+really2.41.3-3ubuntu2.4 |
| login.defs                   | 1:4.17.4-2ubuntu3.2                |
| logsave                      | 1.47.2-3ubuntu4                    |
| lsb-release                  | 12.1-2build1                       |
| lsof                         | 4.99.4+dfsg-2build2                |
| make                         | 4.4.1-3                            |
| man-db                       | 2.13.1-1build1                     |
| manpages                     | 6.17-1                             |
| manpages-dev                 | 6.17-1                             |
| mawk                         | 1.3.4.20260129-1                   |
| media-types                  | 14.0.0build1                       |
| mesa-libgallium              | 26.2.4-1ubuntu1\~26.04.1           |
| mount                        | 2.41.3-3ubuntu2.4                  |
| mysql-common                 | 5.8+1.1.1ubuntu2                   |
| nano                         | 8.7.1-1ubuntu0.1                   |
| native-architecture          | 0.2.6build1                        |
| ncdu                         | 1.22-1build1                       |
| ncurses-base                 | 6.6+20251231-1                     |
| ncurses-bin                  | 6.6+20251231-1                     |
| net-tools                    | 2.10-2ubuntu1                      |
| netbase                      | 6.5build1                          |
| nettle-dev                   | 3.10.2-1                           |
| ocaml-base                   | 5.4.0-3ubuntu1                     |
| openssh-client               | 1:10.2p1-2ubuntu3.8                |
| openssl                      | 3.5.5-1ubuntu3.8                   |
| openssl-provider-legacy      | 3.5.5-1ubuntu3.8                   |
| pandoc                       | 3.15-1                             |
| passwd                       | 1:4.17.4-2ubuntu3.2                |
| perl                         | 5.40.1-7ubuntu0.6                  |
| perl-base                    | 5.40.1-7ubuntu0.6                  |
| perl-modules-5.40            | 5.40.1-7ubuntu0.6                  |
| pinentry-curses              | 1.3.2-3ubuntu1                     |
| pkg-config                   | 2.5.1-4                            |
| pkgconf                      | 2.5.1-4                            |
| pkgconf-bin                  | 2.5.1-4                            |
| procps                       | 2:4.0.4-9ubuntu1                   |
| psmisc                       | 23.7-2ubuntu2                      |
| pwgen                        | 2.08-2build3                       |
| python-apt-common            | 3.1.0ubuntu1.1                     |
| python3                      | 3.14.3-0ubuntu2                    |
| python3-apt                  | 3.1.0ubuntu1.1                     |
| python3-debian               | 1.0.1ubuntu2                       |
| python3-minimal              | 3.14.3-0ubuntu2                    |
| python3-packaging            | 26.0-1                             |
| python3.14                   | 3.14.4-1ubuntu0.2                  |
| python3.14-minimal           | 3.14.4-1ubuntu0.2                  |
| readline-common              | 8.3-4                              |
| rpcsvc-proto                 | 1.4.3-1build1                      |
| rstudio-server               | 2026.12.0+298                      |
| rsync                        | 3.5.2+ds1-2ubuntu0.26.04.1         |
| rust-coreutils               | 0.10.0-1ubuntu2\~26.04.2           |
| sed                          | 4.9-2ubuntu1                       |
| sensible-utils               | 0.0.26build1                       |
| shared-mime-info             | 2.4-5build3                        |
| slirp4netns                  | 1.3.3-1                            |
| socat                        | 1.8.1.1-1ubuntu0.1                 |
| strace                       | 6.19+ds-0ubuntu5                   |
| sudo                         | 1.9.17p2-1ubuntu3.3                |
| sudo-common                  | 1.2ubuntu                          |
| systemd                      | 259.9-0ubuntu0.1                   |
| systemd-sysv                 | 259.9-0ubuntu0.1                   |
| sysvinit-utils               | 3.15-5ubuntu1                      |
| tar                          | 1.35+dfsg-4ubuntu0.5               |
| tree                         | 2.3.1-1                            |
| tzdata                       | 2026f-0ubuntu0.26.04.1             |
| ubuntu-keyring               | 2023.11.28.1build1                 |
| unixodbc-common              | 2.3.14-1                           |
| unixodbc-dev                 | 2.3.14-1                           |
| unzip                        | 6.0-29ubuntu1                      |
| util-linux                   | 2.41.3-3ubuntu2.4                  |
| uuid-dev                     | 2.41.3-3ubuntu2.4                  |
| vim-common                   | 2:9.1.2141-1ubuntu4.12             |
| vim-tiny                     | 2:9.1.2141-1ubuntu4.12             |
| wget                         | 1.25.0-2ubuntu4.5                  |
| x11-common                   | 1:7.7+26ubuntu1                    |
| x11proto-dev                 | 2025.1-1                           |
| xfonts-encodings             | 1:1.0.5-0ubuntu3                   |
| xfonts-utils                 | 1:7.7+7build1                      |
| xorg-sgml-doctools           | 1:1.11-1.1build1                   |
| xtrans-dev                   | 1.6.0-1build1                      |
| xz-utils                     | 5.8.3-1ubuntu0.1                   |
| zip                          | 3.0-15ubuntu3.1                    |
| zlib1g                       | 1:1.3.dfsg+really1.3.1-1ubuntu3.2  |
| zlib1g-dev                   | 1:1.3.dfsg+really1.3.1-1ubuntu3.2  |
| zsh                          | 5.9-8ubuntu3                       |
| zsh-common                   | 5.9-8ubuntu3                       |

### R packages

| package        | version  |
|:---------------|:---------|
| arrow          | 26.0.1.1 |
| askpass        | 1.2.1    |
| assertthat     | 0.2.1    |
| backports      | 1.5.1    |
| base64enc      | 0.1-6    |
| BiocManager    | 1.30.27  |
| bit            | 4.6.0    |
| bit64          | 4.8.6    |
| blob           | 1.3.0    |
| brew           | 1.0-10   |
| brio           | 1.1.5    |
| broom          | 1.0.13   |
| bslib          | 0.12.0   |
| cachem         | 1.1.0    |
| callr          | 3.8.0    |
| carrier        | 0.4.0    |
| cellranger     | 1.1.0    |
| cli            | 3.6.6    |
| clipr          | 0.8.1    |
| collections    | 0.3.12   |
| commonmark     | 2.0.0    |
| conflicted     | 1.3.0    |
| cpp11          | 0.5.5    |
| crayon         | 1.5.3    |
| credentials    | 2.0.3    |
| curl           | 8.3.0    |
| data.table     | 1.18.6.1 |
| DBI            | 1.4.0    |
| dbplyr         | 2.6.1    |
| desc           | 1.4.3    |
| devtools       | 2.5.2    |
| diffobj        | 0.3.10   |
| digest         | 0.6.39   |
| docopt         | 0.7.2    |
| downlit        | 0.4.5    |
| dplyr          | 1.2.1    |
| dtplyr         | 1.3.3    |
| duckdb         | 2.0.1    |
| ellipsis       | 0.3.3    |
| evaluate       | 1.0.5    |
| fansi          | 1.0.7    |
| farver         | 2.1.2    |
| fastmap        | 1.2.0    |
| fontawesome    | 0.5.3    |
| forcats        | 1.0.1    |
| fs             | 2.1.0    |
| fst            | 0.9.8    |
| fstcore        | 0.10.0   |
| gargle         | 1.7.0    |
| generics       | 0.1.4    |
| gert           | 2.5.0    |
| ggplot2        | 4.0.5    |
| gh             | 1.6.1    |
| gitcreds       | 0.1.2    |
| glue           | 1.8.1    |
| googledrive    | 2.2.0    |
| googlesheets4  | 1.1.3    |
| gtable         | 0.3.6    |
| haven          | 2.6.0    |
| highr          | 0.12     |
| hms            | 1.1.4    |
| htmltools      | 0.5.9    |
| htmlwidgets    | 1.6.4    |
| httpgd         | 3.0.0    |
| httpuv         | 1.6.17   |
| httr           | 1.4.9    |
| httr2          | 1.3.0    |
| ids            | 1.0.1    |
| ini            | 0.3.1    |
| isoband        | 0.3.0    |
| jquerylib      | 0.1.4    |
| jsonlite       | 2.0.0    |
| knitr          | 1.52     |
| labeling       | 0.4.3    |
| Lahman         | 14.0-0   |
| languageserver | 0.3.23   |
| later          | 1.4.8    |
| lifecycle      | 1.0.5    |
| littler        | 0.3.24   |
| lobstr         | 1.2.2    |
| lubridate      | 1.9.5    |
| magrittr       | 2.0.5    |
| memoise        | 2.0.1    |
| mime           | 0.13     |
| miniUI         | 0.1.2    |
| mirai          | 2.7.4    |
| modelr         | 0.1.11   |
| nanonext       | 1.10.4   |
| nycflights13   | 1.0.2    |
| openssl        | 3.0.0    |
| otel           | 0.3.0    |
| pak            | 0.11.2   |
| pillar         | 1.11.1   |
| pkgbuild       | 1.4.8    |
| pkgconfig      | 2.0.3    |
| pkgdown        | 2.2.1    |
| pkgload        | 1.5.3    |
| praise         | 1.0.0    |
| prettyunits    | 1.2.0    |
| processx       | 3.10.0   |
| profvis        | 0.4.0    |
| progress       | 1.2.3    |
| promises       | 1.5.0    |
| ps             | 1.9.3    |
| purrr          | 1.3.0    |
| R6             | 2.6.1    |
| ragg           | 1.6.0    |
| rappdirs       | 0.3.4    |
| rcmdcheck      | 1.4.0    |
| RColorBrewer   | 1.1-3    |
| Rcpp           | 1.1.2    |
| rdtools        | 0.1.0    |
| readr          | 2.2.0    |
| readxl         | 1.6.0    |
| rematch        | 2.0.0    |
| rematch2       | 2.1.2    |
| renv           | 1.3.1    |
| reprex         | 2.1.1    |
| rlang          | 1.3.0    |
| RMariaDB       | 1.4.0    |
| rmarkdown      | 2.32     |
| roxygen2       | 8.1.2    |
| RPostgres      | 1.5.0    |
| rprojroot      | 2.1.2    |
| RSQLite        | 3.54.1   |
| rstudioapi     | 0.19.0   |
| rversions      | 3.0.0    |
| rvest          | 1.1.0    |
| S7             | 1.0.1    |
| sass           | 0.5.0    |
| scales         | 1.4.0    |
| selectr        | 0.8-1    |
| sessioninfo    | 1.2.4    |
| shiny          | 1.16.1   |
| sourcetools    | 0.1.7-2  |
| stringi        | 1.8.9    |
| stringr        | 1.6.0    |
| sys            | 3.4.3    |
| systemfonts    | 1.3.6    |
| testthat       | 3.3.2    |
| textshaping    | 1.1.0    |
| tibble         | 3.3.1    |
| tidyr          | 1.3.2    |
| tidyselect     | 1.2.1    |
| tidyverse      | 2.0.0    |
| timechange     | 0.4.0    |
| tinytex        | 0.62     |
| tzdb           | 0.5.0    |
| unigd          | 1.0.0    |
| urlchecker     | 2.0.0    |
| usethis        | 3.2.2    |
| utf8           | 1.2.6    |
| uuid           | 1.2-2    |
| vctrs          | 0.7.4    |
| viridisLite    | 0.4.3    |
| vroom          | 1.7.1    |
| waldo          | 0.6.2    |
| watcher        | 0.2.3    |
| whisker        | 0.4.1    |
| withr          | 3.0.3    |
| xfun           | 0.63     |
| xml2           | 1.6.0    |
| xmlparsedata   | 1.0.5    |
| xopen          | 1.0.1    |
| xtable         | 1.8-8    |
| yaml           | 2.3.12   |
| zip            | 3.0.2    |
| base           | 4.6.2    |
| boot           | 1.3-32   |
| class          | 7.3-24   |
| cluster        | 2.1.8.3  |
| codetools      | 0.2-20   |
| compiler       | 4.6.2    |
| datasets       | 4.6.2    |
| foreign        | 0.8-92   |
| graphics       | 4.6.2    |
| grDevices      | 4.6.2    |
| grid           | 4.6.2    |
| KernSmooth     | 2.23-27  |
| lattice        | 0.23-1   |
| MASS           | 7.3-66   |
| Matrix         | 1.7-6    |
| methods        | 4.6.2    |
| mgcv           | 1.9-4    |
| nlme           | 3.1-171  |
| nnet           | 7.3-21   |
| parallel       | 4.6.2    |
| rpart          | 4.1.27   |
| spatial        | 7.3-19   |
| splines        | 4.6.2    |
| stats          | 4.6.2    |
| stats4         | 4.6.2    |
| survival       | 3.8-12   |
| tcltk          | 4.6.2    |
| tools          | 4.6.2    |
| utils          | 4.6.2    |
