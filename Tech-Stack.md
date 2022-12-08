## Our Tech Stack
Our team intends to use Python for the back end business logic, SQLite for the back end database, and React for the front end (If we end up having time for an interactive front end). For unit testing, we will use Pytest and for containers, we will use Docker.

#### Backend
In terms of the back end business logic, we needed a language that would facilitate handling, transforming and potentially doing calculations on large set of data. We chose Python since there are many Python libraries that are focused on data analysis and transformation such as pandas and sci-kit learn. When looking at other data analysis oriented tech stacks, Python seemed to be one of the most dominant forces. We did consider disadvantages like the fact that Python has poorer performance than other languages like Java and C++. But since the scale of this project wasn't that large, it wouldn't be too much of an issue. Another disadvantage that Python is dynamically typed which could cause more bugs that compiled languages would normally catch. However, this problem could be mitigated with some type annotations.

Some other options we had were: 
 - R since it has a more seamless integration with many data science packages, including ones that are better for visualizing data. However, the team is mostly inexperienced with using R.
 - Java/Kotlin since this is a very popular tech stack for many Android applications and web applications. It is statically typed and has a lot of tools for object oriented programming like interfaces. However, it does not necessarily have an advantage over Python for data analysis.
 - Javascript since it is great for web development and is used a lot in the industry. It would also give us a common language for the front and back end. But, like Java, it does not have any significant advantages in regards to data analysis.
 - Go since this is also another relatively common option and we have seen other projects using this like [mergestat-lite](https://github.com/mergestat/mergestat-lite) and [litestream](https://github.com/benbjohnson/litestream). But it isn't exceptionally good at working with data and analyzing data. Moreover, our team was not as experienced with Go.

#### Database
We chose SQLite as it was small, easy to set up, and has a built in integration with Python. Another big reason is that it is local. If someone else changes their database, we should not need to update any others, so databases do not need to be synchronized. For the scope of this project, we don't need a large server for a database which would take more time to set up and manage. In a lot of projects we have seen, local databases were handled with SQLite.

#### Front end/visualization
Our choice for front end technology is React. We had 3 big choices that were very common in many projects we came across or knew of: React, Angular, Vue. These choices would make it simpler to develop a web application rather than HTML + CSS + JavaScript. All are not super different from each other but for our purpose Angular may be too much overhead. Since the scope is small, we do not need to use a full on framework. Between React and Vue, we tried looking for which had more support for displaying graphs and charts. For example, Reach had: [react-charts](https://canvasjs.com/react-charts/) and [recharts](https://github.com/recharts/recharts) and Vue had: [vue-chartjs](https://vue-chartjs.org/guide). We found a richer collection of potentially useful libraries with React. Paired with our team's prior experience with it, we decided to choose it.  

In terms of language React, we were deciding between plain Javascript and Typescript. We noted some very useful features of Typescript such as typecasting/static typing, and defining custom classes which would make the code much more readable. Though the main advantage of Javascript is that everyone already knew it and did not have to learn anything new. If we had more time to learn, the advantages of Typescript would be very appealing, but since we were all overwhelmed with other classes and assignments, we decided to stick with Javascript since it was what we were most comfortable with.

#### Testing
All testing will be done with Pytest. First, we are most comfortable with Pytest and the other unit testing frameworks were rather similar and it did not seem beneficial to learn them given we would not gain much.

#### Container and build tools
Our team will use Docker as our choice of container. Our team only has experience with docker and make/cmake. Docker is very popular for this purpose. Using Docker will simplify some assumptions we need to make about the user's machine. More specifically, we don't need to assume it has any of our dependencies except Docker itself, which will manage our dependencies such as python, pip, and the packages we need to download for us. Moreover, since we get to choose which OS our docker image uses, we don't have to worry about what package manager is installed on the machine running our application.

We considered make/cmake to run the build, test, and run application commands, but after more consideration, it seemed to be another dependency we would have to potentially manage/install for the user. Instead we will use bash scripts. Although bash scripts don't track dependencies, it is okay since we are using Python which doesn't need to compile anything with make, so dependency management is not necessary. Although bash scripts may build an identical docker image at times, wasting resources, but this is a tradeoff we are willing to make since this does not break anything. Furthermore, Docker does cache builds. This may be something that needs to be addressed in the future if it is a big enough problem. But it is always easy to convert back to make files when we already have bash scripts.

However, what if the host's machine doesn't have bash on it? This is highly unlikely since most modern linuxs have bash as the default shell. But just to be safe, we *strictly* used shell scripting. Since bash is a superset of shell, all shell scripts will run on bash. This makes our build scripts highly compatible with many linux machines. What if the host's machine doesn't have shell on it? Well, this is a situation that is even less likely than the host's computer not having bash. This situation seems so unlikely that it didn't seem like something we needed to manage since the host's machine could be assumed to be running a modern linux. 


## WSGI - Web Server Gateway Interface
As per the flask library's advice, we will not use the built-in WSGI bundled with flask when deploying the application to a "production" environment. According to [this](https://stackoverflow.com/questions/12269537/is-the-server-bundled-with-flask-safe-to-use-in-production) stack overflow post, it seems that the built-in WSGI server has three major flaws.

1. it can only handle one request at a time.
2. it has security issues, more specifically it allows shell injection attacks.
3. it doesn't scale well.

The first and third flaws are not too much of an issue for us right now since we don't plan on deploying the application, but may be an issue in the future, when the application is deployed and can be accessed by multiple users at a time. The second issue is something that we cannot accept since it may cause our application to crash. Although we are not storing any data that should never be leaked, the possibility of shell injection in our application may cause all sorts of problems, and may even cause our application to return wrong data if the attacker can alter the csv file. For these reasons, we chose to use a production ready WSGI, gunicorn.

Other WSGIs were considered however, gunicorn seemed like the superior choice since it was easy to set up with our existing environment, it had very good documentation, and we did not need any of the advanced features other WSGIs may offer at the moment. 

Gunicorn also has the option of having multiple workers and threads, which allow for multiple requests to be processed at a time, faster, and in parallel.
We chose to set up Gunicorn with a single worker and thread. Why? Because we do not need the extra workers and threads, these are just extra load on the server. Our backend is *fast enough* at the moment, each request is small and quick. What this means is that requests will hardly block other requests (no benchmarks yet so you'll have to trust me on this). Since it is expected that a single client will be using our application at any given time (since we are not deploying it) then one worker and thread is more than enough to give the user a fast and seamless experience with our application. This number can also be easily adjusted and experimented with in the future if performance issues are severe, we will not prematurely optimize, it's just not worth the effort yet for a simple project like this.

## Nginx

What is Nginx? [See Here](https://www.nginx.com/resources/glossary/nginx/). tldr; It is basically software that serves as a webserver, reverse proxy, load balancer, cache and mail server. It makes our application faster and more scalable when deployed.

What would we be using nginx for? The only reason we would use nginx at the moment is as a reverse proxy. This would allow our frontend and backend to be treated as if they were on the same domain. This allows the frontend to just send requests to it's own domain for data from the backend.

Nginx has very good compatibility with docker and docker compose, and seems easy to set up with our current codebase.

*However,* We do not need any of the other features that this software provides at the moment. 

1. At the moment, there are no plans of deploying our application. This seems out of the scope of the project, and will add a lot of complexity onto the existing project. Since we are not planning on deploying the application, then there is no need for load balancing at all, and even if we were deploying our application, load balancing is a lot of unnecessary complexity that we do not need to worry about for the project.
2. Speed is not a concern *yet*. Seriously, it's not. If speed was the primary concern of our project, then python would not have been the language chosen to write the whole backend in. If speed was a concern, then we would not be configuring our WSGI (webserver) to use only a single thread and worker.
3. There is a work around that we can currently use to address our need for the reverse proxy: we can simply just pass a url to our frontend instead. This makes the use of nginx not necessary for our use case.

Another argument for using nginx could be that it provides logging for the application. This would allow for a single source of truth for all logs, which is great for us since our backend and frontend are separated, and thus their logs are as well. However, docker does a pretty good job logging errors in a single place (the terminal) and that is good enough for us now.

Since there is no compelling reason to use nginx just yet, we will not. Should we need this in the future, we have put ourselves in a spot where the integration process should be seamless and painless (hopefully).

## Cypress for e2e testing

Cypress was our choice for an end to end testing framework. Why? Well, let's first consider some of the possible contenders. There was Playwright, Puppeteer, and the classic Selenium. The main reason we chose Cypress as our end to end testing framework was because of how easy it was to set up with our already existing frameworks and infrastructure. Cypress works very well with our CI/CD pipeline, and integrates seamlessly with our existing docker compose set up. Selenium was not chosen because it was a lot more complex to set up and use than cypress. Cypress also had very good documentation which made the integration process a lot easier. Playwright is a rather new framework and as a result, naturally has less resources from the community and may be missing some features that are crucial to us, so it was not chosen. Cypress also have a very user friendly user interface, and allows for component testing, which is pretty useful since we were using react to create the frontend. Using Cypress we would be able to test each component individually. For these reasons, Cypress was our end to end testing framework of choice.

## Logging strategies

In terms of logging strategies, there was some debate over whether or not logs should all be put in a single file, or separated into timestamped files based on run date.

We considered the pros and cons of both options. 

Logging in a single file makes the logs easier to query since everything is in one place. You don't need to jump from file to file. Furthermore, an error that occurs right now, might not be caused by anything from the current run of the program. As a result, it might be better to keep all logs in a single file so that we do not restrict ourselves to looking at the a single run of the program each time.

For logging in multiple files, it makes it easier to find what you are looking for. The log files will be time stamped, which allows us to find the log file for any particular date. Furthermore, it only contains logs for a single run, and thus makes it a lot easier to look through a single file, and find what you are looking for. There is no "garbage" (logs that you don't care about since it's not contributing to the problem). Furthermore, you won't have a single very large file, which may be a problem in the future since it could be slow to query through.

Since logging in a single file did not provide any major benefits over logging in multiple files, we chose to log in multiple files since it would make the job of debugging and looking through logs easier on the developer.

## The JavaScript Programming Language

In terms of language React, we were deciding between plain Javascript and Typescript. We noted some very useful features of Typescript such as typecasting/static typing, and defining custom classes which would make the code much more readable. Though the main advantage of Javascript is that everyone already knew it and did not have to learn anything new. If we had more time to learn, the advantages of Typescript would be very appealing, but since we were all overwhelmed with other classes and assignments, we decided to stick with Javascript since it was what we were most comfortable with.