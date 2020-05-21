## Schema Rules
Every work package has a defined schema.

The first level of hierarchy is the work package. In a work package, there can be multiple sections for example: general, equipment, purchase list etc. Every section can have multiple subsections depending on the client needs.

### Field Types
A subsection can have various types of fields with different options according to field type :
#### 1. Text/Number
When text type is specified, only single key-value pair can be present denoting the textual data for example, title: "fix water system".
##### Allowed keys: editable, required

#### 2. File
When file type is specified, only single key-value pair can be present denoting the name of the file and the link to access the file.
##### Allowed keys: editable, due_date, notes, required

#### 3. Checkbox
When element type is a checkbox, single list of items need to be specified. For each item, checked or unchecked value should be provided using true or false. By default, this field is editable.
##### Allowed keys: special identifier, color, required

#### 4. Select-box/Multi-select
When this type is specified, single list of items need to be specified. From the list depending on single/multi select, selected items need to be specified using true/false. By default, this field is editable.
##### Allowed keys: special identifier, color, required

### Unique keys
Unique keys are extra custom keys which can be accessed based on file type.
#### 1. editable
This field should be used when the field can be editable by any user.
##### Values can be : true, false

#### 2. due_date
This field should be used only with file types to specify that the file contains checklist which needs to be completed by a given date.
##### Value can be : any date

#### 3. notes
This field should be used only with file types to have an option of adding notes for that particular file.
##### Values can be : true, false

#### 4. required
This field can be used for any field type to denote if its required to be filled/present
##### Values can be : true, false

#### 5. special identifier
This field is used to add special properties such as color to a field type.
##### Values can be : true, false

#### 6. color
This field is only accessible when special identifier is true. It is used to give a different color to a particular field type.
##### Values can be : Any color name

## Sample Schema
```json
{
    "work package": {
        "general": [
            {
                "Work Order Info Details": [
                    {
                        "type": "number",
                        "Work Order Id": 12,
                        "editable": false
                    },
                    {
                        "type": "text",
                        "Title": "Fix water system",
                        "editable": false
                    },
                    {
                        "type": "text",
                        "Description": "Lorem Ipsum ...",
                        "editable": false
                    }
                ]
            },
            {
                "Work Order Time Line Details": [
                    {
                        "type": "text",
                        "order date": "23rd May, 2020",
                        "editable": false
                    },
                    {
                        "type": "text",
                        "Expected Date of Delivery": "2nd June 2020",
                        "editable": false
                    }
                ]
            }
        ],
        "attachments": [
            {
                "General Info Documents": [
                    {
                        "type": "file",
                        "Details Part 1": "http://google.com",
                        "due_date": "25th May, 2020",
                        "editable": true,
                        "notes": true,
                        "required": true
                    },
                    {
                        "type": "file",
                        "Details Part 2": "http://yahoo.com",
                        "due_date": "26th May, 2020",
                        "editable": true
                    },
                    {
                        "type": "file",
                        "Details Part 3": "http://youtube.com",
                        "editable": false,
                        "notes": true
                    }
                ]
            },
            {
                "Equipment Related Documents": [
                    {
                        "type": "file",
                        "Equipment Doc A": "http://amazon.com/computer",
                        "editable": false,
                        "required": true
                    },
                    {
                        "type": "file",
                        "Equipment Doc B": "http://bestbuy.com/wire",
                        "editable": false,
                        "notes": true
                    }
                ]
            }
        ],
        "purchase items list": [
            {
                "type": "checkbox",
                "Plumbing list": [
                    {
                        "Item 1": false
                    },
                    {
                        "Item 2": false
                    },
                    {
                        "Item 3": true
                    }
                ],
                "Special Identifier": true,
                "Color": "Red"
            },
            {
                "type": "checkbox",
                "Other list": [
                    {
                        "Item 1": false
                    },
                    {
                        "Item 2": true
                    }
                ],
                "Special Identifier": true,
                "Color": "Blue"
            },
            {
                "type": "selectbox",
                "Permission List": [
                    {
                        "Allowed": true
                    },
                    "Not Allowed",
                    "Not appropriate"
                ]
            }
        ]
    }
}