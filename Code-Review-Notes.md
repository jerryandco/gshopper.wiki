npm run lint - runs linter and tells you all the errors

- remove yarn.lock 
- remove text.rst
- remove notes.txt.
- check out git ignore to see what files are there
- remove issues.md 


Admin.js line 30

remove double quotes

more verbiage about why we are closing issues 
better pull request headline format

write tests while creating 

remove extra express.static in index.js
create validation for star rating, not beforeCreate


tests:
use instance methods or class methods to enter dummy data for tests


router.put(/admin) doesn't actually update
router.get('/' all users - have gate keeper function that asks if the person is authorized. 

consider using scopes in definitions as 'Scope' rather than 'defaultScope' so you can opt in and out of scopes when you want them
add a comment where createReview.reload(); to clear up why reload is used


Order.findById line 16, needs a .catch(next)
Order.create(req.body.order) can be Order.createWithCandy?? line 36. Use a static method 


Move more model logic to the model files instead of in routes 

REMOVE commented out code 

no need for dbTest file, shouldn't have it. 


don't need to require CSS in html, we can use SASS loader to just have corresponding css files for each component 

.catch on thunks (fetchUsersThunk) 

users should be aware of any state of deleting - pending, successful or failed. Try to make it not 'optimistic'. 

abstract out bulky functions into their own files and import them in. 