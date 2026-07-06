dc25af3d3d09
================
2026-07-06 13:50:52 UTC

- [Image info](#image-info)
- [Dev Container info](#dev-container-info)
  - [The `devcontainer-info` command's
    output](#the-devcontainer-info-commands-output)
  - [Dev Container metadata](#dev-container-metadata)
- [Installed packages](#installed-packages)
  - [apt packages](#apt-packages)
  - [R packages](#r-packages)
  - [Python3 pip packages](#python3-pip-packages)

*This report was generated from
[`ccdac21`](https://github.com/rocker-org/devcontainer-images/tree/ccdac21993dc652a83673550bf8ee4a240889204),
and based on the amd64 architecture image.*

## Image info

| name | value |
|:---|:---|
| ImageID | `sha256:dc25af3d3d09022093a7b2fe53485167cade28bd06d754ec1669fc0d2104b932` |
| RepoTags | `ghcr.io/rocker-org/devcontainer/tidyverse:4`, `ghcr.io/rocker-org/devcontainer/tidyverse:4.6` |
| RepoDigests | `ghcr.io/rocker-org/devcontainer/tidyverse@sha256:3a9ecbed900f17da528cdb17c3ddc43045fc9b4be7dbd8c61cb7b8a6439bfa6b` |
| CreatedTime | 2026-07-06T13:45:03.421427523Z |
| Size | 3,530MB |
| Env | PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin, R_VERSION=4.6.1, R_HOME=/usr/local/lib/R, TZ=Etc/UTC, CRAN=<https://p3m.dev/cran/__linux__/noble/latest>, LANG=en_US.UTF-8, S6_VERSION=v2.1.0.2, RSTUDIO_VERSION=2026.06.0+242, DEFAULT_USER=rstudio |
| ExposedPorts | 8787/tcp |
| Entrypoint |  |
| Cmd | \["/init"\] |

## Dev Container info

### The `devcontainer-info` command's output

    Development container image information

    - Definition ID: tidyverse
    - Variant: 4.6
    - Source code repository: https://github.com/rocker-org/devcontainer-images
    - Source code revision: ccdac21993dc652a83673550bf8ee4a240889204
    - Timestamp: Mon Jul  6 13:43:14 UTC 2026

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
        "id": "ghcr.io/rocker-org/devcontainer-features/r-packages:1"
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
| adduser                      | 3.137ubuntu1                      |
| apt                          | 2.8.3                             |
| apt-transport-https          | 2.8.3                             |
| apt-utils                    | 2.8.3                             |
| base-files                   | 13ubuntu10.4                      |
| base-passwd                  | 3.6.3build1                       |
| bash                         | 5.2.21-2ubuntu4                   |
| bash-completion              | 1:2.11-8                          |
| binutils                     | 2.42-4ubuntu2.10                  |
| binutils-common              | 2.42-4ubuntu2.10                  |
| binutils-x86-64-linux-gnu    | 2.42-4ubuntu2.10                  |
| bsdextrautils                | 2.39.3-9ubuntu6.5                 |
| bsdutils                     | 1:2.39.3-9ubuntu6.5               |
| bubblewrap                   | 0.9.0-1ubuntu0.1                  |
| bzip2                        | 1.0.8-5.1build0.1                 |
| ca-certificates              | 20260601~24.04.1                  |
| cmake                        | 3.28.3-1build7                    |
| cmake-data                   | 3.28.3-1build7                    |
| coreutils                    | 9.4-3ubuntu6.2                    |
| cpp                          | 4:13.2.0-7ubuntu1                 |
| cpp-13                       | 13.3.0-6ubuntu2~24.04.1           |
| cpp-13-x86-64-linux-gnu      | 13.3.0-6ubuntu2~24.04.1           |
| cpp-x86-64-linux-gnu         | 4:13.2.0-7ubuntu1                 |
| curl                         | 8.5.0-2ubuntu10.10                |
| dash                         | 0.5.12-6ubuntu5                   |
| debconf                      | 1.5.86ubuntu1                     |
| debianutils                  | 5.17build1                        |
| default-libmysqlclient-dev   | 1.1.0build1                       |
| dialog                       | 1.3-20240101-1                    |
| diffutils                    | 1:3.10-1build1                    |
| dirmngr                      | 2.4.4-2ubuntu17.4                 |
| distro-info-data             | 0.60ubuntu0.6                     |
| dpkg                         | 1.22.6ubuntu6.6                   |
| e2fsprogs                    | 1.47.0-2.4~exp1ubuntu4.1          |
| file                         | 1:5.45-3build1                    |
| findutils                    | 4.9.0-5build1                     |
| fontconfig                   | 2.15.0-1.1ubuntu2                 |
| fontconfig-config            | 2.15.0-1.1ubuntu2                 |
| fonts-texgyre                | 20180621-6                        |
| fonts-urw-base35             | 20200910-8                        |
| g++                          | 4:13.2.0-7ubuntu1                 |
| g++-13                       | 13.3.0-6ubuntu2~24.04.1           |
| g++-13-x86-64-linux-gnu      | 13.3.0-6ubuntu2~24.04.1           |
| g++-x86-64-linux-gnu         | 4:13.2.0-7ubuntu1                 |
| gcc                          | 4:13.2.0-7ubuntu1                 |
| gcc-13                       | 13.3.0-6ubuntu2~24.04.1           |
| gcc-13-base                  | 13.3.0-6ubuntu2~24.04.1           |
| gcc-13-x86-64-linux-gnu      | 13.3.0-6ubuntu2~24.04.1           |
| gcc-14-base                  | 14.2.0-4ubuntu2~24.04.1           |
| gcc-x86-64-linux-gnu         | 4:13.2.0-7ubuntu1                 |
| gdebi-core                   | 0.9.5.7+nmu7                      |
| gfortran                     | 4:13.2.0-7ubuntu1                 |
| gfortran-13                  | 13.3.0-6ubuntu2~24.04.1           |
| gfortran-13-x86-64-linux-gnu | 13.3.0-6ubuntu2~24.04.1           |
| gfortran-x86-64-linux-gnu    | 4:13.2.0-7ubuntu1                 |
| gir1.2-freedesktop           | 1.80.1-1                          |
| gir1.2-freedesktop-dev       | 1.80.1-1                          |
| gir1.2-glib-2.0              | 2.80.0-6ubuntu3.8                 |
| gir1.2-glib-2.0-dev          | 2.80.0-6ubuntu3.8                 |
| gir1.2-harfbuzz-0.0          | 8.3.0-2build2                     |
| git                          | 1:2.43.0-1ubuntu7.3               |
| git-man                      | 1:2.43.0-1ubuntu7.3               |
| gnupg                        | 2.4.4-2ubuntu17.4                 |
| gnupg-utils                  | 2.4.4-2ubuntu17.4                 |
| gnupg2                       | 2.4.4-2ubuntu17.4                 |
| gpg                          | 2.4.4-2ubuntu17.4                 |
| gpg-agent                    | 2.4.4-2ubuntu17.4                 |
| gpgconf                      | 2.4.4-2ubuntu17.4                 |
| gpgsm                        | 2.4.4-2ubuntu17.4                 |
| gpgv                         | 2.4.4-2ubuntu17.4                 |
| grep                         | 3.11-4build1                      |
| groff-base                   | 1.23.0-3build2                    |
| gsfonts                      | 2:20200910-8                      |
| gzip                         | 1.12-1ubuntu3.1                   |
| hostname                     | 3.23+nmu2ubuntu2                  |
| htop                         | 3.3.0-4build1                     |
| icu-devtools                 | 74.2-1ubuntu3.1                   |
| init-system-helpers          | 1.66ubuntu1                       |
| iproute2                     | 6.1.0-1ubuntu6.4                  |
| jq                           | 1.7.1-3ubuntu0.24.04.2            |
| keyboxd                      | 2.4.4-2ubuntu17.4                 |
| less                         | 590-2ubuntu2.1                    |
| libacl1                      | 2.3.2-1build1.1                   |
| libapparmor1                 | 4.0.1really4.0.1-0ubuntu0.24.04.7 |
| libapt-pkg6.0t64             | 2.8.3                             |
| libarchive13t64              | 3.7.2-2ubuntu0.7                  |
| libasan8                     | 14.2.0-4ubuntu2~24.04.1           |
| libassuan0                   | 2.5.6-1build1                     |
| libatomic1                   | 14.2.0-4ubuntu2~24.04.1           |
| libattr1                     | 1:2.5.2-1build1.1                 |
| libaudit-common              | 1:3.1.2-2.1build1.1               |
| libaudit1                    | 1:3.1.2-2.1build1.1               |
| libbinutils                  | 2.42-4ubuntu2.10                  |
| libblas-dev                  | 3.12.0-3build1.1                  |
| libblas3                     | 3.12.0-3build1.1                  |
| libblkid-dev                 | 2.39.3-9ubuntu6.5                 |
| libblkid1                    | 2.39.3-9ubuntu6.5                 |
| libbpf1                      | 1:1.3.0-2build2                   |
| libbrotli-dev                | 1.1.0-2build2                     |
| libbrotli1                   | 1.1.0-2build2                     |
| libbsd0                      | 0.12.1-1build1.1                  |
| libbz2-1.0                   | 1.0.8-5.1build0.1                 |
| libbz2-dev                   | 1.0.8-5.1build0.1                 |
| libbz2-ocaml                 | 0.8.0-1                           |
| libc-bin                     | 2.39-0ubuntu8.7                   |
| libc-dev-bin                 | 2.39-0ubuntu8.7                   |
| libc6                        | 2.39-0ubuntu8.7                   |
| libc6-dev                    | 2.39-0ubuntu8.7                   |
| libcairo-gobject2            | 1.18.0-3build1                    |
| libcairo-script-interpreter2 | 1.18.0-3build1                    |
| libcairo2                    | 1.18.0-3build1                    |
| libcairo2-dev                | 1.18.0-3build1                    |
| libcap-ng0                   | 0.8.4-2build2                     |
| libcap2                      | 1:2.66-5ubuntu2.4                 |
| libcap2-bin                  | 1:2.66-5ubuntu2.4                 |
| libcbor0.10                  | 0.10.2-1.2ubuntu2                 |
| libcc1-0                     | 14.2.0-4ubuntu2~24.04.1           |
| libclang-18-dev              | 1:18.1.3-1ubuntu1                 |
| libclang-common-18-dev       | 1:18.1.3-1ubuntu1                 |
| libclang-dev                 | 1:18.0-59~exp2                    |
| libclang1-18                 | 1:18.1.3-1ubuntu1                 |
| libcom-err2                  | 1.47.0-2.4~exp1ubuntu4.1          |
| libcrypt-dev                 | 1:4.4.36-4build1                  |
| libcrypt1                    | 1:4.4.36-4build1                  |
| libctf-nobfd0                | 2.42-4ubuntu2.10                  |
| libctf0                      | 2.42-4ubuntu2.10                  |
| libcurl3t64-gnutls           | 8.5.0-2ubuntu10.10                |
| libcurl4-openssl-dev         | 8.5.0-2ubuntu10.10                |
| libcurl4t64                  | 8.5.0-2ubuntu10.10                |
| libdatrie1                   | 0.2.13-3build1                    |
| libdb5.3t64                  | 5.3.28+dfsg2-7                    |
| libdebconfclient0            | 0.271ubuntu3                      |
| libdeflate-dev               | 1.19-1build1.1                    |
| libdeflate0                  | 1.19-1build1.1                    |
| libdrm-amdgpu1               | 2.4.125-1ubuntu0.1~24.04.2        |
| libdrm-common                | 2.4.125-1ubuntu0.1~24.04.2        |
| libdrm-intel1                | 2.4.125-1ubuntu0.1~24.04.2        |
| libdrm2                      | 2.4.125-1ubuntu0.1~24.04.2        |
| libedit2                     | 3.1-20230828-1build1              |
| libelf1t64                   | 0.190-1.1ubuntu0.1                |
| liberror-perl                | 0.17029-2                         |
| libexpat1                    | 2.6.1-2ubuntu0.4                  |
| libexpat1-dev                | 2.6.1-2ubuntu0.4                  |
| libext2fs2t64                | 1.47.0-2.4~exp1ubuntu4.1          |
| libffi-dev                   | 3.4.6-1build1                     |
| libffi8                      | 3.4.6-1build1                     |
| libfido2-1                   | 1.14.0-1build3                    |
| libfontconfig-dev            | 2.15.0-1.1ubuntu2                 |
| libfontconfig1               | 2.15.0-1.1ubuntu2                 |
| libfontconfig1-dev           | 2.15.0-1.1ubuntu2                 |
| libfontenc1                  | 1:1.1.8-1build1                   |
| libfreetype-dev              | 2.13.2+dfsg-1ubuntu0.1            |
| libfreetype6                 | 2.13.2+dfsg-1ubuntu0.1            |
| libfribidi-dev               | 1.0.13-3build1                    |
| libfribidi0                  | 1.0.13-3build1                    |
| libgbm1                      | 25.2.8-0ubuntu0.24.04.2           |
| libgc1                       | 1:8.2.6-1build1                   |
| libgcc-13-dev                | 13.3.0-6ubuntu2~24.04.1           |
| libgcc-s1                    | 14.2.0-4ubuntu2~24.04.1           |
| libgcrypt20                  | 1.10.3-2ubuntu0.1                 |
| libgdbm-compat4t64           | 1.23-5.1build1                    |
| libgdbm6t64                  | 1.23-5.1build1                    |
| libgfortran-13-dev           | 13.3.0-6ubuntu2~24.04.1           |
| libgfortran5                 | 14.2.0-4ubuntu2~24.04.1           |
| libgirepository-2.0-0        | 2.80.0-6ubuntu3.8                 |
| libgit2-1.7                  | 1.7.2+ds-1ubuntu3                 |
| libgit2-dev                  | 1.7.2+ds-1ubuntu3                 |
| libgl1                       | 1.7.0-1build1                     |
| libgl1-mesa-dri              | 25.2.8-0ubuntu0.24.04.2           |
| libglib2.0-0t64              | 2.80.0-6ubuntu3.8                 |
| libglib2.0-bin               | 2.80.0-6ubuntu3.8                 |
| libglib2.0-data              | 2.80.0-6ubuntu3.8                 |
| libglib2.0-dev               | 2.80.0-6ubuntu3.8                 |
| libglib2.0-dev-bin           | 2.80.0-6ubuntu3.8                 |
| libglut3.12                  | 3.4.0-1build1                     |
| libglvnd0                    | 1.7.0-1build1                     |
| libglx-mesa0                 | 25.2.8-0ubuntu0.24.04.2           |
| libglx0                      | 1.7.0-1build1                     |
| libgmp10                     | 2:6.3.0+dfsg-2ubuntu6.1           |
| libgnutls30t64               | 3.8.3-1.1ubuntu3.6                |
| libgomp1                     | 14.2.0-4ubuntu2~24.04.1           |
| libgpg-error0                | 1.47-3build2.1                    |
| libgprofng0                  | 2.42-4ubuntu2.10                  |
| libgraphite2-3               | 1.3.14-2ubuntu0.24.04.1           |
| libgraphite2-dev             | 1.3.14-2ubuntu0.24.04.1           |
| libgssapi-krb5-2             | 1.20.1-6ubuntu2.6                 |
| libharfbuzz-cairo0           | 8.3.0-2build2                     |
| libharfbuzz-dev              | 8.3.0-2build2                     |
| libharfbuzz-gobject0         | 8.3.0-2build2                     |
| libharfbuzz-icu0             | 8.3.0-2build2                     |
| libharfbuzz-subset0          | 8.3.0-2build2                     |
| libharfbuzz0b                | 8.3.0-2build2                     |
| libhogweed6t64               | 3.9.1-2.2build1.1                 |
| libhttp-parser-dev           | 2.9.4-6build1                     |
| libhttp-parser2.9            | 2.9.4-6build1                     |
| libhwasan0                   | 14.2.0-4ubuntu2~24.04.1           |
| libice-dev                   | 2:1.0.10-1build3                  |
| libice6                      | 2:1.0.10-1build3                  |
| libicu-dev                   | 74.2-1ubuntu3.1                   |
| libicu74                     | 74.2-1ubuntu3.1                   |
| libidn2-0                    | 2.3.7-2build1.1                   |
| libisl23                     | 0.26-3build1.1                    |
| libitm1                      | 14.2.0-4ubuntu2~24.04.1           |
| libjansson4                  | 2.14-2build2                      |
| libjbig-dev                  | 2.1-6.1ubuntu2                    |
| libjbig0                     | 2.1-6.1ubuntu2                    |
| libjpeg-dev                  | 8c-2ubuntu11                      |
| libjpeg-turbo-progs          | 2.1.5-2ubuntu2                    |
| libjpeg-turbo8               | 2.1.5-2ubuntu2                    |
| libjpeg-turbo8-dev           | 2.1.5-2ubuntu2                    |
| libjpeg8                     | 8c-2ubuntu11                      |
| libjpeg8-dev                 | 8c-2ubuntu11                      |
| libjq1                       | 1.7.1-3ubuntu0.24.04.2            |
| libjs-jquery                 | 3.6.1+dfsg+~3.5.14-1              |
| libjs-sphinxdoc              | 7.2.6-6                           |
| libjs-underscore             | 1.13.4<sub>dfsg+</sub>1.11.4-3    |
| libjsoncpp25                 | 1.9.5-6build1                     |
| libk5crypto3                 | 1.20.1-6ubuntu2.6                 |
| libkeyutils1                 | 1.6.3-3build1                     |
| libkrb5-3                    | 1.20.1-6ubuntu2.6                 |
| libkrb5support0              | 1.20.1-6ubuntu2.6                 |
| libksba8                     | 1.6.6-1build1                     |
| liblapack-dev                | 3.12.0-3build1.1                  |
| liblapack3                   | 3.12.0-3build1.1                  |
| libldap2                     | 2.6.10+dfsg-0ubuntu0.24.04.1      |
| liblerc-dev                  | 4.0.0+ds-4ubuntu2                 |
| liblerc4                     | 4.0.0+ds-4ubuntu2                 |
| libllvm18                    | 1:18.1.3-1ubuntu1                 |
| libllvm20                    | 1:20.1.2-0ubuntu1~24.04.3         |
| liblsan0                     | 14.2.0-4ubuntu2~24.04.1           |
| libltdl7                     | 2.4.7-7build1                     |
| liblttng-ust-common1t64      | 2.13.7-1.1ubuntu2                 |
| liblttng-ust-ctl5t64         | 2.13.7-1.1ubuntu2                 |
| liblttng-ust1t64             | 2.13.7-1.1ubuntu2                 |
| liblz4-1                     | 1.9.4-1build1.1                   |
| liblzma-dev                  | 5.6.1+really5.4.5-1ubuntu0.3      |
| liblzma-doc                  | 5.6.1+really5.4.5-1ubuntu0.3      |
| liblzma5                     | 5.6.1+really5.4.5-1ubuntu0.3      |
| liblzo2-2                    | 2.10-2build4                      |
| libmagic-mgc                 | 1:5.45-3build1                    |
| libmagic1t64                 | 1:5.45-3build1                    |
| libmd0                       | 1.1.0-2build1.1                   |
| libmnl0                      | 1.0.5-2build1                     |
| libmount-dev                 | 2.39.3-9ubuntu6.5                 |
| libmount1                    | 2.39.3-9ubuntu6.5                 |
| libmpc3                      | 1.3.1-1build1.1                   |
| libmpfr6                     | 4.2.1-1build1.1                   |
| libmysqlclient-dev           | 8.0.46-0ubuntu0.24.04.3           |
| libmysqlclient21             | 8.0.46-0ubuntu0.24.04.3           |
| libncursesw6                 | 6.4+20240113-1ubuntu2.1           |
| libnettle8t64                | 3.9.1-2.2build1.1                 |
| libnghttp2-14                | 1.59.0-1ubuntu0.4                 |
| libnl-3-200                  | 3.7.0-0.3build1.1                 |
| libnl-genl-3-200             | 3.7.0-0.3build1.1                 |
| libnpth0t64                  | 1.6-3.1build1                     |
| libnuma1                     | 2.0.18-1ubuntu0.24.04.1           |
| libobjc-13-dev               | 13.3.0-6ubuntu2~24.04.1           |
| libobjc4                     | 14.2.0-4ubuntu2~24.04.1           |
| libodbc2                     | 2.3.12-1ubuntu0.24.04.1           |
| libodbccr2                   | 2.3.12-1ubuntu0.24.04.1           |
| libodbcinst2                 | 2.3.12-1ubuntu0.24.04.1           |
| libonig5                     | 6.9.9-1build1                     |
| libopenblas-dev              | 0.3.26+ds-1ubuntu0.1              |
| libopenblas-pthread-dev      | 0.3.26+ds-1ubuntu0.1              |
| libopenblas0                 | 0.3.26+ds-1ubuntu0.1              |
| libopenblas0-pthread         | 0.3.26+ds-1ubuntu0.1              |
| libp11-kit0                  | 0.25.3-4ubuntu2.1                 |
| libpam-modules               | 1.5.3-5ubuntu5.5                  |
| libpam-modules-bin           | 1.5.3-5ubuntu5.5                  |
| libpam-runtime               | 1.5.3-5ubuntu5.5                  |
| libpam0g                     | 1.5.3-5ubuntu5.5                  |
| libpango-1.0-0               | 1.52.1+ds-1build1                 |
| libpangocairo-1.0-0          | 1.52.1+ds-1build1                 |
| libpangoft2-1.0-0            | 1.52.1+ds-1build1                 |
| libpciaccess0                | 0.17-3ubuntu0.24.04.2             |
| libpcre2-16-0                | 10.42-4ubuntu2.1                  |
| libpcre2-32-0                | 10.42-4ubuntu2.1                  |
| libpcre2-8-0                 | 10.42-4ubuntu2.1                  |
| libpcre2-dev                 | 10.42-4ubuntu2.1                  |
| libpcre2-ocaml               | 7.5.2-1build1                     |
| libpcre2-posix3              | 10.42-4ubuntu2.1                  |
| libperl5.38t64               | 5.38.2-3.2ubuntu0.3               |
| libpipeline1                 | 1.5.7-2                           |
| libpixman-1-0                | 0.42.2-1build1                    |
| libpixman-1-dev              | 0.42.2-1build1                    |
| libpkgconf3                  | 1.8.1-2build1                     |
| libpng-dev                   | 1.6.43-5ubuntu0.6                 |
| libpng16-16t64               | 1.6.43-5ubuntu0.6                 |
| libpopt0                     | 1.19+dfsg-1build1                 |
| libpq-dev                    | 16.14-0ubuntu0.24.04.1            |
| libpq5                       | 16.14-0ubuntu0.24.04.1            |
| libproc2-0                   | 2:4.0.4-4ubuntu3.2                |
| libpsl5t64                   | 0.21.2-1.1build1                  |
| libpthread-stubs0-dev        | 0.4-1build3                       |
| libpython3-dev               | 3.12.3-0ubuntu2.1                 |
| libpython3-stdlib            | 3.12.3-0ubuntu2.1                 |
| libpython3.12-dev            | 3.12.3-1ubuntu0.15                |
| libpython3.12-minimal        | 3.12.3-1ubuntu0.15                |
| libpython3.12-stdlib         | 3.12.3-1ubuntu0.15                |
| libpython3.12t64             | 3.12.3-1ubuntu0.15                |
| libquadmath0                 | 14.2.0-4ubuntu2~24.04.1           |
| libreadline8t64              | 8.2-4build1                       |
| librhash0                    | 1.4.3-3build1                     |
| librtmp1                     | 2.4+20151223.gitfa8646d.1-2build7 |
| libsasl2-2                   | 2.1.28+dfsg1-5ubuntu3.1           |
| libsasl2-dev                 | 2.1.28+dfsg1-5ubuntu3.1           |
| libsasl2-modules-db          | 2.1.28+dfsg1-5ubuntu3.1           |
| libseccomp2                  | 2.5.5-1ubuntu3.1                  |
| libselinux1                  | 3.5-2ubuntu2.1                    |
| libselinux1-dev              | 3.5-2ubuntu2.1                    |
| libsemanage-common           | 3.5-1build5                       |
| libsemanage2                 | 3.5-1build5                       |
| libsensors-config            | 1:3.6.0-9build1                   |
| libsensors5                  | 1:3.6.0-9build1                   |
| libsepol-dev                 | 3.5-2build1                       |
| libsepol2                    | 3.5-2build1                       |
| libsframe1                   | 2.42-4ubuntu2.10                  |
| libsharpyuv-dev              | 1.3.2-0.4build3                   |
| libsharpyuv0                 | 1.3.2-0.4build3                   |
| libsm-dev                    | 2:1.2.3-1build3                   |
| libsm6                       | 2:1.2.3-1build3                   |
| libsmartcols1                | 2.39.3-9ubuntu6.5                 |
| libsqlite3-0                 | 3.45.1-1ubuntu2.6                 |
| libsqlite3-dev               | 3.45.1-1ubuntu2.6                 |
| libss2                       | 1.47.0-2.4~exp1ubuntu4.1          |
| libssh-4                     | 0.10.6-2ubuntu0.4                 |
| libssh2-1-dev                | 1.11.0-4.1ubuntu0.24.04.2         |
| libssh2-1t64                 | 1.11.0-4.1ubuntu0.24.04.2         |
| libssl-dev                   | 3.0.13-0ubuntu3.11                |
| libssl3t64                   | 3.0.13-0ubuntu3.11                |
| libstdc++-13-dev             | 13.3.0-6ubuntu2~24.04.1           |
| libstdc++6                   | 14.2.0-4ubuntu2~24.04.1           |
| libstdlib-ocaml              | 4.14.1-1ubuntu1                   |
| libsystemd0                  | 255.4-1ubuntu8.16                 |
| libtasn1-6                   | 4.19.0-3ubuntu0.24.04.2           |
| libthai-data                 | 0.1.29-2build1                    |
| libthai0                     | 0.1.29-2build1                    |
| libtiff-dev                  | 4.5.1+git230720-4ubuntu2.5        |
| libtiff-doc                  | 4.5.1+git230720-4ubuntu2.5        |
| libtiff-opengl               | 4.5.1+git230720-4ubuntu2.5        |
| libtiff-tools                | 4.5.1+git230720-4ubuntu2.5        |
| libtiff5-dev                 | 4.5.1+git230720-4ubuntu2.5        |
| libtiff6                     | 4.5.1+git230720-4ubuntu2.5        |
| libtiffxx6                   | 4.5.1+git230720-4ubuntu2.5        |
| libtinfo6                    | 6.4+20240113-1ubuntu2.1           |
| libtirpc-common              | 1.3.4+ds-1.1build1                |
| libtirpc3t64                 | 1.3.4+ds-1.1build1                |
| libtsan2                     | 14.2.0-4ubuntu2~24.04.1           |
| libturbojpeg                 | 1:2.1.5-2ubuntu2                  |
| libubsan1                    | 14.2.0-4ubuntu2~24.04.1           |
| libuchardet0                 | 0.0.8-1build1                     |
| libudev1                     | 255.4-1ubuntu8.16                 |
| libunistring5                | 1.1-2build1.1                     |
| libunwind8                   | 1.6.2-3build1.1                   |
| libuuid1                     | 2.39.3-9ubuntu6.5                 |
| libuv1-dev                   | 1.48.0-1.1build1                  |
| libuv1t64                    | 1.48.0-1.1build1                  |
| libvulkan1                   | 1.3.275.0-1build1                 |
| libwebp-dev                  | 1.3.2-0.4build3                   |
| libwebp7                     | 1.3.2-0.4build3                   |
| libwebpdecoder3              | 1.3.2-0.4build3                   |
| libwebpdemux2                | 1.3.2-0.4build3                   |
| libwebpmux3                  | 1.3.2-0.4build3                   |
| libwrap0                     | 7.6.q-33                          |
| libx11-6                     | 2:1.8.7-1build1                   |
| libx11-data                  | 2:1.8.7-1build1                   |
| libx11-dev                   | 2:1.8.7-1build1                   |
| libx11-xcb1                  | 2:1.8.7-1build1                   |
| libxau-dev                   | 1:1.0.9-1build6                   |
| libxau6                      | 1:1.0.9-1build6                   |
| libxcb-dri3-0                | 1.15-1ubuntu2                     |
| libxcb-glx0                  | 1.15-1ubuntu2                     |
| libxcb-present0              | 1.15-1ubuntu2                     |
| libxcb-randr0                | 1.15-1ubuntu2                     |
| libxcb-render0               | 1.15-1ubuntu2                     |
| libxcb-render0-dev           | 1.15-1ubuntu2                     |
| libxcb-shm0                  | 1.15-1ubuntu2                     |
| libxcb-shm0-dev              | 1.15-1ubuntu2                     |
| libxcb-sync1                 | 1.15-1ubuntu2                     |
| libxcb-xfixes0               | 1.15-1ubuntu2                     |
| libxcb1                      | 1.15-1ubuntu2                     |
| libxcb1-dev                  | 1.15-1ubuntu2                     |
| libxdmcp-dev                 | 1:1.1.3-0ubuntu6                  |
| libxdmcp6                    | 1:1.1.3-0ubuntu6                  |
| libxext-dev                  | 2:1.3.4-1build2                   |
| libxext6                     | 2:1.3.4-1build2                   |
| libxi6                       | 2:1.8.1-1build1                   |
| libxml2                      | 2.9.14+dfsg-1.3ubuntu3.8          |
| libxml2-dev                  | 2.9.14+dfsg-1.3ubuntu3.8          |
| libxrender-dev               | 1:0.9.10-1.1build1                |
| libxrender1                  | 1:0.9.10-1.1build1                |
| libxshmfence1                | 1.3-1build5                       |
| libxt6t64                    | 1:1.2.1-1.2build1                 |
| libxtables12                 | 1.8.10-3ubuntu2                   |
| libxtst6                     | 2:1.2.3-1.1build1                 |
| libxxf86vm1                  | 1:1.1.4-1build4                   |
| libxxhash0                   | 0.8.2-2build1                     |
| libzstd-dev                  | 1.5.5+dfsg2-2build1.1             |
| libzstd1                     | 1.5.5+dfsg2-2build1.1             |
| linux-libc-dev               | 6.8.0-134.134                     |
| locales                      | 2.39-0ubuntu8.7                   |
| login                        | 1:4.13+dfsg1-4ubuntu3.2           |
| logsave                      | 1.47.0-2.4~exp1ubuntu4.1          |
| lsb-release                  | 12.0-2                            |
| lsof                         | 4.95.0-1build3                    |
| make                         | 4.3-4.1build2                     |
| man-db                       | 2.12.0-4build2                    |
| manpages                     | 6.7-2                             |
| manpages-dev                 | 6.7-2                             |
| mawk                         | 1.3.4.20240123-1build1            |
| media-types                  | 10.1.0                            |
| mesa-libgallium              | 25.2.8-0ubuntu0.24.04.2           |
| mount                        | 2.39.3-9ubuntu6.5                 |
| mysql-common                 | 5.8+1.1.0build1                   |
| nano                         | 7.2-2ubuntu0.2                    |
| ncdu                         | 1.19-0.1                          |
| ncurses-base                 | 6.4+20240113-1ubuntu2.1           |
| ncurses-bin                  | 6.4+20240113-1ubuntu2.1           |
| net-tools                    | 2.10-0.1ubuntu4.4                 |
| netbase                      | 6.4                               |
| ocaml-base                   | 4.14.1-1ubuntu1                   |
| openssh-client               | 1:9.6p1-3ubuntu13.16              |
| openssl                      | 3.0.13-0ubuntu3.11                |
| pandoc                       | 3.10-1                            |
| passwd                       | 1:4.13+dfsg1-4ubuntu3.2           |
| perl                         | 5.38.2-3.2ubuntu0.3               |
| perl-base                    | 5.38.2-3.2ubuntu0.3               |
| perl-modules-5.38            | 5.38.2-3.2ubuntu0.3               |
| pinentry-curses              | 1.2.1-3ubuntu5                    |
| pkgconf                      | 1.8.1-2build1                     |
| pkgconf-bin                  | 1.8.1-2build1                     |
| procps                       | 2:4.0.4-4ubuntu3.2                |
| psmisc                       | 23.7-1build1                      |
| pwgen                        | 2.08-2build2                      |
| python-apt-common            | 2.7.7ubuntu5.2                    |
| python3                      | 3.12.3-0ubuntu2.1                 |
| python3-apt                  | 2.7.7ubuntu5.2                    |
| python3-chardet              | 5.2.0+dfsg-1                      |
| python3-debian               | 0.1.49ubuntu2                     |
| python3-dev                  | 3.12.3-0ubuntu2.1                 |
| python3-minimal              | 3.12.3-0ubuntu2.1                 |
| python3-packaging            | 24.0-1                            |
| python3-pip                  | 24.0+dfsg-1ubuntu1.3              |
| python3-pkg-resources        | 68.1.2-2ubuntu1.2                 |
| python3-setuptools           | 68.1.2-2ubuntu1.2                 |
| python3-wheel                | 0.42.0-2                          |
| python3.12                   | 3.12.3-1ubuntu0.15                |
| python3.12-dev               | 3.12.3-1ubuntu0.15                |
| python3.12-minimal           | 3.12.3-1ubuntu0.15                |
| readline-common              | 8.2-4build1                       |
| rpcsvc-proto                 | 1.4.2-0ubuntu7                    |
| rstudio-server               | 2026.06.0+242                     |
| rsync                        | 3.2.7-1ubuntu1.5                  |
| sed                          | 4.9-2ubuntu0.24.04.1              |
| sensible-utils               | 0.0.22                            |
| shared-mime-info             | 2.4-4                             |
| socat                        | 1.8.0.0-4build3                   |
| strace                       | 6.8-0ubuntu2                      |
| sudo                         | 1.9.15p5-3ubuntu5.24.04.2         |
| sysvinit-utils               | 3.08-6ubuntu3                     |
| tar                          | 1.35+dfsg-3ubuntu0.2              |
| tree                         | 2.1.1-2ubuntu3.24.04.2            |
| tzdata                       | 2026a-0ubuntu0.24.04.1            |
| ubuntu-keyring               | 2023.11.28.1                      |
| unixodbc-common              | 2.3.12-1ubuntu0.24.04.1           |
| unixodbc-dev                 | 2.3.12-1ubuntu0.24.04.1           |
| unminimize                   | 0.2.1                             |
| unzip                        | 6.0-28ubuntu4.1                   |
| util-linux                   | 2.39.3-9ubuntu6.5                 |
| uuid-dev                     | 2.39.3-9ubuntu6.5                 |
| vim-common                   | 2:9.1.0016-1ubuntu7.17            |
| vim-tiny                     | 2:9.1.0016-1ubuntu7.17            |
| wget                         | 1.21.4-1ubuntu4.1                 |
| x11-common                   | 1:7.7+23ubuntu3                   |
| x11proto-core-dev            | 2023.2-1                          |
| x11proto-dev                 | 2023.2-1                          |
| xfonts-encodings             | 1:1.0.5-0ubuntu2                  |
| xfonts-utils                 | 1:7.7+6build3                     |
| xorg-sgml-doctools           | 1:1.11-1.1                        |
| xtrans-dev                   | 1.4.0-1                           |
| xz-utils                     | 5.6.1+really5.4.5-1ubuntu0.3      |
| zip                          | 3.0-13ubuntu0.2                   |
| zlib1g                       | 1:1.3.dfsg-3.1ubuntu2.1           |
| zlib1g-dev                   | 1:1.3.dfsg-3.1ubuntu2.1           |
| zsh                          | 5.9-6ubuntu2                      |
| zsh-common                   | 5.9-6ubuntu2                      |
| zstd                         | 1.5.5+dfsg2-2build1.1             |

### R packages

| package        | version   |
|:---------------|:----------|
| arrow          | 24.0.0    |
| askpass        | 1.2.1     |
| assertthat     | 0.2.1     |
| backports      | 1.5.1     |
| base64enc      | 0.1-6     |
| BiocManager    | 1.30.27   |
| bit            | 4.6.0     |
| bit64          | 4.8.2     |
| blob           | 1.3.0     |
| brew           | 1.0-10    |
| brio           | 1.1.5     |
| broom          | 1.0.13    |
| bslib          | 0.11.0    |
| cachem         | 1.1.0     |
| callr          | 3.8.0     |
| cellranger     | 1.1.0     |
| cli            | 3.6.6     |
| clipr          | 0.8.1     |
| collections    | 0.3.12    |
| commonmark     | 2.0.0     |
| conflicted     | 1.2.0     |
| cpp11          | 0.5.5     |
| crayon         | 1.5.3     |
| credentials    | 2.0.3     |
| curl           | 7.1.0     |
| data.table     | 1.18.4    |
| DBI            | 1.3.0     |
| dbplyr         | 2.6.0     |
| desc           | 1.4.3     |
| devtools       | 2.5.2     |
| diffobj        | 0.3.6     |
| digest         | 0.6.39    |
| docopt         | 0.7.2     |
| downlit        | 0.4.5     |
| dplyr          | 1.2.1     |
| dtplyr         | 1.3.3     |
| duckdb         | 1.5.4     |
| ellipsis       | 0.3.3     |
| evaluate       | 1.0.5     |
| fansi          | 1.0.7     |
| farver         | 2.1.2     |
| fastmap        | 1.2.0     |
| fontawesome    | 0.5.3     |
| forcats        | 1.0.1     |
| fs             | 2.1.0     |
| fst            | 0.9.8     |
| fstcore        | 0.10.0    |
| gargle         | 1.6.1     |
| generics       | 0.1.4     |
| gert           | 2.3.1     |
| ggplot2        | 4.0.3     |
| gh             | 1.6.0     |
| gitcreds       | 0.1.2     |
| glue           | 1.8.1     |
| googledrive    | 2.1.2     |
| googlesheets4  | 1.1.2     |
| gtable         | 0.3.6     |
| haven          | 2.5.5     |
| highr          | 0.12      |
| hms            | 1.1.4     |
| htmltools      | 0.5.9     |
| htmlwidgets    | 1.6.4     |
| httpgd         | 2.1.4     |
| httpuv         | 1.6.17    |
| httr           | 1.4.8     |
| httr2          | 1.2.3     |
| ids            | 1.0.1     |
| ini            | 0.3.1     |
| isoband        | 0.3.0     |
| jquerylib      | 0.1.4     |
| jsonlite       | 2.0.0     |
| knitr          | 1.51      |
| labeling       | 0.4.3     |
| Lahman         | 14.0-0    |
| languageserver | 0.3.18    |
| later          | 1.4.8     |
| lifecycle      | 1.0.5     |
| lintr          | 3.3.0-1   |
| littler        | 0.3.23    |
| lubridate      | 1.9.5     |
| magrittr       | 2.0.5     |
| memoise        | 2.0.1     |
| mime           | 0.13      |
| miniUI         | 0.1.2     |
| modelr         | 0.1.11    |
| nycflights13   | 1.0.2     |
| openssl        | 2.4.2     |
| otel           | 0.2.0     |
| pak            | 0.10.0    |
| pillar         | 1.11.1    |
| pkgbuild       | 1.4.8     |
| pkgconfig      | 2.0.3     |
| pkgdown        | 2.2.0     |
| pkgload        | 1.5.3     |
| praise         | 1.0.0     |
| prettyunits    | 1.2.0     |
| processx       | 3.9.0     |
| profvis        | 0.4.0     |
| progress       | 1.2.3     |
| promises       | 1.5.0     |
| ps             | 1.9.3     |
| purrr          | 1.2.2     |
| R.cache        | 0.17.0    |
| R.methodsS3    | 1.8.2     |
| R.oo           | 1.27.1    |
| R.utils        | 2.13.0    |
| R6             | 2.6.1     |
| ragg           | 1.5.2     |
| rappdirs       | 0.3.4     |
| rcmdcheck      | 1.4.0     |
| RColorBrewer   | 1.1-3     |
| Rcpp           | 1.1.1-1.1 |
| readr          | 2.2.0     |
| readxl         | 1.5.0     |
| rematch        | 2.0.0     |
| rematch2       | 2.1.2     |
| renv           | 1.2.3     |
| reprex         | 2.1.1     |
| rex            | 1.2.2     |
| rlang          | 1.2.0     |
| RMariaDB       | 1.3.5     |
| rmarkdown      | 2.31      |
| roxygen2       | 8.0.0     |
| RPostgres      | 1.4.10    |
| rprojroot      | 2.1.1     |
| RSQLite        | 3.53.2    |
| rstudioapi     | 0.19.0    |
| rversions      | 3.0.0     |
| rvest          | 1.0.5     |
| S7             | 0.2.2     |
| sass           | 0.4.10    |
| scales         | 1.4.0     |
| selectr        | 0.6-0     |
| sessioninfo    | 1.2.4     |
| shiny          | 1.14.0    |
| sourcetools    | 0.1.7-2   |
| stringi        | 1.8.7     |
| stringr        | 1.6.0     |
| styler         | 1.11.0    |
| sys            | 3.4.3     |
| systemfonts    | 1.3.2     |
| testthat       | 3.3.2     |
| textshaping    | 1.0.5     |
| tibble         | 3.3.1     |
| tidyr          | 1.3.2     |
| tidyselect     | 1.2.1     |
| tidyverse      | 2.0.0     |
| timechange     | 0.4.0     |
| tinytex        | 0.60      |
| tzdb           | 0.5.0     |
| unigd          | 0.2.0     |
| urlchecker     | 1.0.1     |
| usethis        | 3.2.1     |
| utf8           | 1.2.6     |
| uuid           | 1.2-2     |
| vctrs          | 0.7.3     |
| viridisLite    | 0.4.3     |
| vroom          | 1.7.1     |
| vscDebugger    | 0.5.7     |
| waldo          | 0.6.2     |
| whisker        | 0.4.1     |
| withr          | 3.0.3     |
| xfun           | 0.59      |
| xml2           | 1.6.0     |
| xmlparsedata   | 1.0.5     |
| xopen          | 1.0.1     |
| xtable         | 1.8-8     |
| yaml           | 2.3.12    |
| zip            | 3.0.0     |
| base           | 4.6.1     |
| boot           | 1.3-32    |
| class          | 7.3-23    |
| cluster        | 2.1.8.2   |
| codetools      | 0.2-20    |
| compiler       | 4.6.1     |
| datasets       | 4.6.1     |
| foreign        | 0.8-91    |
| graphics       | 4.6.1     |
| grDevices      | 4.6.1     |
| grid           | 4.6.1     |
| KernSmooth     | 2.23-26   |
| lattice        | 0.22-9    |
| MASS           | 7.3-65    |
| Matrix         | 1.7-5     |
| methods        | 4.6.1     |
| mgcv           | 1.9-4     |
| nlme           | 3.1-169   |
| nnet           | 7.3-20    |
| parallel       | 4.6.1     |
| rpart          | 4.1.27    |
| spatial        | 7.3-18    |
| splines        | 4.6.1     |
| stats          | 4.6.1     |
| stats4         | 4.6.1     |
| survival       | 3.8-6     |
| tcltk          | 4.6.1     |
| tools          | 4.6.1     |
| utils          | 4.6.1     |

### Python3 pip packages

| package        | version         |
|:---------------|:----------------|
| cffi           | 2.0.0           |
| chardet        | 5.2.0           |
| packaging      | 24.0            |
| pip            | 24.0            |
| prompt_toolkit | 3.0.52          |
| pycparser      | 3.0             |
| Pygments       | 2.20.0          |
| python-apt     | 2.7.7+ubuntu5.2 |
| python-debian  | 0.1.49+ubuntu2  |
| radian         | 0.6.16          |
| rchitect       | 0.4.10          |
| setuptools     | 68.1.2          |
| wcwidth        | 0.8.2           |
| wheel          | 0.42.0          |
