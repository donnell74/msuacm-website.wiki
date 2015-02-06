## What is a Merge Issue?
Sometimes a line of code you worked on has been edited by someone else
When this occurs git is unsure of what to do and its up to you to go in and say what's what

## What do I do First?
Pull in the primary repository to your forked version

### Local Repository

Read through the merge issue. It will state what files there were clashes on.
Open the associated file.

## What do all these lines mean?
###EXAMPLE: The problem file

`<<<<<<< HEAD:index.html`<br />
`<div id="footer">contact : email.support@github.com</div>`<br />
`=======`<br />
`<div id="footer">`<br />
 `please contact us at support@github.com`<br />
`</div>`<br />
`>>>>>>> iss53:index.html'<br />
###Fixing the file
The HEAD up to the ===== is what was in the primary repository's file
From ===== to >>>> is your version

Sometimes this calls for careful analysis of what code was in the head.
You may be replacing that old code or keeping both parts. Here we are replacing it.
`<div id="footer">`<br />
`please contact us at email.support@github.com`<br />
`</div>`<br />