**Disclaimer:** Notes here are based on our experience, not rules by Amazon so they are subject to our tests and perception. 

## Jibri 
We have noted that **t2** is the AWS line that allows to load the generic kernel needed for the sound driver used by Jibri.<br />
We have tested,
* t2 - <span>&#10004;</span>
* t3 - <span>&#128473;</span>
* c5 - <span>&#128473;</span>

So for now and 'til we get more info we'll suggest to stick with AWS t2 instances for jibri nodes.