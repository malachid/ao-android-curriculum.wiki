### Goal
Explore some basic animations.

### Table of Contents
* [Card Flips](#Card-Flips)
* [Cross Fades](#Cross-Fades)
* [Animating between layouts](#Animating-between-layouts)

Let's explore some animations.

# Card Flips

With a card flip animation, we can make it look like your reading list and edit book form are two sides of a card (like from a deck of cards).

For this, we will use the XML resources in the Android Developer site [tutorial](https://developer.android.com/training/animation/reveal-or-hide-view#CardFlip).  Unfortunately, that tutorial is missing a few pieces that we will need to add.

Right-click on your `res` folder and choose `New | Android resource directory`.  On the `Resource type` field, choose `animator` then click `OK`.

#### card_flip_left_in.xml

Right-click on the new `animator` directory and choose `New | Animator resource file`.  

[![New Animation Resource](https://github.com/malachid/ao-android-curriculum/wiki/images/anim1.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/anim1.png)

Give it a name of `card_flip_left_in.xml` and click `OK`.

Copy over the snippet from the Android tutorial:
```xml
<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android">
    <!-- Before rotating, immediately set the alpha to 0. -->
    <objectAnimator
        android:valueFrom="1.0"
        android:valueTo="0.0"
        android:propertyName="alpha"
        android:duration="0" />

    <!-- Rotate. -->
    <objectAnimator
        android:valueFrom="-180"
        android:valueTo="0"
        android:propertyName="rotationY"
        android:interpolator="@android:interpolator/accelerate_decelerate"
        android:duration="@integer/card_flip_time_full" />

    <!-- Half-way through the rotation (see startOffset), set the alpha to 1. -->
    <objectAnimator
        android:valueFrom="0.0"
        android:valueTo="1.0"
        android:propertyName="alpha"
        android:startOffset="@integer/card_flip_time_half"
        android:duration="1" />
</set>
```
There are three property changes that happen as part of this animation resource.  

The first one changes the `alpha` (ie: transparency) from full (1.0) to none (0.0) with no delay (duration of 0).

The second one rotates around the Y axis from -180 degrees to 0 degrees.  IE we are going to flip to the back of the card.

The third one sets the alpha back to full, but with a duration, which means we'll see it happen.

The IDE will give you an error because `@integer/card_flip_time_full` and `@integer/card_flip_time_half` are not defined.

With a little bit of sleuthing, we can determine what the intention was for these values.  The AOSP [shows](https://android.googlesource.com/platform/development/+/01be9fd/samples/training/AnimationsDemo/res/values/integers.xml) that full should be 300 and half should be 150.

#### integers.xml

Let's create them.

Click the `card_flip_time_full` and use the IDE Quick Fix to `Create integer value resource`.

> Remember you can access the IDE quick-fix by clicking on the light bulb or pressing Alt+Enter ( Option+Enter on Mac) 

[![Set value](https://github.com/malachid/ao-android-curriculum/wiki/images/anim2.png)](https://github.com/malachid/ao-android-curriculum/wiki/images/anim2.png)

Set the value to `300`.  Note that this screen doesn't tell you which value you are editing, so if you are unsure, cancel and redo the process.

Do the same process for the other value, setting it to `150`.

To confirm what it created, Ctrl+Click on `card_flip_time_half` to open the new `integers.xml` file.

#### card_flip_left_out.xml

Create another animation resource, `card_flip_left_out.xml`.
```xml
<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android">
    <!-- Rotate. -->
    <objectAnimator
        android:valueFrom="0"
        android:valueTo="180"
        android:propertyName="rotationY"
        android:interpolator="@android:interpolator/accelerate_decelerate"
        android:duration="@integer/card_flip_time_full" />

    <!-- Half-way through the rotation (see startOffset), set the alpha to 0. -->
    <objectAnimator
        android:valueFrom="1.0"
        android:valueTo="0.0"
        android:propertyName="alpha"
        android:startOffset="@integer/card_flip_time_half"
        android:duration="1" />
</set>
```
This one rotates the Y axes from 0 back to 180, with a delay on turning off the transparency.

#### card_flip_right_in.xml

Next we create `card_flip_right_in.xml`.
```xml
<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android">
    <!-- Before rotating, immediately set the alpha to 0. -->
    <objectAnimator
        android:valueFrom="1.0"
        android:valueTo="0.0"
        android:propertyName="alpha"
        android:duration="0" />

    <!-- Rotate. -->
    <objectAnimator
        android:valueFrom="180"
        android:valueTo="0"
        android:propertyName="rotationY"
        android:interpolator="@android:interpolator/accelerate_decelerate"
        android:duration="@integer/card_flip_time_full" />

    <!-- Half-way through the rotation (see startOffset), set the alpha to 1. -->
    <objectAnimator
        android:valueFrom="0.0"
        android:valueTo="1.0"
        android:propertyName="alpha"
        android:startOffset="@integer/card_flip_time_half"
        android:duration="1" />
</set>
```
This one is similar to the first one but starts at 180 degrees instead of -180 degrees.

#### card_flip_right_out.xml

Lastly, create the `card_flip_right_out.xml`.
```xml
<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android">
    <!-- Rotate. -->
    <objectAnimator
        android:valueFrom="0"
        android:valueTo="-180"
        android:propertyName="rotationY"
        android:interpolator="@android:interpolator/accelerate_decelerate"
        android:duration="@integer/card_flip_time_full" />

    <!-- Half-way through the rotation (see startOffset), set the alpha to 0. -->
    <objectAnimator
        android:valueFrom="1.0"
        android:valueTo="0.0"
        android:propertyName="alpha"
        android:startOffset="@integer/card_flip_time_half"
        android:duration="1" />
</set>
```
As you might expect, this one is similar to our second one, but uses -180 degrees instead of 180 degrees.

### Update BookListFragment

There are two places in `BookListFragment` where we call `beginTransaction`.  For each of them, we will want to specify our custom animation.

#### our viewAdapter

Update your `viewAdapter`
```kotlin
    private val viewAdapter = ReadingListAdapter(
        bookClicked = { book ->
            app?.let { readingListApp ->
                fragManager?.let {
                    it.beginTransaction()
                        .setCustomAnimations(
                            R.animator.card_flip_right_in,
                            R.animator.card_flip_right_out,
                            R.animator.card_flip_left_in,
                            R.animator.card_flip_left_out)
                    .replace(R.id.container, EditBookFragment.newInstance(
                        app = readingListApp,
                        source= book))
                    .addToBackStack(null)
                    .commit()
                }
            }
        }
    )
```
#### our FAB

Update your `fab`

```kotlin
        binding.fab.setOnClickListener {
            app?.let { readingListApp ->
                fragManager?.let {
                    it.beginTransaction()
                        .setCustomAnimations(
                            R.animator.card_flip_right_in,
                            R.animator.card_flip_right_out,
                            R.animator.card_flip_left_in,
                            R.animator.card_flip_left_out)
                    .replace(R.id.container, EditBookFragment.newInstance(app = readingListApp))
                    .addToBackStack(null)
                    .commit()
                }
            }
        }
```

Deploy your application and edit a book.

> You'll notice that only the reading list portion of the page swaps.  The title bar remains in place.  That's because the title bar is defined at the activity-level and the reading list is at the fragment level.

# Cross Fades
# Animating between layouts
