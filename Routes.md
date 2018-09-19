Routes API and examples

## Route map

- `/`: main page

- `/challenge/`
    - ***GET***: show list of challenges
    - ***POST***: create new challenge, *require permission*
- `/challenge/<id>`
    - ***GET***: show challenge by id
    - ***POST***: create new submission, *require login*
    - ***PUT***: change challenge by id, *require permission*
    - ***DELETE***: delete challenge by id,

- `/notice/`
    - ***GET***: show list of notices
    - ***POST***: create new notice, *require permission*
- `/notice/<id>`
    - ***GET***: show notice by id
    - ***DELETE***: delte notice by id

- `/qna/`
    - ***GET***: show list of qna
    - ***POST***: create new qna, *require login*
- `/qna/<id>`
    - ***GET***: show qna by id
    - ***DELETE***: delete qna by id

- `/submission/<id>`
    - ***GET***: show submission by id, ***not implemented***
    - ***DELETE***: delete submission by id, ***not implemented***

- `/user/`
    - ***GET***: show user profile, *require login*
    - ***POST***: create new user, *require permission*
    - ***PUT***: update user indo, *require login*
    - ***DELETE***: delete user by id, *require permission*

- `/login/`
    - ***GET***: show login page
    - ***POST***: try login
- `/logout/`
    - ***POST***: try logout

## Examples

This is API examples using CLI or python.

- login

- logout

    just post to `/logout/`

- create user

- create challenge

- create submission

- create notice

- create qna

