# Date
17 October 2016

# Time
17:00 - 19:00

# Location
BM Lobby, Bogazici University

# Expected vs. In Attendance
* [x] [Ahmet Ercan Tekden](Ahmet-Ercan-Tekden)
* [ ] [Furkan Erdem Perşembe](Furkan-Erdem-Perşembe)
* [x] [Esma Özelbaş](Esma-Özelbaş)
* [x] [Mehmet Utkan Gezer](Mehmet-Utkan-Gezer)
* [x] [Kayahan Taşyaran](Kayahan-Taşyaran)
* [x] [Ezgi Tekdemir](Ezgi-Tekdemir)
* [x] [İsmail Enes Yılmaz](İsmail-Enes-Yılmaz)
* [x] [İrem Zöğ](İrem-Zöğ)

# Objectives
* Discuss admins in the system. Is it neccesary? How to implement?
* Initial [Database Schema](https://github.com/bounswe/bounswe2016group12/wiki/Database-Schema) generated, a detailed talk and confirmation of each group member is obligatory. Utkan's comment on Issue #71 will be discussed.
* Addition to 1 person to Android Team must be disccussed.
* [Project plan](Project-Plan) is to be reviewed.

# Conclusions
- Skipped the discussion of the admins.
- Discussed over the Database Schema, decided that the following revisions are necessary:
  - Terminology in the [Requirements Glossary](https://github.com/bounswe/bounswe2016group12/wiki/Requirements#glossary) must be followed.
  - Versions for a comment shall be kept via introduction of two new types; `commentversion` and `comment_commentversion`. `commentversion` will essentially be what `comment` currently is. Other one will relate comments with their versions, and will keep a boolean to indicate whether the commentversion-in-question is the latest revision.
  - `relation` type needs an `is_symmetric` boolean, to ease the frontend job.
  - `user` type needs a field for its provided e-mail.
  - Comments (not their versions, comments themselves) have to get related with the owning users.
- Enes agreed on becoming a member of the Android team, provided that he'll receive help from the more experienced.
- Review of the project is delayed, in favor of the preparation of the presentation.

### on the Presentation (about Mockups and Scenarios)
- Ezgi and Utkan will be the ones on the stage for the presentation.
- Enes and İrem will be the ones keeping their eyes on the customers. They shall try to figure how the customer feels throughout the presentation, and keep the track of their mood with respect to what is being explained at that moment.
- 
- 