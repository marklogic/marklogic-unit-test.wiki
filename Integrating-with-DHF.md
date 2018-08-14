To use ml-unit-test within a [Data Hub Framework (DHF) project](https://marklogic.github.io/marklogic-data-hub/), add the following to your build.gradle file:

    repositories {
      jcenter() // Add this if it doesn't already exist in your build.gradle file
    }
    
    dependencies {
      mlRestApi "com.marklogic:ml-unit-test-modules:0.11.1" // Set this to whatever version you want to use
    }
    
    task copyUnitTestModules(type: Copy) {
      from "build/mlRestApi/ml-unit-test-modules/ml-modules/root"
      into "plugins"
    }
    
    mlDeployApp.dependsOn copyUnitTestModules
    mlLoadModules.dependsOn copyUnitTestModules
    copyUnitTestModules.mustRunAfter mlPrepareRestApiDependencies

When you run "gradle mlDeploy" or "gradle mlLoadModules", the ml-unit-test modules will be copied to "./plugins/test" before modules are loaded, thus ensuring they're included when modules are loaded. You'll most likely want to ensure this directory is ignored by your version control system so that you continue to treat ml-unit-test as a thirdparty dependency. 
