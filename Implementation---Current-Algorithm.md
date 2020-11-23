Welcome to the Implementation Page!
## Purpose
The purpose of this algorithm is to automate Greenwood' current matchmaking process between mentors and students to save them time. Since they already have an app under development that they want this algorithm to fit into, and are under the process of digitising their past records, we have prototyped an algorithm and a rough UI that may help them.

## Inputs
Our algorithm uses three sources of inputs: Greenwood’s Database, a Mentor UI, and a Student UI. 
Input 1: Greenwood Database
![image](https://user-images.githubusercontent.com/14848333/99937579-17a08800-2d8c-11eb-89ab-d67893fb2115.png)
Greenwood is storing/will store student info that they get from student applications in a database. From there, we are extracting students' technical skills, education level, and industry of preference.

Input 2: Mentor UI
![image](https://user-images.githubusercontent.com/14848333/99937638-330b9300-2d8c-11eb-8a4d-90d938af4e56.png)
From an easy to use UI on the mentor landing page, we gauge **their** gender, technical skill, availability, the industry experience that they have, and preferred education level of their student. There are some more features we intend to work with if/when we work with Greenwood in the future such as their past with Greenwood as students/mentors, their current college year, the job they're in, etc. All these features will be thoroughly worked on when we're able to work closely with the members of Greenwood.

Input 3: Student UI
![image](https://user-images.githubusercontent.com/14848333/99937651-3acb3780-2d8c-11eb-9037-1d48a2062958.png)
To take into account the comfort level a student can have with different types of people, our UI asks them a couple of simple questions, whose answers alter the algorithm to yield personalised results.

## Algorithm:
With these features in place, the algorithm gives the students an ordered list of mentors they can choose from. To ensure complete control, students also have filters if they feel the results do not accurately represent their needs.
The algorithm will work as follows:


