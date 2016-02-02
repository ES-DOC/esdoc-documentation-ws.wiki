## Overview

The ES-DOC web-service API is designed to support ES-DOC tools and also tools developed by 3rd parties.  The API, currently at version 2, is a set of relatively simple web-service end-points that can be invoked from both a browser and scripts. 

The ES-DOC API supports 3 types of operation:  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Search** - supports the resolution of various identifiers to project specific documentation;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Publish** - supports remote documentation creation, retrieval, update and deletion.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Compare** - supports download of documentation metadata appropriate for delivering comparison use cases.  

## Search  
The ES-DOC Search web-service API exposes a single HTTP GET endpoint:  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_http://api.es-doc.org/2/document/search_  

### Search facets  

Facets are passed as URL query parameters.  The following URL query parameters **must be supplied for each search**:  

**project**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: project identifier;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_whitelist_: see list of available projects [here](http://search.es-doc.org/).   
**encoding**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: encoding identifier;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_whitelist_: html | json | xml.  
**timestamp**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: integer timestamp when client invoked search endpoint;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
**searchType**    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: type of search being performed;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_whitelist_: drs | externalid | id | name  
**ontology**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: documentation ontology identifier;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_whitelist_: cim.1 | cim.2    
**language**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: documentation language code;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_default_: en  
**onJSONPLoad**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: name of JSONP callback function;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: false;  

The other URL parameters differ according to search type:
### searchType = drs  
**drsPath**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: / delimited string of directory syntax structure (DRS) elements;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  

### searchType = externalid
**externalID**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: an external identifier used to resolve one or more documents;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
**externalType**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: type of external identifier used to resolve one or more documents;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  

### searchType = id
**id**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: document idenftifier;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
**version**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: document version;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  

### searchType = name 
**name**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: document name;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
**type**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: document type;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
**institute**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: institute associated with document;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: false;  

 ## Publish
The ES-DOC Publish API is RESTful and supports 3 endpoints:  

1.  [http://api.es-doc.org/1/publish](http://api.es-doc.org/1/publish)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_desciption_: document collection endpoint.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_supported http verbs_: POST  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;note: new documents are POSTed to this endpoint.  

2.  [http://api.es-doc.org/1/publish/{id}](http://api.es-doc.org/1/publish/{id})  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_desciption_: document instance endpoint.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_supported http verbs_: GET, DELETE, HEAD  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;note: existing document is retrieved, deleted via this endpoint.  

3.  [http://api.es-doc.org/1/publish/{id}/{version}](http://api.es-doc.org/1/publish/{id}/{version})  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_desciption_: document version endpoint.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_supported http verbs_: GET, DELETE, HEAD  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;note: existing document version is retrieved, deleted via this endpoint.  

**NOTE - the publishing endpoint is currently available in test mode only until relevant security policies are agreed upon by ES-DOC partners.**

## Compare
The ES-DOC Compare API does not expose an endpoint  It makes available data in json/jsonp formats so that 3rd parties can build alternative comparators.  The setup data is available [here](https://github.com/ES-DOC/esdoc-static/tree/master/data).  The setup data files are named according to the following convention:  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**compare.setup.{project-code}.{comparator-type}.json**.

## Client Tools

The API can be accessed using the **pyesdoc** library:  

* **installation**: pip install pyesdoc
* **source code**: https://github.com/ES-DOC/esdoc-py-client  

If you have further questions please contact ES-DOC.  