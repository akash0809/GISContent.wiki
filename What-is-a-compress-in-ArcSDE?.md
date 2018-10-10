When a versioned geodatabase is edited over time, the delta tables ([A&D](https://github.com/akash0809/GISContent/wiki/Adds-&-Deletes-Delta-Table-(A&D))) increases in size and the number of associated states and lineages increase. As a housekeeping activity, geodatabase compress is required every day if you have a high volume of edits to maintain database performance and remove unused data.


If larger the delta tables and the more states, the more data ArcGIS must process every time you display or query a version on ArcMap. Therefore, the greatest impact on performance is not the number of versions but the amount of change contained in the delta tables for each version. As a result, versions can have different query response times. 


During compression, the states that are no longer referenced by a version are removed and rows in the delta tables move to the business table. A compress operation can only be performed by the geodatabase administrator (SDE) and operates against all states in the geodatabase.