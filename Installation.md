### Installation

Ensure the settings.xml file in your local .m2 folder points to the GitHub Package, and that your github personal access toekn information is filled out (replace USER with your username and TOKEN with your personal access token): 

```
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
						http://maven.apache.org/xsd/settings-1.0.0.xsd">

	<activeProfiles>
		<activeProfile>github</activeProfile>
	</activeProfiles>

	<profiles>
		<profile>
		<id>github</id>
		<repositories>
			<repository>
				<id>central</id>
				<url>https://repo1.maven.org/maven2</url>
				<!-- <releases><enabled>true</enabled></releases>
				<snapshots><enabled>true</enabled></snapshots> -->
			</repository>
			<repository>
				<id>github</id>
				<name>RMS Core</name>
				<url>https://maven.pkg.github.com/revature-rms/rms-core</url>
			</repository>
		</repositories>
		</profile>
	</profiles>

	<servers>
		<server>
		<id>github</id>
		<username>USER</username>
		<password>TOKEN</password>
		</server>
	</servers>
</settings>
```

Add the dependency to your pom.xml file:

```
<dependency>
    <groupId>com.revature</groupId>
    <artifactId>rms-core</artifactId>
    <version>LATEST</version>
</dependency>
```

Then run from the root dir of the project:

```
mvn install
```
