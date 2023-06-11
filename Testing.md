# Frontend Tests:

| test name | Pre Condition | Test Data | Expected Results | Actual Results | passed |
| :---   | :--- | :--- | :--- | :--- | :--- |
| ViewCandidatesPage - test Edit Candidate option | A candidate needs to be clicked from the Jobs Page | Any Candidate object | the candidate's details will be replaced as the page suggests | | |
| ViewCandidatePage - test Notes Option | A candidate needs to be clicked from the Jobs Page | A single Candidate object | The candidate's notes field will be updated with the new information the user provided. | | |
| ManageJobsPage - test new job option | Navigate to the jobs table and press the "New Job" button | All the jobs in firebase | a new job will be created in firebase, and the jobs table will update | as expected, it updates in firebase and refreshes the table | v |
| ReportsPage -  test a single report | Navigate to the reports page from the navbar, double click on a report | Reports that are saved both in firebase and locally generated | the result will show what it advertised to show | | |
| DrushimPage - test that adding CV actually adds it in firebase, and updates the management system | navigate to the DrushimPage, choose a job and put information there | Candidates, Jobs and CandidateJobStatus | a new Candidate object will be created, and linked to a new CandidateJobStatus object | | |


# Backend Tests:

## General:
| test name | Pre Condition | Test Data | Expected Results | Actual Results | passed |
|:--- | :--- | :---| :--- | :--- | :---|
| deploy to firebase safely | click "build_and_deploy.bat" from main | All the project's files | the project will be hosted at gvanim-app.web.app | the website was hosted correctly, but mobile phones display was like desktop display | x |

### class Candidate:
| test name | Pre Condition | Test Data | Expected Results | Actual Results | passed |
| :---   | :--- | :--- | :--- | :--- | :--- |
| Add single object: no confict| there are no existing objects with conflicting data in the database |Candidate object to be added | The Candidate object is successfully added to the database without any conflicts | The Candidate object was added without conflicts to firebase | v |
|Add single object: with confict| There is an existing object in the database with conflicting data |Candidate object to be added |The Candidate object is added to the database, resolving any conflicts appropriately | | | 
Edit object: no conflict (check that all associated CandidateJobStatus and all associated file edited also[folder+CV]) | There is an existing Candidate object in the database without any conflicts. | Updated Candidate object, associated CandidateJobStatus, and associated files | The Candidate object, associated CandidateJobStatus, and associated files are successfully edited in the database. | |
Edit object: with conflict | There is an existing Candidate object in the database with conflicting data. | Updated Candidate object | The Candidate object is edited in the database, resolving any conflicts appropriately. Associated CandidateJobStatus and associated files are also updated accordingly. | |
Remove: check that all associated CandidateJobStatus removed also | There is an existing Candidate object in the database with associated CandidateJobStatus. | None (since the test is to remove an existing object) | The Candidate object and associated CandidateJobStatus are removed from the database. | |
Apply: one to one check that CandidateJobStatus added to the DB | There is an existing Candidate object in the database. | CandidateJobStatus to be added | The CandidateJobStatus is successfully added to the database for the corresponding Candidate object. | |
Apply: one to many check that CandidateJobStatus added to the DB | There is an existing Candidate object in the database. | CandidateJobStatuses to be added | The CandidateJobStatuses are successfully added to the database for the corresponding Candidate object. | |
UploadCv: check that file uploaded to Firestore, override the file if it exists | None (since the test is to upload a file) | CV file to be uploaded | The CV file is successfully uploaded to Firestore, replacing any existing file with the same name. | |
|UploadCv: check that file uploaded to firestore, Override the file if it exists| | | | | | | 
DeleteCv: check that the file was deleted | There is an existing CV file in Firestore. | None (since the test is to delete the file) | The CV file is successfully deleted from Firestore. | |
GetCvUrl: check that link works | There is an existing CV file in Firestore. | None (since the test is to retrieve the URL) | The URL for accessing the CV file is retrieved and functions correctly. | |
|GetCvUrl: check that link works| | | | | | | 
GetFilteredCandidates: with multiple arguments | There are multiple Candidate objects in the database with different filtering criteria. | Filtering arguments | The function retrieves and returns the filtered Candidate objects based on the provided arguments. | |
Permission: write-(new Candidate: everyone, edit: recruiter or admin), read-recruiter or admin | The user has appropriate permissions (admin, recruiter) for read and write operations. | None (since the test is to check permission restrictions) | Write operations for new Candidate objects are accessible to everyone, while edit operations are restricted to recruiters or admins. Read operations are accessible to recruiters or admins. | |

# More backend tests we haven't filled yet (just written name for now)

### class Job:
| test name | Pre Condition | Test Data | Expected Results | Actual Results | passed |
| :---   | :--- | :--- | :--- | :--- | :--- |
|test jobNumber generation (with >100 jobs in the DB)| | | | | v|
|test add single object: no confict| | | | |v| 
|test add single object: with confict| | | | |v|
|test edit object: no conflict| | | | |v| 
|test edit object: with conflict| | | | |v| 
|test remove: check that all assosied CandidateJobStatus removed also| | | | | |
|test getCandidatures: test that all assosied CandidateJobStatus are returned| | | | | |
|test getCandidates: test that all assosied Candidates are returned| | | | | |
|test getFilteredJobs: with multiple arguments| | | | | |
|test permission: wirte-admin or recruiter of sector, read-everyone| | | | | |
### class CandidateJobStatus:
| test name | Pre Condition | Test Data | Expected Results | Actual Results | passed |
| :---   | :--- | :--- | :--- | :--- | :--- |
|test addRecomendation: add single recomendation - file exist in firestore| | | | | |
|test addRecomendation: add more than 3 recomendations - block upload| | | | | |
|test getRecomendationUrl: gets a unique URL for every single recomendation file | Ensure there's a recommendation available for a candidate in a specific job (CandidateJobStatus) | The recomendation files, and CandidateJobStatus objects | the function will return a link for each object | the function returns 2 links for each object | x |
|test deleteAllRecomendation: delete files not exists in the firestore| | | | | |
|test editInterviewSummery: test case with 0 - add new summery.| | | | | |
|test editInterviewSummery: test case with 1 - add new summery.| | | | | |
|test editInterviewSummery: test case with 1 - adit first summery.| | | | | |
|test editInterviewSummery: test case with 10 - add new summery.| | | | | |
|test add single object: no confict| | | | | |
|test add single object: with confict| | | | | |
|test edit object: the new edited field are updated in DB| | | | | |
|test remove: check that all assosied recomendations files deleted from firestore| | | | | |
|test updateStatu: check that the Candidate get notification about the update| | | | | |
|test getFilteredCandidateJobStatuses: with multiple arguments| | | | | |
|test permission: wirte-(new CandidateJobStatus: everyone, edit: recruiter of sector or admin), read-recruiter or admin| | | | | |
### class Recruiter:
| test name | Pre Condition | Test Data | Expected Results | Actual Results | passed |
| :---   | :--- | :--- | :--- | :--- | :--- |
|test add single object: no confict (check add permission to sectors)| | | | | |
|test add single object: with confict| | | | | |
|test edit object: (check add/remove permission to sectors)| | | | | |
|test remove: check remove permission to sectors and login not works| | | | | |
|test addSector: check permission added| | | | | |
|test removeSector: check permission removed| | | | | |
|test getRecruitersFromDatabase: check that all Recruiters returned| | | | | |
|test permission: wirte-admin only, read-recruiter or admin| | | | | |
### class Role:
| test name | Pre Condition | Test Data | Expected Results | Actual Results | passed |
| :---   | :--- | :--- | :--- | :--- | :--- |
|test add single object: no confict| | | | | |
|test add single object: with confict| | | | | |
|test edit object: update in DB| | | | | |
|test remove: check that the object not exist in the DB| | | | | |
|test getAllRoles: test all roles returned| | | | | |
|test getOpenRoles: test all open roles returned| | | | | |
|test getClosedRoles: test all closed roles returned| | | | | |
|test permission: wirte-admin only, read-recruiter or admin| | | | | |
### class Stage:
| test name | Pre Condition | Test Data | Expected Results | Actual Results | passed |
| :---   | :--- | :--- | :--- | :--- | :--- |
|test add single object: no confict| | | | | |
|test add single object: with confict| | | | | |
|test edit object: update in DB| | | | | |
|test remove: check that the object not exist in the DB| | | | | |
|test getAllStages: test all roles returned| | | | | |
|test getOpenStages: test all open roles returned| | | | | |
|test getClosedStages: test all closed roles returned| | | | | |
|test permission: wirte-admin only, read-recruiter or admin| | | | | |
### Authentication:
| test name | Pre Condition | Test Data | Expected Results | Actual Results | passed |
| :---   | :--- | :--- | :--- | :--- | :--- |
|test registerRecruiter: the recruiter added according to Recruiter object passed as argument| | | | | |
|test loginRecruiter: valid user and pass| | | | | |
|test loginRecruiter: unvalid user| | | | | |
|test loginRecruiter: unvalid pass| | | | | |
|test loginAdmin: check Admin action works| | | | | |
|test logoutRecruiter: check that all Recruiter action is "permission denied"| | | | | |

<h1>combined test:<h1>

### test
| test name | Pre Condition | Test Data | Expected Results | Actual Results | passed |
| :---   | :--- | :--- | :--- | :--- | :--- |
|add 1 Candidate, add 1000 jobs, apply one to many: check the CandidateJobStatus is as expected, cv uploded| | | | | |
|add 1000 Candidate, add 1 jobs, apply many to one: check the CandidateJobStatus is as expected, cv uploded| | | | | |
|add 1000 Candidate, add 1000 jobs, apply one to one: check the CandidateJobStatus is as expected, cv uploded| | | | | |
|add 5 Candidate, add 5 jobs, apply many to many: check the CandidateJobStatus is as expected, cv uploded| | | | | |