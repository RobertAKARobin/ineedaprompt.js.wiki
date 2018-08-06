```
	A big, ugly, and old dog
	A dog who is big, ugly, and old
	A big dog who is ugly and old

	A big, ugly, and old dog *who is* running
	Running, a big, ugly, and old dog
X	A big running ugly and old dog
	Big and running, an ugly and old dog
	Big, running, ugly, and old, a dog
X	A big running dog who is ugly and old
X	A big playing-air-guitar dog who is ugly and old
	A dog who is big, ugly, old, and running

	Big, ugly, old, and running
X	Running, big, ugly and old

	A dog and a cat who is running
	A cat who is running and a dog
X	Running a cat and a dog
	A running cat and a dog

	A cat who is running and sneezing and a dog
X	A running, sneezing cat and a dog



Verb cannot come before noun
Verb cannot come before adjective
Action cannot come before object

Valid
	adj* noun verb*
	noun verb*
	adj* verb*
	adj* noun
	verb* adj* noun
```


```

describe('A prompt', ()=>{
	xit('is made of objects')
})

describe('A object', ()=>{
	describe('that is a "subject"', ()=>{
		xit('contains one noun')
		xit('does not contain a verb')
		xit('ends with a noun or location')
	})
	describe('that is a "description"', ()=>{
		xit('does not contain a noun')
	})
	xit('must end with a noun or verb')
	describe('containing two items', ()=>{
		xit('is delimited with "and"')
	})
	describe('containing three or more items', ()=>{
		xit('is delimited with a comma between all but the last 2 items')
		xit('is delimited with an Oxford comma between the last 2 items')
	})
})

describe('A description', ()=>{
	xit('does not contain a noun or a verb')
})

describe('An item', ()=>{
	xit('has a "type" of object, action, or description')
	describe('that is an object', ()=>{
		xit('contains any number of adjectives followed by a noun')
		xit('begins with "a" if the first word does not start with a vowel')
		xit('begins with "an" if the first word starts with a vowel')
	})
	describe('that is an action', ()=>{
		xit('contains any number of adverbs followed by a verb')
	})
	describe('that is a description', ()=>{
		xit('contains any number of adjectives or adverbs followed by one or no locations')
		xit('converts the adverbs to adjectives by stripping the "-ly" ending')
	})
	describe('containing two words of the same part of speech', ()=>{
		xit('delimits the words with "and"')
	})
	describe('containing three or more words of the same part of speech', ()=>{
		xit('delimits all but the last 2 words with a comma')
		xit('delimits the last 2 words with an Oxford comma')
	})
})
```

```
require('mocha')

describe('A prompt', ()=>{
	xit('is made of objects and descriptions')
})

describe('An object', ()=>{
	xit('is zero or more adjectives followed by one noun')
	describe('followed by two or more objects', ()=>{
		xit('should end with ","')
	})
	describe('followed by another object', ()=>{
		xit('should end with "and"')
	})
	describe('followed by a description', ()=>{
		xit('should end with "who is" unless preceded by one or more objects')
	})
})

describe('A verb', ()=>{
	xit('must not come between an adjective and a noun')
})

describe('An action', ()=>{
	describe('not followed by an object', ()=>{
		xit('must not end with a preposition')
	})
})
```