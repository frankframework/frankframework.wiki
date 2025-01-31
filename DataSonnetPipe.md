

`<DataSonnetPipe name="my-datasonnetpipe" styleSheetName="ds/datasonnetmapping.ds">`
`</DatSonnetPipe>`

datasonnetmapping.ds
```{```
  ```"insured" : [```
    ```{```
      ```name: person.name,```
      ```gender: person.gender```
    ```}```
    ```for person in payload```
    ```if std.objectHas(person, "insurance") &&```
       ```person.insurance == true```
  ```],```
  ```"uninsured" : [```
    ```{```
      ```name: person.name,```
      ```gender: person.gender```
    ```}```
    ```for person in payload```
    ```if !std.objectHas(person, "insurance") ||```
       ```person.insurance == false```
  ```]```
```}```




For examples more advanced you can check the datasonnet documentation or cookbook


https://datasonnet.s3-us-west-2.amazonaws.com/docs-ci/primary/master/datasonnet/1.0-SNAPSHOT/index.html

