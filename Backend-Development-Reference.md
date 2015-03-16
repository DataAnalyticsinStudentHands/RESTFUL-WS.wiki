# Introduction

This page of the wiki is intended to assist backend developers with understanding the design strategies we've used to create this generic and flexible backend and how to extend this code base for a new project.  

# Architecture

Every project extended from this code base is built using a similar architecture.  Please note that we have developed our own flavor of terminology for these layers but for internal purposes it is useful to refer to them the same way.  Simply put our RESTful backends each have: 

1. a resource layer which accepts requests and returns responses with useful HTTP status codes, JSONs and files when appropriate 
1. a service layer where application logic is implemented 
1. a DAO layer which formulates queries to read, write and delete objects in the database. 

### The Resource Layer

