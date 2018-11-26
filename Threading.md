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

An ANR (or Application Not Responding) happens when the delay is so great that your application does not respond to a request in a timely fashion (generally about 5 seconds).

Let's introduce an arbitrary delay so that you can see how this happens.

We'll add the code change inside `saveJson` to mimic a long write operation.

Inside the `try` block, we will introduce a 20-second delay (it's taking a VERY long time to write!).

```kotlin

    private fun saveJson(readingList: ReadingList) {
        try{
            val writer = FileWriter(File(filesDir, JSON_FILE))
            app.gson.toJson(readingList, writer)
            writer.flush()
            writer.close()

            TimeUnit.SECONDS.sleep(20L)
        }catch(e: Exception){
            Log.d(ReadingListApp.TAG, "Failed to save Json to files/$JSON_FILE",e)
        }
    }
```

> Note that this delay is _inside_ a try/catch block.

Deploy your application.  You will see that you will see a mostly-blank screen for a long time, then it will eventually load.

Why didn't it crash?

Remember that the ANR is caused by failure to respond in time.  We need an additional event to be requested.

Redeploy your application, but this time click the back button while the screen is mostly blank.  You will notice that the button stays highlighted before eventually the application throws up the ANR message.

[![ANR](https://github.com/malachid/ao-android-curriculum/wiki/images/anr1.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/anr1.png)

At this stage, it is up to the user whether to wait or close your application.  Some users will wait, in which case your application will continue.  Unfortunately, since applications that have this kind of problem tend to have it repeatedly, I think most people will just click close and some will even give you a negative review.

If they do close the application, Google will report the crash in your dashboard and it is up to you to figure out why it is happening.

Go ahead and remove the new line of code.

# Background Thread

Since the "main" thread is our foreground UI thread, you can think of all other threads as background threads.  They are useful if you want to do some long running process without causing an ANR or slowing down the UI.

So why wouldn't we just put everything in a background thread?

## Updating from the wrong thread

## Handler

# AsyncTask

# RxJava
