# Building the patches

You need a JDK, the Android SDK and a GitHub account. The Morphe build tools are on GitHub Packages, which requires a token even for public packages.

1. Download the source `.tar.gz` of the patch from the [releases page](https://github.com/GalaxyXYZ888/morphe-patches/releases) and extract it.
2. On GitHub, create a [classic personal access token](https://github.com/settings/tokens) with only the `read:packages` scope. Fine-grained tokens don't work for this.
3. Add the token to `~/.gradle/gradle.properties`:

   ```properties
   gpr.user=your-github-username
   gpr.key=your-token
   ```

4. Create a `local.properties` file in the extracted folder with the path to your Android SDK:

   ```properties
   sdk.dir=/path/to/Android/Sdk
   ```

5. Build it:

   ```sh
   ./gradlew buildAndroid
   ```

The bundle is saved as `patches/build/libs/patches-<version>.mpp`.

To test the rule matching of the keyword patch without building anything, run `tools/run-checks.sh`. It only needs the JDK.
