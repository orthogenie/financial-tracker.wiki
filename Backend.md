# Decision Register: Backend Framework

Initially I was going to use C# ASP.NET Core as a learning exercise. But now that I think about it, it is probably overkill for this scope of this project.

It probably makes more sense to use something lightweight such as Express.JS to spin up a small server that will act as the interface between data and rendering. While ASP.NET Core would be better practice, at the end of the day I just need something to get data from my database and send it to my front end to render. This will also condence my application as I won't need to maintain a separate C# project. I also don't think I need that many microservices or middleware.

Both support MVC and REST, which are probably the two most important parts of this project. The fact that I can have the whole project in 1 language will probably make things easier too.

With that being said, I still want a strongly typed language, so I would be using Express with typescript.
