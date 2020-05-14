# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<li>A simple testing showing that your ORM works as expected</li>

<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
<li>Write tests</li>
</ol>
</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 9 points)</strong>
</summary>

<bloquote>
You can get a maximum of 9 points after completing this section. More detailed evaluation is provided after each heading.
</bloquote>

</details>

---

# Database design and implementation

## Database design
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://dbdesigner.net">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.75 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>2.75</strong> points after completing this section.
<ul>
<li>Design of database is coherent: <strong>1.0</strong></li>
<li>Each model and its attributes are named: <strong>0.5</strong></li>
<li>Details for attributes are provided (datatype, default value, characteristics etc.): <strong>0.5</strong></li>
<li>Foreign keys follow the relationship diagram from deadline 1: <strong>0.75</strong>
	<ul></li>
		if necessary, you can update your diagram 
	</li></ul>
</li>
</ul>
</bloquote>

</details>

---

:pencil2: *The table can have the following structure*


All the models have a id that is a primary key for database item. Primary key is integer that cannot be null and it has to be unique. If relations are made Foreing keys always point to this field.

### User

User model contains information about the user(s) of the WeatherTalh API. Model have unique information about the user, from which user can be identified.

|*Name* | *Type*|*Restrictions*|*Description*|*Characteristics* | *Links*|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|name|String|A string that is not null|Unique name of the user ie username|must be unique and not null|Does not have relations| 
|password|String|String that is hashable|Hash(sha512) string of user's password|password cannot be null|password does not have relations| 
|observations|One to many relation|Has to be instance of Observation|Observations made by user|Unique instance of Observation created by user|Relation to Observation's field user(back populates)|
|devices|One to many relation|Has to be instance of Device|Devices that given user have registered|Has to have unique instances of Device model|Relation(Foreing key) to Device's user_id field|
|devive_groups|One to many relation|Has to be instance of DeviceGroup|Group of devices created by user|Has to have unique instances of DeviceGroups|Relation(Foreing key) to DeviceGroups's user_id field|

### Observation

Weather observations made by user or device. Contains information about weather conditions in given location at given time.

|*Name* | *Type*|*Restrictions*|*Description*|*Characteristics* | *Links*|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|humidity|Float|Has to be float or integer|Air humidity from observation|Can be null|Does not have relations| 
|temperature|Float|Has to be float, integer, or null|Tempature of observation|can be null|Does not have relations| 
|pressure|Float|||Can be null|Does not have relations| 
|wind|Float|Has to be float, integer, or null|Measured wind speed|Can be null|Does not have relations|
|wind_direction|String|Can be string or null|Measured wind direction|Can be null|Does not have relations|
|condition|Enum|Has to be one of precreated contitions or null|Enum descripting weather condidtions|Can have only values that dfined in WeatherTypes|Does not have relations|
|description|String|Does not have restrictions|Free description of observation|can be null or empty|Does not have relations| 
|user_id|Integer|Has to be unique and not null integer|Foreing key to user's id whom has made the observation|Not null, unique, Forein key|Forein key to user's id field|
|user|One to One relation to Users|Has to be instance User|Relation to user that has made the observation|Not null and unique|Foreing key to the user's id| 
|longitude|String|Has to be a string|String representing latitude of observation's location|optional can be null|Does not have relations| 
|latitude|String|Has to be a string|String representing longitude of observation's location|optional can be null|Does not have relations|     

### Device

Device is model that represents devices that user is able to register and create. This model contais all needed information about those devices.

|*Name* | *Type*|*Restrictions*|*Description*|*Characteristics* | *Links*|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|name|String|Have to be a string and not null|Name of the device|Not null string in utf-8 encoding|Does not have relations| 
|user_id|Integer|Can only be interger|Unique interger that is not which have Foreing key to user's id|Unique, not null, Foreing key|Relation to user's id by Foreing key|
|device_groups|Many to many relation|Has to be DeviceGroup instance|List of DeviceGroups that Device belongs to|Not null, Foreing key to device group's id|Many to Many relation to DeviceGroup, Foreing key|  


### DeviceGroup

DeviceGroup represents groups of devices specified by user. Model has a name and list of devices that are members if that group.

|*Name* | *Type*|*Restrictions*|*Description*|*Characteristics* | *Links*|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|name|String|Has to be utf-8 encoded string|String representing name of the device group|Not null|Does not have relations| 
|user_id|Interger|Has to be unique integer|Foreing key to the user's id field|Not null, unique|Foreing key to user's id field|
|members|Many to Many relation|Has to have instances of Device|List of devices that belong to this DeviceGroup|Accepts only instances of Device model|Many to Many relation to Device, Foreing keys to device's id field|  

:pencil2: *Do not forget to include a diagram presenting the relations*

## Database implementation
---
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> of a database or the <var>.db file</var> (if you are using SQlite). You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>
<li>If you are using python, the requirements.txt file.</li> 

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
		<li>Instruction on how to run the tests of your database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

<strong>NOTE</strong>: Your code MUST be clearly documented.  Check Exercise 1 for examples on how to document the code.

<strong> In addition, it should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 3.25 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Instructions to set up the database and run the tests are provided in the README.md file: <strong>0.5</strong>
		<ul>
			<li>this means there should be no undocumented extra steps in running the code/tests!</li>
		</ul>
	</li>
	<li>Table in the previous section covers all implemented models: <strong>0.5</strong></li>
	<li>All properties of the table in the previous section are implemented correctly in the model (using correct types...): <strong>0.75</strong></li>
	<li>All Relations are correctly implemented (<i>0.25</i> if 1 or 2 minor errors, <i>0</i> otherwise): <strong>0.5</strong></li>
	<li>The code has clear structure and naming for variables and methods: <strong>0.75</strong></li>
	<li>Methods inside models (if any) are correctly documented in the code (functionality, input, output): <strong>0.25</strong></li></ul>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

### Database testing
---
<details>
<summary>
:computer:&nbsp;&nbsp;<strong>Software that must be included in the section</strong>
</summary>

<bloquote>
<p>
In this course, showing that your code works is primarily your responsibility. Therefore we expect test cases that show that all of your methods work not just with correct parameters, but that they also handle error situations correctly. Tests should always cover the most common error scenarios that are easy to predict (e.g. trying to edit something that doesn't exist, trying to create duplicate primary keys etc.) Each test case has to clearly show what it tests, what test parameters it uses and finally to show that result was as expected.
</p>
<p>You should follow the testing methodologies shown in Exercise 1.</p>
<p>Some guidelines for the testing:</p>
<ul>
		<li>The code of the test MUST be commented indicating what are you testing in each case.</li>
		<li>For each model the test script should, at least:
			<ul>
				<li>Create a new instance of the model</li>
				<li>Retrieve an existing instance of the model (recommended trying with different filter options)</li>
				<li>Update an existing model instance (if update operation is supported by this model)</li>
				<li>Remove an existing model from the database</li>
                                <li>Test possible errors conditions (e.g. Integrity Errors)</li>
			</ul>
		</li>
</ul>

<li>We recommend to include a set of scripts to setup your database and run your test.</li>
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 3.0 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>3.0</strong> points.
<ul>
<li>Methods in the test are correctly documented (functionality of each method): <strong>0.5</strong>(<i>0.25</i> if not all covered / <i>0</i> if just a few are covered)</li>
<li>The test case cover all models in the database: <strong>1.0</strong> (<i>0.5</i> if not all methods covered (~90% coverage) / <i>0</i> if just a few methods covered). 
	<ul>
		<li>In order to get full points, all CRUD methods should be tested for each model. For each model the script should, at least:
			<ul>
				<li>Create a new instance of the model</li>
				<li>Retrieve an existing instance of the model (recommended trying with different filter options)</li>
				<li>Update an existing model instance (if update operation is supported by this model)</li>
				<li>Remove an existing model instance from the database</li>
			</ul>
		</li>
		<li>You should try to force errors (for instance, try to break foreign keys relations)</li>
	</ul>
</li>
<li>Test cases cover also errors scenarios: <strong>0.5</strong></li>
<li>The model implementation do not have errors : <strong>1.0</strong></li>
</ul>

</bloquote>

</details>

:pencil2: *You do not need to write anything here. Just complete the implementation*

---
## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Database design, initial implementation and tests|Juho|10h| 
|Documentation|Juho|1h| 
|Verifying tests|Atte|0.5h| 
|Fixing database issues|Atte|5h| 
|||| 