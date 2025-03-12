This is primarily a dump of features that come from the top of my head. I suspect most of them will be implemented at some point, but in no particular order just yet.

The goal is to come up with a mvp first and build from there while keeping futureproofing in mind.

**Generic**
- A user can create an account
- A user can log in

**CRUD Operations**
(Create, Read, Update, Delete)
- CRUD operations for a Project
- CRUD operations for a Category
- CRUD operations for an Article
- CRUD operations for an Image
- CRUD operations for custom CSS

**Organisation**
- Projects can have one or more categories
- Categories can have one or more articles

**Real Time Editing and Versioning**
- Capable of handling autosave every minute by 100 concurrent users
- Version control up to 5 versions per article

**Community**
- A logged in user can follow one or more projects
- Any user can view/read public content
- Draft and private content can only be viewed/read by the project owner
- A logged in user can like any article or category
- A logged in user can leave a comment on any article or category