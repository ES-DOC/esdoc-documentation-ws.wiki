## Overview

The ES-DOC web-service API is designed to support ES-DOC tools and also tools developed by 3rd parties.  The API, currently at version 2, is a set of relatively simple web-service end-points that can be invoked from both a browser and scripts. 

The ES-DOC API supports 3 types of operation:  

1. **Search** - supports the resolution of various identifiers to project specific documentation;  
2. **Publish** - supports remote documentation creation, retrieval, update and deletion.  
3. **Compare** - supports download of documentation metadata appropriate for delivering comparison use cases.  

## Search  
The ES-DOC Search web-service API exposes a single HTTP GET endpoint:  _http://api.es-doc.org/2/document/search_.  Search facets are passed as URL query parameters.  

The following URL query parameters are standard and **must be supplied for each search**:  
1. **project**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: project identifier;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_whitelist_: see list of available projects [here](http://search.es-doc.org/).   
2. **encoding**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: encoding identifier;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_whitelist_: html | json | xml.  
3. **timestamp**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: integer timestamp when client invoked search endpoint;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
4. **searchType**    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: type of search being performed;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_whitelist_: drs | externalid | id | name  
5. **ontology**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: documentation ontology identifier;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_whitelist_: cim.1 | cim.2    
6. **language**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: documentation language code;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_default_: en  

The other URL parameters differ according to search type:
### documentByDRS
1. **language**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: document language identifier;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_whitelist_: [see ISO 639-1 codes](http://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)  
2. **encoding**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: document encoding type;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_whitelist_: json | xml | xml-metafor-cim-v1;  
3. **ontology**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: document ontology;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_whitelist_: cim.1;  
4. **drsPath**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: / delimited string of directory syntax structure (DRS) elements;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  

### documentByExternalID
1. **language**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: document language identifier;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_whitelist_: [see ISO 639-1 codes](http://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)  
2. **encoding**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: document encoding type;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_whitelist_: json | xml | xml-metafor-cim-v1;  
3. **ontology**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: document ontology;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_whitelist_: cim.1;  
4. **externalID**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: an external identifier used to resolve one or more documents;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
5. **externalType**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: type of external identifier used to resolve one or more documents;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
6. **typeWhiteList**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: list of document types to include in search result;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: false;  
7. **typeBlackList**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: list of document types to exclude in search result;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: false;  

### documentByID
1. **language**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: document language identifier;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_whitelist_: [see ISO 639-1 codes](http://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)  
2. **encoding**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: document encoding type;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_whitelist_: json | xml | xml-metafor-cim-v1;  
3. **ontology**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: document ontology;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_whitelist_: cim.1;  
4. **id**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: document idenftifier;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
5. **version**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: document version;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  

### documentByName
1. **language**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: document language identifier;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_whitelist_: [see ISO 639-1 codes](http://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)  
2. **encoding**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: document encoding type;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_whitelist_: json | xml | xml-metafor-cim-v1;  
3. **ontology**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: document ontology;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_whitelist_: cim.1;  
4. **name**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: document name;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
5. **type**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: document type;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
5. **institute**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: institute associated with document;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: false;  

### se1
1. **documentLanguage**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: document language identifier;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_whitelist_: [see ISO 639-1 codes](http://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)  
2. **documentType**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: document type identifier;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
3. **documentVersion**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_description_: document type identifier;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_required_: true;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_whitelist_: all | latest | a positive integer;
4. **institute**  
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