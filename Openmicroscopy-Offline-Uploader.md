This project aims at providing a means of uploading images to OMERO without the need of having an operation system session open on the client machine. The background is that on our imaging facility users upload images from our analysis and acquisition pcs. However they pay for the time the os session is opened on the machine. Besides the machine is blocked for a new user while the last user is uploading images.

The idea is to create for each upload request an xml-file that contains the list of images to upload and a number of other information (target project, tags, comments, ...)

The user can use a cli and/or a gui client to create the xml file in a normal os session. A batch program that can be run by a system service is watching the folder containing the upload request xml files. It does the upload using the omero cli or api and reports progress into another file.

A number of requirements must be met:
- the normal functioning of the machine must not be disturbed
- the upload must be able to continue gracefully after an interuption
- success and failure must be reported to the user (email or online)
- it might be good to protect the images for which upload requests exists from being moved or deleted

