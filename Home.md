# ClickHouse-Grafana

This Docker container provides an integrated ClickHouse + Grafana pair for development. 


### ReadMe Examples
The following queries power the provided screenshot examples, based on the [ontime](https://clickhouse.yandex/docs/en/getting_started/example_datasets/ontime.html) dataset. To insert the required data in ClickHouse, please follow the dedicated [tutorial](https://github.com/lmangani/docker-clickhouse-grafana/wiki/ClickHouse-Tutorial) first.

![image](https://user-images.githubusercontent.com/1423657/32409700-ef67af3e-c1b0-11e7-80d6-cf75172f9f38.png)

#### Chart
```
SELECT 
    t, 
    groupArray((Carrier, c)) AS groupArr
FROM 
(
    SELECT 
        (intDiv(toUInt32(ArrTime), 60) * 60) * 1000 AS t, 
        Carrier, 
        count(*) AS c
    FROM ontime 
    ANY INNER JOIN ontime USING (Carrier)
    GROUP BY 
        t, 
        Carrier
    ORDER BY 
        t ASC, 
        Carrier ASC
) 
GROUP BY t
ORDER BY t ASC
```

#### Table
```
SELECT
    rand() Time, /* fake timestamp value */
    Carrier,
    sum(ArrDelayMinutes>30) as flights_delayed
FROM ontime
GROUP BY
    Carrier
```

#### Pie
```
SELECT
    1, /* fake timestamp value */
    groupArray((Carrier,  Reqs))
FROM
(
    SELECT
        Carrier,
        sum(ArrDelayMinutes) AS Reqs
    FROM ontime
    GROUP BY Carrier
    ORDER BY Reqs desc
    LIMIT 5
)
```