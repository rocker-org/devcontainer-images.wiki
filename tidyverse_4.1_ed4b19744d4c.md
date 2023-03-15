ed4b19744d4c
================
2023-03-15 17:39:59 UTC

- <a href="#image-info" id="toc-image-info">Image info</a>
  - <a href="#platforms" id="toc-platforms">Platforms</a>
- <a href="#dev-container-info" id="toc-dev-container-info">Dev Container
  info</a>
  - <a href="#the-devcontainer-info-commands-output"
    id="toc-the-devcontainer-info-commands-output">The
    <code>devcontainer-info</code> command's output</a>
  - <a href="#dev-container-metadata" id="toc-dev-container-metadata">Dev
    Container metadata</a>
- <a href="#installed-packages" id="toc-installed-packages">Installed
  packages</a>
  - <a href="#apt-packages" id="toc-apt-packages">apt packages</a>
  - <a href="#r-packages" id="toc-r-packages">R packages</a>
  - <a href="#python3-pip-packages" id="toc-python3-pip-packages">Python3
    pip packages</a>

*This report was generated from
[`d55046c`](https://github.com/rocker-org/devcontainer-images/tree/d55046c521d0b05f0e4f25b7b374e5685ca72d12),
and based on the amd64 architecture image.*

## Image info

| name         | value                                                                                                                                                                                                                                                                                                                  |
|:-------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ImageID      | `sha256:ed4b19744d4c5f043b5ea8f6f5c7bfefd4f1a4784468f1f4a52d287969231e39`                                                                                                                                                                                                                                              |
| RepoTags     | `ghcr.io/rocker-org/devcontainer/tidyverse:4.1`                                                                                                                                                                                                                                                                        |
| RepoDigests  | `ghcr.io/rocker-org/devcontainer/tidyverse@sha256:9a54c7b8093fb38deab8d438293c770e61858b9d6d72611c982114aae2c0d9b4`                                                                                                                                                                                                    |
| CreatedTime  | 2023-02-08T15:03:32.687832441Z                                                                                                                                                                                                                                                                                         |
| Size         | 2,561MB                                                                                                                                                                                                                                                                                                                |
| Env          | PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin, R_VERSION=4.1.3, R_HOME=/usr/local/lib/R, TZ=Etc/UTC, CRAN=<https://packagemanager.rstudio.com/cran/__linux__/focal/2022-04-21>, LANG=en_US.UTF-8, S6_VERSION=v2.1.0.2, RSTUDIO_VERSION=2022.02.2+485, DEFAULT_USER=rstudio, PANDOC_VERSION=default |
| ExposedPorts | 8787/tcp                                                                                                                                                                                                                                                                                                               |
| Entrypoint   |                                                                                                                                                                                                                                                                                                                        |
| Cmd          | \["/init"\]                                                                                                                                                                                                                                                                                                            |

### Platforms

This image was created by a multi-architecture build. The digests for
each platform are as follows.

| platform        | RepoDigests                                                                                                         |
|:----------------|:--------------------------------------------------------------------------------------------------------------------|
| linux/amd64     | `ghcr.io/rocker-org/devcontainer/tidyverse@sha256:1cc4b103cc3ef01d73e89715d672c6fa191aa33f648f935ef62f6df2b99b0097` |
| unknown/unknown | `ghcr.io/rocker-org/devcontainer/tidyverse@sha256:fe0baaf13f675675b015f485cd6804883c9fa64c01156076e4fcd7e7dbd391fc` |

## Dev Container info

### The `devcontainer-info` command's output


    Development container image information

    - Definition ID: tidyverse
    - Variant: 4.1
    - Source code repository: https://github.com/rocker-org/devcontainer-images
    - Source code revision: d55046c521d0b05f0e4f25b7b374e5685ca72d12
    - Timestamp: Wed Feb  8 14:59:11 UTC 2023

### Dev Container metadata

``` json
[
    {
        "id": "ghcr.io/devcontainers/features/common-utils:2"
    },
    {
        "id": "ghcr.io/rocker-org/devcontainer-features/r-rig:1",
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
        "customizations": {
            "vscode": {
                "extensions": [
                    "RDebugger.r-debugger"
                ],
                "settings": {
                    "r.rterm.linux": "/usr/local/bin/radian",
                    "r.bracketedPaste": true,
                    "r.plot.useHttpgd": true
                }
            }
        },
        "remoteUser": "rstudio"
    }
]
 
```

## Installed packages

### apt packages

| package                      | version                           |
|:-----------------------------|:----------------------------------|
| adduser                      | 3.118ubuntu2                      |
| apt                          | 2.0.9                             |
| apt-transport-https          | 2.0.9                             |
| apt-utils                    | 2.0.9                             |
| autoconf                     | 2.69-11.1                         |
| automake                     | 1:1.16.1-4ubuntu6                 |
| autotools-dev                | 20180224.1                        |
| base-files                   | 11ubuntu5.6                       |
| base-passwd                  | 3.5.47                            |
| bash                         | 5.0-6ubuntu1.2                    |
| bash-completion              | 1:2.10-1ubuntu1                   |
| binutils                     | 2.34-6ubuntu1.4                   |
| binutils-common              | 2.34-6ubuntu1.4                   |
| binutils-x86-64-linux-gnu    | 2.34-6ubuntu1.4                   |
| bsdmainutils                 | 11.1.2ubuntu3                     |
| bsdutils                     | 1:2.34-0.1ubuntu9.3               |
| bzip2                        | 1.0.8-2                           |
| ca-certificates              | 20211016ubuntu0.20.04.1           |
| coreutils                    | 8.30-3ubuntu2                     |
| cpp                          | 4:9.3.0-1ubuntu2                  |
| cpp-9                        | 9.4.0-1ubuntu1\~20.04.1           |
| curl                         | 7.68.0-1ubuntu2.15                |
| dash                         | 0.5.10.2-6                        |
| debconf                      | 1.5.73                            |
| debianutils                  | 4.9.1                             |
| default-libmysqlclient-dev   | 1.0.5ubuntu2                      |
| dialog                       | 1.3-20190808-1                    |
| diffutils                    | 1:3.7-3                           |
| dirmngr                      | 2.2.19-3ubuntu2.2                 |
| distro-info-data             | 0.43ubuntu1.11                    |
| dpkg                         | 1.19.7ubuntu3.2                   |
| e2fsprogs                    | 1.45.5-2ubuntu1.1                 |
| fdisk                        | 2.34-0.1ubuntu9.3                 |
| file                         | 1:5.38-4                          |
| findutils                    | 4.7.0-1ubuntu1                    |
| fontconfig                   | 2.13.1-2ubuntu3                   |
| fontconfig-config            | 2.13.1-2ubuntu3                   |
| fonts-dejavu-core            | 2.37-1                            |
| fonts-texgyre                | 20180621-3                        |
| freeglut3                    | 2.8.1-3                           |
| g++                          | 4:9.3.0-1ubuntu2                  |
| g++-9                        | 9.4.0-1ubuntu1\~20.04.1           |
| gcc                          | 4:9.3.0-1ubuntu2                  |
| gcc-10-base                  | 10.3.0-1ubuntu1\~20.04            |
| gcc-9                        | 9.4.0-1ubuntu1\~20.04.1           |
| gcc-9-base                   | 9.4.0-1ubuntu1\~20.04.1           |
| gfortran                     | 4:9.3.0-1ubuntu2                  |
| gfortran-9                   | 9.4.0-1ubuntu1\~20.04.1           |
| gir1.2-glib-2.0              | 1.64.1-1\~ubuntu20.04.1           |
| gir1.2-harfbuzz-0.0          | 2.6.4-1ubuntu4.2                  |
| git                          | 1:2.25.1-1ubuntu3.8               |
| git-man                      | 1:2.25.1-1ubuntu3.8               |
| gnupg                        | 2.2.19-3ubuntu2.2                 |
| gnupg-l10n                   | 2.2.19-3ubuntu2.2                 |
| gnupg-utils                  | 2.2.19-3ubuntu2.2                 |
| gnupg2                       | 2.2.19-3ubuntu2.2                 |
| gpg                          | 2.2.19-3ubuntu2.2                 |
| gpg-agent                    | 2.2.19-3ubuntu2.2                 |
| gpg-wks-client               | 2.2.19-3ubuntu2.2                 |
| gpg-wks-server               | 2.2.19-3ubuntu2.2                 |
| gpgconf                      | 2.2.19-3ubuntu2.2                 |
| gpgsm                        | 2.2.19-3ubuntu2.2                 |
| gpgv                         | 2.2.19-3ubuntu2.2                 |
| grep                         | 3.4-1                             |
| groff-base                   | 1.22.4-4build1                    |
| gsfonts                      | 1:8.11+urwcyr1.0.7\~pre44-4.4     |
| gzip                         | 1.10-0ubuntu4.1                   |
| hostname                     | 3.23                              |
| htop                         | 2.2.0-2build1                     |
| icu-devtools                 | 66.1-2ubuntu2.1                   |
| init-system-helpers          | 1.57                              |
| iproute2                     | 5.5.0-1ubuntu1                    |
| jq                           | 1.6-1ubuntu0.20.04.1              |
| less                         | 551-1ubuntu0.1                    |
| lib32gcc-s1                  | 10.3.0-1ubuntu1\~20.04            |
| lib32stdc++6                 | 10.3.0-1ubuntu1\~20.04            |
| libacl1                      | 2.2.53-6                          |
| libapparmor1                 | 2.13.3-7ubuntu5.1                 |
| libapt-pkg6.0                | 2.0.9                             |
| libasan5                     | 9.4.0-1ubuntu1\~20.04.1           |
| libasn1-8-heimdal            | 7.7.0+dfsg-1ubuntu1.4             |
| libassuan0                   | 2.5.3-7ubuntu2                    |
| libatomic1                   | 10.3.0-1ubuntu1\~20.04            |
| libattr1                     | 1:2.4.48-5                        |
| libaudit-common              | 1:2.8.5-2ubuntu6                  |
| libaudit1                    | 1:2.8.5-2ubuntu6                  |
| libbinutils                  | 2.34-6ubuntu1.4                   |
| libblas-dev                  | 3.9.0-1build1                     |
| libblas3                     | 3.9.0-1build1                     |
| libblkid-dev                 | 2.34-0.1ubuntu9.3                 |
| libblkid1                    | 2.34-0.1ubuntu9.3                 |
| libbrotli1                   | 1.0.7-6ubuntu0.1                  |
| libbsd0                      | 0.10.0-1                          |
| libbz2-1.0                   | 1.0.8-2                           |
| libbz2-ocaml                 | 0.6.0-10build1                    |
| libc-bin                     | 2.31-0ubuntu9.9                   |
| libc-dev-bin                 | 2.31-0ubuntu9.9                   |
| libc6                        | 2.31-0ubuntu9.9                   |
| libc6-dev                    | 2.31-0ubuntu9.9                   |
| libc6-i386                   | 2.31-0ubuntu9.9                   |
| libcairo-gobject2            | 1.16.0-4ubuntu1                   |
| libcairo-script-interpreter2 | 1.16.0-4ubuntu1                   |
| libcairo2                    | 1.16.0-4ubuntu1                   |
| libcairo2-dev                | 1.16.0-4ubuntu1                   |
| libcap-ng0                   | 0.7.9-2.1build1                   |
| libcap2                      | 1:2.32-1                          |
| libcap2-bin                  | 1:2.32-1                          |
| libcbor0.6                   | 0.6.0-0ubuntu1                    |
| libcc1-0                     | 10.3.0-1ubuntu1\~20.04            |
| libclang-10-dev              | 1:10.0.0-4ubuntu1                 |
| libclang-common-10-dev       | 1:10.0.0-4ubuntu1                 |
| libclang-dev                 | 1:10.0-50\~exp1                   |
| libclang1-10                 | 1:10.0.0-4ubuntu1                 |
| libcom-err2                  | 1.45.5-2ubuntu1.1                 |
| libcrypt-dev                 | 1:4.4.10-10ubuntu4                |
| libcrypt1                    | 1:4.4.10-10ubuntu4                |
| libctf-nobfd0                | 2.34-6ubuntu1.4                   |
| libctf0                      | 2.34-6ubuntu1.4                   |
| libcurl3-gnutls              | 7.68.0-1ubuntu2.15                |
| libcurl4                     | 7.68.0-1ubuntu2.15                |
| libcurl4-openssl-dev         | 7.68.0-1ubuntu2.15                |
| libdatrie1                   | 0.2.12-3                          |
| libdb5.3                     | 5.3.28+dfsg1-0.6ubuntu2           |
| libdebconfclient0            | 0.251ubuntu1                      |
| libdpkg-perl                 | 1.19.7ubuntu3.2                   |
| libdrm-amdgpu1               | 2.4.107-8ubuntu1\~20.04.2         |
| libdrm-common                | 2.4.107-8ubuntu1\~20.04.2         |
| libdrm-intel1                | 2.4.107-8ubuntu1\~20.04.2         |
| libdrm-nouveau2              | 2.4.107-8ubuntu1\~20.04.2         |
| libdrm-radeon1               | 2.4.107-8ubuntu1\~20.04.2         |
| libdrm2                      | 2.4.107-8ubuntu1\~20.04.2         |
| libedit2                     | 3.1-20191231-1                    |
| libelf1                      | 0.176-1.1build1                   |
| liberror-perl                | 0.17029-1                         |
| libexpat1                    | 2.2.9-1ubuntu0.6                  |
| libexpat1-dev                | 2.2.9-1ubuntu0.6                  |
| libext2fs2                   | 1.45.5-2ubuntu1.1                 |
| libfdisk1                    | 2.34-0.1ubuntu9.3                 |
| libffi-dev                   | 3.3-4                             |
| libffi7                      | 3.3-4                             |
| libfido2-1                   | 1.3.1-1ubuntu2                    |
| libfontconfig1               | 2.13.1-2ubuntu3                   |
| libfontconfig1-dev           | 2.13.1-2ubuntu3                   |
| libfreetype-dev              | 2.10.1-2ubuntu0.2                 |
| libfreetype6                 | 2.10.1-2ubuntu0.2                 |
| libfreetype6-dev             | 2.10.1-2ubuntu0.2                 |
| libfribidi-dev               | 1.0.8-2ubuntu0.1                  |
| libfribidi0                  | 1.0.8-2ubuntu0.1                  |
| libgc1c2                     | 1:7.6.4-0.4ubuntu1                |
| libgcc-9-dev                 | 9.4.0-1ubuntu1\~20.04.1           |
| libgcc-s1                    | 10.3.0-1ubuntu1\~20.04            |
| libgcc1                      | 1:10.3.0-1ubuntu1\~20.04          |
| libgcrypt20                  | 1.8.5-5ubuntu1.1                  |
| libgcrypt20-dev              | 1.8.5-5ubuntu1.1                  |
| libgdbm-compat4              | 1.18.1-5                          |
| libgdbm6                     | 1.18.1-5                          |
| libgfortran-9-dev            | 9.4.0-1ubuntu1\~20.04.1           |
| libgfortran5                 | 10.3.0-1ubuntu1\~20.04            |
| libgirepository-1.0-1        | 1.64.1-1\~ubuntu20.04.1           |
| libgit2-28                   | 0.28.4+dfsg.1-2                   |
| libgit2-dev                  | 0.28.4+dfsg.1-2                   |
| libgl1                       | 1.3.2-1\~ubuntu0.20.04.2          |
| libgl1-mesa-dri              | 21.2.6-0ubuntu0.1\~20.04.2        |
| libgl1-mesa-glx              | 21.2.6-0ubuntu0.1\~20.04.2        |
| libglapi-mesa                | 21.2.6-0ubuntu0.1\~20.04.2        |
| libglib2.0-0                 | 2.64.6-1\~ubuntu20.04.4           |
| libglib2.0-bin               | 2.64.6-1\~ubuntu20.04.4           |
| libglib2.0-data              | 2.64.6-1\~ubuntu20.04.4           |
| libglib2.0-dev               | 2.64.6-1\~ubuntu20.04.4           |
| libglib2.0-dev-bin           | 2.64.6-1\~ubuntu20.04.4           |
| libglvnd0                    | 1.3.2-1\~ubuntu0.20.04.2          |
| libglx-mesa0                 | 21.2.6-0ubuntu0.1\~20.04.2        |
| libglx0                      | 1.3.2-1\~ubuntu0.20.04.2          |
| libgmp10                     | 2:6.2.0+dfsg-4ubuntu0.1           |
| libgnutls30                  | 3.6.13-2ubuntu1.7                 |
| libgomp1                     | 10.3.0-1ubuntu1\~20.04            |
| libgpg-error-dev             | 1.37-1                            |
| libgpg-error0                | 1.37-1                            |
| libgraphite2-3               | 1.3.13-11build1                   |
| libgraphite2-dev             | 1.3.13-11build1                   |
| libgssapi-krb5-2             | 1.17-6ubuntu4.2                   |
| libgssapi3-heimdal           | 7.7.0+dfsg-1ubuntu1.4             |
| libharfbuzz-dev              | 2.6.4-1ubuntu4.2                  |
| libharfbuzz-gobject0         | 2.6.4-1ubuntu4.2                  |
| libharfbuzz-icu0             | 2.6.4-1ubuntu4.2                  |
| libharfbuzz0b                | 2.6.4-1ubuntu4.2                  |
| libhcrypto4-heimdal          | 7.7.0+dfsg-1ubuntu1.4             |
| libheimbase1-heimdal         | 7.7.0+dfsg-1ubuntu1.4             |
| libheimntlm0-heimdal         | 7.7.0+dfsg-1ubuntu1.4             |
| libhogweed5                  | 3.5.1+really3.5.1-2ubuntu0.2      |
| libhttp-parser-dev           | 2.9.2-2                           |
| libhttp-parser2.9            | 2.9.2-2                           |
| libhx509-5-heimdal           | 7.7.0+dfsg-1ubuntu1.4             |
| libice-dev                   | 2:1.0.10-0ubuntu1                 |
| libice6                      | 2:1.0.10-0ubuntu1                 |
| libicu-dev                   | 66.1-2ubuntu2.1                   |
| libicu66                     | 66.1-2ubuntu2.1                   |
| libidn2-0                    | 2.2.0-2                           |
| libisl22                     | 0.22.1-1                          |
| libitm1                      | 10.3.0-1ubuntu1\~20.04            |
| libjbig-dev                  | 2.1-3.1ubuntu0.20.04.1            |
| libjbig0                     | 2.1-3.1ubuntu0.20.04.1            |
| libjpeg-dev                  | 8c-2ubuntu8                       |
| libjpeg-turbo-progs          | 2.0.3-0ubuntu1.20.04.3            |
| libjpeg-turbo-test           | 2.0.3-0ubuntu1.20.04.3            |
| libjpeg-turbo8               | 2.0.3-0ubuntu1.20.04.3            |
| libjpeg-turbo8-dbg           | 2.0.3-0ubuntu1.20.04.3            |
| libjpeg-turbo8-dev           | 2.0.3-0ubuntu1.20.04.3            |
| libjpeg8                     | 8c-2ubuntu8                       |
| libjpeg8-dev                 | 8c-2ubuntu8                       |
| libjq1                       | 1.6-1ubuntu0.20.04.1              |
| libk5crypto3                 | 1.17-6ubuntu4.2                   |
| libkeyutils1                 | 1.6-6ubuntu1.1                    |
| libkrb5-26-heimdal           | 7.7.0+dfsg-1ubuntu1.4             |
| libkrb5-3                    | 1.17-6ubuntu4.2                   |
| libkrb5support0              | 1.17-6ubuntu4.2                   |
| libksba8                     | 1.3.5-2ubuntu0.20.04.2            |
| liblapack-dev                | 3.9.0-1build1                     |
| liblapack3                   | 3.9.0-1build1                     |
| libldap-2.4-2                | 2.4.49+dfsg-2ubuntu1.9            |
| libldap-common               | 2.4.49+dfsg-2ubuntu1.9            |
| libllvm10                    | 1:10.0.0-4ubuntu1                 |
| libllvm12                    | 1:12.0.0-3ubuntu1\~20.04.5        |
| liblsan0                     | 10.3.0-1ubuntu1\~20.04            |
| libltdl-dev                  | 2.4.6-14                          |
| libltdl7                     | 2.4.6-14                          |
| liblttng-ust-ctl4            | 2.11.0-1                          |
| liblttng-ust0                | 2.11.0-1                          |
| liblz4-1                     | 1.9.2-2ubuntu0.20.04.1            |
| liblzma-dev                  | 5.2.4-1ubuntu1.1                  |
| liblzma-doc                  | 5.2.4-1ubuntu1.1                  |
| liblzma5                     | 5.2.4-1ubuntu1.1                  |
| liblzo2-2                    | 2.10-2                            |
| libmagic-mgc                 | 1:5.38-4                          |
| libmagic1                    | 1:5.38-4                          |
| libmbedcrypto3               | 2.16.4-1ubuntu2                   |
| libmbedtls-dev               | 2.16.4-1ubuntu2                   |
| libmbedtls12                 | 2.16.4-1ubuntu2                   |
| libmbedx509-0                | 2.16.4-1ubuntu2                   |
| libmnl0                      | 1.0.4-2                           |
| libmount-dev                 | 2.34-0.1ubuntu9.3                 |
| libmount1                    | 2.34-0.1ubuntu9.3                 |
| libmpc3                      | 1.1.0-1                           |
| libmpdec2                    | 2.4.2-3                           |
| libmpfr6                     | 4.0.2-1                           |
| libmysqlclient-dev           | 8.0.32-0ubuntu0.20.04.2           |
| libmysqlclient21             | 8.0.32-0ubuntu0.20.04.2           |
| libncurses6                  | 6.2-0ubuntu2                      |
| libncursesw6                 | 6.2-0ubuntu2                      |
| libnettle7                   | 3.5.1+really3.5.1-2ubuntu0.2      |
| libnghttp2-14                | 1.40.0-1build1                    |
| libnpth0                     | 1.6-1                             |
| libnuma1                     | 2.0.12-1                          |
| libobjc-9-dev                | 9.4.0-1ubuntu1\~20.04.1           |
| libobjc4                     | 10.3.0-1ubuntu1\~20.04            |
| libodbc1                     | 2.3.6-0.1build1                   |
| libonig5                     | 6.9.4-1                           |
| libopenblas-dev              | 0.3.8+ds-1ubuntu0.20.04.1         |
| libopenblas-pthread-dev      | 0.3.8+ds-1ubuntu0.20.04.1         |
| libopenblas0                 | 0.3.8+ds-1ubuntu0.20.04.1         |
| libopenblas0-pthread         | 0.3.8+ds-1ubuntu0.20.04.1         |
| libp11-kit0                  | 0.23.20-1ubuntu0.1                |
| libpam-modules               | 1.3.1-5ubuntu4.6                  |
| libpam-modules-bin           | 1.3.1-5ubuntu4.6                  |
| libpam-runtime               | 1.3.1-5ubuntu4.6                  |
| libpam0g                     | 1.3.1-5ubuntu4.6                  |
| libpango-1.0-0               | 1.44.7-2ubuntu4                   |
| libpangocairo-1.0-0          | 1.44.7-2ubuntu4                   |
| libpangoft2-1.0-0            | 1.44.7-2ubuntu4                   |
| libpciaccess0                | 0.16-0ubuntu1                     |
| libpcre16-3                  | 2:8.39-12ubuntu0.1                |
| libpcre2-16-0                | 10.34-7ubuntu0.1                  |
| libpcre2-32-0                | 10.34-7ubuntu0.1                  |
| libpcre2-8-0                 | 10.34-7ubuntu0.1                  |
| libpcre2-dev                 | 10.34-7ubuntu0.1                  |
| libpcre2-posix2              | 10.34-7ubuntu0.1                  |
| libpcre3                     | 2:8.39-12ubuntu0.1                |
| libpcre3-dev                 | 2:8.39-12ubuntu0.1                |
| libpcre32-3                  | 2:8.39-12ubuntu0.1                |
| libpcrecpp0v5                | 2:8.39-12ubuntu0.1                |
| libperl5.30                  | 5.30.0-9ubuntu0.3                 |
| libpipeline1                 | 1.5.2-2build1                     |
| libpixman-1-0                | 0.38.4-0ubuntu2.1                 |
| libpixman-1-dev              | 0.38.4-0ubuntu2.1                 |
| libpng-dev                   | 1.6.37-2                          |
| libpng16-16                  | 1.6.37-2                          |
| libpopt0                     | 1.16-14                           |
| libpq-dev                    | 12.13-0ubuntu0.20.04.1            |
| libpq5                       | 12.13-0ubuntu0.20.04.1            |
| libprocps8                   | 2:3.3.16-1ubuntu2.3               |
| libpsl5                      | 0.21.0-1ubuntu1                   |
| libpthread-stubs0-dev        | 0.4-1                             |
| libpython2-stdlib            | 2.7.17-2ubuntu4                   |
| libpython2.7-minimal         | 2.7.18-1\~20.04.3                 |
| libpython2.7-stdlib          | 2.7.18-1\~20.04.3                 |
| libpython3-dev               | 3.8.2-0ubuntu2                    |
| libpython3-stdlib            | 3.8.2-0ubuntu2                    |
| libpython3.8                 | 3.8.10-0ubuntu1\~20.04.6          |
| libpython3.8-dev             | 3.8.10-0ubuntu1\~20.04.6          |
| libpython3.8-minimal         | 3.8.10-0ubuntu1\~20.04.6          |
| libpython3.8-stdlib          | 3.8.10-0ubuntu1\~20.04.6          |
| libquadmath0                 | 10.3.0-1ubuntu1\~20.04            |
| libreadline8                 | 8.0-4                             |
| libroken18-heimdal           | 7.7.0+dfsg-1ubuntu1.4             |
| librtmp1                     | 2.4+20151223.gitfa8646d.1-2build1 |
| libsasl2-2                   | 2.1.27+dfsg-2ubuntu0.1            |
| libsasl2-dev                 | 2.1.27+dfsg-2ubuntu0.1            |
| libsasl2-modules-db          | 2.1.27+dfsg-2ubuntu0.1            |
| libseccomp2                  | 2.5.1-1ubuntu1\~20.04.2           |
| libselinux1                  | 3.0-1build2                       |
| libselinux1-dev              | 3.0-1build2                       |
| libsemanage-common           | 3.0-1build2                       |
| libsemanage1                 | 3.0-1build2                       |
| libsensors-config            | 1:3.6.0-2ubuntu1.1                |
| libsensors5                  | 1:3.6.0-2ubuntu1.1                |
| libsepol1                    | 3.0-1ubuntu0.1                    |
| libsepol1-dev                | 3.0-1ubuntu0.1                    |
| libsigsegv2                  | 2.12-2                            |
| libsm-dev                    | 2:1.2.3-1                         |
| libsm6                       | 2:1.2.3-1                         |
| libsmartcols1                | 2.34-0.1ubuntu9.3                 |
| libsqlite3-0                 | 3.31.1-4ubuntu0.5                 |
| libsqlite3-dev               | 3.31.1-4ubuntu0.5                 |
| libss2                       | 1.45.5-2ubuntu1.1                 |
| libssh-4                     | 0.9.3-2ubuntu2.2                  |
| libssh2-1                    | 1.8.0-2.1build1                   |
| libssh2-1-dev                | 1.8.0-2.1build1                   |
| libssl-dev                   | 1.1.1f-1ubuntu2.17                |
| libssl1.1                    | 1.1.1f-1ubuntu2.17                |
| libstdc++-9-dev              | 9.4.0-1ubuntu1\~20.04.1           |
| libstdc++6                   | 10.3.0-1ubuntu1\~20.04            |
| libsystemd0                  | 245.4-4ubuntu3.19                 |
| libtasn1-6                   | 4.16.0-2                          |
| libthai-data                 | 0.1.28-3                          |
| libthai0                     | 0.1.28-3                          |
| libtiff-dev                  | 4.1.0+git191117-2ubuntu0.20.04.7  |
| libtiff-doc                  | 4.1.0+git191117-2ubuntu0.20.04.7  |
| libtiff-opengl               | 4.1.0+git191117-2ubuntu0.20.04.7  |
| libtiff-tools                | 4.1.0+git191117-2ubuntu0.20.04.7  |
| libtiff5                     | 4.1.0+git191117-2ubuntu0.20.04.7  |
| libtiff5-dev                 | 4.1.0+git191117-2ubuntu0.20.04.7  |
| libtiffxx5                   | 4.1.0+git191117-2ubuntu0.20.04.7  |
| libtinfo6                    | 6.2-0ubuntu2                      |
| libtsan0                     | 10.3.0-1ubuntu1\~20.04            |
| libturbojpeg                 | 2.0.3-0ubuntu1.20.04.3            |
| libubsan1                    | 10.3.0-1ubuntu1\~20.04            |
| libuchardet0                 | 0.0.6-3build1                     |
| libudev1                     | 245.4-4ubuntu3.19                 |
| libunistring2                | 0.9.10-2                          |
| libunwind8                   | 1.2.1-9build1                     |
| liburcu6                     | 0.11.1-2                          |
| libuuid1                     | 2.34-0.1ubuntu9.3                 |
| libvulkan1                   | 1.2.131.2-1                       |
| libwebp6                     | 0.6.1-2ubuntu0.20.04.1            |
| libwind0-heimdal             | 7.7.0+dfsg-1ubuntu1.4             |
| libx11-6                     | 2:1.6.9-2ubuntu1.2                |
| libx11-data                  | 2:1.6.9-2ubuntu1.2                |
| libx11-dev                   | 2:1.6.9-2ubuntu1.2                |
| libx11-xcb1                  | 2:1.6.9-2ubuntu1.2                |
| libxau-dev                   | 1:1.0.9-0ubuntu1                  |
| libxau6                      | 1:1.0.9-0ubuntu1                  |
| libxcb-dri2-0                | 1.14-2                            |
| libxcb-dri3-0                | 1.14-2                            |
| libxcb-glx0                  | 1.14-2                            |
| libxcb-present0              | 1.14-2                            |
| libxcb-render0               | 1.14-2                            |
| libxcb-render0-dev           | 1.14-2                            |
| libxcb-shm0                  | 1.14-2                            |
| libxcb-shm0-dev              | 1.14-2                            |
| libxcb-sync1                 | 1.14-2                            |
| libxcb-xfixes0               | 1.14-2                            |
| libxcb1                      | 1.14-2                            |
| libxcb1-dev                  | 1.14-2                            |
| libxdmcp-dev                 | 1:1.1.3-0ubuntu1                  |
| libxdmcp6                    | 1:1.1.3-0ubuntu1                  |
| libxext-dev                  | 2:1.3.4-0ubuntu1                  |
| libxext6                     | 2:1.3.4-0ubuntu1                  |
| libxfixes3                   | 1:5.0.3-2                         |
| libxi6                       | 2:1.7.10-0ubuntu1                 |
| libxml2                      | 2.9.10+dfsg-5ubuntu0.20.04.5      |
| libxml2-dev                  | 2.9.10+dfsg-5ubuntu0.20.04.5      |
| libxrender-dev               | 1:0.9.10-1                        |
| libxrender1                  | 1:0.9.10-1                        |
| libxshmfence1                | 1.3-1                             |
| libxtables12                 | 1.8.4-3ubuntu2                    |
| libxtst6                     | 2:1.2.3-1                         |
| libxxf86vm1                  | 1:1.1.4-1build1                   |
| libzstd1                     | 1.4.4+dfsg-3ubuntu0.1             |
| linux-libc-dev               | 5.4.0-137.154                     |
| locales                      | 2.31-0ubuntu9.9                   |
| login                        | 1:4.8.1-1ubuntu5.20.04.4          |
| logsave                      | 1.45.5-2ubuntu1.1                 |
| lsb-base                     | 11.1.0ubuntu2                     |
| lsb-release                  | 11.1.0ubuntu2                     |
| lsof                         | 4.93.2+dfsg-1ubuntu0.20.04.1      |
| m4                           | 1.4.18-4                          |
| make                         | 4.2.1-1.2                         |
| man-db                       | 2.9.1-1                           |
| manpages                     | 5.05-1                            |
| manpages-dev                 | 5.05-1                            |
| mawk                         | 1.3.4.20200120-2                  |
| mime-support                 | 3.64ubuntu1                       |
| mount                        | 2.34-0.1ubuntu9.3                 |
| mysql-common                 | 5.8+1.0.5ubuntu2                  |
| nano                         | 4.8-1ubuntu1                      |
| ncdu                         | 1.14.1-1                          |
| ncurses-base                 | 6.2-0ubuntu2                      |
| ncurses-bin                  | 6.2-0ubuntu2                      |
| net-tools                    | 1.60+git20180626.aebd88e-1ubuntu1 |
| ocaml-base-nox               | 4.08.1-8                          |
| odbcinst                     | 2.3.6-0.1build1                   |
| odbcinst1debian2             | 2.3.6-0.1build1                   |
| openssh-client               | 1:8.2p1-4ubuntu0.5                |
| openssl                      | 1.1.1f-1ubuntu2.17                |
| passwd                       | 1:4.8.1-1ubuntu5.20.04.4          |
| perl                         | 5.30.0-9ubuntu0.3                 |
| perl-base                    | 5.30.0-9ubuntu0.3                 |
| perl-modules-5.30            | 5.30.0-9ubuntu0.3                 |
| pinentry-curses              | 1.1.0-3build1                     |
| pkg-config                   | 0.29.1-0ubuntu4                   |
| procps                       | 2:3.3.16-1ubuntu2.3               |
| psmisc                       | 23.3-1                            |
| pwgen                        | 2.08-2                            |
| python-pip-whl               | 20.0.2-5ubuntu1.7                 |
| python-pkg-resources         | 44.0.0-2ubuntu0.1                 |
| python-setuptools            | 44.0.0-2ubuntu0.1                 |
| python2                      | 2.7.17-2ubuntu4                   |
| python2-minimal              | 2.7.17-2ubuntu4                   |
| python2.7                    | 2.7.18-1\~20.04.3                 |
| python2.7-minimal            | 2.7.18-1\~20.04.3                 |
| python3                      | 3.8.2-0ubuntu2                    |
| python3-dev                  | 3.8.2-0ubuntu2                    |
| python3-distutils            | 3.8.10-0ubuntu1\~20.04            |
| python3-lib2to3              | 3.8.10-0ubuntu1\~20.04            |
| python3-minimal              | 3.8.2-0ubuntu2                    |
| python3-pip                  | 20.0.2-5ubuntu1.7                 |
| python3-pkg-resources        | 45.2.0-1ubuntu0.1                 |
| python3-setuptools           | 45.2.0-1ubuntu0.1                 |
| python3-wheel                | 0.34.2-1ubuntu0.1                 |
| python3.8                    | 3.8.10-0ubuntu1\~20.04.6          |
| python3.8-dev                | 3.8.10-0ubuntu1\~20.04.6          |
| python3.8-minimal            | 3.8.10-0ubuntu1\~20.04.6          |
| readline-common              | 8.0-4                             |
| rstudio-server               | 2022.02.2+485                     |
| rsync                        | 3.1.3-8ubuntu0.4                  |
| sed                          | 4.7-1                             |
| sensible-utils               | 0.0.12+nmu1                       |
| strace                       | 5.5-3ubuntu1                      |
| sudo                         | 1.8.31-1ubuntu1.4                 |
| sysvinit-utils               | 2.96-2.1ubuntu1                   |
| tar                          | 1.30+dfsg-7ubuntu0.20.04.2        |
| tree                         | 1.8.0-1                           |
| tzdata                       | 2022g-0ubuntu0.20.04.1            |
| ubuntu-keyring               | 2020.02.11.4                      |
| ucf                          | 3.0038+nmu1                       |
| unixodbc-dev                 | 2.3.6-0.1build1                   |
| unzip                        | 6.0-25ubuntu1.1                   |
| util-linux                   | 2.34-0.1ubuntu9.3                 |
| uuid-dev                     | 2.34-0.1ubuntu9.3                 |
| vim-common                   | 2:8.1.2269-1ubuntu5.11            |
| vim-tiny                     | 2:8.1.2269-1ubuntu5.11            |
| wget                         | 1.20.3-1ubuntu2                   |
| x11-common                   | 1:7.7+19ubuntu14                  |
| x11proto-core-dev            | 2019.2-1ubuntu1                   |
| x11proto-dev                 | 2019.2-1ubuntu1                   |
| x11proto-xext-dev            | 2019.2-1ubuntu1                   |
| xorg-sgml-doctools           | 1:1.11-1                          |
| xtrans-dev                   | 1.4.0-1                           |
| xxd                          | 2:8.1.2269-1ubuntu5.11            |
| xz-utils                     | 5.2.4-1ubuntu1.1                  |
| zip                          | 3.0-11build1                      |
| zlib1g                       | 1:1.2.11.dfsg-2ubuntu1.5          |
| zlib1g-dev                   | 1:1.2.11.dfsg-2ubuntu1.5          |
| zsh                          | 5.8-3ubuntu1.1                    |
| zsh-common                   | 5.8-3ubuntu1.1                    |

### R packages

| package        | version    |
|:---------------|:-----------|
| arrow          | 7.0.0      |
| askpass        | 1.1        |
| assertthat     | 0.2.1      |
| backports      | 1.4.1      |
| base64enc      | 0.1-3      |
| BH             | 1.78.0-0   |
| BiocManager    | 1.30.16    |
| bit            | 4.0.4      |
| bit64          | 4.0.5      |
| blob           | 1.2.3      |
| brew           | 1.0-7      |
| brio           | 1.1.3      |
| broom          | 0.8.0      |
| bslib          | 0.3.1      |
| cachem         | 1.0.6      |
| callr          | 3.7.0      |
| cellranger     | 1.1.0      |
| cli            | 3.2.0      |
| clipr          | 0.8.0      |
| collections    | 0.3.5      |
| colorspace     | 2.0-3      |
| commonmark     | 1.8.0      |
| cpp11          | 0.4.2      |
| crayon         | 1.5.1      |
| credentials    | 1.3.2      |
| curl           | 4.3.2      |
| cyclocomp      | 1.1.0      |
| data.table     | 1.14.2     |
| DBI            | 1.1.2      |
| dbplyr         | 2.1.1      |
| desc           | 1.4.1      |
| devtools       | 2.4.3      |
| diffobj        | 0.3.5      |
| digest         | 0.6.29     |
| docopt         | 0.7.1      |
| dplyr          | 1.0.8      |
| dtplyr         | 1.2.1      |
| duckdb         | 0.3.2-2    |
| ellipsis       | 0.3.2      |
| evaluate       | 0.15       |
| fansi          | 1.0.3      |
| farver         | 2.1.0      |
| fastmap        | 1.1.0      |
| forcats        | 0.5.1      |
| fs             | 1.5.2      |
| fst            | 0.9.8      |
| fstcore        | 0.9.12     |
| gargle         | 1.2.0      |
| generics       | 0.1.2      |
| gert           | 1.6.0      |
| ggplot2        | 3.3.5      |
| gh             | 1.3.0      |
| gitcreds       | 0.1.1      |
| glue           | 1.6.2      |
| googledrive    | 2.0.0      |
| googlesheets4  | 1.0.0      |
| gtable         | 0.3.0      |
| haven          | 2.5.0      |
| highr          | 0.9        |
| hms            | 1.1.1      |
| htmltools      | 0.5.2      |
| httpgd         | 1.3.0      |
| httr           | 1.4.2      |
| ids            | 1.0.1      |
| ini            | 0.3.1      |
| isoband        | 0.2.5      |
| jquerylib      | 0.1.4      |
| jsonlite       | 1.8.0      |
| knitr          | 1.38       |
| labeling       | 0.4.2      |
| Lahman         | 9.0-0      |
| languageserver | 0.3.12     |
| later          | 1.3.0      |
| lazyeval       | 0.2.2      |
| lifecycle      | 1.0.1      |
| lintr          | 2.0.1      |
| littler        | 0.3.15     |
| lubridate      | 1.8.0      |
| magrittr       | 2.0.3      |
| memoise        | 2.0.1      |
| mime           | 0.12       |
| modelr         | 0.1.8      |
| munsell        | 0.5.0      |
| nycflights13   | 1.0.2      |
| openssl        | 2.0.0      |
| pak            | 0.4.0.9000 |
| pillar         | 1.7.0      |
| pkgbuild       | 1.3.1      |
| pkgconfig      | 2.0.3      |
| pkgload        | 1.2.4      |
| plogr          | 0.2.0      |
| praise         | 1.0.0      |
| prettyunits    | 1.1.1      |
| processx       | 3.5.3      |
| progress       | 1.2.2      |
| ps             | 1.6.0      |
| purrr          | 0.3.4      |
| R.cache        | 0.15.0     |
| R.methodsS3    | 1.8.1      |
| R.oo           | 1.24.0     |
| R.utils        | 2.11.0     |
| R6             | 2.5.1      |
| rappdirs       | 0.3.3      |
| rcmdcheck      | 1.4.0      |
| RColorBrewer   | 1.1-3      |
| Rcpp           | 1.0.8.3    |
| readr          | 2.1.2      |
| readxl         | 1.4.0      |
| rematch        | 1.0.1      |
| rematch2       | 2.1.2      |
| remotes        | 2.4.2      |
| renv           | 0.15.4     |
| reprex         | 2.0.1      |
| rex            | 1.2.1      |
| rlang          | 1.0.2      |
| RMariaDB       | 1.2.1      |
| rmarkdown      | 2.13       |
| roxygen2       | 7.1.2      |
| RPostgres      | 1.4.3      |
| rprojroot      | 2.0.3      |
| RSQLite        | 2.2.12     |
| rstudioapi     | 0.13       |
| rversions      | 2.1.1      |
| rvest          | 1.0.2      |
| sass           | 0.4.1      |
| scales         | 1.2.0      |
| selectr        | 0.4-2      |
| sessioninfo    | 1.2.2      |
| stringi        | 1.7.6      |
| stringr        | 1.4.0      |
| styler         | 1.7.0      |
| sys            | 3.4        |
| systemfonts    | 1.0.4      |
| testthat       | 3.1.3      |
| tibble         | 3.1.6      |
| tidyr          | 1.2.0      |
| tidyselect     | 1.1.2      |
| tidyverse      | 1.3.1      |
| tinytex        | 0.38       |
| tzdb           | 0.3.0      |
| usethis        | 2.1.5      |
| utf8           | 1.2.2      |
| uuid           | 1.1-0      |
| vctrs          | 0.4.1      |
| viridisLite    | 0.4.0      |
| vroom          | 1.5.7      |
| vscDebugger    | 0.5.2      |
| waldo          | 0.4.0      |
| whisker        | 0.4        |
| withr          | 2.5.0      |
| xfun           | 0.30       |
| xml2           | 1.3.3      |
| xmlparsedata   | 1.0.5      |
| xopen          | 1.0.0      |
| yaml           | 2.3.5      |
| zip            | 2.2.0      |
| base           | 4.1.3      |
| boot           | 1.3-28     |
| class          | 7.3-20     |
| cluster        | 2.1.2      |
| codetools      | 0.2-18     |
| compiler       | 4.1.3      |
| datasets       | 4.1.3      |
| foreign        | 0.8-82     |
| graphics       | 4.1.3      |
| grDevices      | 4.1.3      |
| grid           | 4.1.3      |
| KernSmooth     | 2.23-20    |
| lattice        | 0.20-45    |
| MASS           | 7.3-55     |
| Matrix         | 1.4-0      |
| methods        | 4.1.3      |
| mgcv           | 1.8-39     |
| nlme           | 3.1-155    |
| nnet           | 7.3-17     |
| parallel       | 4.1.3      |
| rpart          | 4.1.16     |
| spatial        | 7.3-15     |
| splines        | 4.1.3      |
| stats          | 4.1.3      |
| stats4         | 4.1.3      |
| survival       | 3.2-13     |
| tcltk          | 4.1.3      |
| tools          | 4.1.3      |
| utils          | 4.1.3      |

### Python3 pip packages

| package        | version |
|:---------------|:--------|
| cffi           | 1.15.1  |
| pip            | 20.0.2  |
| prompt-toolkit | 3.0.36  |
| pycparser      | 2.21    |
| Pygments       | 2.14.0  |
| radian         | 0.6.4   |
| rchitect       | 0.3.40  |
| setuptools     | 45.2.0  |
| six            | 1.16.0  |
| wcwidth        | 0.2.6   |
| wheel          | 0.34.2  |
