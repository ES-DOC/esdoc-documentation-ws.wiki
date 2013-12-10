## Overview

The ES-DOC API has been designed not only to support the set of tools developed and maintained by the ES-DOC team but also, overtime, to support tools developed by 3rd parties.  The API, currently at version 1, is a set of relatively simple web-service end-points that can be invoked from both a browser and scripts. 

The ES-DOC API supports 3 types of operation:
1. Search - supports the resolution of various identifiers to project specific documentation;
2. Publish - supports remote documentation creation, retrieval, update and deletion.
3. Compare - supports download of documentation metadata appropriate for delivering comparison use cases.

## Search  
The ES-DOC Search API exposes a single faceted endpoint:  _http://api.es-doc.org/1/search_.  This endpoint supports the HTTP GET verb and the JSONP protocol.  Search facets are passed as URL query parameters.  

The following parameters are standard and mandatory:  
1. **project**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**description**: project identifier;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**required**: true;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**whitelist**: cmip5, dcmip-2012, qed-2013, cordex.   
2. **timestamp**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**description**: timestamp when client invoked search endpoint;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**required**: true;  
3. **searchType** : type of search being performed, must be one of:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**description**: type of search being performed;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**required**: true;  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**whitelist**: documentByDRS, documentByExternalID, documentByID, documentByName, documentSummaryByName, se1  

* _documentByDRS_
* _documentByExternalID_
* _documentByID_
* _documentByName_
* _documentSummaryByName_
* _se1_



## Publish

## Compare