<pre>
&lt;RecordXmlTransformerRecordHandler
  name=&quot;pion.csv&quot;&gt;
  &lt;!-- no manager and flow defined, use always first recordhandler and result handler --&gt;
  &lt;recordHandler
	name=&quot;handleLine&quot;
	inputSeparator=&quot;~&quot;
	outputFields=&quot;
		Naam_BF_PABZ,
		BF-nummer_EBA,
		Telefoon_BF_EBA,
		Telefax_BF_EBA,
		Naam_BF_EBA,
		Aanst_leven,
		Aanst_schade,
		Aanst_nnfd,
		Aanst_comb,
		Aanst_hyp,
		Aanst_nnfdz,
		Aanst_belrek,
		ISKeten,
		ADNPostbusNr&quot;
	rootTag=&quot;Record&quot;/&gt;
  &lt;Result2StringWriterResultHandler
	name=&quot;result&quot;/&gt;
  &lt;forward name=&quot;success&quot; path=&quot;READY&quot; /&gt;
&lt;/StreamTransformerPipe&gt;
</pre>