Steps when doing a new release:
* create a release branch with a name `rel${ver}working` e.g. for version 3.1 branch name is `rel3.1working`
* [stress test](Stress-testing) both 64bit and 32bit versions
* test other stuff
* build and upload a release `go run tools\build\main.go -release -upload`
* test crash reporting works
* verify have been uploaded by downloading, installing, testing
* test crash-testing works (`SumatraPDF.exe -crash-on-open`, check crash report has been submitted)
* update website for the new version
* create a tag `release3.1`. TODO: automate this with a script
* upload sources to s3. TODO: automate this by porting `scripts\upload_sources.py` as `tools\upload_sources.go`
* make an announcement on the forum
* write a blog post, tweet
* after a week or so trigger auto-update check

Testing crash reporting:
* download the binary (both 32bit and 64bit)
* run with `-crash-on-open` flag
* open a document
* verify crash report was submitted

Testing PdfPreview.dll:
* preferably starting with a clean machine, install Sumatra
* in explorer, navigate to a folder that has PDF files
* switch view to thumbnails
* in time a preview should show up

Currently we only ship PDF preview

Testing PdfFilter.dll:
* put a PDF file with fairly unique text in Documents folder
* allow time for it to be scanned
* search for that unique text from task bar, choose "My Stuff" on Windows 10
* that document should be found
