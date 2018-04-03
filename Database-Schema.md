`users`
-
|key|type|note|
|----|----|----|
|id |int |PK|
|email| string| index, not null, unique |
|first_name| string| not null| 
|last_name| string| not null|
|photo_url |string|not null |
|password_digest| string|not null |
|session_token |string |index, not null, unique |
|total_distance| float| not null |

* index on email and session_token, unique: true

`friendships`
-
|key|type|note|
|----|----|----|
|id| int| PK|
|user_id1| int| not null, foreign key |
|user_id2| int| not null, foreign key |

* user_id1 and user_id2 refer to users table\
* Index on combination of user_id1 and user_id2, unique: true

`courses`
-
|key|type|note|
|----|----|----|
|id| int| PK|
|name| string| index, not null|
|user_id| int| not null, foreign key |
|description| text| unique|

* user_id refers to users table\
* Index on name

`courselocations`
-
|key|type|note|
|----|----|----|
|id| int| PK|
|course_id| int| not null, index, foreign key |
|order| int|not null |
|logitude |flaot|not null |
|latitude| float|not null |

* course_id refers to courses table\
* Index on course_id

`runs`
-
|key|type|note|
|----|----|----|
|id| int| PK|
|user_id| int| not null, foreign key |
|course_id |int| not null, foreign key |
|date| date| not null|

* course_id refers to courses table\
* user_id refers to users table\
* Index on user_id and course_id

`comments`
-
|key|type|note|
|----|----|----|
|id |int |pk|
user_id |int |not null, foreign key |
run_id| int |not null, foreign key |
body |text| not null |

* user_id refers to users table\
* run_id refers to runs table\

Note: All db have timestamps