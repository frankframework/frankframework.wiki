# Explanation
The LocalFileSystemPipe is a pipe that lets you do a whole range of things with the local filesystem. There's quite a few different attributes that specify what this pipe will do:

* **action** is used to specify the action that will be excecuted. Possible values are: ``list, info, read, readDelete, move, copy, delete, mkdir, rmdir, write, append, rename``. This attribute can be overwritten by parameter **action**.
* **filename** is applicable if **action** is one of ``info, read, readDelete, move, copy, delete, mkdir, rmdir, write, append, rename``. It can be used to specify the file to operate on. If not specified, parameter **filename** is used instead. If that's not specified either, the input is used.
* **inputFolder** is applicable if **action** is ``list, move, copy, delete``. It can be used to specify the folder of which the contents will be listed. If not specified, the filesystem root contents will be listed.
* **destination** is applicable if **action** is one of ``move, copy, rename``. It can be used to specify the destination file, or in case of action rename, it specifies what the path to the file will be after it has been renamed. If not specified, paramter **destination** is used instead. If that's not specified either, the input is used.
* **createFolder** is applicable if **action** is one of ``move, copy``. It can be used to specify that the destination folder should be created if it doesn't exist. Possible values are ``true, false``. Default value is ``false``.
* **overwrite** is applicable if **action** is one of ``move, copy, rename``. It can be used to specify that the destination file should overwrite the current file with the same name if it exists. Possible values are ``true, false``, Default value is ``false``.
* **wildcard** is applicable if **action** is one of ``list, move, copy, delete``. It can be used to specify a wildcard to filter which files in the inputFolder to include. For example, this could be ``*.txt`` or ``test.*``.
* **excludeWildcard** is applicable if **action** is one of ``list, move, copy, delete``. It's the opposite of **wildcard** and can be used to specify a wildcard to filter which files in the inputFolder to exclude. For example, this could be ``*.txt`` or ``test.*``.
* **removeNonEmptyFolder** is applicable if **action** is ``delete`` and **inputFolder** is defined. It can be used to specify if the folder should be removed too, or just it's contents

There are some extra features to safeguard the XmlSwitchPipe:

# Examples
The following example reads the contents of a file.
<pre>
&lt;LocalFileSystemPipe name="readFile"
    action="read"
    filename="test.txt"&gt;
    &lt;Forward name="success" path="EXIT"/&gt;
    &lt;Forward name="failure" path="EXIT"/&gt;
&lt;/LocalFileSystemPipe&gt;
</pre>

The following example retrieves info about a file specified by the input. It also overwrites the **action** attribute with an **action** parameter.
<pre>
&lt;LocalFileSystemPipe name="readFile"
    action="delete"&gt;
    &lt;Param name="action" value="info"/&gt;
    &lt;Forward name="success" path="EXIT"/&gt;
    &lt;Forward name="failure" path="EXIT"/&gt;
&lt;/LocalFileSystemPipe&gt;
</pre>