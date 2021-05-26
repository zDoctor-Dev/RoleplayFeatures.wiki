# Developer API
## API Usage

RoleplayFeatures has an API for developers who want to make public, or private, add-ons for the plugin.


To start, you need to import RoleplayFeatures into your plugin. 

Maven:
```XML
<repositories>
	<repository>
	    <id>jitpack.io</id>
	    <url>https://jitpack.io</url>
	</repository>
</repositories>

<dependencies>
	<dependency>
	    <groupId>com.github.zDoctor-Dev</groupId>
	    <artifactId>RoleplayFeatures</artifactId>
	    <version>1.0.0</version>
	</dependency>
</dependencies>
```

You can also use gradle if you prefer:
```Gradle
allprojects {
	repositories {
		...
		maven { url 'https://jitpack.io' }
	}
}
```
```Gradle
dependencies {
        implementation 'com.github.zDoctor-Dev:RoleplayFeatures:1.0.0'
}
```


To see available methods, go to the [methods page](https://github.com/zDoctor-Dev/RoleplayFeatures/wiki/API-methods).