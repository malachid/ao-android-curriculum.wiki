### Goal
Add some common UI elements and learn about databinding.

### Table of Contents
* [Enable Databinding](#Enable-Databinding)
* [Layout Changes](#Layout-Changes)
  * [findViewById](#findViewById)
* [Adding Models](#Adding-Models)
  * [ObservableField](#ObservableField)
* [RecyclerView](#RecyclerView)
  * [Adapters](#Adapters)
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
# Adding Models
## ObservableField
# RecyclerView
## Adapters
# EditText
# Buttons