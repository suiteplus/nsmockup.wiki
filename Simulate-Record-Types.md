Default structure of Record Types Metadata is:
```json
{
  "code": "customrecord_code",
  "id": 0,
  "name": "RecordName",
  "inactive": false,
  "fields": [],
  "subLists": {},
  "tabs": [],
  "transformTypes": [] 
}
```

### Example

Look my Custom Record Type details:

![](http://i.imgur.com/Oa2UUJM.png)
![](http://i.imgur.com/MPJ81N2.png)

The Metadata for this Record is:
```json
{
  "code": "customrecord_sp_my_record",
  "id": 271,
  "name": "Sp My Record",
  "inactive": false,
  "fields": [
   {
      "code": "name",
      "type": "TEXT",
      "label": "Name",
      "mandatory": true
    },
    {
      "code": "custrecord_sp_my_field_text",
      "type": "TEXT",
      "label": "Sp My Field Text",
      "mandatory": false
    },
    {
      "code": "custrecord_sp_my_field_ck",
      "type": "CHECKBOX",
      "label": "Sp My Field Text",
      "mandatory": false
    },
    {
      "code": "custrecord_sp_my_field_select",
      "type": "SELECT",
      "label": "Sp My Field Text",
      "mandatory": false,
      "recordType": "location"
    }
  ]
}
```
