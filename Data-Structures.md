# Class JBer
`JBer(English_Name, Hebrew_Name, Phone_Number, Roles, Birthdate, User_ID)`
***

The JBer class contains all the needed info about any JBer.
* English_Name (str) – The name in English of the JBer.
* Hebrew_Name (unicode) – The name in Hebrew of the JBer.
* Phone_Number (str) – The phone number of the JBer.
* Roles (List[str]) – The roles of the JBer within the JB.
  * None: no permanent role
  * fourth / fifth / sixth / seventh / eighth / ninth / JA: leader of the written grade
  * JB!!!: NJR
  * dev: developer of the bot
  * communication: the communication manager of the JBB
  * projects: the projects manager of the JBB
  * store: the store manager of the JBB
  * treasure: the treasurer of the JBB
  * criticize: the criticizer of the JB
* Birthdate (str): the birth date of the JBer. 'Xd-Xm'
* User_ID (int):  the telegram user id of the JBer

# Dictionaries
## Newbies dictionary
`{_id_: {"JBer": _JBer Class Object_, "stage": _stage_}}`
***

* Key: _id_ (str); the id of the new JBer. Value: {"JBer":_JBer Class Object_, "stage":_stage_} (dict)
* Key: "JBer" (str). Value: _JBer Class Object_ (JBer) – the information of the new JBer.
* Key: "stage" (str). Value: _stage_ (int) – indicator of which field to ask about.

## Nameies dictionary
`{_id_: _letter_}`
***

* Key: _id_ (str); the id of the new JBer. Value: _letter_ (str); the first of the name searched

## Editing dictionary
`{_id_:{"JBer":_JBer Class Object_, "field":_parameter_, "change":_change_}}`
***

* Key: _id_ (str); the id of the user making the changes. Value: {"JBer": _JBer Class Object_, "field": _parameter_, "change": _change_} (dict)
* Key: "JBer" (str). Value: _JBer Class Object_ (JBer) – the information of the edited JBer.
* Key: "field" (str). Value: _parameter_ (int) – indicator of which field to apply changes to.
  * English name
  * Hebrew name (currently not functional)
  * Phone number
  * Roles
  * Birth date
  * User ID
* Key: "change" (str). Value: _change_ (str) – the change to be applied

## activitors dictionary
`{_id_: {"grade": _grade_, "tags": [_tags_], "messageID": _messageId_, "files": {_fileName_: _fileID_}}}`
***

* Key: _id_ (str); the id of the user. Value: {"grade":_grade_, "tags": [_tags_], "messageID": _messageId_, "files": {_fileName_:_fileID_}}
* Key: "grade" (str). Value: _grade_ (str) – search for activities that fit this grade.
* Key: "tags" (str). Value: [_tags_] (List[str]) – list of the tags that are to be filtered.
* Key: "messageID" (str). Value: _messageID_ (int) – the id of the message that is to be edited.
* Key: "files" (str). Value: {_fileName_:_fileID_} (dict)
* Key: _fileName_ (str) – the name of the file found. Value: _fileID_ (str) – the Google Drive file ID of the file.
## Folders dictionary
`{_folder_: {_fileName_: {"file_id": _fileID_, "tags": [_tags_]}}}`
***

* Key: _folder_ (str) – the name of the folder. Value: {_fileName_: {"file_id": _fileID_, "tags": [_tags_]}} (dict)
* Key: _fileName_ (str) – the name of the file. Value: {"file_id": _fileID_, "tags": [_tags_]} (dict)
* Key: "file_id" (str). Value: _fileID_ (str) – the Google Drive file ID of the file.
* Key: "tags" (str). Value: [_tags_] (List[unicode]) – list of tags of the file.

# Lists
## Energizers list
(List[str]) – list of all the energizers found on the drive
## Lullaby list
(List[str]) – list of all the lullabies found on the drive
## Tags list
(List[unicode]) – list of all the tags of all the files found on the drive.
## JB_names list
(List[JBer]) – list of all the JBers found on the CSV file.