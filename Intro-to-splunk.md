# Objective
Get familiar with what splunk is and the basic overview of how its structured.

***

### What is splunk?
splunk is a software platform. It collects indexes, searches and analyzed machine data from various sources to create insights. Hundreds of apps are available from splunkbase and you can create your own. 

### splunk>enterprise Roles
1. Admin: Can install apps, ingest data and create knowledge objects for ALL users.
2. Power: Can create and share knowledge objects with users of an app and perform searches. Power users can only see their own knowledge objects and ones that have been shared with them.
3. User

### splunk>cloud
* sc_admin
* power
* user
* can_delete
* token_auth
* apps

# Search and Reporting
* Default interface for searching and analyzing data
* Data summary gives you data indexed by host, source and sourcetypes.

*** 

## Using Search
* someone is using bad credentials and failing -> "failed" into the search bar
* can sort based on time in the time range picker

<img width="1512" height="829" alt="Screenshot 2025-10-15 at 3 14 53 PM" src="https://github.com/user-attachments/assets/f168643f-7f43-4d91-a3b6-1e796e2a29d1" />

* "save as" lets you save as a knowledge object
* search jobs stay alive for 10 min, shared search jobs stay active for 7 days
* search returns a list of events w/ newest events first w/ default selected fields

### Search mode selector
* Fast: cuts down on field information returned, field discovery disabled
* Verbose: returns as much field and event data as possible.
* Smart: default - changes behavior based on the type of search you run

### Search Terms
* \* = wildcard
* Boolean: AND OR NOT
> * If no boolean is written AND is applied (I.e failed password = failed AND password)
* Boolean has an order of evaluation: 1. NOT 2. OR 3. AND
> * i.e) failed NOT (success OR accepted) evaluates inside the parentheses first 
* "" = exact
* \ = escape character

### Commands
* Search Language has 5 components
> 1. Search Terms: foundation of queries
> 2. Commands: what to do with search results
> 3. Functions: how we want to evaluate the results
> 4. Arguments: variables to apply to function
> 5. Clauses: how we want results grouped or defined
* i.e) ```index=network sourcetype=cisco_wsa_squid usage=Violation | stats count(usage) as Visits```
> * ```index=network sourcetype=cisco_wsa_squid usage=Violation``` are the search terms
> * ```stats``` is the command
> * ```count``` is the function
> * ```(usage)``` is the argument
> * ```as``` is the clause
> This query searches the web security appliance data in the network index, and counts the number of visits that have been prohibited sites in the environment. It stores the count in a field called "Visits"
> adding ```by cs_username``` at the end we can split the count by employee.
* You can add ```| search Visits``` to then query the results further sorting
* Search terms, command names, clauses, and functions are NOT case sensitive.
> * If a command references a value the value WILL be case sensitive
* Default search terms are the most powerful
> * index
> * source
> * host
> * sourcetype
* inclusion is better than exclusion. I.e better to search for ```access denied``` than ```NOT access granted```
* use OR or IN operators instead of wildcards when possible

***

## Knowledge Objects
* help you + users discover and analyze data
* 5 categories
> 1. Data Interpretation
> 2. Data Classification
> 3. Data Enrichment
> 4. Data Normalization
> 5. Data Models (search-time mapping of knowledge)
* Knowledge Managers oversee creation, implement naming conventions, normalize event data and create models. 

### Data Interpetation
* Fields
* Field extractions
* Calculated fields

### Data Classification
* Event Types
* Transaction

### Data Enrichment
* Lookups
* Workflow Actions

### Data Normalization
* Tags
* Field Aliases

### Data Models
* Hierarchically structured datasets

### Creating Reports
* You can save queries as reports and if you exclude the time picker whenever people open them the data will be repopulated. Kind of like defining a function in programming.
* Can schedule reports

### Creating Dashboards
* Can save visualizations of reports or results from searches to our dashboard
* 







