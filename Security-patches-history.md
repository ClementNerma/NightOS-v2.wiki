Here are the patched security issues.

[Patch #1 7b96bf8](https://github.com/ClementNerma/NightOS/commit/7b96bf8b9e7c4a4b6079f1e1f394e35f8f979c3c) : Shared libraries were running with the `eval` function inside the `Night` class, the issue was permitting them accessing the entire main frame's scope, including Node.js modules.

[Patch #2 1eafab9](https://github.com/ClementNerma/NightOS/commit/1eafab97d998a41afa0a4b4523cdf987954e462f) : Document parser was allowing 'webview' and 'object' elements.
*Note : Document parser is no longer used*

[Patch #3 fb8f7e4](https://github.com/ClementNerma/NightOS/commit/fb8f7e455563188ce70b3421819f94dda12e8417) : Shared libraries were runned into the `Night` class' scope, which was allowing them to access the entire main frame's scope, including Node.js modules.

[Path #4 425dc7f](https://github.com/ClementNerma/NightOS/commit/425dc7fb54e126796343fbbcb8a84fd26b9d04eb) : Shared libraries were read anywhere on the disk. A new entry on the registry would allow applications to read any file on the disk, including NightOS system files (like passwords).