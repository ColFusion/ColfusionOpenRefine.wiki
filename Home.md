# How to run open refine project from terminal with maven:

The very first time or later any time to install local jars in to local maven repo run:
    ```mvn initialize```

Then to create executable jar run:
    ```mvn clean package```

Then to run the project run:
   ```java -jar server/target/openrefine-server-2.7.0-SNAPSHOT.jar```


# How to run open refine project from Eclipse:

To run refine from eclipse a system property must be specified with the location of the webapp. To do that, go to run or debug run configuration and on the Arguments tab in the VM arguments enter

-Drefine.webapp=${workspace_loc:/openrefine-core/webapp}