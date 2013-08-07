<p>
If a user is viewing the simulation through the concept warehouse (cw.edudiv.org), answers can be sent to the CW database.  Each question and response to be sent is tagged with a question or answer id.  Ids should be coordinated with the concept warehouse.  If questions tagged with ids are used outside of the CW, nothing will be sent.  Examples below.
</p>
<p>
For multiple choice, both the question and the responses must be tagged.  The question has a `CWQuestionId` attribute and the answers have a `CWAnswerId` attribute.  For short answer questions, the question has a `CWQuestionId` attribute.
</p>
###Multiple choice question
```
quiz: [
	{
		type: 'multChoice',
		CWQuestionId: 1,
		questionText: '<p>If we compress the adiabatic system pictured to the right at a constant external pressure from state 1 to state 2, which of the following equations best represents the work done?</p>',
		options:[
			{text:"## W = -\\int_{V_{1}}^{V_{2}}P_{sys}dV ##", correct: false, message:"That's not correct", CWAnswerId: 1},
			{text:"## W = - V\\Delta P_{ext} ##", correct: false, message:"That's not correct", CWAnswerId: 2},
			{text:"## W = -P_{ext}\\Delta V ##", correct: true, CWAnswerId: 3},
			{text:"## W = -T\\Delta V ##", correct: false, message:"That's not correct", CWAnswerId: 4}
		]
	},
]
```

###Short answer question
```
quiz: [
	{
		questionText: "Above is a well insulated piston cylinder assembly.  Place the block on top of the piston and observe the response.  Calculate the amount of work that the piston and block did on the system?",
		CWQuestionId: 4, 
		type: 'textSmall', 
		storeAs: 'WorkDoneAnswer', 
		units: 'kJ', 
		boxText: ''
	}
]
```