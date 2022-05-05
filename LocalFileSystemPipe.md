# Explanation
The LocalFileSystemPipe lets you do a whole range of things with the local filesystem. There's quite a few different attributes that specify what this pipe will do:

* **action** is used to specify the action that will be excecuted. Possible values are: `list, info, read, readDelete, move, copy, delete, mkdir, rmdir, write, append, rename`. This attribute can be overwritten by parameter **action**.
* **filename** is applicable if **action** is one of `info, read, readDelete, move, copy, delete, mkdir, rmdir, write, append, rename`. It can be used to specify the file to operate on. If not specified, parameter **filename** is used instead. If that's not specified either, the input is used.
* **inputFolder** is applicable if **action** is `list, append`. It can be used to specify the folder of which the contents will be listed. If not specified, the filesystem root contents will be listed.
* **destination** is applicable if **action** is one of `move, copy, rename`. In case **action** is one of `move, copy`, it specifies the destination folder. In case **action** is `rename`, it specifies the new file or foldername. It is possible to specify a path to a file that is in a different folder than the source file, in that case it will attempt to move and rename the file, but if the parent of the destination file/folder does not exist, it will fail. **createFolder** has no effect on this behavior. If not specified, parameter **destination** is used instead. If that's not specified either, the input is used.
* **createFolder** is applicable if **action** is one of `move, copy`. It can be used to specify that the destination folder should be created if it doesn't exist. Possible values are `true, false`. Default value is `false`.
* **overwrite** is applicable if **action** is one of `move, copy, write, rename`. It can be used to specify that the destination file should be overwritten if it exists. Possible values are `true, false`, Default value is `false`.
* **rotateDays** is applicable if **action** is `append`. It can be used to specify that a new file should be created every day. The number given as value to this attribute is the amount of files that is kept. This means that files older then the amount of days specified by this attribute will be deleted.
* **rotateSize** is applicable if **action** is `append`. It can be used to specify that a new file should be created if the current file reaches a size specified by this attribute. The number of files that is kept should be specified by **numberOfBackups**. The size should be specified in plain bytes, without any letters like `K` or `M`
* **numberOfBackups** is applicable if **action** is one of `move, copy, write, rename` or `append` if **rotateSize** is not `0`. In case **action** is one of `move, copy, write, rename`, this attribute is only used if **overwrite** is `false`. This attribute can be used to specify the number of backups that should be kept of a file.
* **wildcard** is applicable if **action** is one of `list, move, copy, delete`. It can be used to specify a wildcard to filter which files in the inputFolder to include. For example, this could be `*.txt` or `test.*`.
* **excludeWildcard** is applicable if **action** is one of `list, move, copy, delete`. It's the opposite of **wildcard** and can be used to specify a wildcard to filter which files in the inputFolder to exclude. For example, this could be `*.txt` or `test.*`.
* **removeNonEmptyFolder** is applicable if **action** is `rmdir`. It can be used to specify if a folder that is not empty should be removed, and therefore it's contents too . If set to `false`, a non empty folder will not be deleted.

# Examples
The following example reads the contents of a file using **action** `read`.
<pre>
&lt;LocalFileSystemPipe name="readFile"
    action="read"
    filename="testReadFile.txt"&gt;
    &lt;Forward name="success" path="EXIT"/&gt;
    &lt;Forward name="failure" path="EXIT"/&gt;
&lt;/LocalFileSystemPipe&gt;
</pre>

The following example lists the contents of a folder using **action** `list`.
<pre>
&lt;LocalFileSystemPipe name="listFolder"
    action="list"
    inputFolder="testListFolder"&gt;
    &lt;Forward name="success" path="EXIT"/&gt;
    &lt;Forward name="failure" path="EXIT"/&gt;
&lt;/LocalFileSystemPipe&gt;
</pre>

The following example retrieves info about a file specified by the input. It overwrites the **action** attribute with an **action** parameter with value `info`.
<pre>
&lt;LocalFileSystemPipe name="fileInfo"
    action="delete"&gt;
    &lt;Param name="action" value="info"/&gt;
    &lt;Forward name="success" path="EXIT"/&gt;
    &lt;Forward name="failure" path="EXIT"/&gt;
&lt;/LocalFileSystemPipe&gt;
</pre>

The following example reads, and then deletes a file specified by a **filename** parameter, using **action** `readDelete`.
<pre>
&lt;LocalFileSystemPipe name="readDeleteFile"
    action="readDelete"&gt;
    &lt;Param name="filename" value="testReadDeleteFile.txt"/&gt;
    &lt;Forward name="success" path="EXIT"/&gt;
    &lt;Forward name="failure" path="EXIT"/&gt;
&lt;/LocalFileSystemPipe&gt;
</pre>

The following example moves a file into a destination folder using **action** `move`. This will not create the destination folder in case it doesn't exist, but will instead throw an exception.
<pre>
&lt;LocalFileSystemPipe name="moveFile"
    action="move"
    filename="testMoveFile.txt"
    destination="../siblingFolder"&gt;
    &lt;Forward name="success" path="EXIT"/&gt;
    &lt;Forward name="failure" path="EXIT"/&gt;
&lt;/LocalFileSystemPipe&gt;
</pre>

The following example copies a file into a destination folder using **action** `copy`.
<pre>
&lt;LocalFileSystemPipe name="copyFile"
    action="copy"
    filename="testCopyFile.txt"
    destination="../siblingFolder"&gt;
    &lt;Forward name="success" path="EXIT"/&gt;
    &lt;Forward name="failure" path="EXIT"/&gt;
&lt;/LocalFileSystemPipe&gt;
</pre>

The following example deletes a file using **action** `delete`.
<pre>
&lt;LocalFileSystemPipe name="deleteFile"
    action="delete"
    filename="testDeleteFile.txt"&gt;
    &lt;Forward name="success" path="EXIT"/&gt;
    &lt;Forward name="failure" path="EXIT"/&gt;
&lt;/LocalFileSystemPipe&gt;
</pre>

The following example misuses **action** `delete` to delete a folder. This is possible if the folder is empty, otherwise, this will throw an exception. It's not a good idea to use this, instead, use **action** `rmdir` as shown in the next example.
<pre>
&lt;LocalFileSystemPipe name="deleteFolder"
    action="delete"
    filename="testDeleteFolder"&gt;
    &lt;Forward name="success" path="EXIT"/&gt;
    &lt;Forward name="failure" path="EXIT"/&gt;
&lt;/LocalFileSystemPipe&gt;
</pre>

The following example deletes a folder using **action** `rmdir`. This is the correct way of removing a folder, as opposed to the previous example. In case the folder is empty, it will be removed, otherwise, it will fail.
<pre>
&lt;LocalFileSystemPipe name="rmdir"
    action="rmdir"
    filename="testRmdirFolder"&gt;
    &lt;Forward name="success" path="EXIT"/&gt;
    &lt;Forward name="failure" path="EXIT"/&gt;
&lt;/LocalFileSystemPipe&gt;
</pre>

The following example deletes a folder using **action** `rmdir`. This example also uses **removeNonEmptyFolder** `true` to ensure potential contents of the folder are removed before attempting to remove the folder itsself.
<pre>
&lt;LocalFileSystemPipe name="rmdir"
    action="rmdir"
    filename="testRmdirFolder"
    removeNonEmptyFolder="true"&gt;
    &lt;Forward name="success" path="EXIT"/&gt;
    &lt;Forward name="failure" path="EXIT"/&gt;
&lt;/LocalFileSystemPipe&gt;
</pre>

The following example mkdir using **action** `mkdir`. This will also make all parent folders if they don't yet exist.
<pre>
&lt;LocalFileSystemPipe name="mkdir"
    action="mkdir"
    filename="nonExistingParentFolder/testMkdirFolder"
    removeNonEmptyFolder="true"&gt;
    &lt;Forward name="success" path="EXIT"/&gt;
    &lt;Forward name="failure" path="EXIT"/&gt;
&lt;/LocalFileSystemPipe&gt;
</pre>

The following example creates a file and writes to it using **action** `write`.
<pre>
&lt;LocalFileSystemPipe name="write"
    action="write"
    filename="testWriteFile.txt"&gt;
    &lt;Forward name="success" path="EXIT"/&gt;
    &lt;Forward name="failure" path="EXIT"/&gt;
&lt;/LocalFileSystemPipe&gt;
</pre>

The following example creates a file and writes to it using **action** `write`. It also uses **numberOfBackups** to specify that 5 backups should be kept. Note that **numberOfBackups** can be used in exactly the same way when **action** is one of `move, copy, rename`.
<pre>
&lt;LocalFileSystemPipe name="write"
    action="write"
    numberOfBackups="5"
    filename="testWriteFile.txt"&gt;
    &lt;Forward name="success" path="EXIT"/&gt;
    &lt;Forward name="failure" path="EXIT"/&gt;
&lt;/LocalFileSystemPipe&gt;
</pre>

The following example creates a file and writes to it using **action** `write`. It also uses **overwrite** to specify that it should overwrite a potentially already existing file in the same location. Note that **overwrite** can be used in exactly the same way when **action** is one of `move, copy, rename`.
<pre>
&lt;LocalFileSystemPipe name="write"
    action="write"
    overwrite="true"
    filename="testWriteFile.txt"&gt;
    &lt;Forward name="success" path="EXIT"/&gt;
    &lt;Forward name="failure" path="EXIT"/&gt;
&lt;/LocalFileSystemPipe&gt;
</pre>

The following example and writes to the end of a file using **action** `append`.
<pre>
&lt;LocalFileSystemPipe name="append"
    action="append"
    filename="testAppendFile.txt"&gt;
    &lt;Forward name="success" path="EXIT"/&gt;
    &lt;Forward name="failure" path="EXIT"/&gt;
&lt;/LocalFileSystemPipe&gt;
</pre>

The following example and writes to the end of a file using **action** `append`. It also uses **rotateDays** `5` to specify that a new file should be made every day and that 5 old files should be kept.
<pre>
&lt;LocalFileSystemPipe name="append"
    action="append"
    rotateDays="5"
    filename="testAppendRotateDaysFile.txt"&gt;
    &lt;Forward name="success" path="EXIT"/&gt;
    &lt;Forward name="failure" path="EXIT"/&gt;
&lt;/LocalFileSystemPipe&gt;
</pre>

The following example and writes to the end of a file using **action** `append`. It also uses **rotateSize** `1048576` to specify that a new file should be made when the size reaches 1Mb.
<pre>
&lt;LocalFileSystemPipe name="append"
    action="append"
    rotateSize="1048576"
    filename="testAppendRotateSizeFile.txt"&gt;
    &lt;Forward name="success" path="EXIT"/&gt;
    &lt;Forward name="failure" path="EXIT"/&gt;
&lt;/LocalFileSystemPipe&gt;
</pre>

The following example and writes to the end of a file using **action** `append`. It also makes a new file when the current size reaches 1Mb, but here we also use **numberOfBackups** to specify that 5 old files should be kept, whereas in the example above we delete the file when a new one is created because **numberOfBackups** is 0 by default.
<pre>
&lt;LocalFileSystemPipe name="append"
    action="append"
    rotateSize="1048576"
    numberOfBackups="5"
    filename="testAppendRotateSizeFile.txt"&gt;
    &lt;Forward name="success" path="EXIT"/&gt;
    &lt;Forward name="failure" path="EXIT"/&gt;
&lt;/LocalFileSystemPipe&gt;
</pre>

The following example will rename a file using **action** `rename`.
<pre>
&lt;LocalFileSystemPipe name="renameFile"
    action="rename"
    filename="testRenameSourceFile.txt"
    destination="testRenameDestinationFile.txt"&gt;
    &lt;Forward name="success" path="EXIT"/&gt;
    &lt;Forward name="failure" path="EXIT"/&gt;
&lt;/LocalFileSystemPipe&gt;
</pre>

The following example will rename a file using **action** `rename`. It is possible to make **filename** a path to a file in a different parent folder, in which case it will not only rename, but also move the file. This will fail if the parent of the destination file/folder doesn't exist. So in this case, we need to be 100% sure that `../siblingFolder` will exist.
<pre>
&lt;LocalFileSystemPipe name="renameFile"
    action="rename"
    filename="testRenameSourceFile.txt"
    destination="../siblingFolder/testRenameDestinationFile.txt"&gt;
    &lt;Forward name="success" path="EXIT"/&gt;
    &lt;Forward name="failure" path="EXIT"/&gt;
&lt;/LocalFileSystemPipe&gt;
</pre>

**Note, the following example has not been tested:**

The following example will rename a folder using **action** `rename`. It is possible to make **filename** a folder and it should be possible to combine this with the moving functionality that was shown in the previous example. In this case the folder `testMoveFolder` should be moved from it's original location to the location `../siblingFolder/testMoveFolder`, relative from the original folders parent.
<pre>
&lt;LocalFileSystemPipe name="renameFile"
    action="rename"
    filename="testMoveFolder"
    destination="../siblingFolder"&gt;
    &lt;Forward name="success" path="EXIT"/&gt;
    &lt;Forward name="failure" path="EXIT"/&gt;
&lt;/LocalFileSystemPipe&gt;
</pre>

The following example will create a .tmp file in earlier version of the framework we used the filepipe with the action create to do this.
<pre>
&lt;pipe className=&quot;nl.nn.adapterframework.pipes.XsltPipe&quot;
	getInputFromFixedValue=&quot;&amp;lt;dummy/&amp;gt;&quot;
	name=&quot;deliverNoContent&quot; 
	xpathExpression=&quot;&apos;&apos;&quot; &gt;
	&lt;forward name=&quot;success&quot; path=&quot;CreateTempFile&quot; /&gt;
&lt;/pipe&gt;

&lt;pipe className=&quot;nl.nn.adapterframework.pipes.LocalFileSystemPipe&quot; name=&quot;CreateTempFile&quot;
	action=&quot;write&quot;&gt;
	&lt;param name=&quot;filename&quot; pattern=&quot;{uuid}.tmp&quot;/&gt;
	&lt;forward name=&quot;success&quot; path=&quot;resolveTempFileName&quot;/&gt;
&lt;/pipe&gt;
					
&lt;pipe className=&quot;nl.nn.adapterframework.pipes.PutInSession&quot; name=&quot;resolveTempFileName&quot;&gt;
	&lt;param name=&quot;tempFileName&quot; xpathExpression=&quot;/file/@name&quot;/&gt;
	&lt;forward name=&quot;success&quot; path=&quot;SelectMaxRecords&quot;/&gt;
&lt;/pipe&gt;
</pre>