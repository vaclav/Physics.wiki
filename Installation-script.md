This section describe the steps taken by the installation gradle script.

## Runtime dependencies
_Physics_ java runtime depends on [Processing](https://processing.org/) and [ode4j](https://github.com/tzaeschke/ode4j). A gradle script to fetch the binaries and package them into one single file is located into `./dependencies/java_runtime/`.

The project is configured to load the `java-runtime-all.jar` file, which is located in the build folder generated when running `./gradlew packageJavaRuntime` in the repository root directory.

As for the javascript runtime, the bundle is committed with the sources, but you can optionally regenerate it with `npm` with the below script.
```sh
# In Physics root directory
cd ./solutions/jetbrains.mps.samples.Physics.javascript.runtime
npm install
npm run build
```

## Languages dependencies
_Physics_ is based on [iets3.opensource](https://github.com/IETS3/iets3.opensource), which would require [mbeddr](http://mbeddr.com/) and on [iets3.opensource.genjs](https://github.com/cdelabou/iets3.genjs), which generate javascript using [ecmascript4mps](https://github.com/mar9000/ecmascript4mps/tree/development).

Those dependencies are fetched into the `artifacts` directory with the gradle script using maven repositories : 
- [mbeddr repository](https://projects.itemis.de/nexus/content/repositories/mbeddr/): for _mbeddr_ and _iets3.opensource_
- your local maven repository : for _iets3.opensource.genjs_ after it is installed on your system

If _iets3.opensource.genjs_ is not found on your local (or configured remote) repository, the script will download it and build it from source.

Afterwards, those dependencies are made visible to MPS with the `generateLibrariesXml` gradle task. It creates a `libraries.xml` in the `.mps` folder which point to all required artifacts.