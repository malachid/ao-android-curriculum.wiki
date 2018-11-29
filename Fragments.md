### Goal
Convert our Activity-based UI to a Fragment-based UI.

### Table of Contents
* [Creating the Layouts](#Creating-the-Layouts)
* [Creating the Fragments](#Creating-the-Fragments)
* [Our v2 Activity](#Our-v2-Activity)
  * [v2 Layout](#v2-Layout)
  * [BookListV2Activity](#BookListV2Activity)
  * [AndroidManifest](#AndroidManifest)
* [supportFragmentManager](#supportFragmentManager)
* [Business Logic Decisions](#Business-Logic-Decisions)
  * [BookListService](#BookListService)
* [Completing the Fragments](#Completing-the-Fragments)

In the next chapter, we are going to take a look at animation.

Before we can animate the transition, we need to switch from an Activity-based application to a Fragment-based application.

Currently, we have our `BookListActivity` and our `EditBookActivity`.  Each of these are standalone, only one being active at a time.

The Fragment design allows us to have one or more active at the same time.  We end up with one Activity that owns whichever Fragments are currently active.

Why does this matter?  Well, in our case specifically, we are going to ask the Fragment Manager to show the animation when switching between two fragments.

Normally, you would refactor the activity to become a fragment; but in this case, we will make new classes to make it obvious what the differences are.

# Creating the Layouts

Our layouts are exactly the same in both Activity-based and Fragment-based.  In a production app, you would just rename the file.  In our case, we will keep both around around so it's clear what the difference is between the two approaches.

#### fragment_edit_book.xml

Right-click on your `res/layout/activity_edit_book.xml` and choose `Copy`.

Right-click on your `res/layout` folder and choose `Paste`.

[![Copy Fragment](https://github.com/malachid/ao-android-curriculum/wiki/images/fragment1.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/fragment1.png)

Enter `fragment_edit_book.xml` and click `OK`.

#### fragment_book_list.xml

Copy `activity_book_list.xml` to `fragment_book_list.xml`

Deploy your application to regenerate binding files.

# Creating the Fragments

Just like before, we are going to create new classes to represent these layouts.

#### EditBookFragment

Now, it might be tempted to use the `New | Fragment | Fragment (Blank)` option here, but it adds a lot of unnecessary cruft that you don't need.  Let's do it by hand instead.

Just like you've done before, create a new Kotlin class in your `ui` package called `EditBookFragment`. It will extend `Fragment`.

```kotlin
package com.aboutobjects.curriculum.readinglist.ui

import androidx.fragment.app.Fragment

class EditBookFragment: Fragment() {
}
```
For now, override the `onCreateView` method to reference our new layout.
```kotlin
package com.aboutobjects.curriculum.readinglist.ui

import android.os.Bundle
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import androidx.databinding.DataBindingUtil
import androidx.fragment.app.Fragment
import com.aboutobjects.curriculum.readinglist.R
import com.aboutobjects.curriculum.readinglist.databinding.FragmentEditBookBinding

class EditBookFragment: Fragment() {

    private lateinit var binding: FragmentEditBookBinding

    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View? {
        binding = DataBindingUtil.inflate(inflater, R.layout.fragment_edit_book, container,false)
        return binding.root
    }
}
```

#### BookListFragment

Create a `BookListFragment` and do the same for `R.layout.fragment_book_list`.
```kotlin
package com.aboutobjects.curriculum.readinglist.ui

import android.os.Bundle
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import androidx.databinding.DataBindingUtil
import androidx.fragment.app.Fragment
import com.aboutobjects.curriculum.readinglist.R
import com.aboutobjects.curriculum.readinglist.databinding.FragmentBookListBinding

class BookListFragment: Fragment() {

    private lateinit var binding: FragmentBookListBinding

    override fun onCreateView(inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?): View? {
        binding = DataBindingUtil.inflate(inflater, R.layout.fragment_book_list, container, false)
        return binding.root
    }
}
```

# Our v2 Activity

While we are talking about changing from an Activity-based layout to a Fragment-based layout; we actually still need at least one Activity to launch our application.

## v2 Layout

#### activity_book_list_v2.xml

Create a new layout, `activity_book_list_v2.xml` with a `layout` root element.

This one will be much simpler than our previous ones. It's just going to contain a single container.
```xml
<?xml version="1.0" encoding="utf-8"?>
<layout xmlns:android="http://schemas.android.com/apk/res/android">
    <data>

    </data>
    <FrameLayout
        android:id="@+id/container"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />
</layout>
```

Deploy your application to regenerate the binding files.

## BookListV2Activity

#### BookListV2Activity

And for the class to represent that layout, create a new `BookListV2Activity` in your `readinglist` package.

We will once again extend `AppCompatActivity`, which in turn extends `FragmentActivity`.
```kotlin
package com.aboutobjects.curriculum.readinglist

import androidx.appcompat.app.AppCompatActivity

class BookListV2Activity: AppCompatActivity() {
}
```
Use the Quick Fix to add the activity to the manifest.

## AndroidManifest

#### AndroidManifest.xml

Open your `AndroidManifest.xml` and copy the `intent-filter` from `.BookListActivity` to `.BookListV2Activity`. 

```xml
        <activity
            android:name=".BookListV2Activity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN"/>
                <category android:name="android.intent.category.LAUNCHER"/>
            </intent-filter>
        </activity>
```
Highlight the entire `intent-filter` block of code for the original `BookListActivity`.  Use `Ctrl+/` (or `Command+/` on a Mac) to comment out that block of code.

You can deploy your application now, but it won't do much.  The old application code is still here, but it is no longer being launched.

> If you choose to keep both, you can add an `android:label` to the `activity` element to give them each different names in the phones' application drawer.

> If you wanted to keep both active by default, you _could_ change your configuration under `Run | Edit Configurations` to specify which one should start up.  

# supportFragmentManager

To switch between fragments, we use the `supportFragmentManager`.

#### build.gradle

In your module-level `build.gradle` add another KTX dependency.
```gradle
implementation 'androidx.fragment:fragment-ktx:1.0.0'
```

This dependency gives us extensions for managing fragment transactions more cleanly.

Sync your application.

#### Back in BookListV2Activity

Override the `onCreate(savedInstanceState: Bundle?)` method.  There are a lot of `onCreate` methods, so make sure you grab the correct one.

```kotlin
package com.aboutobjects.curriculum.readinglist

import android.os.Bundle
import android.util.Log
import androidx.databinding.DataBindingUtil
import androidx.appcompat.app.AppCompatActivity
import com.aboutobjects.curriculum.readinglist.databinding.ActivityBookListV2Binding
import com.aboutobjects.curriculum.readinglist.ui.BookListFragment

class BookListV2Activity: AppCompatActivity() {
    private lateinit var binding: ActivityBookListV2Binding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = DataBindingUtil.setContentView(this, R.layout.activity_book_list_v2)

        savedInstanceState?.let {
            Log.d(ReadingListApp.TAG, "UI already loaded")
        } ?: let {
            supportFragmentManager
                .beginTransaction()
                .add(R.id.container, BookListFragment())
                .commitAllowingStateLoss()
        }
    }
}
```
This is similar to what we did before.  We are now adding a check for the `savedInstanceState`. Most of the time, developers do not put that initial block in - but we will include it to help us better understand what is happening.

In the case where the `savedInstanceState` is `null`, we then request that the `supportFragmentManager` (based on the KTX component we just added) add a new instance of our `BookListFragment` to the `@+id/container` in our `activity_book_list_v2.xml`.

Deploy your application.

What do you see?


# Business Logic Decisions
## BookListService
# Completing the Fragments
