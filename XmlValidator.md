**XmlValidator**


**Explanation**
The XmlValidator is a pipe that validates an input message against a XML-Schema.

It's available in the form of **XmlInputValidator**, **XmlOutputValidator** and **XmlValidatorPipe**.

**XmlInputValidator** when put on the pipeline it will validate the input it recieves against the XML-schema, when used in a sender the inputvalidator will be validating the input it recieves which will become the output of the sender.

**XmlOutputValidator** when put on a sender it will validate the input recieved back from the sender which is output for the sender it resides in.

After the correct validator has been chosen there should be specified in which way the pipe can find the xml-schema:

* **schema** The path to the file in which the schema resides.
* **schemaLocation** This should be a pair where the first part of the pair should be the namespace (_this can be found within the xml-schema as the xmlns_) followed by a space and then the location of the file where the schema resides in.

  **example:**
  `schemaLocation="http://nn.nl/XSD/LifeRetailCB/PolicyJuice/1/GetPolicyDetails/1 /GetPolicyDetails_1/xsd/GetPolicyDetails.xsd"`


 



 


