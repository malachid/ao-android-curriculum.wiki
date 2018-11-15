### Goal
Learn how to load, save and convert data.

### Table of Contents
* [buildConfigField and BuildConfig.java](#buildConfigField-and-BuildConfig.java)
  * [int](#int)
  * [boolean](#boolean)
  * [String](#String)
  * [rootProject.ext](#rootProject.ext)
* [SharedPreferences](#SharedPreferences)
  * [Migrate to AndroidX](#Migrate-to-AndroidX)
  * [Add Android KTX](#Add-Android-KTX)
  * [Editing with KTX](#Editing-with-KTX)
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
This is specifying that we want an int named `SAMPLE_NUMBER` with a value of 123.

Once you make this change, the IDE will tell you that a sync is necessary.

[![AS Sync](https://github.com/malachid/ao-android-curriculum/wiki/images/as-sync.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/as-sync.png)

This is because you have changed the rules of the build and it needs to regenerate files.  The reason this wasn't necessary earlier is because you were only modifying resources and not the build script itself.

Click the `Sync Now` button.

> It is possible to automatically sync whenever a change is made.  Unfortunately, this has the side effect on constantly syncing and slowing you down while you are making a lot of changes to those files.

Once the sync has finished, go back to your `BuildConfig.java` and notice the new entries.

```java
  // Fields from default config.
  public static final int SAMPLE_NUMBER = 123;
```
> You might be wondering why the number has to be wrapped in single-quotes.  Try removing them and syncing.

### boolean

What about true/false instead of a number?

In the same way, add another entry to your `build.gradle`:
```gradle
buildConfigField "boolean", "SAMPLE_BOOLEAN", 'true'
```

Once you sync, the new value will show up in your `BuildConfig`.

> You might be asking why the value `'true'` instead of just `true`. Try it.

### String

That's all well and good, but you would like something a bit more complex right?  Maybe a string?  We've got you covered.

```gradle
buildConfigField "String", "SAMPLE_STRING", '"This is a string"'
```
Sync and verify.

> Now wait a sec, why the double-quotes inside the single-quotes?  Try with just double quotes and look at your BuildConfig results.

### rootProject.ext

Gradle has the ability to specify variables in the project-level `build.gradle`.  How would you then use them inside the module-level `build.gradle` buildConfigField?

In your project-level `build.gradle`, let's add a global variable.

After `buildscript` but before `allprojects` add a new closure at the same level as those two, like so:

```gradle
// Top-level build file where you can add configuration options common to all sub-projects/modules.

buildscript {
    ext.kotlin_version = '1.3.10'
    repositories {
        google()
        jcenter()
    }
    dependencies {
        classpath 'com.android.tools.build:gradle:3.2.1'
        classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:$kotlin_version"

        // NOTE: Do not place your application dependencies here; they belong
        // in the individual module build.gradle files
    }
}

project.ext {
    sampleVariable = "This is a sample variable"
}

allprojects {
    repositories {
        google()
        jcenter()
    }
}

task clean(type: Delete) {
    delete rootProject.buildDir
}
```

Now, we want to reference that `sampleVariable`.  Back in your module-level `build.gradle`, add another buildConfigField:

```gradle
buildConfigField "String", "SAMPLE_VARIABLE", "\"${rootProject.ext.sampleVariable}\""
```

> You might have noticed that the IDE wanted to sync when you modified the first file.  Since we do not have it set to auto-sync, we were able to edit both files before syncing.

Sync and look at your `BuildConfig`.

> You are most likely wondering why we used double-quotes on the outside instead of single-quotes and then escaped the inside one.  Try using `'"${rootProject.ext.sampleVariable}"'` instead and see what happens.
>
> The single-quotation marks prevent the variable from being processed, thus treating the `${` as a string literal instead of as instructions.

# SharedPreferences

Google recently introduced the Android KTX (Kotlin Extensions) to reduce some of the boilerplate code.  Let's use that for this example.

## Migrate to AndroidX

Google also recently started changing the package structure of their APIs.  In order to use KTX, we need to first migrate our application to the new API structure, AndroidX.  You can read more about the change [here](https://developer.android.com/jetpack/androidx/).

[![Refactor AndroidX 1](https://github.com/malachid/ao-android-curriculum/wiki/images/refactor-ax-1.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/refactor-ax-1.png)
First, in the toolbar go to `Refactor | Migrate to AndroidX`.  

[![Refactor AndroidX 2](https://github.com/malachid/ao-android-curriculum/wiki/images/refactor-ax-2.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/refactor-ax-2.png)
It will give you a warning.  Select `Migrate`

[![Refactor AndroidX 3](https://github.com/malachid/ao-android-curriculum/wiki/images/refactor-ax-3.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/refactor-ax-3.png)
It shows you what it will do. Choose `Do Refactor`.

## Add Android KTX

In the `dependencies` closure of your module-level `build.gradle`, add this
```gradle
implementation 'androidx.core:core-ktx:1.0.1'
```
You can find the latest version of the various KTX modules on the [Android Developer site](https://developer.android.com/kotlin/ktx#ktx).

Sync and re-deploy your project.

At this point, your application should look exactly the same -- but we have added some new functionality for us to use.

## Editing with KTX

SharedPreferences are often used to keep track of session or local data.  It might be used to keep track of the timestamp the user last posted a picture or a webservice token for API access.

Our application doesn't really have any functionality yet, so for now let's do something simple.

Open your `BookListActivity`.  I'll include some code here, then we can walk through it.

```kotlin
package com.aboutobjects.curriculum.readinglist

import android.content.Context
import android.content.SharedPreferences
import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity
import androidx.core.content.edit
import java.text.SimpleDateFormat
import java.util.*

class BookListActivity : AppCompatActivity() {

    companion object {
        // from https://docs.oracle.com/javase/7/docs/api/java/text/SimpleDateFormat.html
        const val timestampPattern = "yyyy-MM-dd'T'HH:mm:ss.SSSXXX"
        val KEY_TIMESTAMP = "${BookListActivity::class.java.name}::timestamp"
    }

    private val timestampFormat: SimpleDateFormat by lazy {
        // Don't set Locale.getDefault() in companion because user may change it at runtime
        SimpleDateFormat(timestampPattern, Locale.getDefault())
    }

    private fun timestamp(): String {
        return timestampFormat.format(Calendar.getInstance().time)
    }

    private val prefs: SharedPreferences by lazy {
        getSharedPreferences("samplePrefs", Context.MODE_PRIVATE)
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_book_list)
        prefs.edit {
            putString(KEY_TIMESTAMP, timestamp())
        }
    }
}
```

First we have our Kotlin `companion object`.  If you are unfamiliar with Kotlin, think of this as a block of static variables and functions in Java. 

First, we are defining a `timestampPattern` which comes directly from the Javadocs for SimpleDateFormat.  

Next, we specify a unique key to be stored in our SharedPreferences.  Often strings in Kotlin have variables embedded in them, as in this case. `${BookListActivity::class.java.name}` portion translates to the equivalent of `BookListActivity.class.getName()` in Java.

We then specify a `timestampFormat` value that is created the first time it is called (ie: `by lazy`).  If you put this in the `companion object`, the IDE will complain that `Locale.getDefault()` should not be called statically.

We have a function called `timestamp` that just uses the above format to convert the current time to a String and return it.

When we specify the `prefs` value, we are giving it the name of a file to use, and telling it what mode to use.  In this case, we are telling the system that it is a private file called `samplePrefs.xml`.

With all the boilerplate out of the way, we now use the Android KTX inside `onCreate` to just store (with the `putString`) when the user last launched this activity.

Save and run your application.

So far, nothing has changed on the UI.  We can still take a look at the file that was created.

On the bottom right corner of the editor, click on the tab that says `Device File Explorer`.

You are going to navigate to `data/data/com.aboutobjects.curriculum.readinglist/shared_prefs`.

[![Shared Prefs](https://github.com/malachid/ao-android-curriculum/wiki/images/shared-prefs.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/shared-prefs.png)

Right-click on `samplePrefs.xml` and choose `Open`.

It should look something like this:
```xml
<?xml version='1.0' encoding='utf-8' standalone='yes' ?>
<map>
    <string name="com.aboutobjects.curriculum.readinglist.BookListActivity::timestamp">2018-11-15T13:14:47.515-08:00</string>
</map>
```

