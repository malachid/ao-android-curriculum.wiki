### Goal
Explore some basic animations.

### Table of Contents
* [Card Flips](#Card-Flips)
* [Cross Fades](#Cross-Fades)
* [Animating between layouts](#Animating-between-layouts)

Let's explore some animations.

# Card Flips

With a card flip animation, we can make it look like your reading list and edit book form are two sides of a card (like from a deck of cards).

## Fragments vs Activities

Before we can animate the transition, we need to switch from an Activity-based application to a Fragment-based application.

Currently, we have our `BookListActivity` and our `EditBookActivity`.  Each of these are standalone, only one being active at a time.

The Fragment design allows us to have one or more active at the same time.  We end up with one Activity that owns whichever Fragments are currently active.

Why does this matter?  Well, in our case specifically, we are going to ask the Fragment Manager to show the animation when switching between two fragments.

Normally, you would refactor the activity to become a fragment; but in this case, we will make new classes to make it obvious what the differences are.

#### fragment_edit_book.xml

Right-click on your `res/layout/activity_edit_book.xml` and choose `Copy`.

Right-click on your `res/layout` folder and choose `Paste`.

[![Copy Fragment](https://github.com/malachid/ao-android-curriculum/wiki/images/fragment1.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/fragment1.png)

Enter `fragment_edit_book.xml` and click `OK`.

#### fragment_book_list.xml

Copy `activity_book_list.xml` to `fragment_book_list.xml`

Deploy your application to regenerate binding files.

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

#### BookListV2Activity

Create a new `BookListV2Activity` in your `readinglist` package.

This time, instead of extending `AppCompatActivity`, we will extend `FragmentActivity`.
```kotlin
package com.aboutobjects.curriculum.readinglist

import androidx.fragment.app.FragmentActivity

class BookListV2Activity: FragmentActivity() {
}
```
Use the Quick Fix to add the activity to the manifest.

#### AndroidManifest.xml

Open your `AndroidManifest.xml` and copy the `intent-filter` from `.BookListActivity` to `.BookListV2Activity`.  Let's also add a custom label to it.

```xml
        <activity
            android:name=".BookListV2Activity"
            android:label="ReadingList v2">
            <intent-filter>
                <action android:name="android.intent.action.MAIN"/>
                <category android:name="android.intent.category.LAUNCHER"/>
            </intent-filter>
        </activity>
```

#### build.gradle

In your module-level `build.gradle` add another KTX dependency.
```gradle
implementation 'androidx.fragment:fragment-ktx:1.0.0'
```

This dependency gives us extensions for managing fragment transactions more cleanly.

Sync your application.

#### back in BookListV2Activity

Override the `onCreate(savedInstanceState: Bundle?)` method.  There are a lot of `onCreate` methods, so make sure you grab the correct one.

```kotlin
package com.aboutobjects.curriculum.readinglist

import android.os.Bundle
import android.util.Log
import androidx.databinding.DataBindingUtil
import androidx.fragment.app.FragmentActivity
import com.aboutobjects.curriculum.readinglist.databinding.ActivityBookListV2Binding
import com.aboutobjects.curriculum.readinglist.ui.BookListFragment

class BookListV2Activity: FragmentActivity() {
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
Most of this should look pretty familiar to you by now.  What we are adding is the `supportFragmentManager` section, based on the KTX component we just added.  Here, we are telling it to add a new instance of our `BookListFragment` to the `@+id/container` in our `activity_book_list_v2.xml`.

Deploy your application.

What do you see?

Why do you think nothing has changed?

#### Back in the AndroidManifest.xml

Close the application and open your application drawer.  You'll notice there are currently two applications listed.  Currently, they live side-by-side, and either one can be run.  

Open the `AndroidManifest.xml` and highlight the entire `intent-filter` block of code for the original `BookListActivity`.  Use `Ctrl+/` (or `Command+/` on a Mac) to comment out that block of code.

Run your application.

Ok, now only that one is active by default.

> If you wanted to keep both active by default, you _could_ change your configuration under `Run | Edit Configurations` to specify which one should start up.

### Decisions

Before, where logic should exist was obvious.  Now, we have decisions to make.

While it is clear that editing should be done in the `EditBookFragment`, should we read the `ReadingList` in the `BookListV2Activity` or in the `BookListFragment`?

Surprisingly, it could be done either way and you will find that people will not always agree.  In fact, you might not agree with yourself a few months into the project.

There may actually be another option for us.  What if neither does?

#### BookListService

Right-click on your `readinglist` package and create a `New | Package` called `service`.

In it, create a new class called `BookListService`.

```kotlin
package com.aboutobjects.curriculum.readinglist.service

import com.aboutobjects.curriculum.readinglist.ReadingListApp

class BookListService(val app: ReadingListApp) {
}
```

> Note:  In a production application, it is recommended that you would use dependency injection using something like [Dagger](https://google.github.io/dagger/), but that is out of scope for this chapter.

Open your `ReadingListApp` and create a val for the new service.
```kotlin
    val bookListService: BookListService by lazy {
        BookListService(app = this)
    }
```

Now, we will copy a lot of the logic from the original `BookListActivity` into the new generic `BookListService`.


# Cross Fades
# Animating between layouts
