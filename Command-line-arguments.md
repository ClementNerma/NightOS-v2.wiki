Here are the command-line arguments you can use when you run NightOS with the `node start.js` command.

|    Argument    | Value  | Description
|----------------|--------|------------
| --debug        |   -    | Enables the debug mode
| --force-debug  |   -    | Enables the debug mode and keeps the developper's tools when the system crashes
| --main-frame   | *file* | Loads a custom main frame instead of 'index.html' (ref. 1)
| --force-crash  |   -    | Forces the system to crashes. It permits to manage the errors handler
| --language     | *lang* | Changes the system's default language (ref. 2)
| --load-script  | *file* | Loads a startup script, just before the UI's loading (so before the launcher)
| --allow-reload |   -    | By default, you can't reload NightOS. This argument allows you to
| --devtron      |   -    | Enables the [Devtron](http://electron.atom.io/devtron/) module if installed

Here is the syntax you have to use :

```bash
$ node start.js --force-debug --load-script=.dev/startup.js --language=fr-FR
```

*Ref. 1 :* The loaded frame will be launched as the renderer process and will be able to access the native
Node.js and Electron features, like 'require' or the 'electron' module. It will also be able to use
the NightOS Node.js launcher's (*/sys/launcher.js*) functions by using the [Electron's IPC](https://github.com/electron/electron/blob/master/docs/api/ipc-renderer.md#ipcrenderer) feature.

*Ref. 2 :* NightOS will try to read your translation by loading the */sys/data/translations/*lang*.ntp* file.
Check the *fr-FR.ntp* to see how it's made or check the documentation.
