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

```
For each Prime Minister that did not lead a Labor government, had four or more children and enjoyed outdoor sports, list their name, party, recreation(s), name of their spouse and number of children.

```
SELECT DISTINCT ministry.pm_name, ministry.party, pm_recreation.recreation, pm_marriage.spouse_name, pm_marriage.nr_children
    FROM ministry, pm_marriage, pm_recreation
WHERE ministry.pm_name = pm_marriage.pm_name
    AND ministry.pm_name = pm_recreation.pm_name
    AND pm_recreation.pm_name = pm_marriage.pm_name
    AND pm_recreation.recreation NOT LIKE 'antique*'
    AND pm_recreation.recreation NOT LIKE 'reading'
    AND pm_recreation.recreation NOT LIKE 'theatre'
    AND pm_recreation.recreation NOT LIKE 'music'
    AND ministry.party * 'Labor'
    AND pm_marriage.nr_children >= 4;
'''
