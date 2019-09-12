# Json2XmlValidator

If you receive a json message and want to validate this against an XSD, or even convert it to XML (via XSD validation), you can use the Json2XmlValidator.

----

By setting certain attributes (such as minOccurs and maxOccurs) you can specify how the Json2XmlValidator validates and converts the json message. Specifying type as "xs:string" will for example map it to a string, and "xs:integer" parses the json value to an integer.

Watch out, if you create a recursive reference to your element, such as:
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

_Make sure you don't set any upper limits (maxOccurs="unbounded") op het attachment element, as this will generate an empty list_ e.q. `[[]]`
