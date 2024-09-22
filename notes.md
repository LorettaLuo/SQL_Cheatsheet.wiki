## Date
1. Time range: Trace back to 7 days
`SELECT treat_date BETWEEN DATE_SUB(validate_date, INTERVAL 7 DAY) AND validate_date`
```Swift
> example: calculate the 2nd day log in number：
select count(a.id) from t
join (select id, min(date) from t group by id) b 
on a.id = b.id and a.date=date_add(b.1st_date, interval 1 day)
```
> Typical example: 不同的汇率在规定的有效时间内，计算net sales
https://www.youtube.com/watch?v=iqfSmy7Jhr8&list=PLt_np4tyN7RO9XgsyKhr5YOXK8LA7X85-&index=22 
2. Format date 
* `SELECT DATE_FORMAT('31-01-2021','%d-%m-%Y') as data_value`
* `SELECT CAST(time_stamp as Date)` --- convert the timestamp to only date 
* `SELECT extract(year from transaction_date) = 2022)`
* `SELECT Weekday(CURDATE())` >> get day of the week 
* `to_char(visit_date,'Day')` >> get day of the week (Monday/Tuesday/Wednesday...)
* `yesterday + INTERVAL '1 day' = today`
* `SELECT TIMESTAMPDIFF(SECOND,'2009-05-18','2009-07-29') from post_statistics`
3. Find the difference between 2 days: 
* `WHERE t2.date = DATE_ADD(t1.date, INTERVAL 1 DAY) `
* windows function: `(volume - LAG(volume) OVER (ORDER BY trade_date))`
> Example: find previous 7 days & not include most recent day
```Swift
where event_date < (SELECT MAX(event_date) FROM Events)
	AND event_date >= (SELECT DATE_SUB((SELECT MAX(event_date) FROM Events), INTERVAL 7 DAY))
```
> Alternative way: 
```Swift:
SELECT name, event_date
FROM Events, (SELECT MAX(event_date) AS max_event_date FROM Events) AS max_event
WHERE event_date < max_event.max_event_date
AND event_date >= DATE_SUB(max_event.max_event_date, INTERVAL 7 DAY)
ORDER BY event_date DESC;
```
4. Calculate Moving Avg:
```Swift
# 7 day rolling average for each artist
AVG(daily_listens) OVER (
  PARTITION BY artist_id 
  ORDER BY listen_date 
  RANGE BETWEEN INTERVAL '6 days' PRECEDING AND CURRENT ROW
) AS rolling_avg_listens
```
```Swift
AVG(volume) OVER (ORDER BY market_date DESC 
RANGE BETWEEN '7 DAYS' PRECEDING AND '1 DAY' PROCEDING) as daily_avg
```
5. Get avg from today to previous 2 rows: 
* `AVG(price) OVER (ORDER BY date ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) `
* `round(avg(tweet_count) over (partition by user_id order by tweet_date ROWS BETWEEN 2 PRECEDING AND CURRENT ROW),2) rolling_avg_3d`

## Text
1. get "at least one character + % + first_name + _ + second_name + % + sth else"
* `where attribute like BINARY CONCAT('%_\%%',first_name,'_',second_name, '%\%%')`
2. combine columns using ; 根据group来组合
* `GROUP_CONCAT(t.country SEPARATOR ';')`
3. Extract text:
* `SELECT SUBSTRING(full_name, instr(full_name, ;;,1,1)-1) as first_name`
4. Combine text: 
* `GROUP_CONCAT( DISTINCT product order by product ASC separator ',' ) as products`
5. 辨别一定pattern的text
```Swift
where phone_number REGEXP '^1-[0-9]{3}-[0-9]{3}-[0-9]{4}$'
or phone_number REGEXP '^\\(1\\)[0-9]{3}-[0-9]{3}-[0-9]{4}$'
```

## JOIN
1. 在join里面on加条件和where加条件的区别： 顺序 on > where <br>
如果想显示0要用join的条件，因为where会把不符合的条件移除 
2. Calculate the accumulative sum
* Way 1: windows functions
* Ways 2: self join>> join t2 on t1.date >= t2.date 
> Example
```Swift
select r1.id, visit_date, people 
from result r1, result r2, result r3
where r1.people > 100 and r1.people > 100 and r1.people > 100
and ((r1.id+1 = r2.id and r2.id+1 = r3.id) or (r1.id+1 = r2.id and r2.id+1 = r3.id) or (r1.id+1 = r2.id and r2.id+1 = r3.id))
group by 1,2,3
```

## Limitation
1. only take 5 results, starting from 4th 
`LIMIT 5 OFFSET 3`
2. Get first 3 letters 
`SUBSTRING(Name,1,3)` 
3. 取之后的一个数
`LAG(number,1) over ()`
4. 取前一个数
`LEAD(number,1) over ()`

## Others
### Basic functions 
1. lower case: 
`LOWER()`
2. length: 
`LENGTH()`
3. delete a row in the table: 
`DELETE FROM employee where id ='st'`
`COMMIT;`
* OR
`TRUNCATE TABLE employee;`
4. TRUNCATE vs ROUND: TRUNCATE remove fractional parts directly:
`TRUNCATE(number, decimals)`

## Recursive table 
```Swift
WITH RECURSIVE alarm_dates AS (
    -- Base case: Start with the input date and its year
    SELECT input_date AS alarm_date, EXTRACT(YEAR FROM input_date) AS alarm_year
    FROM userInput
    UNION ALL
    -- Recursive case: Add 7 days to the previous alarm_date
    SELECT alarm_date + INTERVAL 7 DAY, alarm_year
    FROM alarm_dates
    WHERE alarm_date + INTERVAL 7 DAY < CONCAT(alarm_year, '-12-31 23:59:59')
)
SELECT alarm_date
FROM alarm_dates
ORDER BY alarm_date ASC;
```
1. example1: https://app.codesignal.com/arcade/db/time-river-revisited/G9zoZjTzk6JpJGFbd
2. example2: https://www.youtube.com/watch?v=GehlfkaOIXo&list=PLt_np4tyN7RO9XgsyKhr5YOXK8LA7X85-&index=39
## Pivot
example: https://www.youtube.com/watch?v=rb7jZGqCgwk&list=PLt_np4tyN7RO9XgsyKhr5YOXK8LA7X85-&index=19

## Python：
1. 每行少一个单词：
https://www.youtube.com/watch?v=WJVBwoX2tVQ&list=PLt_np4tyN7RO9XgsyKhr5YOXK8LA7X85-&index=33


SQL:

1.) Aggregation (sum vs. count, avg, etc....)

2.) How would Select data from table A that is not in table B (they are looking for NOT EXISTS or a LEFT JOIN scenario here)

3.) Union vs. Union all

4.) Difference in JOINS (usually a real world example is asked here such as "You have a customers table and order table. What JOIN would you use to find all customers that had orders?"

5.) Date manipulation (this is tricky, because each of these companies have asked varying levels of complexity. One question was asked "how to get the previous 6 months worth of data", another asked "How would you convert a DATETIME field to just DATE"

6.) Inserting data into an already created table

7.) Case statements (the questions were always a bit ambiguous here, but I was asked a case statement question in each interview)

8.) Subquery or CTE related questions. They cared less about the answer, but more about how these are actually used

9.) How to identify duplicates in a table? What about multiple tables?

10.) Difference between WHERE and HAVING.

11.) Windows Functions (LAG / LEAD here).

BONUS QUESTIONS (this is a good way to stand out as a Data Analyst): How would you improve query performance / what would you do if a query is running slow? How would you improve Data Quality in this scenario?



