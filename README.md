# DriverPass System Analysis and Design

## DriverPass project overview

The client was DriverPass, a company owned by Liam that wanted to help students prepare for their DMV exams. I designed a web application where students could take online practice tests, review their progress, and schedule behind-the-wheel lessons. DriverPass employees also needed a way to manage reservations and keep the training materials up to date.

## What I did well

I think I did particularly well breaking down what sounded like a simple request to schedule a driving lesson. An instructor could be available at a time when all the vehicles were already booked. I accounted for that by requiring the system to check the availability of the student, instructor, and vehicle before confirming a reservation.

## What I would revise

I would revisit the scheduling activity diagram and expand on what happens when a time slot is no longer available. For example, two students could select the same opening before either one confirms it. I would show the system checking availability again at confirmation and offering the second student other times without making them start over.

## How user needs shaped my design

I used the client interview to identify who would use the system and what each person needed to accomplish. I then used UML use cases to organize those tasks by role. One detail that stood out to me was that a student could book a lesson online or call the office and have an employee book it for them. I designed the system so both would work from the same schedule and the activity log would record who made each change. Considering how people actually make reservations helped me see where a design could lead to double bookings or confusion over who changed an appointment.

## How I approach software design

I start by walking through a task from the user's point of view. I use activity diagrams to map out the decisions involved and sequence diagrams to work through how the different parts of the system interact. In future projects, I would also create a simple prototype and ask users to complete a common task, such as rescheduling a lesson. Watching where they hesitate would help me catch assumptions I made before I start coding.
