# bajaj-quiz

This is my submission for the Bajaj Finserv Health Java qualifier task given during the SRM internship drive.

## What the task was

We had to call a quiz API 10 times, each call gives some participant scores. The catch is the API repeats some data across polls so if you just keep adding scores without checking you'll get a wrong answer. Had to handle that and submit a clean leaderboard at the end.

## How to run

Just need Java.

javac QuizLeaderboard.java
java QuizLeaderboard


Will take around 45-50 seconds because there's a mandatory 5 second wait between each poll. Just let it run.

## What I did

Polled the API 10 times with poll values 0 to 9. For every event in the response I made a key using the roundId and participant name together. Stored all seen keys in a HashSet. If the same key came again in a later poll I skipped it, otherwise added the score.

After all polls done, sorted participants by total score and posted the result once to the submit endpoint. Built the JSON manually, didn't want to add any dependency just for this.

## Output I got

final scores:
Diana : 470
Ethan : 455
Fiona : 440
total = 1365
server said: {"regNo":"RA2311003012299","totalPollsMade":10,"submittedTotal":1365,"attemptCount":1}


Name - Om Bihari
Reg_no - RA2311003012299  
email_id - ob5158@srmist.edu.in
