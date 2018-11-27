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

We'll extend the `RecyclerView.ItemDecoration` class.  We'll also pass a `Context` in as a parameter.

```kotlin
package com.aboutobjects.curriculum.readinglist.ui

import android.content.Context
import androidx.recyclerview.widget.RecyclerView

class CustomDivider(context: Context): RecyclerView.ItemDecoration() {
}
```

If you attempt to override any methods at that point, you will notice that we have a few `onDraw` methods available to us.  Unfortunately, it does _NOT_ tell you which ones are deprecated.

[![onDraw Methods](https://github.com/malachid/ao-android-curriculum/wiki/images/drawing2.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/drawing2.png)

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
addItemDecoration(CustomDivider(context = this@BookListActivity))
```

Enable `Logcat` and watch for your `ReadingListApp` tag.  

Deploy your application and scroll through the reading list.

What did you notice?

These methods get called so frequently, we want to make sure that they execute very fast.  There is more to it than that.  Any memory leak in this code can also skyrocket quickly.  Some of the blogs will tell you that `onDraw` is only called once - but Logcat has just shown you otherwise.

Open your `CustomDivider`.

#### Reduce memory

One of the ways we can reduce memory is by avoiding re-allocation of variables that don't change.  For example, instead of specifying a `Paint` object every single time the `onDraw` method is called, we can set it up once and re-use it on each call.

Let's setup a couple variables to use.

Since we have one method that will draw "under" and one that will draw "over", let's setup two sets of variables so that we can clearly see what is happening.

```kotlin
    private val overPaint = Paint()
    private val underPaint = Paint()
    private val thickness = TypedValue.applyDimension(
        TypedValue.COMPLEX_UNIT_DIP,
        5.5f,
        context.resources.displayMetrics
    )
    private val center = thickness / 2

    init {
        overPaint.color = Color.WHITE
        overPaint.strokeWidth = thickness / 3

        underPaint.color = Color.BLUE
        underPaint.strokeWidth = thickness
    }
```

Here we setup two `Paint` objects and set the "under" one to BLUE and the "over" one to WHITE.  We are setting the thickness of the BLUE one to 5.5 [dp](Basic-UI#ic_launcherpng-ic_launcher_roundpng-hdpi-mdpi-xhdpi-xxhdpi-xxxhdpi) and the WHITE one to 1/3rd of that.  Since both will be centered, the end result will be a WHITE line centered within a thicker BLUE line.

#### getItemOffsets

Let's start by updating our `getItemOffsets`.  We only want a line between items, not above or below our list.
```kotlin
    override fun getItemOffsets(outRect: Rect, view: View, parent: RecyclerView, state: RecyclerView.State) {
        val position = parent.getChildAdapterPosition(view)

        // and add a separator to any view but the first or last one
        when {
            position == 0 -> outRect.setEmpty()
            position >= state.itemCount -> outRect.setEmpty()
            else -> outRect.set(0, 0, 0, thickness.toInt())
        }
    }
```
The IDE will show you that this is `outRect.set(left, top, right, bottom)`.`

#### drawLines, onDraw, onDrawOver

Since both `onDraw` and `onDrawOver` are going to draw a centered line, and the only difference is the paint color... let's simplify rather than duplicate.

First, we'll create a generic method that also takes a `Paint` variable.

```kotlin
    private fun drawLines(c: Canvas, parent: RecyclerView, paint: Paint) {
        // this will iterate over every visible view
        for (i in 1 until parent.childCount - 1) {
            // get the view
            val view = parent.getChildAt(i)

            // and finally draw the separator
            c.drawLine(view.left.toFloat(),
                view.bottom.toFloat() + center,
                view.right.toFloat(),
                view.bottom.toFloat() + center,
                paint)
        }
    }
```
Of note here is our for loop skips the first and last item.   The `c.drawLine(startX, startY, stopX, stopY, paint)` wants us to specify the center.  If startY and stopY are different, you will get a diagonal line. We are specifying that the startY/stopY should be below the previous view, at the center of our thickness.

Now we can implement our `onDraw` and `onDrawOver`
```kotlin
    override fun onDraw(c: Canvas, parent: RecyclerView, state: RecyclerView.State) {
        drawLines(c, parent, underPaint)
    }

    override fun onDrawOver(c: Canvas, parent: RecyclerView, state: RecyclerView.State) {
        drawLines(c, parent, overPaint)
    }
```
Deploy your application.

[![Custom Dividers](https://github.com/malachid/ao-android-curriculum/wiki/images/drawing4.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/drawing4.png)

Note the lack of divider at the top and bottom of the list.

# Advanced Graphics

This just scratches the surface of custom drawing.  If you are interested in more advanced graphic development, here are some additional resources to look into.

* [Sceneform/ARCore](https://developers.google.com/ar/develop/java/sceneform/)
> Sceneform makes it straightforward to render realistic 3D scenes in AR and non-AR apps, without having to learn OpenGL.
* [OpenGL](https://developer.android.com/guide/topics/graphics/opengl)
> OpenGL is a cross-platform graphics API that specifies a standard software interface for 3D graphics processing hardware.
* [Vulkan](https://developer.android.com/ndk/guides/graphics/)
> Vulkan is a low-overhead, cross-platform API for high-performance, 3D graphics.
* [LWJGL](https://github.com/LWJGL/android-test)
> LWJGL is a Java library that enables cross-platform access to popular native APIs useful in the development of graphics (OpenGL, Vulkan), audio (OpenAL) and parallel computing (OpenCL) applications.
