User
-
|key|type|note|
|----|----|----|
|id |int |PK|
|username| string| index| 
|photo_url |string|
|password_digest| string|
|session_token |string |index|
|total_distance| float| 

Friendships
-
|key|type|note|
|----|----|----|
|id| int| PK|
|user_id1| int| FK >- User.id|
|user_id2| int| FK >- User.id|

Course
-
|key|type|note|
|----|----|----|
|id| int| PK|
|name| string| index|
|user_id| int| FK >- User.id|
|description| text| unique|
|image_url|string||

CourseGPS
-
|key|type|note|
|----|----|----|
|id| int| PK|
|course_id| int| FK >- Course.id|
|order| int|
|logitude |flaot||
|latitude| float|

Workout
-
|key|type|note|
|----|----|----|
|id| int| PK|
|user_id| int| FK >- User.id|
|course_id |int| FK >- Course.id|

Comments
-
|key|type|note|
|----|----|----|
|id |int |pk|
user_id |int |FK >- User.id
workout_id| int |FK >- Workout.id
body |text 

Note: All db have timestamps