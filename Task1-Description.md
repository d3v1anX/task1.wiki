# Preparation:
Checkout the repository from https://github.com/d3v1anX/task1

The base is:
* Laravel 10.2.6
* Livewire 3.0.0-beta.9
* Laravel Jetstream

# Task:
Imagine you are a driving instructor and you have at least 5 driving students every day.

# Problem:
The students always have different availability, and they cannot always attend the driving lessons as the instructor envisions.
Therefore, an "interactive" scheduling needs to be implemented with the students.
The instructor should be able to log in to an internal area where they can create a daily schedule.
The instructor specifies the day (e.g., Saturday, 19th August 2023) and provides time blocks for conducting driving lessons. 

For example:
Saturday, 19th August 2023

08:00 - 09:30 AM

10:00 - 11:30 AM

12:00 - 01:30 PM

02:00 - 03:30 PM

04:00 - 05:30 PM

The instructor has a selection of students and adds them to the day.
Subsequently, the students receive an email with a secure link displaying the time block options. 
Each student can choose one or more time blocks that they are available for. They can also indicate if they are not available the entire day.
The students should provide two priority levels: "Definitely can" and "Only if absolutely necessary".

Once all students have confirmed their selections, the system generates a schedule that takes the students' choices into account, weighted by priority. 

Each student then receives an email with a PDF containing the daily schedule. In the PDF for the students, all participant names, except for their own, should be anonymized.
The instructor also receives an email with the PDF containing the daily schedule, including all names and times.

# Usable Tools:
You should implement the entire project using Laravel, Livewire, and TailwindCSS. You are allowed to utilize any tools or install additional dependencies with Composer that will assist you in solving this problem.
Attempt to create a user-friendly interface based on TailwindCSS.

# Time Constraint:
6 days, each consisting of 8 hours.
If you finish earlier, please contact me via email at [patrick.luehr@baaboo.com](mailto:patrick.luehr@baaboo.com).

# Completion of the Task:
Commit your work to the GitHub repository and schedule a discussion of the results.