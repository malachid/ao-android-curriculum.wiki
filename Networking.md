### Goal
Learn how to retrieve data from the network, convert it into usable models and then use it to update our UI.

### Table of Contents
* [Updating our Models](#Updating-our-Models)
* [RESTful Server](#RESTful-Server)
* [Retrofit](#Retrofit)
  * [Defining our API](#Defining-our-API)
  * [Calling our API](#Calling-our-API)
  * [Improvements](#Improvements)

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

Open your `AndroidManifest.xml` and add a new permission inside the `manifest` tag, before the `application` tag.  Also add the `android:usesCleartextTraffic` to the `application` tag since our demo is not using HTTPS.

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
          package="com.aboutobjects.curriculum.readinglist">

    <uses-permission android:name="android.permission.INTERNET" />
    
    <application
            android:usesCleartextTraffic="true">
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

Our update calls look just like a mix of what we have already done.

```kotlin
    @FormUrlEncoded
    @POST("/authors/update/{id}")
    fun updateAuthor(
        @Path("id") id: Int,
        @Field("firstName") firstName: String,
        @Field("lastName") lastName: String
    ): Single<Author>

    @FormUrlEncoded
    @POST("/books/update/{id}")
    fun updateBook(
        @Path("id") id: Int,
        @Field("title") title: String,
        @Field("year") year: String,
        @Field("authorId") authorId: Int
    ): Single<Book>

    @FormUrlEncoded
    @POST("/lists/update/{id}")
    fun updateReadingList(
        @Path("id") id: Int,
        @Field("title") title: String,
        @Field("bookIds") bookIds: List<Int>
    ): Single<ReadingList>
```

> You might be wondering why we are using POST instead of PATCH.  We must match whatever protocol method the server chose.  In this case, the server coding was simpler using POST due to the way the parameters were being parsed.  What matters is that the client matches the server specification.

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

Here, we are specifying that we are `Completable` because the server just returns `ok` rather than one of our models.

#### authors/find

There is also a method to lookup Authors by name. It allows `firstName`, `lastName` or both to be specified and returns the found `Author`, if it exists; or `404 Not Found`.

```kotlin
    @FormUrlEncoded
    @POST("/authors/find")
    fun findAuthor(
        @Field("firstName") firstName: String?,
        @Field("lastName") lastName: String?
    ): Single<Author>
```
You'll notice that we are using `String?` instead of `String` here?  That's because these fields are optional on the server; whereas on the other calls they were required.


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

> You might be wondering why we aren't implementing the API directly.  Maybe we want to add debug logging, don't want to expose some of the methods, or maybe we want change the parameters...
>
> That being said, you _could_ make that backend variable publicly available directly and remove the need for this class entirely.  It just removes your ability to tweak or mock behavior.

Let's add a couple implementations.

```kotlin
    fun getReadingLists(): Single<List<ReadingList>> {
        return backend.getReadingLists()
    }

    fun getReadingList(id: Int): Single<ReadingList> {
        return backend.getReadingList(id = id)
    }
```
For creating the `Author` we have to be a little creative.  Our client-side allows first and last name to be null, but the server does not.  
```kotlin
    private fun createAuthor(author: Author): Single<Author> {
        return backend.createAuthor(
            firstName = author.firstName ?: "",
            lastName = author.lastName ?: ""
        )
    }
```
If they aren't provided, we'll set them to a blank string.

But, what if that author already exists?  Let's add another method to double-check that first.

```kotlin
    private fun findOrCreateAuthor(source: Author): Single<Author> {
        return backend.findAuthor(
            firstName = source.firstName,
            lastName = source.lastName
        ).onErrorResumeNext{
            createAuthor(author = source)
        }
    }
```
We will attempt to find the author by name. If that fails, then we will call our `createAuthor` function.

Now we can add a function to create a new book.
```kotlin
    fun createBook(source: Book): Single<Book> {
        return findOrCreateAuthor(source = source.author ?: throw IllegalArgumentException("Source Author missing"))
            .flatMap { author ->
                backend.createBook(
                    title = source.title ?: "",
                    year = source.year ?: "",
                    authorId = author.id ?: throw IllegalArgumentException("Source Author ID missing")
                )
            }
    }
```
We will rely on our `findOrCreateAuthor` to ensure that the Author already exists on the backend before we make the backend call to create the book with the Author's ID.  If there is no Author specified in our `source` book, we'll just bail as we can't do anything without that required parameter.

If you recall, our UI currently allows the user to change the Author's name in the same screen as the Book's title and year.  A more robust design might require those to be edited on completely different screens.  For our current design, we need to take additional precautions.

Let's add a method to our `Author` model.
```kotlin
    fun isSameAs(other: Author?): Boolean {
        return displayName().equals(other?.displayName())
    }
```

Back in `CurriculumService`, we can now write the `updateBook` function and take advantage of the new `isSameAs`.
```kotlin
    fun updateBook(source: Book, edited: Book): Single<Book> {
        if (source.id == null) {
            throw IllegalArgumentException("Source Book ID missing")
        }

        if (source.author?.id == null) {
            throw IllegalArgumentException("Source Author missing")
        }

        return when {
            // source author HAS id, but edited author does NOT
            source.author.isSameAs(edited.author) -> Single.just(source.author)
            // maybe we typed a different existing authors' name?
            edited.author != null -> findOrCreateAuthor(edited.author)
            // fail-safe
            else -> Single.just(source.author)
        }.flatMap { author ->
            backend.updateBook(
                id = source.id,
                title = edited.title ?: "",
                year = edited.year ?: "",
                authorId = author.id ?: throw IllegalArgumentException("Source Author ID missing")
            )
        }
    }
```

We start off by doing some sanity checks.  If the source id or source author id are missing, we don't make any backend calls.  We could have done those both using let, but in this case doing the fail-fast first is much cleaner.

We then try to determine who the `Author` is.  If the `source` and `edited` books both list the same author (remember, same display name) - then we will use the `source` version since it has an `id`. The edited version would not have one yet.

If they do not match, we will call our `findOrCreateAuthor` function using the new `edited` author information.  If the `Author` exists on the server, we will use it. If not, we will create it.

As a final sanity check, and because you should *ALWAYS* have an `else`/`default` clause, we will default to using the original author if the new one is missing.

Once we have determined the author, then we will make a call to the server to update the book.  There is another `throw` in there; but it is just a sanity check. Our `authorId` should not be null at this stage.


> As you can see, you can customize how the backend calls are made rather than a 1:1 match.  

## Calling our API

Let's hook our new service up.  If we were using dependency injection (like Dagger) we would be doing this a bit different; but for now, let's add it to our `ReadingListApp`.

```kotlin
    val curriculumService: CurriculumService by lazy { 
        CurriculumService(app = this)
    }
```

#### Loading from the Server

Open our `BookListService` and add a new method
```kotlin
    private fun loadFromServer(): Maybe<ReadingList> {
        return app.curriculumService
            .getReadingList(id = 0)
            .toMaybe()
            .onErrorComplete()
    }
```
Since we aren't using any `FileReader` this time, it won't throw any Exceptions that we can catch.  If there is a problem, it will come back in the `onError` callback.

And since we want to gracefully fall-over to something else rather than bailing out, we tell it to treat a failure to read the server the same way it would treat reading an empty cache file.


Now we can change our `init` block... maybe like:
```kotlin
    init {
        val loadDisposable = loadFromServer()
            .switchIfEmpty(loadFromFiles())
            .switchIfEmpty(loadFromAssets())
            .subscribeOn(Schedulers.newThread())
            .observeOn(AndroidSchedulers.mainThread())
            .subscribeBy(
                onSuccess = { readingList -> save(readingList) },
                onError = { Log.w(ReadingListApp.TAG, "Error loading books", it) },
                onComplete = { Log.w(ReadingListApp.TAG, "No books found") }
            )
    }
```
So here, we will try to load from the server first. If that fails, we will try to load our cached copy. If that ALSO fails, we will try to load the original version shipped with the application.

To understand what this looks like, I added a couple additional logs, cleared the cache and started the application without the server running:
```
12-04 08:39:59.442 D/ReadingListApp( 6240): Reading from SERVER
12-04 08:39:59.497 D/ReadingListApp( 6240): Reading from FILES
12-04 08:39:59.499 D/ReadingListApp( 6240): Failed to load Json from files/BooksAndAuthors.json
12-04 08:39:59.499 D/ReadingListApp( 6240): java.io.FileNotFoundException: /data/user/0/com.aboutobjects.curriculum.readinglist/files/BooksAndAuthors.json (No such file or directory)
12-04 08:39:59.499 D/ReadingListApp( 6240): 	at java.io.FileInputStream.open0(Native Method)
12-04 08:39:59.499 D/ReadingListApp( 6240): 	at java.io.FileInputStream.open(FileInputStream.java:231)
12-04 08:39:59.499 D/ReadingListApp( 6240): 	at java.io.FileInputStream.<init>(FileInputStream.java:165)
12-04 08:39:59.499 D/ReadingListApp( 6240): 	at java.io.FileReader.<init>(FileReader.java:72)
12-04 08:39:59.499 D/ReadingListApp( 6240): 	at com.aboutobjects.curriculum.readinglist.service.BookListService.loadFromFiles(BookListService.kt:62)
12-04 08:39:59.499 D/ReadingListApp( 6240): 	at com.aboutobjects.curriculum.readinglist.service.BookListService.<init>(BookListService.kt:29)
...clip...
12-04 08:39:59.499 D/ReadingListApp( 6240): Reading from ASSETS
12-04 08:39:59.768 I/ReadingListApp( 6240): 18 books loaded
```
We can see that it tried to read from the (temporarily down) server, then from the (not yet written) cache then finally from the assets copy.

> You might be asking why we'd go through so much effort?  Why not just rely on the server copy?  This is just to give you an idea of what might be required to support "Offline Mode".  You need the local cache in order to read/write changes when the app is offline.  You need the asset copy in order to seed the app if it is offline when they first launch it.  It could also be useful if they chose to 'factory reset' your application.

#### Saving to the Server

Currently, our application does have the concept of creating new reading lists.  The API supports it, so that is functionality you could add (maybe some additional UI elements).  For now, let's focus on what we need to do to update a single book entry on the server.

Our application currently supports both ADD BOOK and EDIT BOOK functionality.  Both functions do their processing through `BookListService.edit`.  The ADD BOOK scenario just has `source` set to null.

As such, that function is the one we will hijack to change the behavior.

To re-cap, this is the current _offline_-only function:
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

Let's replace it with a new _online_-only function:
```kotlin
    fun edit(source: Book?, edited: Book): Single<Book> {
        return when (source) {
            null -> app.curriculumService.createBook(source = edited)
            else -> app.curriculumService.updateBook(source = source, edited = edited)
        }.flatMap { book ->
            app.curriculumService
                .getReadingList(id = 0)
                .map { it -> Pair(it, book) }
                .doOnSuccess { (readingList, _) -> save(readingList) }
        }.map { (_, book) ->
            book
        }
    }
```

If the `source` book is null, we call our `createBook` method.  If it is not, we call `updateBook`.  Both of those methods return a `Single<Book>`.  

We take that result and get an update from the server with the updated reading list.

Why would we do that?  Why not just alter the reading list locally?  

What if the server has business rules that dictate a cap on the number of books?  What if your reading list was altered on your browser and in your mobile app?  We are relying on the server as the defacto source of truth.

> You might find it interesting to figure out how to combine these two together so your application can support your server going down.  Just make sure to synchronize the updates when you restart the application.

As a final change, since our old function returned `Completable` and the new one returns `Single<Book>`, let's update our `EditBookFragment.onOptionsItemSelected`.  Just change the word `onComplete` to `onSuccess`.

Deploy your application and edit some books.

The other students in the classroom are currently sharing the same reading list as you.  Are you seeing each others books?

## Improvements

What improvements could be made to the application?

* Maybe a periodic refresh in case you didn't edit any books?
* Maybe a personalized reading list rather than a shared one?
* Maybe a share button so you could email the list to a friend?
* How about a separate page to edit the Author directly?
* Maybe you would like to specify a sort order or filtering rules?

