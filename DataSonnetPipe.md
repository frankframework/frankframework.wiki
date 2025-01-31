
**pipe**
```
<DataSonnetPipe name="my-datasonnetpipe" styleSheetName="ds/datasonnetmapping.ds">
</DatSonnetPipe>
```

**pipe input**
```
[
  {
    "name" : "Joe",
    "gender" : "Male",
    "age" : 46,
    "insurance": true
  },
  {
    "name" : "Bob",
    "gender" : "Male",
    "age" : 40,
    "insurance": false
  },
  {
    "name" : "Jane",
    "gender" : "Female",
    "age" : 33
  },
  {
    "name" : "Mary",
    "gender" : "Female",
    "age" : 40
  }
]
```

**datasonnetmapping.ds**
```
{
  "insured" : [
    {
      name: person.name,
      gender: person.gender
    }
    for person in payload
    if std.objectHas(person, "insurance") &&
       person.insurance == true
  ],
  "uninsured" : [
    {
      name: person.name,
      gender: person.gender
    }
    for person in payload
    if !std.objectHas(person, "insurance") ||
       person.insurance == false
  ]
}
```

**pipeoutput**
```
{
  "insured": [
    {
      "gender": "Male",
      "name": "Joe"
    }
  ],
  "uninsured": [
    {
      "gender": "Male",
      "name": "Bob"
    },
    {
      "gender": "Female",
      "name": "Jane"
    },
    {
      "gender": "Female",
      "name": "Mary"
    }
  ]
}
```




For examples more advanced you can check the datasonnet documentation or cookbook


https://datasonnet.s3-us-west-2.amazonaws.com/docs-ci/primary/master/datasonnet/1.0-SNAPSHOT/index.html

