## This wiki will define the application experience from the election runner's perspective.

_Who is an election runner?_ The election runner is the person in charge of conducting an election for an organization/group. This person has all the election polls (office, questions, choices, etc) and a list of all [voters](https://github.com/MagKoush/polling-view/wiki/MVP---Voter's-Experience) (users).

The following is the process of creating an election in our MVP app:

1. The election runner (_in our MVP, there is no login for an election runner, admins act as election runners_) starts a new election by providing the following top level info: election title, start date, end date
2. On the next page, the election runner adds polls to the election. This is done by adding the following for each poll: poll title, choices, type (single/multi-choice)
3. On the next page, the election runner adds voters. This is best done by uploading a csv file with 2 columns: email address, token code
4. The election runner verifies the info and submits the election.

***

_Note about voter (user) upload:_ The user toke code can be skipped if it can be randomly generated.