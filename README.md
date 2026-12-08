
The aim is to find and recommend jobs which the user would be a suitable candidate for.
This is achieved by matching job advertisements with the user's job profile.


## How it works
1. User uploaded cover letters, cvs and LinkedIn.
2. The app creates a structured career profile for the user based on the uploaded information.
3. The user specifies his work preferences and location into the app.
4. Within the user's query, This system searches for job listings with descriptions similar to their personal profile using an LLM.
5. The app returns some recommended jobs to the user, with evidence and explanation of suitablity. 


## Data to store
- **Profile:** skills and examples, experience, education, qualities, interests, career goals. 
- **Job listing:** title, employer, description, location, source, original URL, date added.
- 
- **Recommendation:** skillPassage, Requirement, experiencePassage, matchExtent, action?.

- **skillPassage:** ID, Document, bullet, phrases.
- ExperiencePassage?

  
## Technical approach



