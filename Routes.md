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

    post to `/login/`, also requires *studentid* and *password* as form data. Currently, passwords are not encrypted and transmitted.

```
requests.post('/login/', files={
    'studentid': "0000",
    'password': "1234"
})
```

- logout

    just post to `/logout/`

```
requests.post('/logout/')
```

- create user

    Creating student require _studentid_, _password_, _TA_ as json type data. This user create as **TA** when *TA* is true. 

```
requests.post('/user/' json={
    "studentid": "0000",
    "password": "1234",
    "TA": false
})
```

- create challenge

    Creating challenge require *title*, *cate*, *start*, *due*, *desc*, *label*, *train*, *test* as form data. *cate* is category of challenge, must be one of `Metric`[Classification, mIOU, mAP]. *start* and *due* is data type. *desc*, *label*, *train* and *test* are files.

```
requests.post('/challenge/')
```

- create submission

    Creating submission require *desc*, *file*. *desc* is string format as form data. *file* is submission file. It's require login.

```
requests.post('/challenge/')
```

- create notice

- create qna

