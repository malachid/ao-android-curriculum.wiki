### Goal
Add some common UI elements and learn about databinding.

### Table of Contents
* [Enable Databinding](#Enable-Databinding)
* [Layout Changes](#Layout-Changes)
  * [findViewById](#findViewById)
* [RecyclerView](#RecyclerView)
  * [Adapters](#Adapters)
  * [Adding Models](#Adding-Models)
* [EditText](#EditText)
* [Buttons](#Buttons)

Up until now, our application has still resembled a Hello World app.  Throughout this chapter, you will transform it into our Reading List application.

# Enable Databinding

Open your module-level `build.gradle` and add a new `dataBinding` closure inside the `android` closure. Remember that it is case sensitive.

```gradle
android {
    dataBinding {
        enabled = true
    }
}
```
Sync your application.

# Layout Changes

The most obvious change you will see initially is around the layout files.  Let's take our existing layout and do a minimal conversion for it.

Open your `activity_book_list.xml`.

Currently, it looks like this:
```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
        xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:tools="http://schemas.android.com/tools"
        xmlns:app="http://schemas.android.com/apk/res-auto"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:background="@android:color/black"
        tools:context=".BookListActivity">
...your text and image views...
</androidx.constraintlayout.widget.ConstraintLayout>
```
We are going to make a new top-level element, and this ConstraintLayout will become a child of it (remember, only one top-level element can be present).

The databound format looks like:
```xml
<?xml version="1.0" encoding="utf-8"?>
<layout xmlns-from-original-layout-here>
    <data>
        
    </data>
    <your original layout here... />
</layout>
```
When we make the layout a child, and move the xmlns from the ConstraintLayout to the new layout element, the end result looks like this:
```xml
<?xml version="1.0" encoding="utf-8"?>
<layout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    xmlns:app="http://schemas.android.com/apk/res-auto">

    <data>

    </data>

    <androidx.constraintlayout.widget.ConstraintLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:background="@android:color/black"
        tools:context=".BookListActivity">
...your text and image views...
    </androidx.constraintlayout.widget.ConstraintLayout>
</layout>
```
Make sure `app` is selected and redeploy your application. Let's make sure we haven't broken anything yet.

## findViewById

So what can it do for us?

Remember our conversation about `findViewById`?  The way that function works is by iterating over all your views until it finds the one with the correct identifier.  When your application calls that function over and over and over again, you introduce a lot of lag.

We can improve the speed and readability at the same time using databinding.

When we modified that layout, we instructed the build to auto-generate a new class, `ActivityBookListBinding` (based on `activity_book_list.xml`).  This auto-generated class acts as a view holder for any variables defined in the layout and keeps a list of all the ids we specified.

Let's see how we can use it.

Open your `BookListActivity`.  First we are going to add a new variable
```kotlin
private lateinit var binding: ActivityBookListBinding
```

This tells the system that we _will_ give it a value later.  It's not set yet, but we can not set it to null.

Then, in our `onCreate`, replace this line
```kotlin
setContentView(R.layout.activity_book_list)
```
with
```kotlin
binding = DataBindingUtil.setContentView(this, R.layout.activity_book_list)
```
While we didn't really _have_ to save that binding for later, it can come in really handy.

Now, our first findViewById looks like this:
```kotlin
findViewById<TextView>(R.id.hello_text).text = getBooksLoadedMessage(it.books.size)
```
We are going to replace that line with
```kotlin
binding.helloText.text = getBooksLoadedMessage(it.books.size)
```
Notice that it replaced the underscores with camel cases.

Let's do the next one.
Replace
```kotlin
findViewById<TextView>(R.id.login_text).text = resources.getString(R.string.last_login, displayFormat.format(time))
```
with
```kotlin
binding.loginText.text = resources.getString(R.string.last_login, displayFormat.format(time))
```

If you ever catch yourself writing `findViewById`, stop and ask yourself if it could be databound instead.

# RecyclerView

It's time to try to do something more useful with our application.

A RecyclerView is like a list, but when rows are off-screen, it removes them from memory.  As such, they suffer less from large amounts of data than a normal list would.

There are multiple parts to setting up a RecyclerView.  While it is one of the more complicated UI elements, it is also one of the most used.

## Adapters
## Adding Models
# EditText
# Buttons