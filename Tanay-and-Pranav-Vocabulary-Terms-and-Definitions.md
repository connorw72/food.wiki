# Binary/Hexadecimal, Bit, Nibble, Byte
Binary is a 2 digit number system that computers used to process data (1s and 0s).
The lowest binary digit is a bit, and there are 8 bits in a byte.
Binary physically represents an on/off switch.
For each binary digit, there is a decimal place that is 2x.
Nibble is 4 bits; Hexadecimal is a group of 4 bits.
Hexadecimal is a base 16 system to simplify the representation of binary sequences.

![Screen Shot 2022-01-19 at 9 59 00 PM](https://user-images.githubusercontent.com/60719508/150282106-67e7f28c-5101-446c-b96a-f6616ff93909.png)
![Screen Shot 2022-01-19 at 10 01 15 PM](https://user-images.githubusercontent.com/60719508/150282360-8bc4a8bf-cc2f-4fb1-95c9-44557ffd9d59.png)



# Data, Data Abstraction
In python, we can achieve abstraction by using classes and interfaces that are abstract. A class consists of one or more abstract methods. They usually don’t contain their implementation.
An example of abstraction in python is when we hide the real implementation of an application from the user and emphasize only the part in which they are using it.

<img width="699" alt="Screen Shot 2022-01-19 at 10 32 40 PM" src="https://user-images.githubusercontent.com/60719508/150285840-23d6e31f-8966-4626-93ce-f95d339316ba.png">

<img width="358" alt="Screen Shot 2022-01-19 at 10 33 15 PM" src="https://user-images.githubusercontent.com/60719508/150285916-d5ad012a-be20-450a-975a-5b4d664042ea.png">



# Lossless/Lossy Compression
This is when the compression restores the large files to its original form with loss of some data which can be considered as not as noticeable, whereas the lossy compression makes sure that the original is restored without any loss of data.
JPEG is an example of lossy compression as the file loses some data but most of it is restored to the original.

![Screen Shot 2022-01-19 at 10 32 13 PM](https://user-images.githubusercontent.com/60719508/150285777-f4dd56fc-9d1a-4e50-8213-0570ecb947a7.png)



# Metadata
This is a library that provides access to different installed packages within metadata.
This is built through the Python import system and replaces similar functionality in the entry point API and through the metadata API.

![Screen Shot 2022-01-19 at 10 31 42 PM](https://user-images.githubusercontent.com/60719508/150285713-b7c6e13c-fcca-4746-a6d3-61dd3bf21455.png)


# Computer Network, Parallel/Distributed computing
Computer network is where multiple computers are connected in order to electronically communicate data. It is done through common communication protocols.
Parallel/distributed computing is where two or more computers each perform numerous tasks and are able to share data by staying connected over a network.

![Screen Shot 2022-01-20 at 12 22 43 PM](https://user-images.githubusercontent.com/89223545/150416199-b2366e43-78ed-48a4-8d67-7478ab65bfbc.png)


# Protocol, TCP/IP, HTTP, GET, POST
Network protocol is a set of rules that allow devices to transmit and receive data on the same network. It breaks down large/complex processes and allows computers to practically communicate with each other. 
HTTP is a type of protocol that runs on the TCP/IP protocol. It connects local network servers to Web servers on the internet, sending HTML pages back and forth, which allows users to interact. 
GET is a specific method that determines how form data is submitted to a server. The form data, through the method GET, is called to the url of the server, with POST being another method where it requests the parameter in a message body.


# Library, Dependencies, Import
Collections of prewritten code and a suite of data that helps users compile, build, and execute programs/applications. It’s a collection of files, programs, script paths, and functions that make the application easier for users to use.
Dependencies are where objects use a function of another object in order to run and execute a program; one form of this is data dependencies, which use a piece of software that relies on another one.
Import requests from a library or different programs into the one you are using. This allows you to export or save a file so that you can use that program in your own.

![Screen Shot 2022-01-19 at 10 02 08 PM](https://user-images.githubusercontent.com/60719508/150282477-627cf88d-cbaf-4053-baa6-a8e9db8562e1.png)



# Web API, REST, FETCH, Async, Request, Response
Web API’s pull data from databases and sources in order to provide an interface for users on the server.

![Screen Shot 2022-01-19 at 10 30 22 PM](https://user-images.githubusercontent.com/60719508/150285572-294cec05-c686-4997-b0c1-5f496c507202.png)

REST API is where the server is constantly pulling the same resources and data from the databases.



Fetch is an asynchronous request that “fetches” the data from the database.

![Screen Shot 2022-01-19 at 10 29 37 PM](https://user-images.githubusercontent.com/60719508/150285494-a80137f6-974c-490c-84be-07ae32bb2df2.png)

Async request will automatically update the data by constantly pulling from the database.



# Blueprints
It can have both templates static files, and views that are connected with the routes run.
It is usually an extension that is used for building rest API’s.
It also helps to simplify the jobs of applications and provide central operation for flask extensions to be registered within the application

![Screen Shot 2022-01-19 at 10 03 02 PM](https://user-images.githubusercontent.com/60719508/150282576-d7bccb34-402a-4ea2-8a8c-ebe5a4deffcf.png)

![Screen Shot 2022-01-19 at 10 03 57 PM](https://user-images.githubusercontent.com/60719508/150282689-c329e2bc-67f7-4a12-91a7-f2383d07d83a.png)



# MVC
MVC stands for Model View Controller.
This also helps to manage the data and also to define rules within the application.

**Model**

Model code helps update new data and information from the database.


**View**

View is basically the front-end of code that displays the updated data.


![Screen Shot 2022-01-19 at 10 26 19 PM](https://user-images.githubusercontent.com/60719508/150285108-f437760f-71f3-41f0-b999-86cb23babe23.png)

![Screen Shot 2022-01-19 at 10 26 51 PM](https://user-images.githubusercontent.com/60719508/150285162-5dd3ea1a-a31d-4083-964d-4cac9092af0d.png)



**Control**

Control is where you create new databases under CRUD.


# Code Sequence, Procedures/Functions, Procedural Abstraction

**Code Sequence**

Code sequences are the structure of programs or algorithms that are executed

**Procedures/Functions**

Procedures/Functions are pieces of programs that perform individual tasks

**Procedural Abstraction**

Procedural Abstraction is where we construct programs using methods, classes, and variable parameters when we don’t know how the action will be implemented.

# OOP, Class, Attribute, Method, Object

**OOP**

OOP (Object-oriented Programming) is a model where software is implemented around the use of objects and data



**Class, Attribute, Method, Object**

Class is a blueprint or definition of the object, while the attributes are the variables/parameters of the class with the methods being the basic procedures and functions of the program

![Screen Shot 2022-01-19 at 10 27 34 PM](https://user-images.githubusercontent.com/60719508/150285261-a6df3266-373f-4643-8f5e-9f3759a8750b.png)

![Screen Shot 2022-01-19 at 10 28 07 PM](https://user-images.githubusercontent.com/60719508/150285323-eaefb290-9aa7-474f-ba13-fb3d817b326f.png)


# CRUD
Create, Read, Update, Delete. This acronym involves the process of storage application.

**Create**

Create is where data and information are added to the database.

![Screen Shot 2022-01-19 at 10 13 12 PM](https://user-images.githubusercontent.com/60719508/150283671-5d89e7e1-6ac4-4bdf-b77a-de3d81dd447e.png)

**Read**

Read is where the data is displayed after being retrieved from the database.

![Screen Shot 2022-01-19 at 10 12 56 PM](https://user-images.githubusercontent.com/60719508/150283636-d4f8a019-31d3-49e6-9210-ac7c6de6d8d7.png)


**Update**

Update allows for the constant updating of data from the database source.

![Screen Shot 2022-01-19 at 10 12 02 PM](https://user-images.githubusercontent.com/60719508/150283544-a3cb21a6-94e5-4b1a-8b8c-277381ed0049.png)

**Delete**

Delete removes any of the unnecessary data from the database.

![Screen Shot 2022-01-19 at 10 12 32 PM](https://user-images.githubusercontent.com/60719508/150283605-35786060-e9e2-4fd0-9bb4-c341b3a3274e.png)


# Sort, Search-Linear/Binary
Sort is where items are reorganized in a specific order, which can help with a linear search that involves checking all the elements of a list.
Similarly, binary search is where the list of data is divided in half until the data needed is achieved.

![Screen Shot 2022-01-19 at 10 35 05 PM](https://user-images.githubusercontent.com/60719508/150286120-cc97b191-76b7-4afa-83ed-461898d7432a.png)

