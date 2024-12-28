## Version 1.8.5

This is a fairly important release to upgrade to if you're using an earlier version. There was a bug in the server's implementation of FPGetExtAttrib which caused copying files from the server on MacOS X (Tiger) to fail if they contained resource forks larger than ~32K.

## Version 1.8.3

* If a file with no file type or creator is encountered, the server will now look at the extension and set the correct file and creator so they look correct on the mac client and open as expected when clicked. Supported types currently are for extensions ".sit", ".hqx" and ".txt".
* Other minor bug fixes.