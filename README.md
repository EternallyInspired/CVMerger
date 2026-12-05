# CVMixer
An app that finds job listings which match your job profile.


## Approach
System populates profile with skills, experience, education, career goals.
It will look for job listings with descriptions which the user would be suited for, then returns recommendations with clear explanations of why suitable.

## First user flow
1. The user enters skills and 
2. The app saves the profile.
3. The app compares it with a small collection of job listings.
4. The app shows recommended jobs, evidence of fit, possible gaps, and links to the original listings.
5. The user can mark recommendations useful or irrelevant.


## Data to store
- **Profile:** skills and examples, education or projects, interests, career goals, location, work preferences.
- **Job listing:** title, employer, description, location, source, original URL, date added.
- **Recommendation:** profile, job listing, fit evidence, possible gaps, explanation, user feedback.

## Technical approach



