# Claude Client

Fabric client mod for Minecraft 1.21.1 (Java 21). Work in progress: foundation only, GUI/modules/HUD still to come.

## Getting the JAR from GitHub
1. Push this folder to a GitHub repository (branch `main`).
2. Open the repo's **Actions** tab. The "Build Claude Client" workflow runs on every push.
3. Open the finished run and download the **claude-client-jar** artifact (a zip containing the `.jar`).
4. For a permanent download link, tag a release:

       git tag v0.1.0
       git push origin v0.1.0

   The JAR is attached automatically under the repo's **Releases** page.

## Installing
Put the JAR (not the `-sources` one) in `.minecraft/mods` together with Fabric Loader 0.16.x and Fabric API for 1.21.1.

## Building locally
Install Gradle 8.10+ and JDK 21, then:

    gradle build

The JAR appears in `build/libs/`.
