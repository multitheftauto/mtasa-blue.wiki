These are _just very brief notes_ for anyone who would want to implement this.

**Windows**

You probably need to use the [Debug Help Library](https://docs.microsoft.com/en-us/windows/desktop/debug/debug-help-library), only available for Windows:

- [About DbgHelp](https://docs.microsoft.com/en-us/windows/desktop/debug/about-dbghelp)
- ["Symbol Files"](https://docs.microsoft.com/en-us/windows/desktop/debug/symbol-files)

To deploy this API on Linux, you could use Wine. [Wine support for `dbghelp.dll`](https://source.winehq.org/WineAPI/dbghelp.html) is positive.

_Authors: qaisjp_