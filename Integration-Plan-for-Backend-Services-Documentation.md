# Query Methods Required (from other view-points)
For the integration process to be simpler and efficient, ideally the different viewpoints should follow the same domain model and Data Transfer Objects (DTOs). 
<ol>
<li>Receive all universities from the Manager Viewpoint (MV)
<li>Receive all courses from the MV
<li>Receive post mapping for tutor registration from Tutor Viewpoint (TV)
<li>Receive all tutors from the TV
<li>Receive Tutor availabilities for each tutor from the TV
<li>Receive tutor profile from TV
<li>Receive tutor confirmation indicating whether the tutor has accepted the session from the TV
</ol>

The API interface that we would need to use from other view-points are:

# Login for tutor
`public TutorDto loginTutor(String username, String password);`

# Register tutor
`public TutorDto registerTutor(String username, String password, Integer rate);`

# Approved request course from Manager
`public Course approveCourse(String CourseCode);`

# Get tutor availabilities
`public <Set>TutorAvailability getTutorAvailability(String tutorUsername);`

# Remove student from the system
`public void removeStudent (String username);`

# Remove Tutor from the system
`public void fireTutor (String username);`

