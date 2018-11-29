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
# Creating the Fragments
# Our v2 Activity
## v2 Layout
## BookListV2Activity
## AndroidManifest
# supportFragmentManager
## BookListService
# Completing the Fragments
