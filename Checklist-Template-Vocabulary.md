## Checklist Template Properties

| Property | Expected Type | Description | Reference
|   ---    |      ---      |     ---     |    ---   |
|  name  |   Text   |   Name of the template   |  [http://schema.org/name](http://schema.org/name)
|  description  |   Text   |   Description of the template (optional)   | [http://schema.org/description](http://schema.org/description)
|  template-id  |   Number   |   The unique identifier for a template   |

## Entities

| Classes | Relations |   Href | Description
| --- | --- | --- | --- |
|  items  |   collection   |   /checklist-template/{template-id}/items   | This indicates a sub-entity of Checklist Template. This sub-entity is a resource for a collection of items belonging to the template

## Links

| Link Relation | Href | Description
| --- | --- | --- |
|  self  | /checklist-template/{template-id} | This is a link for the current resource, like the [rel link relation](https://tools.ietf.org/html/rfc4287) indicates
|  previous  | /checklist-template/{previous-template-id}  | This is a link for the previous (if exists) template of an user
|  next  | /checklist-template/{next-template-id}  | This is a link for the next (if exists) template of an user

## Template to create a new checklist template

| Name | Prompt
| --- | --- |
|  name | Template Name|
|  description | Description | 