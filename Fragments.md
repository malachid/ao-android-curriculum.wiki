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
## v2 Layout
## BookListV2Activity
## AndroidManifest
# supportFragmentManager
## BookListService
# Completing the Fragments
