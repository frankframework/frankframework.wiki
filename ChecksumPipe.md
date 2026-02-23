The following is a simple example configuration for using the ChecksumPipe:

``` xml
<ChecksumPipe name="create CRC32 checksum"
		type="CRC32">
	<forward name="success" path="READY"/>
</ChecksumPipe>
```
