Features to add:

More question-asking tools:

```javascript
alfred.add('talk to me', function *() {
  // this is for open-ended questions where the answer can
  // be any amount of data
  var topic = yield this.ask('What are we talking about?');
  
  // this method of asking a question will result in the answer
  // being compiled with pennyworth
  var data = yield this.ask('Who are you?', 'I am $name');
  
  // this method of asking a question is to select an answer
  // from a series of answers
  var answer = yield this.ask('Do you need any more help?', ['yes', 'no']);
});
```