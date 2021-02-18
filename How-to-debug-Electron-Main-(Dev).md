## Problem Statement.  Electron Apps run some code in a main process that cannot be debugged through browser development tools.  The following instructions specify how to use Visual Studio Code to debug code running in the main process.

## Steps
* In the root folder of your repo -- create a folder named .vscode
* Add a file entitled launch.json
* Save the following contents to launch.json
	
`{
	"version": "0.2.0",
	"configurations":[{
		"name": "Debug Main Process",
		"type": "node",
		"request": "launch",
		"cwd": "${workspaceFolder}",
		"runtimeExecutable": "${workspaceFolder}/node_modules/.bin/electron",
		"windows": {
			"runtimeExecutable": "${workspaceFolder}/node_modules/.bin/electron.cmd"
		},
	"args" : ["."],
	"outputCapture": "std"
	}]
}`	
* Click the Visual Studio Code 'Run' arrow button (Ctrl+Shift+D)
* Click Node.js in the drop down 
* Select your script from drop down (e.g.  Run Script: electron)
* Place a breakpoint on the desired Javascript file (located on 'host' in IoT Explorer)
* Click the green run arrow.










https://www.electronjs.org/docs/tutorial/debugging-vscode




