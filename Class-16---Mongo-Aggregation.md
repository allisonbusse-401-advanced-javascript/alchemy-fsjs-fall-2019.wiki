Mongo aggregation allows us to transform documents from a database through a multi-stage pipeline to produce aggregated results. Each pipeline stage might increase, decrease, or not affect the number of documents based on its query. 

Some of the most common pipeline stages include:
* $match: Filters documents to match a certain query
* $count: Returns a count of all documents in the current stage
* $group: Groups documents by a specified field (or multiple fields) and can also mutate the data for each group
* $limit: Define the number of documents to be returned
* $project: Reshape how documents are displayed including adding or removing fields
* $set: Add new fields to documents
* $unwind: Deconstruct an array field into separate documents for each index of the array.