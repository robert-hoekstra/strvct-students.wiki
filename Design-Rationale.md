# Prologue
Welcome to the Design Rationale of STRVCT, a web application made by students. Supported by WallScope.

## Linked Data is getting popular

![Linked Data Cloud Diagram](https://hangingtogether.org/wp-content/uploads/2014/08/LOD_Cloud_Diagram_as_of_September_2011-wikimedia.org_.png)
And it has been here for decades. Linked data is getting more and more popular among businesses. But why? Linked Data can be very complex and scary at first. But if you get to know the full potential of Linked Data, you'll see that Linked Data holds a tremendous amount of knowledge about organizations and businesses.

Linked Data has always been here for a while. However it is one of the forgotten technologies within the World Wide Web. It is still a vague sandboxing project for most developers. Visualizing Linked Data is still something that is considered experimental and therefore a standard for displaying such data is not yet been made.

# The Problem: Visualizing Linked Data
WallScope is a company based in Edinburgh. They work a lot with (linked) data. Their main goal is to create a structured vocabulary out of files, documents and all kinds of stuff that holds information. When it comes to knowledge within an organization. One will surely stumbleupon different kinds of information connected to each other. In other words: Data is related to each other in different ways.

Structuring the data into a structured vocabulary is not a problem anymore for WallScope. It is still time consuming however. And displaying the data is also a problem on it's own. Thus the developers of WallScope came with an concept that would relieve them from endlessly writing vocabularies. But also a tool that would help WallScope and their clients to understand their own Linked Data in a better way.

# Design Challenge
Considering the complexity of Linked Data that should be easy to understand and manage we came with the following challenge:

_How do we create a web application that makes Linked Data manageable and easy to understand?_
To solve this question we started to think in subquestions.

_What is Linked Data_
* What is a RDF Schema
* How is Linked Data Created
* How is Linked Data Structured

_How is the user going to manage Linked Data_
* How can the user add, edit or even delete Linked Data

_How do you visualize Linked Data (JSON-lD)_
* What tools are out there to visualize JSON-LD
* What are the best ways to visualize complex (large) datasets

## Progress
### Points of Improvement
Creating an environment in which the user created it's own TTL file.

> Design Decision: After a coaching talk with Laurens. Laurens told us that creating,manipulating structured vocabularies and visualizing that data are two complete different complex concepts. Therefore Laurens advised us to narrow the scope to visualizing the data. So we discussed that latter with WallScope and WallScope agreed. WallScope also indicated that their problem that needs to be solved is mainly the visualizing part. As they struggle with big datasets becoming to complex for the user to understand.
 
### Accomplishments 

We managed to understand what Linked Data is and how it can be created and used. WallScope supported us with an public API in which we could send requests to. The API provided us with a array of objects. Constructed out of a .ttl file that is uploaded to the API.

> Design Decision: 

At first it was our primary goal to structure the JSON-LD in a way that it became hierarchical of itself. A lot of concepts might share the same concept as a broader 'parent'. And it can also be the other way around of course. We managed to structure the data in a way that we could implement it in our Front-end section of the application.


# What is Linked Data
## Why do we use Linked Data
## RDF
## Triple Store
## How is the user going to manage Linked Data

# How to visualize Linked Data
## D3
## JSON-LD

# The Prototype
## STRVCT
## Uploading Data
## Visualizing Data
## Interaction
## CRUD

# Design Decisions
# Conclusion
## Future Improvements
# Sources
# Attachments
