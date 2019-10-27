# Examples

Sample email.xml:
```
        <email>
            <recipients>
                <recipient>***@natned</recipient>
                <recipient>***@nn.nl</recipient>
            </recipients>
            <from>***@nn.nl</from>
            <subject>this is the subject</subject>
            <message>dit is de message</message>
        </email>
```

Notice: it must be valid XML. Therefore, especially the message element must be plain text or be wrapped as CDATA.

example:
```
 <message><![CDATA[<h1>This is a HtmlMessage</h1>]]></message>
```