## Functionality
Through our REST API a user is able to:
* to request the execution plan from Exareme
* submit queries
* retrieve results

##Settings
A POST request is used to perform any of the tasks described in **Functionality**. 
* Exareme listens on port 9090
* **Content Type** should be _application/x-www-form-uriencoded_
* Every request should contain a form with the following values:
  * **db** : path to the database
  * **query** : the ExaDFL query
  * **mode** : _json _or _viz_ (applicable on when requesting the execution plan from Exareme

##Endpoints
* http://\<ip\>:9090/query/ : to perform a query 
* http://\<ip\>:9090/table/
* http://\<ip\>:9090/explain/ : to request the execution plan from Exareme

##Example
1. Select your favorite REST client. The following screenshots are from Andvanced REST client addon from chrome.
2. Issue a ExaDFL query.

3.Retrieve the contents of a table.


##Notes
The explain endpoint when used with the _viz_ mode returns a html page that shows a graphic representation of the execution plan, same colors represent same workers.