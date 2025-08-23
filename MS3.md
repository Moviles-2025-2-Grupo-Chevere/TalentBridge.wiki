# Brainstorming process

During our brainstorming process, we performed a "Yes And" activity. We started understanding the issues we were thinking about and expanding on them with our own struggles and from those around us. It was quite productive, as we ended up diving deep and understanding the issues we were trying to understand and afterwards solve. The brainstorming activity was divided in two sessions. The main points that we came up with for both of them can be found in the table below.


|Session 1| Session 2|
|---|---|
|**Problem / Need**<br>- Students need a platform to connect with each other for projects.<br>- Current issues:<br>&nbsp;&nbsp;- Unclear project contexts.<br>&nbsp;&nbsp;- Difficulty finding committed volunteers.<br>&nbsp;&nbsp;- Lack of visibility into past experiences.<br><br>**Key Features / Requirements**<br>- **Project Clarity**: Clearly describe project goals, responsibilities, expectations, and required skills (not just degrees).<br>- **Connections**: Include history of past projects, highlight soft skills, and allow both learners and experienced students to participate.<br>- **Accessibility**: Information should be available anywhere; scope: the entire university.<br>- **Value / Rewards**: Specify rewards (resume-building, certificates, employer reviews, experience) even if not monetary.<br>- **Search & Discovery**: Use structured tags (skills, time, field of study); avoid vague/informal postings.<br>- **Networking & Engagement**: Support announcements; enhance resumes and career development.<br>- **Dual Views**: One for students seeking projects, one for project leaders seeking team members.<br><br>**Concerns**<br>- Uncertainty about how widespread the problem is.<br>- Past difficulty recruiting unpaid volunteers.|**Problem / Need**<br>- Students struggle to find jobs in their field.<br>- Example: Electrical engineering graduates often end up making websites.<br>- Civil engineering graduates also struggle to find jobs.<br>- Job offers are not easy to find.<br>- University job fairs often focus on industrial and systems engineering, leaving others out.<br>- Many opportunities are located outside the city.<br><br>**Key Requirements**<br>- Companies should specify:<br>&nbsp;&nbsp;- What exactly they want.<br>&nbsp;&nbsp;- The programs or tools they use.<br>&nbsp;&nbsp;- Skills required (e.g., not just “Python” but also “Pandas,” “SciPy,” etc.).<br>- Consider the recruiters’ perspective — what do they want?<br>- Facilitate international connections.<br>- Companies should explain clearly what they do (e.g., not just “make models”).<br>- Differentiate from LinkedIn by showing clearer requirements.<br>- Many companies only hire from certain universities — allow filtering by university.  
|


# Decision process
**Taks**: [Max 1 points] You must explain the decision process based on what you have
learned to select one idea (i.e., converge and divergence strategies). Include the
process that you used to choose the idea for the semester. It must be clear that
you used one of the techniques taught in class

**Answer**

During and off the class session, the team applied the convergence and divergence process: 

> The key is follow the divergence-convergence pattern. Divergence is a simple but powerful tool in creative thinking, as it allows people to explore a wide search space without limitations (like in a brainstorming session) (taken from the course book).

We took turns intervening on the ideas given. We focused on building upon the previous ideas, coming up with "diverging" paths of thinking. For that, we began our contributions with "Yes, and", and sometimes with "Yes, but". A rough summary of the transcript (the original is in the [previous](https://github.com/Moviles-2025-2-Grupo-Chevere/Grupo-Chevere-API/wiki/MS2#brainstorm-process) entry of the wiki) of our first brainstorming session is the one shown in the section above.

After the brainstorming session, the team debated about which problem to choose. We had already narrowed it down to the problems outlined above. After careful consideration, we realized that the problem about a lack of job opportunities had a lot of already popular alternatives like LinkedIn or ZipRecruiter. On the other hand, we realized the other problem (connecting Students for Multidisciplinary Projects) hasn't been tackled just yet and is sitll open for solutions. It allows as to have an unexplored market and a more targeted ans specific solution. Hence, allowing us to be innovative in the field and quite possibly more impactful.

# Empathy Maps

## Perspective: Student who wants to publish a project and find collaborators from other specialties. 
<p align="center">
<img class="center" width="500" alt="image" src="https://github.com/user-attachments/assets/8ea73115-4c56-4676-9921-989d48d4fc1f" />
</p>

<p align="center">
<img width="500" alt="image" src="https://github.com/user-attachments/assets/ef19b89d-4ed3-4cbc-a7c6-11bb8ec32cd4" />
</p>

<p align="center">
<img width="500" alt="image" src="https://github.com/user-attachments/assets/9c58a4b8-d88c-4e5f-8ba5-2a9be175e6c5" />
</p>
## Perspective: Student that is looking for jobs or projects in order to get more experience.

<p align="center">
<img width="500" alt="image" src="https://github.com/user-attachments/assets/12b3593e-b8e3-4874-8e6e-17297dc6ad68" />
</p>

## Perspective: Student that is looking for jobs or projects as a way to gain money.
<p align="center">
<img width="500" alt="image" src="https://github.com/user-attachments/assets/bcd4e313-5ac5-471b-9eb2-b4c7821685bd" />
</p>




# Persona

## Sara Angarita-Persona Hypothesis
<p align="center">
<img width="500" alt="image" src="https://github.com/user-attachments/assets/c0ff0491-ff46-4a35-bd48-abaacaaa75cd" />
</p>

## Omar Pérez-Persona Hypothesis
<p align="center">

<img width="500" height="624" alt="image" src="https://github.com/user-attachments/assets/63b525fb-4156-452e-b586-734c031705d1" />

</p>

## David Cuevas-Persona Hypothesis
<p align="center">

<img width="500" height="624" alt="image" src="https://github.com/user-attachments/assets/5029d109-f252-4b7f-a0d4-ae42f2bee906" />" />

</p>


# Description of the solution chossen

After thorough consideration, trying to understand the problem and the users suffering from it, we have decided to create an application that takes into account the perspective of the main two types of users we found in our interviews:

Recruiters leading projects or research (students or professors) looking for students with the necessary skills and experience to work in their project.
Students trying to find projects to either gain experience or trying to get monetary value out of it.
Our mobile application will be able to unite them in a single platform, allowing students to find their perfect match with a project and vice versa. To do so, we will have 4 main views: 

1. Profile view
2. Students list view
3. Projects list view
4. Create a Project view

1. Profile view

Whitin this profile view, users will be able to add their contact information (name, email, home university, academic year, current location and a brief description of their interests and studies. More importantly, user will be able to add their skills... as specific as they might be. For example, a skill might be Python (knowing how to use this programming language) or it might be more specific, like Pandas (knowing how to use this Python library in particular). A skill might be Virtual Prototyping for Architecture (knowing how to model virtually) or it might more specific, like Autodesk (being able to use this particular software for modeling). This skills will be visible for recruiters and other students, so that they can see if the user's skills are useful for their particular needs. Additionally, users will be able to add their experience, so that recruiters and other students see if they have worked in similar tasks. A protype for said view can be found below.
<p align="center">
<img width="500" alt="image" src="https://github.com/user-attachments/assets/ed046766-8ad0-4af7-a410-a29735405c67" />
</p>


2. Students list view

Within this view, recruiters and other students will be able view a list of all students possibly looking for projects. This list will be filterable by the Major of the Student (in case a student from a particular major is needed), by Skills (in case a particular set of skills is needed) and by University (in case the student has to be from an specific university). This view in particular tackles the issue in which recruiters have a hard time looking for students for their projects. A prototype for said view can be found below.

<p align="center">
<img width="500"  alt="image" src="https://github.com/user-attachments/assets/258b7f62-9d2f-4f59-be36-f704a27e2a9b" />
<img width="500" alt="image" src="https://github.com/user-attachments/assets/ab172ef1-2477-4572-a2b1-8a4220550e65" />
</p>

3. Projects list view

Within this view, students will be able to view a list of all the projects in which they might be interested. Said projects will be filterable by type of payment (either paid with money or with experience), required skills (necessary skills needed to work in the project), and university in which the project is being held. This view in particular tackles the issue in which students have a hard time finding projects that match their skills and the type of payment they are looking for. A prototype for said view can be found below.

<p align="center">
<img width="500" alt="image" src="https://github.com/user-attachments/assets/ed06083b-67c7-4c5f-8199-133f3e736762" />

<img width="500" alt="image" src="https://github.com/user-attachments/assets/27d4496d-8749-4cde-ab4a-002e80fa1a3f" />
</p>


4. Create a project view. 

Within this view, recruiters will be able to create their offer for a certain project. They can add basic information like Project Title, Company or Organization leading the project, a description for the project, duration for said project and expected team size. More importantly they can add the required skills for said project and the compensation (payment or experience) they are willing to give. Once this project is created, it will be posted in the projects list view stated beforehand. A prototype for said view can be found below.

<p align="center">
<img width="500" alt="image" src="https://github.com/user-attachments/assets/91cf2857-712b-4e01-a65f-46b1b97f897f" />
<img width="500" alt="image" src="https://github.com/user-attachments/assets/20399a9b-8071-498c-9432-508a87f62285" />
</p>


With this application we hope to solve the issues previously explained. On the one hand, we believe this will be the solution for students struggling to find projects, as it will show available projects with the required skills and the proposed payment. On the other hand, it will be the solution for project leaders or professors that can't seem to find students interested or skillful enough for their particular necessities, by making their project visible and helping them find students with the skills they require. 
