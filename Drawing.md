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

Right-click on your `res/drawable` folder and choose `New | Drawable resource file`. 

[![XML Drawables](https://github.com/malachid/ao-android-curriculum/wiki/images/drawable1.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/drawable1.png)

Name it `bg_title.xml` and click `OK`.



# onDraw

# Advanced Graphics
