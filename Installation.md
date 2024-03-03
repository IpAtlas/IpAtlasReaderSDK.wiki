To install the IpAtlasReaderSDK, follow these steps:
1. Add the GitHub Maven repository to your build.gradle file:
```
repositories {
    maven {
        url = uri("https://maven.pkg.github.com/IpAtlas/IpAtlasReaderSDK")
        credentials {
            username = 'your-github-username'
            password = 'your-github-token'
        }
    }
}
```
Replace your-github-username and your-github-token with your GitHub username and personal access token.

2. Add the IpAtlasReaderSDK dependency to your build.gradle file:
```
dependencies {
    implementation("net.ipatlas:ipatlasreadersdk:<version>")
}
```
Replace [version](https://github.com/IpAtlas/IpAtlasReaderSDK/packages/2085710) of the IpAtlasReaderSDK you want to use.

3. Run the following command in your terminal to download and install the IpAtlasReaderSDK:
```
./gradlew build
```
4. Now, you can import and use the IpAtlasReaderSDK in your Java or Kotlin files
```
import com.github.username.IpAtlasReaderSDK;
```
For more details on how to use the SDK Reader, see the example [project](https://github.com/IpAtlas/IpAtlasReaderSDK/tree/main/SdkConsumerExample/src/main/java/org/example) and the Wiki page for more details.
