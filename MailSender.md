# Examples

Sample email.xml:
```
        <email>
            <recipients>
                <recipient type="to">***@natned</recipient>
                <recipient type="cc">***@nn.nl</recipient>
            </recipients>
            <from>***@nn.nl</from>
            <subject>this is the subject</subject>
            <message>dit is de message</message>
            <attachments>
                <attachment name="filename1.txt" type="text">contents of first attachment</attachment>
                <attachment name="filename2.txt" type="text" url="url-to-resource" base64="false">this is an attachment with a resource</attachment>
            </attachments>
        </email>
 ```

Notice: it must be valid XML. Therefore, especially the message element must be plain text or be wrapped as CDATA.

example:
```
 <message><![CDATA[<h1>This is a HtmlMessage</h1>]]></message>
```