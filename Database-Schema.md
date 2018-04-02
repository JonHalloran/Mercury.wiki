User
-
|key|type|note|
|----|----|----|
|id |int |PK|
|username| string| index, not null, unique| 
|photo_url |string|not null |
|password_digest| string|not null |
|session_token |string |index, not null, unique |
|total_distance| float| not null |


Friendships
-
|key|type|note|
|----|----|----|
|id| int| PK|
|user_id1| int| not null |
|user_id2| int| not null |

Course
-
|key|type|note|
|----|----|----|
|id| int| PK|
|name| string| index|
|user_id| int| not null |
|description| text| unique|
|image_url|string|| not null |

CourseGPS
-
|key|type|note|
|----|----|----|
|id| int| PK|
|course_id| int| not null |
|order| int|not null |
|logitude |flaot|not null |
|latitude| float|not null |

Workout
-
|key|type|note|
|----|----|----|
|id| int| PK|
|user_id| int| not null |
|course_id |int| not null |

Comments
-
|key|type|note|
|----|----|----|
|id |int |pk|
user_id |int |not null |
workout_id| int |not null |
body |text| not null |

Note: All db have timestamps