# Introduction

Welcome to the Frontier wiki! Here you'll learn how configure and use the Frontier framework.

But before you proceed, you should be familiar with the usage of %CSP.REST, if you don't know
how to create a simple %CSP.REST application, then it's recommended to learn about it from the 
[official documentation](https://docs.intersystems.com/latest/csp/docbook/DocBook.UI.Page.cls?KEY=GREST_preface).

You'll also need Caché 2016 or higher.

## Table of Contents

1.  Concept and guidelines
2.  Getting started
3.  Differences with %CSP.REST: What to do and what not to do
5.  The OnSetup and the context object: A brief overview
5.  Routes I: Replying to http requests
7.  Routes II: Handling and enforcing errors
8.  Routes III: Mixing output types (marshalling)
9.  Routes IV: Disabling the strict mode
11. Routes V: Considerations about using Map.
12. Arguments I: Identifying route or query parameters.
13. Arguments II: Understanding how typing works
14. Arguments III: Defining default values
15. Arguments IV: Variable arity
16. Arguments V: Validations and gotchas
17. Payloads I: The %DynamicObject argument
18. Payloads II: The %DynamicArray argument
19. Payloads III: The UNMARSHALL parameter
20. Files API I: Serving files
21. Files API II: Handling uploads
22. SQL API I: Using SQL queries
23. SQL API II: Using named queries
24. SQL API III: Introducing the inline query builder
25. Authentication I: Protecting your routes
26. Authentication II: How strategies work
27. Authentication III: Enforcing a named strategy to a route
28. Authentication IV: Removing an authentication from a route
29. Authentication V: Implementing custom strategies
30. Reporter I: Sending an notification when an error happens
31. Reporter II: How notifications work
32. Reporter III: Implementing a reporter
33. Property formatters: Setting up a naming convention
34. Shared object: Same data over all router methods