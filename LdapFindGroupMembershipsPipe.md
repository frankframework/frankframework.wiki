# Example
Sample result:
```
        <ldap>
         <entry name="CN=ni83nz,OU=Users,OU=PRD,OU=AB,OU=Tenants,DC=INSIM,DC=BIZ">
           <attributes>
            <attribute>
            <attribute name="memberOf" value="Extern"/>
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
        </ldap>
```
Pipe example
<pre>	
&lt;LdapFindGroupMembershipsPipe
	name=&quot;LdapFindGroupMembershipsPipe&quot;
	useSsl=&quot;true&quot;&gt;
	&lt;forward name=&quot;success&quot; path=&quot;EXIT&quot; /&gt;
&lt;/LdapFindGroupMembershipsPipe&gt;
</pre>
