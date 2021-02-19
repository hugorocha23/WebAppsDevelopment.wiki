## Item Properties
| Property | Expected Type | Description | Reference
|   ---    |      ---      |     ---     |    ---   |
|  name  |   Text   |   Name of the template   |  [http://schema.org/name](http://schema.org/name)
|  description  |   Text   |   Description of the template (optional)   | [http://schema.org/description](http://schema.org/description)
|  state  |   Text   |   The state of an item (can take two values: completed/uncompleted)    |
|  item-id  |   Number   |   The identifier for an item   |
|  checklist-id  |   Number   |   The identifier for the item checklist   |
|  template-id  |   Number   |   The identifier for the item template| 

## Entities

| Classes | Relations |   Href | Description
| --- | --- | --- | --- |
|  items or template_items  |   collection   |   /checklist-template/{template-id}/items or /checklist/{checklist-id}/items  | This indicates a parent entity of Item. This parent entity is a resource for a collection of items belonging to the checklist/template

## Links

| Link Relation | Href | Description
| --- | --- | --- |
|  self  | /checklist/{checklist-id}/items/{item-id} or /checklist-template/{template-id}/items/{item-id} | This is a link for the current resource, like the [rel link relation](https://tools.ietf.org/html/rfc4287) indicates
|  previous  | /checklist/{checklist-id}/items/{previous-item-id} or /checklist-template/{template-id}/items/{previous-item-id}  | This is a link for the previous (if exists) item in the checklist
|  next  | /checklist/{checklist-id}/items/{next-item-id} or /checklist-template/{template-id}/items/{next-item-id}  | This is a link for the next (if exists) item in the checklist

## Template to create a new item

| Name | Prompt
| --- | --- |
|  name | Item Name|
|  description | Item Description | 