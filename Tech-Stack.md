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

#### Testing
All testing will be done with Pytest. First, we are most comfortable with Pytest and the other unit testing frameworks were rather similar and it did not seem beneficial to learn them given we would not gain much.

#### Container and build tools
Our team will use Docker as our choice of container. Our team only has experience with docker and make/cmake. Docker is very popular for this purpose. Using Docker will simplify some assumptions we need to make about the user's machine. More specifically, we don't need to assume it has any of our dependencies except Docker itself, which will manage our dependencies such as python, pip, and the packages we need to download for us. Moreover, since we get to choose which OS our docker image uses, we don't have to worry about what package manager is installed on the machine running our application.

We considered make/cmake to run the build, test, and run application commands, but after more consideration, it seemed to be another dependency we would have to potentially manage/install for the user. Instead we will use bash scripts. Although bash scripts don't track dependencies, it is okay since we are using Python which doesn't need to compile anything with make, so dependency management is not necessary. Although bash scripts may build an identical docker image at times, wasting resources, but this is a tradeoff we are willing to make since this does not break anything. Furthermore, Docker does cache builds. This may be something that needs to be addressed in the future if it is a big enough problem. But it is always easy to convert back to make files when we already have bash scripts.

However, what if the host's machine doesn't have bash on it? This is highly unlikely since most modern linuxs have bash as the default shell. But just to be safe, we *strictly* used shell scripting. Since bash is a superset of shell, all shell scripts will run on bash. This makes our build scripts highly compatible with many linux machines. What if the host's machine doesn't have shell on it? Well, this is a situation that is even less likely than the host's computer not having bash. This situation seems so unlikely that it didn't seem like something we needed to manage since the host's machine could be assumed to be running a modern linux. 


## WSGI - Web Server Gateway Interface
As per the flask framework's advice, we will not use the built-in WSGI bundled with flask when deploying the application to a "production" environment. According to [this](https://stackoverflow.com/questions/12269537/is-the-server-bundled-with-flask-safe-to-use-in-production) stack overflow post, it seems that the built-in WSGI server has three major flaws.

1. it can only handle on request at a time.
2. it has security issues, more specifically it allows shell injection attacks.
3. it doesn't scale well.

The first and second flaws are too much of an issue for us right now, but may be an issue in the future, when the application is deployed and can be accessed by multiple users at a time. The second issue is something that we cannot accept since it may cause our application to crash. Although we are not storing any data that should never be leaked, the possibility of shell injection in our application may cause all sorts of problems, and may even cause our application to return wrong data if the attacker can alter the csv file. For these reasons, we chose to use a production ready WSGI, gunicorn.

Other WSGIs were considered however, gunicorn seemed like the superior choice since it was easy to set up with our existing environment, it had very good documentation, and we did not need any of the advanced features other WSGIs may offer at the moment. 

## Nginx, the reverse proxy