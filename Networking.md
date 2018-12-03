### Goal
Learn how to retrieve data from the network, convert it into usable models and then use it to update our UI.

### Table of Contents
* [Updating our Models](#Updating-our-Models)
* [RESTful Server](#RESTful-Server)
* [Retrofit](#Retrofit)
  * [Defining our API](#Defining-our-API)
  * [Calling our API](#Calling-our-API)

Earlier we were looking at how to know which book is being edited.  We briefly touched on the idea that we could [add identifiers to the data](Advanced-UI#and-back-to-booklistactivity) so that we knew which book it was.

While we chose to not take that approach early on, it becomes imperative when we start talking to REST servers. When using RESTful services, we [identify the resource element](https://en.wikipedia.org/wiki/Representational_state_transfer#Relationship_between_URL_and_HTTP_methods) by an identifier, whether that is `tom` or `12345`.

# Updating our Models

To better support this functionality, we will update our existing application to have IDs.  Since we have broken our nested json into multiple models, it will make it easier to follow.

First, download [this file](https://gist.githubusercontent.com/malachid/42016991438ab9dcd3155c7db72521f3/raw/d16d4dd991f5505be43ebef4bc7b8f3b6a50dc6a/BooksAndAuthors-v2.json) to replace your current `app/src/main/assets/BooksAndAuthors.json`.  Make sure to overwrite the original file.

Clear your application cache and deploy your application.

Although we changed the json source, the models don't yet know about the change.

Add the _optional_ id parameter to the `ReadingList` model.
```kotlin
package com.aboutobjects.curriculum.readinglist.model

data class ReadingList(
    val title: String? = null,
    val books: List<Book> = emptyList(),
    val id: Int? = null
)
```

Why is it optional?

If we were to create a _new_ `ReadingList`, we don't yet know what the id should be.

Add the same parameter to the `Book` and `Author` models.

Deploy your application.  Everything still OK?

Let's open your `BookListService.edit` function and change our `filterNot` criteria.  Since we have an identifier now, we no longer need all of that other criteria. There should only ever be one match.

```kotlin
    fun edit(source: Book?, edited: Book): Completable {
        return readingList.value?.let { oldReadingList ->
            // Create a new ReadingList
            val newReadingList = ReadingList(
                title = oldReadingList.title,
                books = oldReadingList.books
                    .toMutableList()
                    .filterNot { it.id == source?.id}
                    .plus(edited)
                    .toList()
            )
            // Save the results
            save(newReadingList)
        } ?: error(IllegalArgumentException("Reading List not found"))
    }
```
> This function will change a bit when we start talking to the network.

Clear your app storage, re-deploy your app and make sure that you can still edit books.

# RESTful Server

At this point, the instructor will start up [this RESTful server](https://github.com/malachid/ao-android-curriculum-server) for us to talk to.

We will want to add a buildConfigField to represent the server we are going to talk to.

Open your module-level `build.gradle` and add a new `buildConfigField`.  Note that although we are putting ours inside the `default` block, you could easily point to one server for production and another for your debug application.

```gradle
buildConfigField "String", "CURRICULUM_SERVER", '"http://192.168.122.1:4567"'
```

The specific address you use will come from the instructor.

Sync your project.

#### Child IDs vs Full Population

It is quite common for a RESTful server to only return the IDs of children so as to avoid sending unnecessary information. For an example of this, visit `<CURRICULUM_SERVER>/lists` in your browser.

You notice how each book is represented by only an ID?  Let's look at a specific book. Visit `<CURRICULUM_SERVER>/books/12`.

Here we see that the author is represented by only an ID. `<CURRICULUM_SERVER>/authors/10`

If you were to retrieve the entire Reading List for display, you would make 1 call for the Reading List, 18 more calls for the Books, and 15 more calls for the Authors.  

34 network calls for a single UI display is a bit much, don't you think?

When you encounter situations like that, make sure to call attention to it.  The backend teams can likely add functionality for specific use cases.

For example, visit `<CURRICULUM_SERVER>/books/12?full=true` and notice how the Author is populated?

Similarly, you can visit `<CURRICULUM_SERVER>/lists?full=true` to view everything.

Obviously, if you have millions of Reading Lists, that would not be acceptable either.  You have to draw a balance between low bandwidth / high performance calls and the number of calls required.

Our RESTful server for this class supports both methods.  

# Retrofit

While Java and Android both have built-in libraries for doing HTTP and network calls, using them to make RESTful calls can be quite tedious as you have to implement a lot of boilerplate code.  

Wouldn't it be nice if you could skip all that and just define the API contract?

That's exactly what Retrofit allows you to do.

In your project-level `build.gradle`, let's add a new `retrofitVersion`.
```gradle
project.ext {
    sampleVariable = "This is a sample variable"
    retrofitVersion = '2.5.0'
}
```

Then in your module-level `build.gradle` add the dependencies.
```gradle
    implementation "com.squareup.retrofit2:retrofit:${rootProject.ext.retrofitVersion}"
    implementation "com.squareup.retrofit2:adapter-rxjava2:${rootProject.ext.retrofitVersion}"
    implementation "com.squareup.retrofit2:converter-gson:${rootProject.ext.retrofitVersion}"
```

Sync your project.

#### AndroidManifest

For our application to be able to talk to the internet, we need to ask for permission.

Open your `AndroidManifest.xml` and add a new permission inside the `manifest` tag, before the `application` tag.

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
          package="com.aboutobjects.curriculum.readinglist">

    <uses-permission android:name="android.permission.INTERNET" />
    
    <application
```

## Defining our API

### CurriculumAPI

Right-click on your `service` package and add a new `CurriculumAPI` with a Kotlin type of `interface`.

This class will just define the interface of our API.  More information about the API can be found [here](https://github.com/malachid/ao-android-curriculum-server).


#### /lists

To retrieve all the reading lists (using the `bookIds` child instead of the `books` child), we could do:
```kotlin
    @GET("/lists")
    fun getReadingLists(): Single<List<ReadingList>>
```
When we call `getReadingLists()`, we expect it to call the "/lists" on the backend and return a list of `ReadingList` models.  The `Single` here tells it that we expect there will be either 1 result, or an error.

However, since we want to pass the `?full=true`, we need to tweak it slightly.
```kotlin
    @GET("/lists")
    fun getReadingLists(
        @Query("full") full: String = "true"
    ): Single<List<ReadingList>>
```

#### /books

Let's retrieve the list of `Book`s.
```kotlin
    @GET("/books")
    fun getBooks(
        @Query("full") full: String = "true"
    ): Single<List<Book>>
```

#### /authors

And the same for `Author`s
```kotlin
    @GET("/authors")
    fun getAuthors(): Single<List<Author>>
```
We aren't passing the `full` parameter to the `/authors` parameter because it has no ID-based children.

#### /authors/13

What about a specific author?
```kotlin
    @GET("/authors/{id}")
    fun getAuthor(@Path("id") id: Int): Single<Author>
```
Here, we include the information in the url as a template, and then provide the `@Path` annotation.

#### /books/12

For a specific book, we can do the same thing.
```kotlin
    @GET("/books/{id}")
    fun getBook(
        @Path("id") id: Int,
        @Query("full") full: String = "true"
    ): Single<Book>
```

#### /lists/0

And the same for a specific reading list.
```kotlin
    @GET("/lists/{id}")
    fun getReadingList(
        @Path("id") id: Int,
        @Query("full") full: String = "true"
    ): Single<ReadingList>
```

#### /authors/create

What if we want to create an `Author` using the POST method?

```kotlin
    @FormUrlEncoded
    @POST("/authors/create")
    fun createAuthor(
        @Field("firstName") firstName: String,
        @Field("lastName") lastName: String
    ): Single<Author>
```
We specify that we are using form URL encoding and what the names of the fields are on the server side. The server will send back the created model, which contains the new ID.

#### /books/create

Creating a `Book` via POST looks the same.
```kotlin
    @FormUrlEncoded
    @POST("/books/create")
    fun createBook(
        @Field("title") title: String,
        @Field("year") year: String,
        @Field("authorId") authorId: Int
    ): Single<Book>
```

Notice that the REST endpoint only accepts an `authorId` parameter, not a fully-resolved `Author` object. We'll handle that in the upcoming `CurriculumService`.

#### /lists/create

We have a similar situation with the `ReadingList`.  We will need the list of book ids rather than the books themselves.

```kotlin
    @FormUrlEncoded
    @POST("/lists/create")
    fun createReadingList(
        @Field("title") title: String,
        @Field("bookIds") bookIds: List<Int>
    ): Single<ReadingList>
```
#### update calls

Our update calls look just like a mix of what we have already done, except we are using the `PATCH` http method.  We will also just listen for Success/Failure with `Completable` since the ID doesn't change.

```kotlin
    @FormUrlEncoded
    @PATCH("/authors/update/{id}")
    fun updateAuthor(
        @Path("id") id: Int,
        @Field("firstName") firstName: String,
        @Field("lastName") lastName: String
    ): Completable

    @FormUrlEncoded
    @PATCH("/books/update/{id}")
    fun updateBook(
        @Path("id") id: Int,
        @Field("title") title: String,
        @Field("year") year: String,
        @Field("authorId") authorId: Int
    ): Completable

    @FormUrlEncoded
    @PATCH("/lists/update/{id}")
    fun updateReadingList(
        @Path("id") id: Int,
        @Field("title") title: String,
        @Field("bookIds") bookIds: List<Int>
    ): Completable
```

#### delete calls

Similarly, our delete calls use the `DELETE` http method.
```kotlin
    @DELETE("/authors/delete/{id}")
    fun deleteAuthor(@Path("id") id: Int): Completable

    @DELETE("/books/delete/{id}")
    fun deleteBook(@Path("id") id: Int): Completable

    @DELETE("/lists/delete/{id}")
    fun deleteReadingList(@Path("id") id: Int): Completable
```

> As a side note, you would not normally implement every single method on your REST server.  We are only showing these for completeness.

### CurriculumService

Right-click on your `service` package and add a new `CurriculumService` with a Kotlin type of `class`.  Add our `ReadingListApp` as a parameter to it.

```kotlin
package com.aboutobjects.curriculum.readinglist.service

import com.aboutobjects.curriculum.readinglist.ReadingListApp

class CurriculumService(val app: ReadingListApp) {
}
```

This class will provide the concrete implementation of our API.

Let's add a couple variables to tie things together.

```kotlin
    private val retrofit = Retrofit.Builder()
        .baseUrl(BuildConfig.CURRICULUM_SERVER)
        .addConverterFactory(GsonConverterFactory.create(app.gson))
        .addCallAdapterFactory(RxJava2CallAdapterFactory.createWithScheduler(Schedulers.io()))
        .build()

    private val backend = retrofit.create(CurriculumAPI::class.java)
```

Here, we build a new private `Retrofit` instance using our previously defined server endpoint.  We also specify that POJOs should be converted using our Gson configuration and that all network calls should be bound to the io thread.

We then create a `backend` variable that matches our API contract we built, using Retrofit.

> You might be wondering why we aren't implementing the API directly.  What if we don't want some of those methods exposed?  Or maybe we want to pass in a Book and send out a Book ID?  
>
> That being said, you _could_ make that backend variable publicly available directly and remove the need for this class entirely.  It just removes your ability to tweak or mock behavior.

Let's add a couple implementations.

```kotlin
    fun getReadingLists(): Single<List<ReadingList>> {
        return backend.getReadingLists()
    }
```



## Calling our API
