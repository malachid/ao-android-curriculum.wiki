### Goal
Do some processing on the background thread then update the UI thread.

### Table of Contents
* [Main Thread](#Main-Thread)
  * [ANR](#ANR)
* [Background Thread](#Background-Thread)
  * [Updating from the wrong thread](#Updating-from-the-wrong-thread)
  * [Handler](#Handler)
* [AsyncTask](#AsyncTask)
* [RxJava](#RxJava)

# Main Thread

You might recall that our `onActivityResult` [is being called on the main (UI) thread](https://github.com/malachid/ao-android-curriculum/wiki/Debugging#frames).

Let's discuss for a moment what that means.

Each thread in the system is given a name.

## ANR

# Background Thread

## Updating from the wrong thread

## Handler

# AsyncTask

# RxJava
