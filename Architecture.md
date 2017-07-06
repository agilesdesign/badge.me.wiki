# Overview

# Entities

### Submissions
	Created by a User (relates to one user)
	Relates to one Photo
	Relates to one Proof
	Date Created
	Has one status, either:
		Date Approved
		Date Denied

### Uploads
	Has a Type ('App\Models\Photo', 'App\Models\Proof')
	Has a file in storage, knows file name, calculates directory based on config
	Relates to one Submission
		Has a calculated status through the Submission
		Has a User through the Submission
	Date Created
	Date Archived	

### User
	First Name
	Last Name
	Email Address
	Date Created
	Date Deleted
	Has none or many Groups

### Group
	Name / Title / Label

### ExternalIdentifiers
	Local Entity ID
	Local Entity (App\Models\User)
	An External App Entity ID
	An External App Entity (App\Models\Jenzabar\NameMaster)

### Revisions (current and historic)
	Whatever other shit the package has, based on configuration
	Updated by a User (relates to one User)
	Date Updated