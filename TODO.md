## Config

- Use local Sysmon config file (and possible other files)

## Python

Nothing at the moment :)

## Security

- Run https://github.com/DataDog/guarddog on pip packages.
- Check binaries against Virustotal?

## Tools

- https://github.com/last-byte/PersistenceSniper
- https://github.com/Yamato-Security/hayabusa
- https://github.com/Bioruebe/UniExtract2/releases
- https://www.clamav.net/downloads
- https://docs.remnux.org/discover-the-tools/dynamically+reverse-engineer+code/scripts

## Chocolatey

Look at having Chocolatey available in the container to make it easier to install nuget packages.

https://docs.chocolatey.org/en-us/choco/setup#completely-offline-install

Packages that would be available:

- https://github.com/horsicq/Detect-It-Easy - new build are only available via https://community.chocolatey.org/packages/die

## Not working in Sandbox

Should look at the following packages again later.

- http://www.dependencywalker.com/
- binwalk
