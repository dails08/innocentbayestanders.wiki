## Prompt: HHS Insurance Marketplace prompt

### Overall problem: 

Currently very challenging for ACA (ObamaCare) patients to find suitable health care plans. 
They are only allowed to choose once a year, in the fall. And they might only be able to view one plan at a time. 

Given datasets: tabulated data: 

plan.zip 
prov.zip
drug.zip

### Phase 1: 

Put datasets in database and enable specific queries. 

If a patient specifies: location, deductible range, specific physicians, specific treatment options, specific drug coverage, return a list of suitable plans. 

### Phase 2: 

Address the "physician staleness" issue. 
Very often patients discover AFTER they sign up that their desired physician has shifted coverage options (no longer accepts plan) or no longer accepts new patients. The data for CMS is supposed to be updated every 30 days, but is often stale in this critical area. 

Solutions? 
- Before letting a patient choose a plan, the recommender gives the patient Physician contact info. The patient has to contact the Physician to ensure coverage before committing. 

-? 

### Phase 3: 

A recommender system for vague natural language types of queries. 
Based on: 

- "Like" patients? (Patients like you chose ...)
- ? 