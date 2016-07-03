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

```
For each Prime Minister that did not lead a Labor government, list their name, the year they commenced service as Prime Minister, the party they led and the year they finally lost office. Order by the year they commenced service.
```
'''
SELECT ministry.pm_name, MIN(ministry.yr_comm) AS start_year, ministry.party, MAX(ministry.yr_comm) AS finish_year 
    FROM ministry 
WHERE party * 'Labor'
GROUP BY pm_name, party
ORDER BY MIN(yr_comm) ASC;

'''

```
Did any Deputy Prime Minister(s) subsequently become Prime Minister? List the Deputy Prime Ministers name, the year that he/she commenced as Deputy Prime Minister, the year he/she commenced as Prime Minister and the party that they led. Order the list by name, year commencing as Prime Minister and Party in ascending order.
```
'''
SELECT ministry.pm_name, MIN(ministry.yr_comm) AS deputy_pm_start_year, MAX(ministry.yr_comm) AS pm_start_year, ministry.party
    FROM ministry, deputy_pm
WHERE deputy_pm.deputy_name = ministry.pm_name
GROUP BY ministry.pm_name, ministry.party
ORDER BY ministry.pm_name, MAX(yr_comm), ministry.party ASC;

'''
 