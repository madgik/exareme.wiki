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
  * **query** : the ExaDFL query/script
  * **mode** : _json _or _viz_ (applicable on when requesting the execution plan from Exareme

Note: an ExaDFL script can contain more than one queries separated by semi-column (;). At most one table can have as output a non temporary table.

##Endpoints
* http://\<ip\>:9090/query/ : to perform a query 
* http://\<ip\>:9090/table/
* http://\<ip\>:9090/explain/ : to request the execution plan from Exareme

##Example
1. Select your favorite REST client. The following screenshots are from Advanced REST client add-on from chrome.
  
2. Issue a ExaDFL query. 
  * endpoint: http://\<ip\>:9090/query/
  * db: /tmp/db
  * query : create distributed table example_table as select * from range(100);

![](https://raw.githubusercontent.com/madgik/exareme/dev/images/query_REST.png)
  
3. Retrieve the contents of a table.
  * endpoint: http://\<ip\>:9090/table/
  * db: /tmp/db
  * query : example_table

![](https://raw.githubusercontent.com/madgik/exareme/dev/images/table_result_REST.png)

4. Drop table
  * endpoint: http://\<ip\>:9090/query/
  * db: /tmp/db
  * query : distributed drop table example_table;

![](https://raw.githubusercontent.com/madgik/exareme/dev/images/drop_REST.png)


##Notes
The explain endpoint when used with the _viz_ mode returns a html page that shows a graphic representation of the execution plan, same colors represent same workers.