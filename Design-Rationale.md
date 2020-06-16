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

We managed to understand what Linked Data is and how it can be created and used. WallScope supported us with an public API in which we could send requests to. The API provided us with a array of objects. Constructed out of a .ttl file that is uploaded to the API. So we could focus more on the visualizing part of the product. Rather than the CRUD functionality of the product.

A more in depth explanation of our design and product can be read in the following part of the Design Rationale

> Design Decision: At first it was our primary goal to structure the JSON-LD in a way that it became hierarchical of itself. A lot of concepts might share the same concept as a broader 'parent'. And it can also be the other way around of course. We managed to structure the data in a way that we could implement it in our Front-end section of the application.


# What is Linked Data
Linked Data is a way of storing data in a set. Linked data contains all kinds of objects. Those objects are called concepts. Concepts contain several properties like: URI, note, broader concept, related concepts etc.

## Why do we use Linked Data
Linked Data becomes interesting when multiple computers within an infrastructure can share and read their collective linked data. That way computers can add and query data from different locations for different purposes. Thus creating a very rich and valuable infrastructure of information.

## RDF
The Resource Description Framework is a framework that started in 1999. It is a semantic web standard to give meta-descriptions to objects that need to fit the linked Data structure. The meta-description of an object makes up the semantic value of it's position within the dataset. This description is also called a Triple. More about Triples in the next section.

## Triple Store
What makes RDF so strong within linked data is that it is build out of triples. Those triples consist of an object, predicate and a subject. Those three values tell the computer how the object is related to the subject.
An object can be a parent, sibling or child concept of the subject. Thus if A is parent of B. B is child of A. This kind of logic makes linked data so powerful.

## How is the user going to manage Linked Data
Because WallScope offered us some ways to work with data we could focus more on the visualizing part of the data. Thus at first we added a check if there is already data uploaded. If so, the data will get rendered into a visualisation. However, if there is no data present we want to give the user the ability to upload the data.
Data needs to be uploaded in a .ttl syntax

> Design Decision: For the duration of the project we focussed on complete datasets and visuals. Thus some functionality like creating, editing, and deleting complete or nodes from the dataset has been left aside.
We are working on it within the last week of the project.

# How to visualize Linked Data
Visualizing Linked Data is a pretty complex problem. Because one has to determine how to display the data. There has to be some kind of structure that is more easy to oversee. We ended up by recursively check if concepts share the same parent concept. Then we nest those concepts in the parent concept. Thus creating a hierarchy consisting of 1 parent node splitting up in multiple children that in their turn can be parents as well.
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
