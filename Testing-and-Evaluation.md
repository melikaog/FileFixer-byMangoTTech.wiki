
Test Cases And Suites

The test suite is located in the test folder in the file-fixer src folder.


...FileFixer-byMangoTTech/file-fixer/src/Test

User testers are able to run each method of the SubmissionsTest class individually. You will see that, if run together, not all of the test cases will have completed without errors. This is normal since each method in this class tests a different scenario (based on the samples given on my-elearning for testing). For example: 

AllValidSubmissionsTest() method will only run successfully and without errors using sample3 case_i.zip placed in the filesToRenameFolder. Any other sample will result in an error thrown as the expected result will not be equal to the actual result from the assert() statement within this method. 

For vsCode users, you may run tests by going to the beaker Icon on the left menu bar of the application. You may run the individual tests on methods by hovering over that method and clicking the leftmost play button.





You will see that there are five tests under the SubmissionsTest class. Without too much detail, the overall idea for each method is as follows: 

AllValidSubmissionsTest() - this method checks for 49 records in the provided CSV. If 49 pdfs are processed, i.e. 49 students are renamed from convention 1 to convention 2, the test passes. Otherwise, it fails.

sample3 case_i.zip is used for this test

NoPDFsToRenameTest() - this method checks for 49 records in the provided CSV. If 0 pdfs are processed, i.e. 0 students are renamed from convention 1 to convention 2, the test passes. Otherwise, it fails.’

	sample3 case_ii.zip is used for this test

SomeInvalidFlaggedSubmissionsTest() - this method checks for 49 records in the provided CSV. If 30 pdfs are processed, i.e. 30 students are renamed from convention 1 to convention 2, and 19 students are flagged in the “DID NOT SUBMIT” text file, the test passes. Otherwise, it fails. 

The difference between this method and the following is that it prints those students who are flagged in the debug console. 

For this test a sample was created by the developers consisting of 30 PDF files in convention 1, and 19 files in no convention (not in convention 1).

SomeInvalidSubmissionsListTest() - this method checks for 49 records in the provided CSV. If 30 pdfs are processed, i.e. 30 students are renamed from convention 1 to convention 2, and 19 students are flagged by being placed in the “DID NOT SUBMIT.txt” file - the test passes. Otherwise, it fails.

	sample3 case_iv.zip is used for this test

AllInvalidFlaggedSubmissionsTest() - this method checks for 49 records in the provided CSV. If 0 pdfs are processed, i.e. 0 students are renamed from convention 1 to convention 2, and 49 students are flagged by being placed in the “DID NOT SUBMIT.txt” file - the test passes. Otherwise, it fails. 

	This method also prints the flagged submissions in the console.

	sample3 case_v.zip is used for this test

