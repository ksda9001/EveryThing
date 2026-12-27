# EveryThing — Java NTFS file search experiment

[简体中文](readme.md)

A Copilot-assisted Java filename-search prototype inspired by Everything. It uses JNA to access the Windows NTFS USN Journal, builds an index, and presents a Swing desktop search window.

## What should the first search look like?

After building and launching Swing on Windows, prepare two distinctively named files, for example demo-alpha.txt and demo-beta.txt, **only in an NTFS test environment you are authorized to index**. Wait for the intended volume enumeration to finish, then search for demo. The expected list contains files with the corresponding indexed names.

If no result appears, distinguish ongoing volume enumeration, a non-NTFS volume, unavailable USN Journal, and missing volume permission. Do not broaden permissions or access volumes you do not own. The prototype indexes filenames/paths rather than document contents. This walkthrough was not executed on Windows.

## Features

- Enumerates NTFS volumes and file records to build a filename and directory index.
- Attempts to read ongoing USN Journal changes and update the index incrementally.
- Searches indexed files from a Java Swing window.

## Requirements and build

- Windows, NTFS volumes, and permission to access the intended volumes.
- Java 8 or later (Java 8 compiler target in the POM), Maven.
- JNA Platform 5.14.0, resolved by Maven.

From the repository root:

```sh
mvn clean package
```

The Maven Assembly Plugin is expected to produce a JAR with dependencies. The existing manifest specifies Main, but the entry point is org.everything.Main. If direct JAR execution reports a missing main class, run it via the classpath:

```sh
java -cp target/EveryThing-1.0-SNAPSHOT-jar-with-dependencies.jar org.everything.Main
```

This documentation is based on source and build configuration inspection; neither a Windows build nor disk indexing was verified. USN Journal availability and access depend on the operating system and volume configuration. Only index data you are authorized to access.

## Layout

| File | Purpose |
| --- | --- |
| [Main.java](src/main/java/org/everything/Main.java) | Starts enumeration, journal updates, and the Swing UI |
| [NtfsUsnEnumerator.java](src/main/java/org/everything/NtfsUsnEnumerator.java) | File-record enumeration |
| [UsnTailer.java](src/main/java/org/everything/UsnTailer.java) | Journal change monitoring |
| [IndexStore.java](src/main/java/org/everything/IndexStore.java) | Index data |
| [SearchFrame.java](src/main/java/org/everything/SearchFrame.java) | Desktop search interface |
| [pom.xml](pom.xml) | Build and dependencies |

## Status and license

A learning prototype, not an official Everything product or complete replacement. No standalone license file is present.
