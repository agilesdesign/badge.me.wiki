# Overview

# Entities
**Review semantics between "Has a", "should know", "relates to", and ones that don't use qualifiers**
### Submissions
	Has a created by User through Revisions
	Has a created at through Revisions
	Relates to one Photo
	Relates to one Proof
	Has one status, either:
		Date Approved
		Date Denied
	Has an updated by User through Revisions
	Has an updated at through Revisions


### Uploads
	Has a Type ('App\Models\Photo', 'App\Models\Proof')
	Has a file in storage, knows file name, calculates directory based on config
	The HasUploads Entity ID
	The HasUploads Entity type
	Date Archived
	Has an updated by User through Revisions
	Has an updated at through Revisions

### User
	Has a created by User through Revisions
	Has a created at through Revisions
	First Name
	Last Name
	Email Address
	Date Deleted
	Date Activated
	Date Deactivated
	Has none or many Groups
	Has an updated by User through Revisions
	Has an updated at through Revisions

### Group
	Name
	Has a created by User through Revisions
	Has a created at through Revisions
	Has an updated by User through Revisions
	Has an updated at through Revisions

### ExternalIdentifiers
	Local Entity ID
	Local Entity (App\Models\User)
	An External App Entity ID
	An External App Entity (App\Models\Jenzabar\NameMaster)

### Revisions (current and historic)
	Has a created by User
	Has a created at date
	The Revised Entity ID
	The Revised Entity type
	The Revised Entity data