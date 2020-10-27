# example
                           <pipe name="isParentRelationSet" className="nl.nn.adapterframework.pipes.XmlIf"
				xpathExpression="number(/rows/row) > 0"
				getInputFromSessionKey="updatedRows"
				preserveInput="True">

				<forward name="then" path="SetIS_PARENT_RECORD" />
				<forward name="else" path="EXIT" />
			   </pipe>