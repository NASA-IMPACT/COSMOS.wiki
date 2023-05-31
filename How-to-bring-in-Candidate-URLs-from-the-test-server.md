# Bringing in select collections

1. Log into the test server (bastion)

2. From the bastion, RDP into the following server 10.51.14.135

3. On the server, open up Anaconda Powershell Prompt (miniconda3) and navigate to E:\sde-indexing-helper\config_generation

4. Find python file called `export_collections.py` and, in the list called `COLLECTIONS_TO_UPLOAD`, add a list of collection config folders. 

5. Run `python export_collections.py` 

6. This will upload zipped json files to the S3 bucket [here](https://s3.console.aws.amazon.com/s3/buckets/sde-ingest-static-files?region=us-east-1&prefix=scraped_urls/&showversions=false).

7. Go to the collections admin page [here](https://sde-indexing-helper.nasa-impact.net/admin/sde_collections/collection/).

8. Select collection ONE OR TWO AT A TIME (otherwise celery might throw an error because each process tries to write to postgres at the same time). Then from the dropdown menu click on `Import candidate URLs`


# Bringing in everything on the test server

Follow steps, 1, 2, 3 from above.

4. Run `python export_whole_index.py`

5. This will upload one large zipped json file to the S3 bucket [here](https://s3.console.aws.amazon.com/s3/buckets/sde-ingest-static-files?region=us-east-1&prefix=scraped_urls_all/&showversions=false).

6. Log into the `sde_indexing_helper` server and navigate to the folder `sde_indexing_helper`. Run `drun /bin/bash`. Then inside the docker run `python manage.py load_urls_from_s3`


If you spot something in the pipeline or this documentation that can be optimized, be the change you wish to see in the world. :D
