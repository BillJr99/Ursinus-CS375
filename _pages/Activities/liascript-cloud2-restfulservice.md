<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS375/gh-pages/_pages/Activities/liascript-cloud2-restfulservice.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# RESTful Services and JSON

Web services send data as JSON and use the HTTP verbs to say what to do with it. Today we read JSON, name the path to a value, and build a service that creates, reads, updates and deletes items.

**By the end of today you can:**

- Read a JSON object and say what its braces and brackets mean
- Write the path to a value in a JSON response
- Map the REST operations onto the HTTP verbs GET, POST, PUT and DELETE

<details><summary>Speaker notes</summary>

Students need only basic JavaScript. We start with reading data, then move to writing a service. The weather client example from the course site is the running example.

</details>

## Reading a JSON Response

This forecast came from [a web request](https://api.weatherusa.net/v1/forecast?q=40.1915,-75.4559&daily=0&units=e&maxtime=7d) for the 7-day forecast at Ursinus College, given the College's latitude and longitude. A [JSON pretty printer](https://jsonformatter.org/json-pretty-print) makes it easier to read.

```javascript
jsonobj.forEach(function(obj) {
    console.log(obj.field_name);
});
```

**Discuss:** What do the curly braces represent? What does the square bracket represent?

**Do:** Modify the [Weather Client Example](https://www.billmongan.com/Ursinus-CS375/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS375%2Fgh-pages%2Ffiles%2Freplit%2FWeatherClientExample.zip&title=Weather%20Client%20Example) to call this endpoint and, in a loop, print each day's date (`validt`) and temperature.

<details><summary>Speaker notes</summary>

Braces are an object (names with values). Brackets are an array (an ordered list). Let teams struggle with the loop for a few minutes before showing the pattern above.

</details>

## Paths into JSON

```json
{
    "response": { "version": "0.1" },
    "current_observation": {
        "display_location": {
            "city": "Philadelphia",
            "state": "PA",
            "latitude": "39.96150970",
            "longitude": "-75.19716644"
        },
        "temp_f": 76.5
    }
}
```

**Discuss:** What is the path to `longitude`? What is the path to `temp_f`?

Arrays add an index to the path:

```json
"forecast": {
    "txt_forecast": {
        "forecastday": [
            { "period": 0, "title": "Sunday", "pop": "30" }
        ]
    }
}
```

**Discuss:** What is the path to the first `title` element?

<details><summary>Speaker notes</summary>

Answers: current_observation.display_location.longitude, current_observation.temp_f, and forecast.txt_forecast.forecastday[0].title. The point is the habit of reading one level at a time.

</details>

## A RESTful Service

Launch the [RESTful Service Example](https://www.billmongan.com/Ursinus-CS375/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS375%2Fgh-pages%2Ffiles%2Freplit%2FRESTfulServiceExample.zip&title=RESTful%20Service%20Example). It stores items in a [MongoDB](http://mongodb.com) database.

**Do:**

1. Set up a MongoDB database, add a test user with a password, and allow access from any IP address. MongoDB gives you a connection string for the service.
2. Call the service from a Node.js program or a browser client.
3. Call it again with a REST client (Postman, the Advanced REST Client or `curl`) and compare the results.


The screenshots below show a post with form parameters, a post with an `application/json` Content-Type, a GET, the data store after posting, and the same calls from `curl`.

![Posting with form parameters](https://raw.githubusercontent.com/BillJr99/Ursinus-CS375/gh-pages/images/examples/restfulserviceexample/postman-restserviceexample.png)

![Posting with application/json Content-Type](https://raw.githubusercontent.com/BillJr99/Ursinus-CS375/gh-pages/images/examples/restfulserviceexample/postman-restserviceexample-contenttype-applicationjson.png)

![A GET request](https://raw.githubusercontent.com/BillJr99/Ursinus-CS375/gh-pages/images/examples/restfulserviceexample/postman-restserviceexample-get.png)

![The data store after posting data](https://raw.githubusercontent.com/BillJr99/Ursinus-CS375/gh-pages/images/examples/restfulserviceexample/mongodb-restserviceexample.png)

![Posting with cURL from the console](https://raw.githubusercontent.com/BillJr99/Ursinus-CS375/gh-pages/images/examples/restfulserviceexample/curl-restserviceexample.png)

![Performing an update with cURL](https://raw.githubusercontent.com/BillJr99/Ursinus-CS375/gh-pages/images/examples/restfulserviceexample/curl-restserviceexample-postputget.png)

**Discuss:** Which HTTP verb creates an item? Retrieves one? Updates one? Deletes one?

<details><summary>Speaker notes</summary>

Expect setup problems with the database user and the allowed IP address. Walk the room. Verbs: POST creates, GET retrieves, PUT updates, DELETE deletes.

</details>

## Verbs, Nouns and Design

**Discuss:**

- Why is POST used to create items while PUT updates them? Are they interchangeable?
- Suppose you want an action like `putOnSale`. Are endpoints usually nouns or verbs? How would you rework a sale into a CRUD endpoint?
- What is the advantage of separating the code into a model and a controller?

**Do:** Define a schema with an [array of sub-objects](https://mongoosejs.com/docs/2.7.x/docs/embedded-documents.html), then a schema with an [embedded sub-object](https://alexanderzeitler.com/articles/mongoose-referencing-schema-in-properties-and-arrays/).

<details><summary>Speaker notes</summary>

Endpoints name things, and the verb says what to do to them, so a sale becomes a change to an item (for example, a field on it). The model-controller split lets us change storage without changing the routes.

</details>

## Wrap-Up

**After class:** Continue with [RESTful Calls](liascript-cloud3-restfulcall.md).
