### Goal
Learn about debugging and logging.

### Table of Contents
* [TODO](#TODO)
* [Logging](#Logging)
* [Debugger](#Debugger)
* [Profilers](#Profilers)

At the bottom of your IDE you will see some tabs that look like this
[![Debugging Tabs](https://github.com/malachid/ao-android-curriculum/wiki/images/debugging1.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/debugging1.png)

We're going to spend some time looking at a couple of these.

# TODO

Let's first click on the `TODO` tab.

[![TODO](https://github.com/malachid/ao-android-curriculum/wiki/images/debugging2.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/debugging2.png)

As we were coding, we left a couple of `// @TODO` comments in the code to remind us to come back and do something later.

This window allows us to quickly find all of them throughout the codebase.

> If you are using an issue tracker like JIRA, best practice is to include the ticket number at the beginning of the comment, like `// @TODO [MYAPP-1234] Remove this once server is ready`.  That will greatly simplify cross-correlation.

It's important to note that only the _first_ line of text will show up here, so on multi-line comments, make sure to make the first line count.  The latest version of IntelliJ just changed that within the last month, so it will likely roll out to Android Studio fairly soon.

If you double-click on one of those entries, it will take you directly to that line of code in the editor.  We'll be using that feature in the next section.

> One word of caution: The TODO are only useful if you actually look at them.  Adding hundreds of them might lead you to ignoring them.  Recommendation would be to add them (with issue tracking identifiers) with the goal of removing them as soon as feasible.  

# Logging

There are multiple logging libraries available (like Timber, log4j, etc).  We're going to focus on Androids' built-in logging facility.  Devs sometimes refer to this in the vernacular as `Log.d`, though that is just one of the methods.

Double-click on the `BookListActivity` TODOs.  Pick the `loadJsonFromAssets` one.

We're going to replace `// @TODO introduce logging` with a log statement.

There are [multiple log methods](https://developer.android.com/reference/android/util/Log) available.  For now, we will focus on "`d`ebug"-level logging. It takes the form of `Log.d(tag, message, throwable)`.

> Most of the documentation you find out there will encourage you to specify a tag based on the class name.  As such every class in your application has a different tag.  While that can be very helpful for you to differentiate different parts of your application, it is extremely annoying to any developer that is trying to filter out the noise.  They have to filter out every single tag that they don't want to listen to, but there is a character limit.
>
>Generally, it is recommended that your application not expose any logs in release builds - but if you have ever used logcat on your device, you will know that almost every application from every vendor spams you.
>
> As such, we will take a different approach. We will use a single tag for our entire application.  A single filter can be used to filter our logs, or everything but our logs.

Let's start by adding a new value to your `ReadingListApp`
```kotlin
companion object {
    const val TAG = "ReadingListApp"
}
```

Ok, back in our BookListActivity, we can construct our new log message.
```kotlin
private fun loadJsonFromAssets(): ReadingList? {
    return try{
        val reader = InputStreamReader(assets.open(JSON_FILE))
        app.gson.fromJson(reader, ReadingList::class.java)
    } catch (e: Exception) {
        Log.d(ReadingListApp.TAG, "Failed to load Json from assets/$JSON_FILE", e)
        null
    }
}
```
You will notice that the TODO no longer shows up on the bottom of the screen.

Let's go ahead and update the other two in this class as well.
```kotlin
Log.d(ReadingListApp.TAG, "Failed to load Json from files/$JSON_FILE", e)
```
and
```kotlin
Log.d(ReadingListApp.TAG, "Failed to save Json to files/$JSON_FILE", e)
```

While we are at it, let's add an "`i`nformational" log as well.  The format is basically the same as the debug log.  Add a log to your `onCreate`.

```kotlin
loadJson()?.let {
    Log.i(ReadingListApp.TAG, "${it.books.size} books loaded")
    viewAdapter.readingList = it
    saveJson(it)
}
```

To see these logs, click on the `Logcat` button on the bottom of the screen.

In the search bar, enter your TAG, ie `ReadingListApp`

Deploy your application.

You should see a log like this:
```
2018-11-22 11:34:32.202 10761-10761/com.aboutobjects.curriculum.readinglist I/ReadingListApp: 19 books loaded
```
This gives you your timestamp, process information, package name, log level ("`I`nfo" in this case), the tag (`ReadingListApp`) and your message (`19 books loaded`, because I have one that I added through our UI).

How would we validate the failure message?

We can temporarily force ourselves to mis-save it.

Update our save routine.
```kotlin
private fun saveJson(readingList: ReadingList) {
    try{
        val writer = FileWriter(File(filesDir, JSON_FILE))
        app.gson.toJson(readingList, writer)
        writer.append("XYZ") // @TODO temporary for testing - REMOVE
        writer.flush()
        writer.close()
    }catch(e: Exception){
        Log.d(app.TAG, "Failed to save Json to files/$JSON_FILE", e)
    }
}
```
This will output an additional invalid `XYZ` at the end of the json.

Right-click in the Logcat window and `Clear logcat`.  That will make it easier to differentiate new logs from old.

Deploy the application with Logcat visible.

The first pass through, everything will seem OK because we are saving not reading the failure.

If you wish to look at the results that were saved, you can see those in the Device File Explorer in the bottom right corner, as before.

Now that we have corrupted our saved data, Deploy the application again with Logcat visible.

```
2018-11-22 11:43:41.182 11275-11275/com.aboutobjects.curriculum.readinglist D/ReadingListApp: Failed to load Json from files/BooksAndAuthors.json
    com.google.gson.JsonSyntaxException: com.google.gson.stream.MalformedJsonException: Use JsonReader.setLenient(true) to accept malformed JSON at line 157 column 3 path $
        at com.google.gson.Gson.assertFullConsumption(Gson.java:903)
        at com.google.gson.Gson.fromJson(Gson.java:866)
        at com.aboutobjects.curriculum.readinglist.BookListActivity.loadJsonFromFiles(BookListActivity.kt:57)
        at com.aboutobjects.curriculum.readinglist.BookListActivity.loadJson(BookListActivity.kt:65)
        at com.aboutobjects.curriculum.readinglist.BookListActivity.onCreate(BookListActivity.kt:99)
        at android.app.Activity.performCreate(Activity.java:7136)
        at android.app.Activity.performCreate(Activity.java:7127)
        at android.app.Instrumentation.callActivityOnCreate(Instrumentation.java:1271)
        at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:2893)
        at android.app.ActivityThread.handleLaunchActivity(ActivityThread.java:3048)
        at android.app.servertransaction.LaunchActivityItem.execute(LaunchActivityItem.java:78)
        at android.app.servertransaction.TransactionExecutor.executeCallbacks(TransactionExecutor.java:108)
        at android.app.servertransaction.TransactionExecutor.execute(TransactionExecutor.java:68)
        at android.app.ActivityThread$H.handleMessage(ActivityThread.java:1808)
        at android.os.Handler.dispatchMessage(Handler.java:106)
        at android.os.Looper.loop(Looper.java:193)
        at android.app.ActivityThread.main(ActivityThread.java:6669)
        at java.lang.reflect.Method.invoke(Native Method)
        at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:493)
        at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:858)
     Caused by: com.google.gson.stream.MalformedJsonException: Use JsonReader.setLenient(true) to accept malformed JSON at line 157 column 3 path $
        at com.google.gson.stream.JsonReader.syntaxError(JsonReader.java:1568)
        at com.google.gson.stream.JsonReader.checkLenient(JsonReader.java:1409)
        at com.google.gson.stream.JsonReader.doPeek(JsonReader.java:542)
        at com.google.gson.stream.JsonReader.peek(JsonReader.java:425)
        at com.google.gson.Gson.assertFullConsumption(Gson.java:899)
        at com.google.gson.Gson.fromJson(Gson.java:866) 
        at com.aboutobjects.curriculum.readinglist.BookListActivity.loadJsonFromFiles(BookListActivity.kt:57) 
        at com.aboutobjects.curriculum.readinglist.BookListActivity.loadJson(BookListActivity.kt:65) 
        at com.aboutobjects.curriculum.readinglist.BookListActivity.onCreate(BookListActivity.kt:99) 
        at android.app.Activity.performCreate(Activity.java:7136) 
        at android.app.Activity.performCreate(Activity.java:7127) 
        at android.app.Instrumentation.callActivityOnCreate(Instrumentation.java:1271) 
        at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:2893) 
        at android.app.ActivityThread.handleLaunchActivity(ActivityThread.java:3048) 
        at android.app.servertransaction.LaunchActivityItem.execute(LaunchActivityItem.java:78) 
        at android.app.servertransaction.TransactionExecutor.executeCallbacks(TransactionExecutor.java:108) 
        at android.app.servertransaction.TransactionExecutor.execute(TransactionExecutor.java:68) 
        at android.app.ActivityThread$H.handleMessage(ActivityThread.java:1808) 
        at android.os.Handler.dispatchMessage(Handler.java:106) 
        at android.os.Looper.loop(Looper.java:193) 
        at android.app.ActivityThread.main(ActivityThread.java:6669) 
        at java.lang.reflect.Method.invoke(Native Method) 
        at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:493) 
        at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:858) 
2018-11-22 11:43:41.184 11275-11275/com.aboutobjects.curriculum.readinglist I/ReadingListApp: 18 books loaded
```
You'll notice that it told us specifically which one failed (thanks to our unique messages): `Failed to load Json from files/BooksAndAuthors.json`.

It also told us where it failed: `BookListActivity.loadJsonFromFiles(BookListActivity.kt:57)` as well as the full stack trace that got it there.  This part may be more or less useful depending on the interaction between various threads.

In this case, it also told us the `Caused by` was `malformed JSON at line 157 column 3`

Remove the bad line we added from the `saveJson`, clear logcat and re-deploy.

So why did it still fail?

Like last time, it attempted to read the un-corrected json first. That failed, so it read the assets version.

This time, however, it saved a good copy over the top of the bad one.  If you re-deploy again, everything should be fine (though you now only have the original 18 books).

> It's important that you keep this in mind if you are deploying changes to your customers that affect how the data is saved and restored.

If you look at your TODO list, we have one more. Let's complete that.  It's in your `ReadingListAdapter.onBindViewHolder`.  This one would only happen when we are trying to bind an item that we hadn't already accounted for.  Currently, it would never happen - but it could down the road as you are making tweaks.

Let's use a `w`arning log statement this time.
```kotlin
else -> {
    Log.w(ReadingListApp.TAG, "Trying to bind to unknown type: ${holder.binding}")
}
```
Now, if we add a new type to `getItemViewType` and forget to update `onBindViewHolder`, we'll get a warning; which looks something like this:
```
2018-11-22 12:30:26.455 11888-11888/com.aboutobjects.curriculum.readinglist W/ReadingListApp: Trying to bind to unknown type: com.aboutobjects.curriculum.readinglist.databinding.ItemFakeBindingImpl@967fcda
```
> No matter how good our tools get, you will always rely on some amount of logging.  If you use services like Fabric or Google Play, the logs may be all you have to go on to debug a customer issue.  Sometimes it's all about seeing something out of place or comparing two logs and noticing that something looks different between them.

# Debugger

Other times, you want to step through the code and try to understand what is happening.

Let's look at an example.

Open `BookListActivity` and scroll down to `onActivityResult`.

In the margin near the line numbers, click here to set a breakpoint.  Make sure you match the content of the line rather than the particular line number.
[![Set Breakpoint](https://github.com/malachid/ao-android-curriculum/wiki/images/debugging3.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/debugging3.png)

When set it will look like this
[![Breakpoint Set](https://github.com/malachid/ao-android-curriculum/wiki/images/debugging4.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/debugging4.png)

You can click it again to turn it on/off.  Leave it on for now.

A breakpoint indicates where you would like execution to pause, so that you can inspect what is going on.  In this case, we want the program to pause when we have an `edited` book that we are about to save.

[![Launch Debug Session](https://github.com/malachid/ao-android-curriculum/wiki/images/debugging5.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/debugging5.png)

Near the green `Run 'app'` "play" button is a `Debug 'app'` button.  You can identify it because it looks like a gray bug with a play button on it.

Click that button to launch a debugging session.

This will deploy your application.  Edit a book and click save.

[![Debugger Active](https://github.com/malachid/ao-android-curriculum/wiki/images/debugging6.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/debugging6.png)

When the breakpoint is activated, the IDE will show a lot of useful information.

## Editor

First, you will notice that the IDE highlights the line where you set the breakpoint.

You will also notice that it shows some hints about values.  For example, next to the `source` and `edited` lines, it tells you what those values are.

## Variables

Below the editor, you will see a `Variables` window.

It contains a tree-view of all the variables currently in scope. Expand `edited`, then expand `author`. Notice how it shows the values of your nested models.

### New Watch

What if you wanted to know about some variable that wasn't displayed?

Right-click in that window, and choose `New Watch`.  In the new box, type `ReadingListApp.TAG` and hit enter.

### Evaluate Expression

What if you want to evaluate some expression?

[![Evaluate](https://github.com/malachid/ao-android-curriculum/wiki/images/debugging7.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/debugging7.png)

Click this button. The tooltip says `Evaluate Expression`.

[![Evaluate Window](https://github.com/malachid/ao-android-curriculum/wiki/images/debugging8.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/debugging8.png)

You can enter most expressions that would be valid if they were entered in the source code where the breakpoint is currently at.

Make sure the text box has focus, and enter `app.gson.toJson(source)` and click `Evaluate`.

You'll notice that the results look more like our `Variables` window than the pretty printing that `Gson` would normally provide for us.

Go ahead and close that window.

## Frames

[![Frames](https://github.com/malachid/ao-android-curriculum/wiki/images/debugging9.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/debugging9.png)

To the left of the `Variables` is a tabbed section within another tabbed section.  The top tabbed section has `Debugger` and `Console`.  When `Debugger` is selected, the inside one has `Frames` and `Threads`.

The `Frames` tab shows the stack trace that got us to the current line of code.

Here, we can see that are currently in the `main`(UI) thread and that we are in `onActivityResult` line 124 of `BookListActivity`.

> Don't be concerned if your line numbers are off slightly.  Extra carriage returns and comments can change this spacing.  In addition, the IDE will automatically change your imports to be more optimial as you use more or less classes within a single package.

Further, we can see it was called from `dispatchActivityResult` line 7454 of `Activity`.  Click it.

Notice how it takes you directly to that source code?

Go ahead and click back on the first `onActivityResult` line to go back to where we were.

## Threads

[![Threads](https://github.com/malachid/ao-android-curriculum/wiki/images/debugging10.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/debugging10.png)

If you click on the Threads tab, and collapse `main`, you will see a list of threads.  

> While you may not be creating a lot of threads yet, there are still multiple threads being created behind the scenes.  It's important to realize that _all_ apps are multi-threaded, whether you intend them to be or not.

You'll use the `Frames` tab most of the time. Switch back to it.

## Console

The `Console` tab is similar to logcat.  It also includes information about the `adb` commands the IDE is executing on your behalf.

If you start working from the command line, this can be a useful view to understand why your commands may not be working the same way.

Switch back to the `Debugging` tab.

## Debugging Controls

[![Debugging Controls](https://github.com/malachid/ao-android-curriculum/wiki/images/debugging11.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/debugging11.png)

On the far left of the screen you will see your debugging controls.

There is a green `Resume Program` button.  This should _**NOT**_ be confused with the green `Run 'app'` "play" button at the top of the screen.  If you click the `Run 'app'` button instead, it will stop the debugging session and redeploy your application.

The `Resume Program` button will continue execution until it finds another breakpoint.

There is also a `Pause Program` and `Stop 'app'` button.

`Pause Program` will allow you to pause execution wherever it is right now.  That can be useful if you want to figure out what it is doing.

`Stop 'app'` will disconnect the debugger from your application.

[![Debugging Controls](https://github.com/malachid/ao-android-curriculum/wiki/images/debugging12.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/debugging12.png)

There are also some controls across the top of the window.

If you have ever used a debugger before, these will be familiar.  The most useful ones to you will most likely be `Step Over`, `Step Into` and `Step Out`.  If you are ever unsure which icon is which, hover over them for the tooltips.

`Step Over` will allow you to go to the next line.

`Step Into` will let you go into the method and examine it.

`Step Out` will allow you to return from a Step Into.

Let's take a look at a couple of these.

Press the `Step Over` and notice that it took you to the next line (outside of the lambda):
```kotlin
super.onActivityResult(requestCode, resultCode, data)
```

Press the `Step Into` and notice it took you into the `FragmentActivity.onActivityResult`.

Press the `Step Out` and notice it takes us back to where we were (actually to the `}` right after).

Finally, press the `Resume Program`.  Since we have no more breakpoints, the application is running normally and won't trigger again unless you edit another book.

## Attaching the Debugger

What if you already have the program running and you want to attach the debugger without restarting the application?

We can do that.

First, let's get ourselves into that state.

If your application is currently running, click the red `Stop 'app'` button at the top of the screen so we can start this exercise from scratch.

Deploy (not Debug) your application, with the `Run 'app' button`.

Edit a book and confirm that the debugger doesn't interject.

From the Toolbar, click on `Run | Attach debugger to Android process`. It's probably at the bottom of the menu.

[![Attach Debugger](https://github.com/malachid/ao-android-curriculum/wiki/images/debugging13.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/debugging13.png)

It should auto-select your application.  If not, select it.

Click `OK`.

Edit another book and save.

The debugger should have interrupted your saving process.  Go ahead and click on `Resume program`.

> Note: If you attach and stop the debugger repeatedly, this dialog may eventually not show your application as an option.  If that happens, you will have to stop your application and restart it.

# Profilers

While outside the scope of this class, you can find more information about the profilers available in the IDE on the [Android Site](https://developer.android.com/studio/profile/).

#

* [Current Repo: v1-Debugging](https://github.com/malachid/ao-android-curriculum/tree/v1-Debugging)
* [Continue to Threading -->](Threading)
