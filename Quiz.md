There are three main types of quizes:  Multiple choice, short answer, and value setting.  Short answer can be set to have a large or small text box.  Value setting quizzes allow you to feed user input back into the current scene by reloading the scene with new [[get|Interpreted Expressions]] data rendered. 
<br>
Quizzes are input as lists, so there can be multiple questions per quiz 
<br>
Responses are saved under the question's `storeAs` key.  Multiple choice questions answers store the index of the answer selected with 0 being the first choice, 
## Multiple choice:
The `messageWrong` is an alert displayed when the option is clicked.  It is optional.  If the user selects the correct answer, the simulation advances, else it does not.  
<br>
Only `setVals` cannot be mixed with other question types in one quiz.  
<p>
Stored values can be retrieved using [[get | Interpreted Expressions]].
</p>
<p>
Example:
```
quiz: [
	{	
		type:'multChoice', 
		storeAs: 'theIndexTheyChose',
		options: [
			{text:"img(img/cvcp/eq1.gif) and img(img/cvcp/eq3.gif)", correct: false, message:"That's not correct"},
			{text:"img(img/cvcp/eq2.gif) and img(img/cvcp/eq3.gif)", correct: false, message:"That's not correct"},
			{text:"img(img/cvcp/eq1.gif) and img(img/cvcp/eq4.gif)", correct: true},
			{text:"img(img/cvcp/eq2.gif) and img(img/cvcp/eq5.gif)", correct: false, message:"That's not correct"}
		]
	}
]
```
</p>

## Short answer / set value:
Creates text boxes.  

<p>
Using a type of `'textSmall'` will make the text box be a single line.  Use a short `text` for optimal display.
</p>
<p>
Using a type of `'setVals'` will reload the current level with new user input data.  THIS IS A REALLY POWERFUL FEATURE.
</p>
<p>
In `text` and `textSmall` you can set the correct numerical answer using the answer attribute.  User answers must be within 5% of specified value.  You can set a message to be displayed on a wrong answer using `messageWrong`.  
</p>
<p>
Note that `messageWrong` _is_ [[interpreted | Interpreted Expressions]], so `get`s and `eval`s can be used.
</p>
<p>
Example:
```
quiz: [
	{	
		type: 'text',
		label: 'This label will be displayed to the left of the text box',
		storeAs: 'thatOneAnswer',
                answer: 5,
                messageWrong: 'Your parents have been notified of your poor performance',
		text: 'Type your answer here.',
	},
	{	
		type: 'text',
		preText: 'This text will to above this question',
		label: 'This is another question that will be displayed below the first.',
		storeAs: 'thatOtherAnswer',
		text: 'Type your answer here.',
	},

```
</p>