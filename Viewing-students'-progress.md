Once you've set up a skillsaudit and asked students to rate their skills, you'll be able to get a detailed report of the confidence for each student for every skill in that topic as well as an overview of each user in each group.

You can track students' progress by click on the 'Track students progress' button at the top and bottom of the page shown when you click on any skillsaudit. 

Here's an overview of what all of the data on screen means:

![image](https://user-images.githubusercontent.com/760604/33808950-9246c914-dde6-11e7-866a-e81a05e3cdcc.png)

1. Average confidence level for this topic.
This is calculated by getting the latest confidence rating for every skill in this skillsaudit (or 0, if that skill hasn't been rated yet) and finding the mean of all of those values. It should give you a good idea of how confident that student is on this topic as a whole. This value is also stored in the moodle gradebook for the current course.

2. Average progress for this topic.
This is calculated by finding the difference between the lowest confidence rating for each skill and the highest confidence rating for each skill and then finding the mean of all of those values. A high value here means that the student's confidence has increased dramatically over time. This value is also stored in the moodle gradebook for the current course.

3. Coverage for this topic.
This is calculated by counting how many of the skills in this skillsaudit have been rated so far compared to the total number of skills selected as being relevant. 100% here means that the student has rated their confidence in each skill at least once. Multiple ratings for the same skill are ignored here (you can't have more than 100%).

4. Number of times each skill has been rated
This number shows how many times an individual skill has been rated. A lower number here compared to other students means that they might have missed an instruction to update their confidence ratings.

5. Time an individual skill was last rated
If you've asked all students to complete a particular skillsaudit for homework or as part of a lesson, this detail allows you to check who's not followed that instruction. It also gives an idea of how up to date the confidence ratings are.

6. Lowest confidence for an individual skill
The little coloured blob on top of a confidence rating indicator shows the student's lowest confidence rating for an individual skill. The gap between the blob and the right hand side of the coloured bar shows how much progress that student has made in terms of confidence for that particular skill. If the student has only rated their confidence once, this indicator is pretty meaningless. The skillsaudit module is designed to allow students to go back and re-rate their confidence (at the end of a topic or whilst revising) so this indicator gains more meaning over time as their confidence (hopefully) increases.

7. Latest confidence indicator for an individual skill
This coloured bar shows the confidence rating that that student saved most recently. Students are given buttons with words to click on (by default: Very low, low, medium, high and very high) but their confidence is saved as a percentage (0, 25, 50, 75 and 100% respectively). If you change the confidence settings in the options page to have fewer or more options, the percentages will be calculated based on the order and number of options (e.g. Low, medium and high will equate to 0, 50 and 100%). These values are subjective for each student so I'd advise against treating the percentages as means of comparing students confidence with each other. What I hope that this value will show is a quick indication of who is struggling with any particular skill so you can focus your attention towards supporting them.

8. Average confidence for the whole course
This value is similar to (1) but takes all the skills for each skillsaudit in the current course into account rather than those just for the current topic / skillaudit. The higher number the better. This value is also stored in the moodle gradebook.

9. Coverage for the whole course
This value is similar to (2) but takes all the skills for each skillsaudit in the current course into account rather than those just for the current topic / skillsaudit. The higher number the better. This value is also stored in the moodle gradebook.

10. Autorefresh option.
If you've asked students to update their skillsaudit confidence ratings in a lesson, you may want to see your summary screen update in real time. Changing this drop down box will allow you to choose how frequently the table updates (every second, 5s, 30s or minute).

11. Highlight skills option
Changing this drop down box will give a quick tick or cross next to each individual skill for every student based on some frequently used scenarios:

- Skills that have been rated within the last 24 hours; 
- Skills that have been rated at least once;
- Skills that have been rated at least twice (usually I ask students to update their ratings once at the start of a topic and again at the end so that they can demonstrate progress)

12. Group option
Changing this option will allow you to see a summary of any group if the course is set up to have groups of students.
If the course doesn't have any groups, this will just show All Students.

# Tips:

- If you hover your mouse over any skill ID number you should see the description of that skill
- If you click on any individual skill for any student you can see the ratings and comments that student has saved for that skill:
![Seeing an individual skill summary](https://user-images.githubusercontent.com/760604/33797986-fd423c00-dd08-11e7-9888-a73f8adf52c7.png)
- If you click on any student's name you'll see all of the comments they've saved and an overview of how their confidence and coverage has changed over time (for the current skillsaudit / topic as well as the whole course):
![Viewing a user's summary](https://user-images.githubusercontent.com/760604/33809233-8e0efac4-ddeb-11e7-9e50-5ad6df71b9fd.png)
