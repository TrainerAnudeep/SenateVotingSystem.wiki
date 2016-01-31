# Scenario:

Congratulations!  You have been selected by the United States Senate to create a Java solution for managing the voting on motions once debate has concluded on the senate floor.

The system you create must accept votes on a specified motion, tabulate Yeas and Nays and determine whether motions pass or fail.

* No votes can be accepted upon a motion until it is opened for voting.
* When a motion is closed for voting, a result is returned that describes 
      whether the motion passed or failed
      the number of votes for and against
      the time that voting opened and closed
* A motion cannot be closed for voting less than 15 minutes after it was opened.
* No voter can vote more than once on the same motion.
* The maximum votes that can be received on a motion is 101.
* If voting is a tie, then an attempt to close the motion for voting will cause it to enter a special “tied” state.  
    In the “tied” state, the Vice-president of the United States is the only person allowed to vote.  Once the VP votes, the motion is automatically closed.
    The VP is not allowed to vote except when voting has entered the “tied” state.
    If the VP is not available to vote, then voting can be forced to the closed state which causes the motion to fail.
* The system must support a query to discover the current state of a motion.

Do not build a UI; instead, include JUnit tests with your code to verify all the above requirements.  Do not authenticate voters or persist results (another government entity will be responsible for that).

IMPORTANT:   Immediately after your work is complete, a team of government experts will take over maintenance of the code.  There is no budget to pay you for consulting in the future, so write code that can be easily understood and maintained by others without wasting tax payer money.
