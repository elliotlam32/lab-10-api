# Lab 10: Knowledge check

**Take the screenshot for question 1, and answer question 2 below it, in your own words, in one to three sentences.** Replace the `...` below **Your answer:** with your text.

## 1. From the URL to the function

A classmate calls `${API}books/pg74.txt` and gets an error. To help, you need to know which Lambda function answered the request. In the **AWS Console**, open **API Gateway** → **APIs** → `book-analyzer` → **Resources**, click the `GET` method under `/books/{key}`, and look at its **Integration request**: the setting that tells API Gateway where to pass the request.

Take a screenshot that shows the integration request and the Lambda function it names, and save it as `results/api-gateway.png`.

## 2. Which Lambda function answers the request?

Name the Lambda function from your screenshot. Why did Chalice create this function instead of using `book-analyzer-dev-analyze_new_book` from Lab 07?

book-analyzer-dev answers the request because it's the function behind all the @app.route handlers (index(), list_books(), get_book() and page()), while book-analyzer-dev-analyze_new_book is the Lab 07 function and only handles the @app.on_s3_event handler. Chalice created a new function for the API because the two are triggered by different things: an S3 upload sends an event notification to book-analyzer-dev-analyze_new_book, while a curl request goes through API Gateway, which forwards every route to book-analyzer-dev. Chalice puts all the route handlers into one shared function, while the S3 event handler keeps its own function.
...
