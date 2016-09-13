#Persistent of resources
Currently the content part of resource is persisted to S3 on controller layer, <b> S3 credential file is located at ~/.aws/credential </b>. Ideally this change shall be made in model layer, separate content first, persist/change/delete on s3, then call super of create/update/delete of model.

#Format mismatch
Right now xhr request of resource are wrongly directed to widget_html, this made turbo-link unusable on resource management page, need an overall fix on format categorization and format based resource fetch routing solution 