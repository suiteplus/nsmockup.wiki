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

### nsmockup Metadata

The list of nsmockup Metadata you can see here: [nsmockup Metadata](https://github.com/suiteplus/nsmockup/tree/master/src/defaults-records/metadata).

*Help us, if you found any mistake, please submit your Pull Resquest with yours changes.*

### Create Metadata JSON

Look my Custom Record Type details:

![](http://i.imgur.com/Oa2UUJM.png)
![](http://i.imgur.com/MPJ81N2.png)

##### metadata-customrecord_sp_my_record.js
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

### Create Data JSON

Then you can populate your Record Type with any values that you need for Unit Tests.

![](http://i.imgur.com/g746YH3.png)

##### customrecord_sp_my_record.js
```json
[
   {
      "internalid": 1,
      "name": "My Record",
      "custrecord_sp_my_field_text": "My Record Field Text Value",
      "custrecord_sp_my_field_ck": "T",
      "custrecord_sp_my_field_select": 1
   }
]
```

*If your test needed information about __location__, you will create other Data JSON.*

##### location.js
```json
[
   {
      "internalid": 1,
      "name": "Florianopolis",
      "other-field1": "other-value1",
      "other-field2": "other-value2"
   }
]
```
