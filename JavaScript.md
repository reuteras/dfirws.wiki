You can use the following tools to inspect JavaScript:

- [synchrony](https://github.com/beautify-web/js-beautify)
- [Visual Studio Code](https://code.visualstudio.com/) with [NodeJS](https://nodejs.org/en) and [jsdom](https://www.npmjs.com/package/jsdom)
- [js-beautify](https://github.com/beautify-web/js-beautify) installed via Python pip

## synchrony

Save the script and only the script in a file, for example *malware.js*. Then run

```PowerShell
.\synchrony .\malware.js
```

The cleaned file will be available as *malware.cleaned.js*. 

## js-beautify

