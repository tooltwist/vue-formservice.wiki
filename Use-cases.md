
# Use Cases for Form Service

#### Data Entry screens
- write only
- stored for later access (?)
- export facility
- versioned
- locked
- merge facility
  - external
    - adaptors
  - other forms
  - previous version


#### Access existing database
- simplified form pages
  - search
  - view
  - add
  - edit
  - other


#### UI-driven Data Modelling
- good for prototyping


#### Data Storage
- existing DB
- NoSQL
- Crowdhound


#### Types of Data
- form design
- form data


#### Time form design is returned
- when requested
- when selecting list
- when selecting data (list of specific row)


#### References to Other Tables
- Dropdowns, lookups
- Search popups
- Description fields on select list/record


#### Specific data values
  - numeric types
  - dates
  - symbols (dollar, pound, yen, etc)


#### Protocols
- Form Design
  - by form name
  - optional list of modes
- Form Data
  - list
  - record
  - optionally with descriptions from referenced tables
    - may pass specific fields that require descriptions


#### Form editing
- Only display widgets in toolbox when editing form
- Widgets for view fields only
- Widgets for all field types
  - List from ADL


TODO
----
- Form widget for contentservice
  - mode (add, edit, etc)
  - store against data model for the "view"
  - form widget should request definition of form
  - submit data to server
- document existing protocol
  - view definition
  - select list
  - select record
  - edit/save record
  - add record
  - delete record
    - mark as deleted only(?)
  - validating field values on server
- merge tt views API with Content Service form definition
-






-------------------------------------------------------------------------------
# Use Cases for Content Service

As a Website User



As a Website Administrator
- edit on the page
- edit on app admin pages
- edit content on ToolTwist website (paid only)


As a Developer







Pricing
$1 per 1,000 (?)
First 1,000/day free


Enforcement
- warning email / SMS
- throttling
- remove access


Incentive plan
- friends get a "free month coupon" using a voucher code
- referrer gets a "free month coupon", on first paying month of a referee


-------------------------------------------------------------------------------
# A3
