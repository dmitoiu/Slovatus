# Slovatus

![](docs/a0fa1bfe477d9b2f127658f37eb5599c.png)

The Slovatus Project is an HTTP GitHub tracker written in C++ and Microsoft Visual C++.

## Slovatus Project Compile-time Dependencies

* [C++17](https://en.cppreference.com/w/cpp/17) (VC17 required)
* [Libcurl](https://www.curl.se/libcurl) (8.17.0+ required)
* [JSONCPP](https://www.github.com/open-source-parsers/jsoncpp) (1.9.3 required)
* [Microsoft Visual C++](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) (required)

## Installation

The [Slovatus installation guides] includes instructions for installing the project as part of a local application.

### Standalone Installation

Create the following requests according to the [Slovatus Project requests]:

- `users:follow`
- `users:unfollow`
- `users:repos`

## Configuration

The Slovatus Agent uses configuration files located in same location directory as the Portable Executable.

- `.env` - Main Slovatus Agent configuration file for the Portable Executable

#### Slovatus Agent will use the following fields in your working environment

- `GITHUB_API_URL` - default value `https://api.github.com`
- `MIN_CONTRIBUTIONS` - default value `0`
- `MAX_FOLLOWERS` - default value `100`
- `SLEEP_TIME` - default value `1`
- `ACCESS_TOKEN` - default value `GitHub API Key`

## Running Graded Unit

### Run-time options:

* `start <path/to/slovatus.exe>` - Path to entry point file. If unspecified, the current working directory is used.

![](docs/3aa4e2f4f4f74266ff14dc2e0eab25c5.png)

## License

**Copyright [2024] [Darie-Dragos Mitoiu]**
