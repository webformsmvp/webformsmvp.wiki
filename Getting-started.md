## Overview

Web Forms MVP is best understood in context with [ASP.NET Web
Forms](https://docs.microsoft.com/aspnet/web-forms/) and [ASP.NET
MVC](https://docs.microsoft.com/aspnet/core/mvc/).

Let's assume you have an old ASP.NET Web Forms site that you'd like to move to
MVC (perhaps all the way up to ASP.NET Core MVC ultimately). You've found that
[migration
guides](https://docs.microsoft.com/en-us/archive/msdn-magazine/2013/march/asp-net-migrating-asp-net-web-forms-to-the-mvc-pattern-with-the-asp-net-web-api)
assume a healthier starting point than you're facing. In your situation you have
a nest of business logic and display logic riddled with deep assumptions of the
underlying framework.

Web Forms MVP allows you to keep Web Forms (for now) but superimpose MVC-like
structure. You can separate and unit test the business logic, positioning
yourself ready for switching out the underlying framework with minimal fuss.

In Web Forms, the ASPX page receives the HTTP request, invokes the business
logic, renders the page markup and returns the response. This is a lot of
responsibility for one class. In particular, having business and display logic
in the same place results in those two separate concerns becoming conflated over
time.

ASP.NET MVC divides these responsibilities up: the controller invokes the
business logic, then populates the model with the resulting data; the view
renders the page, populating placeholders in the markup with the data from the
model. The controller also orchestrates the sequence of actions: it receives the
request and issues the response.

ASP.NET MVC's structure does not map directly to ASP.NET Web Forms because an
ASPX page has both view responsibilities (page rendering) and controller
responsibilities (request/response handling). Web Forms MVP accepts that Web
Forms - acting as the View - has these two responsibilities, but recognises the
value in breaking out business logic invocation into another class and returning
the result of that invocation to the View in a Model. This other class isn't a
Controller though, because it doesn't orchestrate the sequence of actions;
instead, we call this class the Presenter.

[![Communication diagram comparing MVC, Web Forms and Web Forms MVP](https://user-images.githubusercontent.com/773389/115446148-e197ff00-a26a-11eb-9fd8-31e7330f328a.png)](https://user-images.githubusercontent.com/773389/115446148-e197ff00-a26a-11eb-9fd8-31e7330f328a.png)

Web Forms MVP brings a Model-View-Presenter structure to ASP.NET Web Forms.

## In detail

In podcast "[A different way to do ASP.NET WebForms with
WebFormsMVP](http://www.hanselminutes.com/202)", Scott Hanselman of
[Hanselminutes](http://www.hanselminutes.com) sits down with Tatham Oddie to
talk Web Forms MVP. This is a wonderful starting point.
