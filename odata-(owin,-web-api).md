### oData  Samples:
https://github.com/OData/ODataSamples/tree/master/WebApi

* odata v3 : System.Web.Http.OData
* odata v4 : System.Web.OData
* odata linq - Ihar
* https://pragmatiqa.com/xodata/

### Side effects
* OWIN
* api/$metadata - to read

### Swagger + oData
* Install-Package Swashbuckle.OData

### OData Test Cases
* api/Entity
* api/Entity/guid
* api/Entity?$filter=Id%20eq%20guid
* api/Entity?$filter=contains(Field,%27text%27)
* api/Entity?$select=Field

https://stackoverflow.com/questions/26676879/webapi-and-odatacontroller-return-406-not-acceptable
http://www.software-architects.com/devblog/2014/09/12/10-OData-FAQs

### Popular Errors
* odata URL is case sensitive;
* 406 Not Acceptable errors;
* combine Web API controller routes + oData routes;