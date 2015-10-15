## To build the client library (for re-distribution)

 * Run `mvn clean package`

## To build and upload a new version of the client library and supporting artifacts to the Central Repository
 If you are authorized to upload artifacts to the repository:
 * Add the following entries to your `settings.xml` file, replacing the `YOUR__...` placeholders with your information: 
````
   <servers>
    <server>
      <id>ossrh</id>
      <username>YOUR_OSSRH_USERNAME</username>
      <password>YOUR_OSSRH_PASSWORD</password>
    </server>
  </servers>
  <profiles>
    <profile>
      <id>ossrh</id>
      <activation>
        <activeByDefault>true</activeByDefault>
      </activation>
      <properties>
        <gpg.executable>gpg2</gpg.executable>
        <gpg.passphrase>YOUR_GPG_PASSPHRASE</gpg.passphrase>
      </properties>
    </profile>
  </profiles>
````
 * Run `mvn clean deploy` to build the artifacts and upload them to the staging area on https://oss.sonatype.org/.
 * Log in to https://oss.sonatype.org/.
 * Click on **Staging Repositories**.
 * Locate the **com.ibm.bluemix.deploymenttracker** repository.
 * Check the box and click **Release**.
 * The artifacts should now be available for download from http://search.maven.org/.
