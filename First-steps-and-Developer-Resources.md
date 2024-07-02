0. Be or get familiar with:
  - [OSGi and Felix](https://en.wikipedia.org/wiki/Apache_Felix)
  - [Swing](https://en.wikipedia.org/wiki/Swing_(Java))
  - [Gradle](https://en.wikipedia.org/wiki/Gradle)

1. Clone muCommander repository

```
git clone https://github.com/mucommander/mucommander.git
git submodule update --init --remote --recursive
```

2. Run muCommander

```
./gradlew run
```

3. Import the project to your favorite IDE
  - Intellij IDEA: https://www.jetbrains.com/idea/download/
  - Eclipse (good for designing Swing UI): https://www.eclipse.org/downloads/packages/

4. Working on forked repo for PR
  - sync your fork with main (upstream) repo:
```
git pull --rebase upstream master
```
  - if `jre` submodule was changed in main (upstream) repo, run:
```
git submodule update --recursive --remote
```
