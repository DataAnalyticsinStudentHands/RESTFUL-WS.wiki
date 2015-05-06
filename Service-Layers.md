## Introduction

The service layer is comprised of two pieces: an interface and the implementation. In addition to the usual benefits of using an interface/implementation pair, Spring Security allows us to perform access control inside the service interface.

A resources method will call a service layer method via the interface, passing POJOs into the service layer.  The service layer then can perform any operations necessary on the data and then can do any combination of the following: return data back to the resource layer for transmission to the client and/or it can access methods of the DAO layer to manipulate the database.

## The Service Interface

### Access Control

We utilize Spring Security to protect data from unauthorized access.  We will be referencing  .../Service/SampleObjectService.java

#### Restrict Access 

The first use case of ACLs is to prevent access to data that a client does not have permission to read.  By default the permissions required are checked against the permissions granted to the currently authorized user.

    @PostAuthorize("hasPermission(#returnObject, 'read')")
    public SampleObject getSampleObjectById(Long id) throws AppException;

The PostAuthorize tag is used to perform access control after the method has been executed, particularly useful for read operation.   The tag accepts a string parameter which is evaluated as a boolean expression.  In this case it looks at the object being returned from the database (#returnObject) and checks if the currently authenticated user has the 'read' permission.

Another similar tag is the PostFilter.

    @PostFilter("hasPermission(filterObject, 'READ')"
    public List<SampleObject> getSampleObjects(int numberOfSampleObjects, Long startIndex) throws AppException;

PostFilter will read through the returned collection(filterObject) and removed any objects which the current user doesn't have the required permission (in this case READ)

For more information about built in security annotations please see http://docs.spring.io/spring-security/site/docs/3.0.x/reference/el-access.html