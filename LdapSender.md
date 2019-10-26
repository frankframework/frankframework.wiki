# Examples

Consider the following configuration example:
```
   <sender
        className="nl.nn.adapterframework.ldap.LdapSender"
        ldapProviderURL="ldap://servername:389/o=ing"
        operation="read"
        attributesToReturn="givenName,sn,telephoneNumber" >
     <<param name="entryName" xpathExpression="entryName" />
   </sender>
 ```

This may result in the following output:
```
 <ldap>
        <entryName>uid=srp,ou=people</entryName>

        <attributes>
                <attribute attrID="givenName">
                        <value>Jan</value>
                </attribute>

                <attribute attrID="telephoneNumber">
                        <value>010 5131123</value>
                        <value>06 23456064</value>
                </attribute>

                <attribute attrID="sn">
                        <value>Jansen</value>
                </attribute>
        </attributes>
 </ldap>
```
  

Search or Read? Read retrieves all the attributes of the specified entry. Search retrieves all the entries of the specified (by entryName) context that have the specified attributes, together with the attributes. If the specified attributes are null or empty all the attributes of all the entries within the specified context are returned. Sample result of a read operation:
```
        <attributes>
            <attribute>
            <attribute name="employeeType" value="Extern"/>
            <attribute name="roomNumber" value="DP 2.13.025"/>
            <attribute name="departmentCode" value="358000"/>
            <attribute name="organizationalHierarchy">
                <item value="ou=ING-EUR,ou=Group,ou=Organization,o=ing"/>
                <item value="ou=OPS&IT,ou=NL,ou=ING-EUR,ou=Group,ou=Organization,o=ing"/>
                <item value="ou=000001,ou=OPS&IT,ou=NL,ou=ING-EUR,ou=Group,ou=Organization,o=ing"/>
            </attribute>
            <attribute name="givenName" value="Gerrit"/>
        </attributes>
 ```
 

Sample result of a search operation:
```
        <entries>
         <entry name="uid=srp">
           <attributes>
            <attribute>
            <attribute name="employeeType" value="Extern"/>
            <attribute name="roomNumber" value="DP 2.13.025"/>
            <attribute name="departmentCode" value="358000"/>
            <attribute name="organizationalHierarchy">
                <item value="ou=ING-EUR,ou=Group,ou=Organization,o=ing"/>
                <item value="ou=OPS&IT,ou=NL,ou=ING-EUR,ou=Group,ou=Organization,o=ing"/>
                <item value="ou=000001,ou=OPS&IT,ou=NL,ou=ING-EUR,ou=Group,ou=Organization,o=ing"/>
            </attribute>
            <attribute name="givenName" value="Gerrit"/>
           </attributes>
          </entry>
   <entry> .... </entry>
   .....
        </entries>
```