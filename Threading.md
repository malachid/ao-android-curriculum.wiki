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

You might recall that our `onActivityResult` [is being called on the main (UI) thread](Debugging#frames).

Let's discuss for a moment what that means.

Each thread in the system is given a name.  We saw [some of these](Debugging#threads) when we reviewed Debugging.

`main` is the name given to the primary thread responsible for the UI.  There is a queue running on it, and it just keeps executing everything in that queue in order.  When you ask for some activity to be opened, an image to be drawn, or touch the screen - each of these things add new events to that queue to be processed.  The more items in that queue, the slower and less responsive your application (and in fact the phone) _feels_, because it takes longer and longer to finally get to that draw call you requested or to respond to that touch event.  

## ANR

# Background Thread

## Updating from the wrong thread

## Handler

# AsyncTask

# RxJava
