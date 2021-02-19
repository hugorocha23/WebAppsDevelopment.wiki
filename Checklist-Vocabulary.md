## Checklist Properties

| Property | Expected Type | Description | Reference
|   ---    |      ---      |     ---     |    ---   |
|  name  |   Text   |   Name of the checklist   |  [http://schema.org/name](http://schema.org/name)
|  description  |   Text   |   Description of the checklist (optional)   | [http://schema.org/description](http://schema.org/description)
|  dateToCompletion  |   Text   |   Deadline for checklist to be completed. This property must follow [ISO-8601 date format](https://en.wikipedia.org/wiki/ISO_8601)  |  
|  status  |   Text   |   The current status of a checklist. It has values of "uncompleted" or "completed"   |
|  checklist-id  |   Number   |   The unique identifier for a checklist   |

## Entities

| Classes | Relations |   Href | Description
| --- | --- | --- | --- |
|  checklist-items  |   collection   |   /checklists/{checklist-id}/items   | This indicates a sub-entity of Checklist. This sub-entity is a resource for a collection of items belonging to the checklist

## Links

| Link Relation | Href | Description
| --- | --- | --- |
|  self  | /checklist/{checklist-id} | This is a link for the current resource, like the [rel link relation](https://tools.ietf.org/html/rfc4287) indicates
|  previous  | /checklist/{previous-checklist-id}  | This is a link for the previous (if exists) checklist of an user
|  next  | /checklist/{next-checklist-id}  | This is a link for the next (if exists) checklist of an user

## Template to create a new checklist

| Name | Prompt
| --- | --- |
|  name | Checklist Name|
|  description | Description | 
|  dateToCompletion | Completion Date
