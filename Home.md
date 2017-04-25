Welcome to the smallbackendproject wiki!


Chris Hyatt's Comments on the project.

1)
I would create another column in the table to insert the change over time at the time of insertion.  Right now it is done when creating the JSON file.  This might add processing time when dealing with such a large data set as it is now.  Currently, the script is already set up for batch entries.  But, a limit might be needed to separate the batches up so that the queries do not reach the batch limit.  From the API reference the batch limit for facebook is 50 requests and mySQL is around 800B.
2)
There might be an issue with using a single compute node to run all the cron jobs.  I would think that the network bandwidth would hit a limit with 100,000 jobs.  Staggering cron jobs over time may help.  But, that is still 1666 queries every minute.  It might be useful to use a mapreduce method over a number of compute nodes.
3)
If the work is divided up between multiple compute nodes there could be a chance of race conditions.  However, mySQL allows the user to lock the tables.  This could help prevent those cases of race conditions.  Also, it might be good to calculate the expected number of entries for a given company and check it against the actual number of entries.  Lastly, with a little bit of linear regression, one could check the actual fan_count data against the projected values over time.  Assuming that the values are linear in nature.