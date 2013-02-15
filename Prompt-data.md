The data the text and [[scene data|Scene data]] in the prompt.  Any scene data is added to the [[section's|Section data]] scene data and is removed on leaving the prompt. 
<p>
Example:

```
{
	sceneData: {
		type: 'prompt',
		listeners: [
			{dataSet: {wallInfo: 'left', data: 'temp'}, is:'equalTo', checkVal:250, alertUnsatisfied:"Bring the containers to 250 K", priorityUnsatisfied:1, checkOn:''},
			{dataSet: {wallInfo: 'right', data: 'temp'}, is:'equalTo', checkVal:250, alertUnsatisfied:"Bring the containers to 250 K", priorityUnsatisfied:1, checkOn:'conditions'}
		]
			
		},
	title:"Current step",
	text:"I am the text that is displayed for this prompt.",
	quiz:[
		{	
			type:'text',
			label: 'This is the label for the first question',
			text:'The default text',
		},
		{
			type:'text',
			label: 'How much work did you do?',
			text: '',
			units: 'kJ'
		}
	]
},
```
</p>

## Attributes

* ###[[Scene data]]: 
<ul>
<li>The scene data for the prompt.  Any elements added in will be removed on leaving this prompt.</li>
<li>Optional.</li>
<li>Code: 'handle'. </li>
</ul>
Example: [[See scene data|Scene data]]
<br>


* ###Title: 
<ul>
<li>The text of the title in the base</li>
<li>Optional.</li>
<li>Code: 'title'. </li>
<li>Type: String </li>
</ul>
Example: `title: 'Current step'`
<br>


* ###Text:
<ul>
<li>The text of the prompt.  If prompt is a cut scene, goes in the main block, else goes in the base.</li>
<li>Optional.</li>
<li>Code: 'text'. </li>
<li>Type: String </li>
</ul>

<br>



* ###[[Quiz]]: 
<ul>
<li>Can be multiple choice, short answer, or value setter.</li>
<li>Optional</li>
<li>Code: 'quiz' </li>
<li>Type: [[Quiz]] </li>
</ul>
Example: See [[quiz|Quiz]]
<br>

* ###Is cut scene: 
<ul>
<li>If true, the base's contents are displayed in the main block.  No simulation is displayed.  </li>
<li>Optional</li>
<li>Code: 'cutScene' </li>
<li>Type: Boolean </li>
</ul>
Example: `cutScene: true`
<br>


