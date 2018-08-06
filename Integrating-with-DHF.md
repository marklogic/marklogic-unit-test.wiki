To use ml-unit-test within a [Data Hub Framework (DHF) project](https://marklogic.github.io/marklogic-data-hub/), add the following to your build.gradle file:

    dependencies {
      mlRestApi "com.marklogic:ml-unit-test-modules:0.11.1" // Set this to whatever version you want to use
    }
    task copyUnitTestModules(type: Copy) {
      from "build/mlRestApi/ml-unit-test-modules/ml-modules/root"
      into "plugins"
    }
    mlPostDeploy.dependsOn copyUnitTestModules

When you run "gradle mlDeploy", the ml-unit-test modules will be copied to "./plugins/test". You'll most likely want to ensure this directory is ignored by your version control system so that you continue to treat ml-unit-test as a thirdparty dependency. 

**Coming very soon** - instructions how to load ml-unit-test modules as part of a deployment. The above isn't quite what we want yet, it just copies the test modules over. 