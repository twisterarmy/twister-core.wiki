If the `twisterd` build fails because your operating system has a newer version of [libboost](https://www.boost.org/) that is incompatible with the current `twister-core` API, follow these steps to build a custom version from source:

> [!NOTE]
> Recently tested `libboost` version: `1.83.0`

## Fedora / Debian / Ubuntu

1. `wget https://archives.boost.io/release/1.83.0/source/boost_1_83_0.tar.gz`
2. `tar -xzf boost_1_83_0.tar.gz`
3. `cd boost_1_83_0`