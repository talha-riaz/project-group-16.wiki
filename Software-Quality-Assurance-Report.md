## R1: Register a Student
Service method used: <br>
`createStudent(String username, String password, String name)` <br>
****Statement Coverage:**** 100% <br>
****Branches Covered:**** 4/4 <br>
****Branch Coverage:**** 100% <br>

`getStudentByUsername(String username)` <br>
****Statement Coverage:**** 100% <br>
****No Branches****

## R2: Log In Student
Service Method used: <br>
`getStudent(String username)` <br>
****Statement Coverage:**** 100% <br>
****Branches Covered:**** 2/2 <br>
****Branch Coverage:**** 100% <br>

## R3: Search Course using Course Number
Service Methods used: <br>
`getAllCourses()` <br>
****Statement Coverage:**** 100% <br>

`getCourse(String courseCode)` <br>
****Statement Coverage:**** 100% <br>
****Branches Covered:**** 2/2 <br>
****Branch Coverage:**** 100% <br>

## R4: Search Course using University
Service Methods used: <br> 
`getUniversity(String name)` <br>
****Statement Coverage:**** 100% <br>
****Branches Covered:**** 2/2 <br>
****Branch Coverage:**** 100% <br>

## R5: Search Course using Subject Category
Service Method used: <br> 
`getAllCourses()` <br>
****Statement Coverage:**** 100% <br>
****No Branches****


## R6: Tutor Profile
Service Method used: <br> 
`getCourse(String courseCode)` <br>
****Statement Coverage:**** 100% <br>
****Branches Covered:**** 2/2 <br>
****Branch Coverage:**** 100% <br>

## R7: Request New Course

Service Method used: <br> 
`getCourse(String courseCode)` <br>
****Statement Coverage:**** 100% <br>
****Branches Covered:**** 2/2 <br>
****Branch Coverage:**** 100% <br>

Service Methods used: <br> 
`getUniversity(String name)` <br>
****Statement Coverage:**** 100% <br>
****Branches Covered:**** 2/2 <br>
****Branch Coverage:**** 100% <br>

Service Method used: <br> 
`createCourse(String courseCode, String subject, University university)` <br>
****Statement Coverage:**** 100% <br>
****Branches Covered:**** 10/12 <br>
****Branch Coverage:**** 83.3% <br>

Service Method used: <br> 
`updateCourse(String courseCode, String subject, University university, Boolean isRequested)` <br>
****Statement Coverage:**** 100% <br>
****Branches Covered:**** 10/12 <br>
****Branch Coverage:**** 83.3% <br>

## R8: Book a Session

Service Method used: <br>
`getStudent(String username)` <br>
****Statement Coverage:**** 100% <br>
****Branches Covered:**** 2/2 <br>
****Branch Coverage:**** 100% <br>

Service Method used: <br>
`getTutor(String username)` <br>
****Statement Coverage:**** 72.2% <br>
****Branches Covered:**** / <br>
****Branch Coverage:**** % <br>

Service Method used: <br>
`getRoom(Integer roomNr)` <br>
****Statement Coverage:**** 70.6% <br>
****Branches Covered:**** / <br>
****Branch Coverage:**** % <br>

Service Method used: <br>
`getCourse(String courseCode)` <br>
****Statement Coverage:**** 100% <br>
****Branches Covered:**** 2/2 <br>
****Branch Coverage:**** 100% <br>

Service Method used: <br>
`createSession(Integer id, Boolean isConfiremed, Time startTime, Time endTime, Date date, Boolean isGroupSession, Set<Student> tutee, Tutor tutor, Room room, Course course)` <br>
****Statement Coverage:**** 83.6% <br>
****Branches Covered:**** / <br>
****Branch Coverage:**** % <br>

Service Method used: <br>
`updateTutor(String username, String name, String password, Double hourlyRate, Set<Session> pendingSessions, Set<Session> sessions)` <br>
****Statement Coverage:**** 94.8% <br>
****Branches Covered:**** / <br>
****Branch Coverage:**** % <br>

## R9: Check Room Availability
_No service method used_ <br>


## R10: Notify Tutor

Service Method used: <br>
`getCourse(String courseCode)` <br>
****Statement Coverage:**** 88.2% <br>
****Branches Covered:**** 6/6 <br>
****Branch Coverage:**** 100% <br>

## R11: Assign Room

Service method used: <br>
`getSession(Integer id)` <br>
****Statement Coverage:**** % <br>
****Branches Covered:**** / <br>
****Branch Coverage:**** % <br>

Service method used: <br>
`getAllLargeRooms()` <br>
****Statement Coverage:**** % <br>
****Branches Covered:**** / <br>
****Branch Coverage:**** % <br>

Service method used: <br>
`getSession(Integer id)` <br>
****Statement Coverage:**** % <br>
****Branches Covered:**** / <br>
****Branch Coverage:**** % <br>

Service method used: <br>
`createRoomBooking(Integer id, Time startTime, Time endTime, Date date)` <br>
****Statement Coverage:**** 100% <br>
****Branches Covered:**** 21/24 <br>
****Branch Coverage:**** 87.5% <br>

Service method used: <br>
`updateSession(Integer id, Boolean isConfiremed, Time startTime, Time endTime, Date date, Boolean isGroupSession, Set<Student> tutee, Tutor tutor, Room room, Course course)` <br>
****Statement Coverage:**** % <br>
****Branches Covered:**** / <br>
****Branch Coverage:**** % <br>

Service method used: <br>
`getAllSmallRooms()` <br>
****Statement Coverage:**** % <br>
****Branches Covered:**** / <br>
****Branch Coverage:**** % <br>

## R12: Cancel Session
Service method used: <br>
`deleteSession(Integer id)` <br>
****Statement Coverage:**** % <br>
****Branches Covered:**** / <br>
****Branch Coverage:**** % <br>

## R13: Tutor Reviews

Service method used: <br>
`createTutorReview(String id, String comments, Tutor reviewee, int rating,Student reviewee)` <br> 
****Statement Coverage:**** 93.9% <br>
****Branches Covered:**** 2/2 <br>
****Branch Coverage:**** 100.0% <br>
## R14: Student Reviews
Service method used: <br>
`createStudenReview(String id, String comments, Student reviewee, Tutor reviewer)` <br> 
****Statement Coverage:**** 92.6% <br>
****Branches Covered:**** 4/6 <br>
****Branch Coverage:**** 66.6% <br>

## R15: Manage Session
_No service method used_ <br>

