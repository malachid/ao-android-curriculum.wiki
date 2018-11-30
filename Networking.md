### Goal
Learn how to retrieve data from the network, convert it into usable models and then use it to update our UI.

### Table of Contents
* [Updating our Models](#Updating our Models)
* [HttpUrlConnection](#HttpUrlConnection)
* [OkHttp](#OkHttp)
* [Retrofit](#Retrofit)
* [Retrofit + RxJava](#Retrofit--Rxjava)

Earlier we were looking at how to know which book is being edited.  We briefly touched on the idea that we could [add identifiers to the data](Advanced-UI#and-back-to-booklistactivity) so that we knew which book it was.

While we chose to not take that approach early on, it becomes imperative when we start talking to REST servers. When using RESTful services, we [identify the resource element](https://en.wikipedia.org/wiki/Representational_state_transfer#Relationship_between_URL_and_HTTP_methods) by an identifier, whether that is `tom` or `12345`.

# Updating our Models

To better support this functionality, we will update our existing application to have IDs.



# HttpUrlConnection
# OkHttp
# Retrofit
# Retrofit + RxJava