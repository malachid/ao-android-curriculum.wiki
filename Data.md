### Goal
Learn how to load, save and convert data.

### Table of Contents
* [buildConfigField and BuildConfig.java](#buildConfigField-and-BuildConfig.java)
  * [int](#int)
  * [boolean](#boolean)
  * [String escaping](#String-escaping)
  * [rootProject.ext escaping](#rootProject.ext-escaping)
  * [project.hasProperty](#project.hasProperty)
* [SharedPreferences](#SharedPreferences)
  * [commit vs apply](#commit-vs-apply)
* [Gson](#Gson)
  * [Creating a Model](#Creating-a-Model)
  * [Serializing](#Serializing)
  * [Deserializing](#Deserializing)
* Room? 

Data is a necessary part of any application.  We will show you a few ways you can store and retrieve data on Android.

# buildConfigField and BuildConfig.java

In your IDE menu bar, click on `Navigate` and notice the shortcut for `Class...`.  For me it is currently `Ctrl+N`.  It will be different for various platforms, and can also be changed by you in your `File | Settings | Keymap`.  While you can use the menu to open this dialog, you will use it a lot.

Open that dialog now.

Search for `BuildConfig` and open the found class.

```java
/**
 * Automatically generated file. DO NOT MODIFY
 */
package com.aboutobjects.curriculum.readinglist;

public final class BuildConfig {
  public static final boolean DEBUG = Boolean.parseBoolean("true");
  public static final String APPLICATION_ID = "com.aboutobjects.curriculum.readinglist";
  public static final String BUILD_TYPE = "debug";
  public static final String FLAVOR = "";
  public static final int VERSION_CODE = 1;
  public static final String VERSION_NAME = "1.0";
}
```

> You will note that even though we selected a Kotlin project, this file was still created as a Java class.  

This class has some constants for things like your application package, version and whether it is the debug build.

You will also notice that it tells you not to modify it.  So how do you add new values to it?

Open your module-level `build.gradle`.

## int

First, let's look at how to store a number.  Inside the `android`/`defaultConfig` closure, add this line:
```gradle
buildConfigField "int", "SAMPLE_NUMBER", '123'
```
