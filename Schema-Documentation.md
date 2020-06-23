## Schema Rules
Every work package has a defined schema.

The first level of hierarchy is the work package. In a work package, there can be multiple sections for example: general, equipment, purchase list etc. Every section can have multiple subsections depending on the client needs. Work package also need to have a user and status field indicating which user has created the work package and the status of it.

### Field Types
A subsection can have various types of fields with different options according to field type :
#### 1. Text/Number/Date
When text type is specified, only single key-value pair can be present denoting the textual data for example, title: "fix water system".
##### Allowed keys: editable, required, notes

#### 2. File
When file type is specified, only single key-value pair can be present denoting the name of the file and the link to access the file.
##### Allowed keys: editable, due_date, notes, required

#### 3. Checkbox
When element type is a checkbox, single list of items need to be specified. For each item, checked or unchecked value should be provided using keywords checked/unchecked. By default, this field is editable.
##### Allowed keys: special identifier, required

#### 4. Select-box/Multi-select
When this type is specified, single list of items need to be specified. From the list depending on single/multi select, selected items need to be specified using true/false. By default, this field is editable.
##### Allowed keys: special identifier, required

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

#### 5. special-identifier
This field is used to give color to a particular field/subsection
##### Values can be : any color name

## Sample Schema
```json
{
  "work_package": [
    {
      "type": "section",
      "general": [
        {
          "type": "sub_section",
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
          "type": "sub_section",
          "Work Order Time Line Details": [
            {
              "type": "date",
              "order date": "05/23/2020",
              "editable": false
            },
            {
              "type": "date",
              "Expected Date of Delivery": "06/03/2020",
              "editable": false
            }
          ]
        }
      ]
    },
    {
      "type": "section",
      "attachments": [
        {
          "type": "sub_section",
          "General Info Documents": [
            {
              "type": "file",
              "Details Part 1": "https://via.placeholder.com/150",
              "due_date": "05/25/2020",
              "editable": true,
              "notes": true,
              "required": true
            },
            {
              "type": "file",
              "Details Part 2": "https://via.placeholder.com/150",
              "due_date": "05/26/2020",
              "editable": true
            },
            {
              "type": "file",
              "Details Part 3": "https://via.placeholder.com/150",
              "editable": false,
              "notes": true
            }
          ]
        },
        {
          "type": "sub_section",
          "Equipment Related Documents": [
            {
              "type": "file",
              "Equipment Doc A": "https://via.placeholder.com/150",
              "editable": false,
              "required": true
            },
            {
              "type": "file",
              "Equipment Doc B": "https://via.placeholder.com/150",
              "editable": false,
              "notes": true
            }
          ]
        }
      ]
    },
    {
      "type": "section",
      "purchase items list": [
        {
          "type": "sub_section",
          "Plumbing list": [
            {
              "Item 1": "unchecked",
              "type": "checkitem"
            },
            {
              "Item 2": "unchecked",
              "type": "checkitem"
            },
            {
              "Item 3": "checked",
              "type": "checkitem"
            }
          ],
          "special_identifier": true
        },
        {
          "type": "sub_section",
          "Other list": [
            {
              "Item 1": "unchecked",
              "type": "checkitem"
            },
            {
              "Item 2": "checked",
              "type": "checkitem"
            }
          ],
          "special_identifier": true
        },
        {
          "type": "sub_section",
          "Permission List": [
            {
              "type": "selectbox",
              "fruits": [
                {
                  "Allowed": "selected",
                  "type": "selectitem"
                },
                {
                  "Not Allowed": "not-selected",
                  "type": "selectitem"
                },
                {
                  "Not applicable": "not-selected",
                  "type": "selectitem"
                }
              ]
            }
          ]
        }
      ]
    }
  ],
  "user": "clee@gmail.com",
  "title": "New Work package",
  "status": 1
}