Thinking about a solid design before starting implementation is important in my opinion. That said, for this project, I find myself unsure on how I want to set it up specifically.

There are two major things at play:
- Managing a project
- Handling article creation and editing

## Overall Architecture
For the management part, I think a microservice architecture with RestAPIs would be sufficient. Request and response would be fast enough to cover the demand for the most part. If, by some miraculous reason, this project gets off the ground and R&R will be too much to handle for single services, it should be relatively easy to scale proper services horizontally - likely by implementing a loadbalancer with a eureka discovery server and clients. However, the project is not there yet, far from it.

For handling article editing, it becomes a different story. A good chunk of data - albeit flattened and not full html of course - will be processed frequently. I'd like the system to be capable of "saving" article state every minute with 100 concurrent users (see [Initial Features](https://github.com/Tavern-Rumours/TavernRumoursCMS/wiki/Initial-Features)). The best way I know to get this done relatively quickly, would be using an event-driven architecture.

So, my first thoughts for Tavern Rumours' CMS is to combine microservice and event-driven architecture.

## Data Management
The same issue arises for data management as well with a similar result as the architecture discussion.

For the management side, I believe a relational database is actually perfect: it would allow for quick queries usually based on uuids to retrieve data and setting up the different relations between them.

However, for handling article editing, it would be a terrible idea. With large chunks of data in a single table, performance is bound to suffer. It isn't unheard of to create articles that are several thousand words long _without_ any formatting, let alone with formatting. Essentially, it'll be a map of the article uuid and the content, that's it. The content could be split into multiple parts for the webpage eventually, but that can still be solved within the article content json. Therefore, I think it'd be a good idea to use a nosql database just for the content paired with its uuid. This way, it doesn't matter for whom the content is, whether that be a project homepage, a category page, an article, or maybe something entirely else that I hadn't thought of just yet.

## Design Startpoint
With that thought out for a bit, I think the first signs of a design are starting to form. The architecture will likely look something like this:

```mermaid
flowchart TB
    consumer(("Consumer"))
    gateway["`
    **API Gateway**
    _Routing_
    _Authentication_
    `"]
    queue(["`
    **Message Queue**
    `"])
    management["`
    **Project Management Service**
    _CRUD Operations_
    `"]
    content["`
    **Content Service**
    _Processing Edits_
    `"]
    db_sql[("`
    **SQL Database**
    _Project Data_
    `")]
    db_nosql[("`
    **NoSQL Database**
    _Content_
    `")]
    
    consumer -->|Requests| gateway
    gateway -->|Responds| consumer

    gateway ----> content
    gateway --> queue
    queue --> content
    queue --> management
    gateway ----> management

    content -->db_nosql
    management --> db_sql
```