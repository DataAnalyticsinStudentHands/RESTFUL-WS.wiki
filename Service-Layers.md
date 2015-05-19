## Introduction

The service layer is comprised of two pieces: an interface and the implementation. In addition to the usual benefits of using an interface/implementation pair, Spring Security allows us to perform access control inside the service interface.

A resources method will call a service layer method via the interface, passing POJOs into the service layer.  The service layer then can perform any operations necessary on the data and then can do any combination of the following: return data back to the resource layer for transmission to the client and/or it can access methods of the DAO layer to manipulate the database.

