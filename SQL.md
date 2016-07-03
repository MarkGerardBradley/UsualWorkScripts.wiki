### SQL queries on Australian Prime Ministers

List the name,  year commenced service as Prime Minister, party, state represented and the name of the Deputy Prime Minister for each Prime Minister that served for less than 2 years. Order by the year they commenced service as Prime Minister in ascending order
```
'''
SELECT prime_minister.pm_name, ministry.yr_comm, deputy_pm.party, prime_minister.state_rep, deputy_pm.deputy_name
    FROM prime_minister, ministry, deputy_pm
WHERE ministry.pm_name = prime_minister.pm_name
    AND ministry.party = deputy_pm.party
    AND deputy_pm.min_nr = ministry.min_nr
    AND prime_minister.yrs_served <=2
ORDER BY ministry.yr_comm ASC;

'''
