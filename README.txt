Spear and Mace - Fabric 1.21.11 (singleplayer only)

GET THE JAR WITHOUT INSTALLING ANYTHING (GitHub)
1. Unzip this file on your computer.
2. Make a free account on github.com and create a new repository.
3. Upload everything inside the "spearmace" folder (Add file > Upload files).
   The .github folder is hidden on some computers. If it did not upload, use
   Add file > Create new file, name it .github/workflows/build.yml and paste
   in the contents of that file.
4. Open the Actions tab, wait for "Build jar" to get a green tick (run it with
   "Run workflow" if it has not started).
5. Click the run, download "spearmace-jar" and unzip it.

OR BUILD ON YOUR PC
Install Java 21 and Gradle 9.2.1, open a terminal in this folder, run: gradle build
The jar is in build/libs.

INSTALL
Put these two files in .minecraft/mods:
  - spearmace-1.0.0.jar (not a -sources jar)
  - Fabric API for 1.21.11
You also need Fabric Loader 0.18.1 or newer.

USE
Left Shift  open the menu (change it under Keybinds)
V           pearl catch (pearl and wind charge in hotbar)
Lunge swap  attack while holding a sword or axe, Lunge spear in hotbar
Auto mace   aim at a mob while falling, mace in hotbar
