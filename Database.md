### Candidate:

Test

Checkbox

test add single object: no conflict

test add single object: with conflict

test edit object: no conflict (check that all associated CandidateJobStatus and all associated file edited also \[folder+CV\])

test edit object: with conflict

test remove: check that all associated CandidateJobStatus removed also

test apply: one to one check that CandidateJobStatus added to the DB

test apply: one to many check that CandidateJobStatus added to the DB

test uploadCv: check that file uploaded to firestore, Override the file if it exists

test deleteCv: check that the file was deleted

test getCvUrl: check that link works

test getFilteredCandidates: with multiple arguments

test permission: write-(new Candidate: everyone, edit: recruiter or admin), read-recruiter or admin
<h1>Unit Tests<h1>

### Candidate:

*   test add single object: no conflict
*   test add single object: with conflict
*   test edit object: no conflict (check that all associated CandidateJobStatus and all associated file edited also \[folder+CV\])
*   test edit object: with conflict
*   test remove: check that all associated CandidateJobStatus removed also
*   test apply: one to one check that CandidateJobStatus added to the DB
*   test apply: one to many check that CandidateJobStatus added to the DB
*   test uploadCv: check that file uploaded to firestore, Override the file if it exists
*   test deleteCv: check that the file was deleted
*   test getCvUrl: check that link works
*   test getFilteredCandidates: with multiple arguments
*   test permission: write-(new Candidate: everyone, edit: recruiter or admin), read-recruiter or admin

### Job:

*   test jobNumber generation (with >10000 jobs in the DB)
*   test add single object: no conflict
*   test add single object: with conflict
*   test edit object: no conflict
*   test edit object: with conflict
*   test remove: check that all associated CandidateJobStatus removed also
*   test getCandidatures: test that all associated CandidateJobStatus are returned
*   test getCandidates: test that all associated Candidates are returned
*   test getFilteredJobs: with multiple arguments
*   test permission: write-admin or recruiter of sector, read-everyone

### CandidateJobStatus:

*   test addRecomendation: add single recommendation - file exist in firestore
*   test addRecomendation: add more than 3 recommendations - block upload
*   test deleteAllRecomendation: delete files not exists in the firestore
*   test editInterviewSummery: test case with 0 - add new summary.
*   test editInterviewSummery: test case with 1 - add new summary.
*   test editInterviewSummery: test case with 1 - edit first summary.
*   test editInterviewSummery: test case with 10 - add new summary.
*   test add single object: no conflict
*   test add single object: with conflict
*   test edit object: the new edited field are updated in DB
*   test remove: check that all associated recommendations files deleted from firestore
*   test updateStatu: check that the Candidate get notification about the update
*   test getFilteredCandidateJobStatuses: with multiple arguments
*   test permission write-(new CandidateJobStatus: everyone, edit: recruiter of sector or admin), read-recruiter or admin

### Recruiter:

*   test add single object: no conflict (check add permission to sectors)
*   test add single object: with conflict
*   test edit object: (check add/remove permission to sectors)
*   test remove: check remove permission to sectors and login not works
*   test addSector: check permission added
*   test removeSector: check permission removed
*   test getRecruitersFromDatabase: check that all Recruiters returned
*   test permission: write-admin only, read-recruiter or admin

### Role:

*   test add single object: no conflict
*   test add single object: with conflict
*   test edit object: update in DB
*   test remove: check that the object not exist in the DB
*   test getAllRoles: test all roles returned
*   test getOpenRoles: test all open roles returned
*   test getClosedRoles: test all closed roles returned
*   test permission: write-admin only, read-recruiter or admin

### Stage:

*   test add single object: no conflict
*   test add single object: with conflict
*   test edit object: update in DB
*   test remove: check that the object not exist in the DB
*   test getAllStages: test all roles returned
*   test getOpenStages: test all open roles returned
*   test getClosedStages: test all closed roles returned
*   test permission: write-admin only, read-recruiter or admin

### Authentication:

*   test registerRecruiter: the recruiter added according to Recruiter object passed as argument
*   test loginRecruiter: valid user and pass
*   test loginRecruiter: invalid user
*   test loginRecruiter: invalid pass
*   test loginAdmin: check Admin action works
*   test logoutRecruiter: check that all Recruiter action is "permission denied"

<h1>Combined Tests<h1>

### multiple candidatures:

*   add 1 Candidate, add 1000 jobs, apply one to many: check the CandidateJobStatus is as expected, cv uploaded
*   add 1000 Candidate, add 1 jobs, apply many to one: check the CandidateJobStatus is as expected, cv uploaded
*   add 1000 Candidate, add 1000 jobs, apply one to one: check the CandidateJobStatus is as expected, cv uploaded
*   add 5 Candidate, add 5 jobs, apply many to many: check the CandidateJobStatus is as expected, cv uploaded