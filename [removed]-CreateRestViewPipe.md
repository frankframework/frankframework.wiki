removed 
only available in FF 7 release 


# Examples
expected format after performing the XSLT transformation:
```
   <page title="...">
      ...
   </page>
 ```
example:
```
   <page title="Generate WSDL">
      <script type="text/javascript">
         //&lt;![CDATA[
         function changeBg(obj,isOver) {
            var color1="#8D0022";
            var color2="#b4e2ff";
            if (isOver) {
               obj.style.backgroundColor=color1;
               obj.style.color=color2;
            } else {
               obj.style.backgroundColor=color2;
               obj.style.color=color1;
            }
         }
         //]]&gt;
      </script>
      <form method="post" action="" enctype="multipart/form-data">
         <table border="0" width="100%">
            <tr>
               <td>Upload xsd/zip file</td>
               <td>
                  <input type="file" name="file" value=""/>
               </td>
            </tr>
             <tr>
                <td/>
                <td>
                   <input type="submit" onmouseover="changeBg(this,true);" onmouseout="changeBg(this,false);" value="send"/>
                </td>
             </tr>
         </table>
      </form>
   </page>
 ```
example:
```
   <page title="Show Generated WSDL">
      <table>
         <caption class="caption">Files</caption>
         <tr>
            <th class="colHeader">Name</th>
            <th class="colHeader">Size</th>
            <th class="colHeader">Date</th>
            <th class="colHeader">Time</th>
            <th class="colHeader">as</th>
         </tr>
         <tr class="filterRow">
            <td class="filterRow">GetCollectionDisbursementAccountInformationOnPolicy_2_concrete.wsdl</td>
            <td class="filterRow">25269</td>
            <td class="filterRow">28-05-15</td>
            <td class="filterRow">11:33:30</td>
            <td class="filterRow">
               <a href="../FileViewerServlet?resultType=xml&amp;fileName=C:\Temp\GetCollectionDisbursementAccountInformationOnPolicy_2_concrete.wsdl">xml</a>
               <a href="../FileViewerServlet?resultType=text&amp;fileName=C:\Temp\GetCollectionDisbursementAccountInformationOnPolicy_2_concrete.wsdl">text</a>
            </td>
         </tr>
         <tr class="rowEven">
            <td class="filterRow">GetCollectionDisbursementAccountInformationOnPolicy_2_concrete.zip</td>
            <td class="filterRow">5759</td>
            <td class="filterRow">28-05-15</td>
            <td class="filterRow">11:33:30</td>
            <td class="filterRow">
               <a href="../FileViewerServlet?resultType=zip&amp;fileName=C:\Temp\GetCollectionDisbursementAccountInformationOnPolicy_2_concrete.zip">zip</a>
            </td>
         </tr>
      </table>
   </page>
```