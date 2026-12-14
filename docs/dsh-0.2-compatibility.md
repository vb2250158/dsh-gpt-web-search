# DSH host compatibility

The DSH 0.3.0-rc.2 Windows source-Web target uses Core `c2cdf419bb3a33e21dccc0879a1072cc2f5e9ac1`, Node 24.22.3 and pnpm 11.28.5. The existing DSH 0.2 peer range is retained.

The host supplies `dsh-home-paths` for the subscription store and `schemastery` for plugin configuration. Development dependencies pin the RC.2 versions for reproducible tests. The plugin registers its provider with the Web service.

Install the fixed commit reachable from the repository main branch through dsh plugin. The shared environment stores full commit ids; local source paths are not portable plugin pins.

The maintenance lockfile disables implicit peer installation and uses the current Cordis and schemastery versions. Git packages build without depending on the source checkout node_modules.
