### Goal
Information about custom drawing.

### Table of Contents
* [Drawable xml files](#Drawable-xml-files)
* [onDraw](#onDraw)
* [Advanced Graphics](#Advanced-Graphics)

There are various ways you can do custom drawing within your application.  Before you do so, however, you should always make sure that it is absolutely necessary.  While custom components can give you the exact look you are looking for, they will rarely auto-adjust to newly released versions of Android or updated theme guidelines.

While the Android documentation still shows the [Activity Lifecycle](https://developer.android.com/guide/components/activities/activity-lifecycle#alc) and the [Fragment Lifecycle](https://developer.android.com/guide/components/fragments#Creating), it no longer seems to host an image for the [View Lifecycle](https://developer.android.com/training/custom-views/custom-drawing).  There are some available in Google Images - but perhaps it is better if we just try it and see what happens?

Let's consider a real world example.  How about we customize your reading list?

# Drawable xml files

Android allows us to specify drawable resources in XML.

### colors.xml
First, let's define a couple colors.  Open your `colors.xml`.  Add these
```xml
    <color name="cornflower">#6495ed</color>
    <color name="lightGray">#d3d3d3</color>
    <color name="hanBlue">#446ccf</color>
```
### bg_title.xml

Now, right-click on your `res/drawable` folder and choose `New | Drawable resource file`. 

[![XML Drawables](https://github.com/malachid/ao-android-curriculum/wiki/images/drawable1.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/drawable1.png)

Name it `bg_title.xml` and click `OK`.

It may start you in `Design` mode. Switch to `Text` mode. We're going to replace the XML.
```xml
<?xml version="1.0" encoding="utf-8"?>
<shape xmlns:android="http://schemas.android.com/apk/res/android">
    <gradient
        android:startColor="@color/cornflower"
        android:centerColor="@color/lightGray"
        android:endColor="@color/hanBlue"
        android:angle="90"/>
    <corners
        android:radius="0dp"/>
</shape>
```

### item_title.xml

Open your `item_title.xml` and  add a new background element to the TextView:
```xml
android:background="@drawable/bg_title"
```
> Remember that auto-complete it your friend.

Deploy and see the change.

# onDraw

Let's try some custom drawing.

Create a new class in your `ui` package called `CustomDivider`.

We'll extend the `RecyclerView.ItemDecoration` class.

[![onDraw Methods](https://github.com/malachid/ao-android-curriculum/wiki/images/drawing2.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/drawing2.png)

If you attempt to override any methods at that point, you will notice that we have a few `onDraw` methods available to us.  Unfortunately, it does _NOT_ tell you which ones are deprecated.

Select all of the `ItemDecoration` methods, make sure `Copy Javadoc` is selected and click `OK`.

[![Deprecated Methods](https://github.com/malachid/ao-android-curriculum/wiki/images/drawing3.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/drawing3.png)

Remove any method that has a strikethrough on it.  You should be left with only 3 methods.

```kotlin
override fun onDrawOver(c: Canvas, parent: RecyclerView, state: RecyclerView.State)
override fun onDraw(c: Canvas, parent: RecyclerView, state: RecyclerView.State)
override fun getItemOffsets(outRect: Rect, view: View, parent: RecyclerView, state: RecyclerView.State)
```

Before we go too far off in the weeds, let's understand when these are called.  Add a log message to each function to tell you that the function was called.

In your `BookListActivity` replace this line:
```kotlin
addItemDecoration(DividerItemDecoration(this@BookListActivity, DividerItemDecoration.VERTICAL))
```
with
```kotlin
addItemDecoration(CustomDivider())
```

Enable `Logcat` and watch for your `ReadingListApp` tag.  

Deploy your application and scroll through the reading list.

What did you notice?

These methods get called so frequently, we want to make sure that they execute very fast.  There is more to it than that.  Any memory leak in this code can also skyrocket quickly.  Some of the blogs will tell you that `onDraw` is only called once - but Logcat has just shown you otherwise.

Open your `CustomDivider`.

#### getItemOffsets

First, let's adjust our `getItemOffsets`.  If you copied the Javadoc, read through it first.

```kotlin
    override fun getItemOffsets(outRect: Rect, view: View, parent: RecyclerView, state: RecyclerView.State) {
        Log.d(ReadingListApp.TAG, "getItemOffsets called")

        // Let `super` setup the defaults
        super.getItemOffsets(outRect, view, parent, state)

        // We don't want a divider above the top row
        if (parent.getChildAdapterPosition(view) == 0) return

        // Let's match the parent padding
        outRect.left = parent.paddingLeft
        outRect.right = parent.width - parent.paddingRight

        // Add space for our divider
        outRect.top = 100 // arbitrary at the moment
    }
```

Here we are making sure we respect the left/right padding.  We avoid adding anything before the first item.  Currently, we are adding an arbitrarily large blank space for a divider.

Deploy your application to see that.



# Advanced Graphics
