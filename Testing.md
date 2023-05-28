#Backend Testing:

### class Candidate:
| test name | Pre Condition | Test Data | Expected Results | Actual Results | passed |
| :---   | :--- | :--- | :--- | :--- | :--- |
| Add single object: no confict| there are no existing objects with conflicting data in the database |Candidate object to be added | The Candidate object is successfully added to the database without any conflicts | The Candidate object was added without conflicts to firebase | v |
|Add single object: with confict| There is an existing object in the database with conflicting data |Candidate object to be added |The Candidate object is added to the database, resolving any conflicts appropriately | | | 
|Edit object: no conflict (check that all assosied CandidateJobStatus and all assosied file edited also[folder+CV])| | | | | | 
|Edit object: with conflict| | | | | | | 
|Remove: check that all assosied CandidateJobStatus removed also| | | | | | | 
|Apply: one to one check that CandidateJobStatus added to the DB| | | | | | | 
|Apply: one to many check that CandidateJobStatus added to the DB| | | | | | | 
|UploadCv: check that file uploaded to firestore, Override the file if it exists| | | | | | | 
|DeleteCv : check that the file was deleted| | | | | | | 
|GetCvUrl: check that link works| | | | | | | 
|GetFilteredCandidates: with multiple arguments| | | | | | | 
|Permission: wirte-(new Candidate: everyone, edit: recruiter or admin), read-recruiter or admin| | | | | | | 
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
| test name | passed |
| :---   | :--- |
|test addRecomendation: add single recomendation - file exist in firestore| | | | | |
|test addRecomendation: add more than 3 recomendations - block upload| | | | | |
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
| test name | passed |
| :---   | :--- |
|test add single object: no confict (check add permission to sectors)| | | | | |
|test add single object: with confict| | | | | |
|test edit object: (check add/remove permission to sectors)| | | | | |
|test remove: check remove permission to sectors and login not works| | | | | |
|test addSector: check permission added| | | | | |
|test removeSector: check permission removed| | | | | |
|test getRecruitersFromDatabase: check that all Recruiters returned| | | | | |
|test permission: wirte-admin only, read-recruiter or admin| | | | | |
### class Role:
| test name | passed |
| :---   | :--- |
|test add single object: no confict| | | | | |
|test add single object: with confict| | | | | |
|test edit object: update in DB| | | | | |
|test remove: check that the object not exist in the DB| | | | | |
|test getAllRoles: test all roles returned| | | | | |
|test getOpenRoles: test all open roles returned| | | | | |
|test getClosedRoles: test all closed roles returned| | | | | |
|test permission: wirte-admin only, read-recruiter or admin| | | | | |
### class Stage:
| test name | passed |
| :---   | :--- |
|test add single object: no confict| | | | | |
|test add single object: with confict| | | | | |
|test edit object: update in DB| | | | | |
|test remove: check that the object not exist in the DB| | | | | |
|test getAllStages: test all roles returned| | | | | |
|test getOpenStages: test all open roles returned| | | | | |
|test getClosedStages: test all closed roles returned| | | | | |
|test permission: wirte-admin only, read-recruiter or admin| | | | | |
### Authentication:
| test name | passed |
| :---   | :--- |
|test registerRecruiter: the recruiter added according to Recruiter object passed as argument| | | | | |
|test loginRecruiter: valid user and pass| | | | | |
|test loginRecruiter: unvalid user| | | | | |
|test loginRecruiter: unvalid pass| | | | | |
|test loginAdmin: check Admin action works| | | | | |
|test logoutRecruiter: check that all Recruiter action is "permission denied"| | | | | |

<h1>combined test:<h1>

### test
| test name | passed |
| :---   | :--- |
|add 1 Candidate, add 1000 jobs, apply one to many: check the CandidateJobStatus is as expected, cv uploded| | | | | |
|add 1000 Candidate, add 1 jobs, apply many to one: check the CandidateJobStatus is as expected, cv uploded| | | | | |
|add 1000 Candidate, add 1000 jobs, apply one to one: check the CandidateJobStatus is as expected, cv uploded| | | | | |
|add 5 Candidate, add 5 jobs, apply many to many: check the CandidateJobStatus is as expected, cv uploded| | | | | |