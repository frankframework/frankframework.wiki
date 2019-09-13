If you receive a JSON message and want to validate this against an XSD, or even convert it to XML (via XSD validation), you can use the Json2XmlValidator. Similarly the Json2XmlValidator can also convert the reply from XML back to JSON

----

By setting certain attributes (such as minOccurs and maxOccurs) you can specify how the Json2XmlValidator validates and converts the JSON message. Specifying type as "xs:string" will for example map it to a string, and "xs:integer" parses the json value to an integer.

Recursive reference, example:
```
  <xs:element name="attachments">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="attachment" minOccurs="0">
          <xs:complexType>
            <xs:sequence>
              <xs:element type="xs:string" name="name"/>
              <xs:element ref="attachments" minOccurs="0"/>
            </xs:sequence>
          </xs:complexType>
        </xs:element>
      </xs:sequence>
    </xs:complexType>
  </xs:element>
```

When you set an upper limits (eq. maxOccurs="larger then 1") on the attachment reference, element itself become a list as well. This might give unexpected results; `[[...]]`
