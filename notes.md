### LIMITE OFFSET: only take 5 results, starting from 4th 
```Swift
LIMIT 5 OFFSET 3
```
### Get first 3 letters 
```Swift
SUBSTRING(Name,1,3)
```
### Basic functions 
```Swift
LOWER()  --> lower case
LENGTH() --> get the length of text 
```
### get "at least one character + % + first_name + _ + second_name + % + sth else"
```Swift
where attribute like BINARY CONCAT('%_\%%',first_name,'_',second_name, '%\%%');
```
```Swift
GROUP_CONCAT(t.country SEPARATOR ';')
```
### How to delete a row in the table: 
```Swift
DELETE FROM employee where id ='st'
COMMIT;

TRUNCATE TABLE employee;
```
### TRUNCATE vs ROUND: TRUNCATE remove fractional parts directly 
```Swift
TRUNCATE(number, decimals);
```
### anything related to date: Trace back to 7 days/formate/extract year 
```Swift
SELECT treat_date BETWEEN DATE_SUB(validate_date, INTERVAL 7 DAY) AND validate_date
# calculate the 2nd day log in number：
select count(a.id) from t
join (select id, min(date) from t group by id) b 
on a.id = b.id and a.date=date_add(b.1st_date, interval 1 day)
# formate date 
SELECT DATE_FORMAT('31-01-2021','%d-%m-%Y') as data_value
# extract year 
where extract(year from transaction_date) = 2022)
```
### Extract/combine text
```Swift
SELECT SUBSTRING(full_name, instr(full_name, ;;,1,1)-1) as first_name

GROUP_CONCAT( DISTINCT product order by product ASC separator ',' ) as products
```
### Calculate Moving Avg:
```Swift
AVG(volume) OVER (ORDER BY market_date DESC 
RANGE BETWEEN '7 DAYS' PRECEDING AND '1 DAY' PROCEDING) as daily_avg
# from today to previous 2 rows: 
AVG(price) OVER (ORDER BY date ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) 

round(avg(tweet_count) over (partition by user_id order by tweet_date ROWS BETWEEN 2 PRECEDING AND CURRENT ROW),2) rolling_avg_3d
```
### Calculate the accumulative sum
```Swift
Way 1: windows functions
Ways 2: self join>> join t2 on t1.date >= t2.date 
```
### Find the difference between 2 days: 
```Swift
WHERE t2.date = DATE_ADD(t1.date, INTERVAL 1 DAY) 

windows function: (volume - LAG(volume) OVER (ORDER BY trade_date))
```
### LAG vs LEAD: 
LAG(number,1) over () >> 取之后的一个数
LEAD(number,1) over () >> 取前一个数
### Join vs Where 
在join里面on加条件和where加条件的区别： 顺序 on > where 
如果想显示0要用join的条件，因为where会把不符合的条件移除
### self join hard example: 
```Swift
select r1.id, visit_date, people 
from result r1, result r2, result r3
where r1.people > 100 and r1.people > 100 and r1.people > 100
and ((r1.id+1 = r2.id and r2.id+1 = r3.id) or (r1.id+1 = r2.id and r2.id+1 = r3.id) or (r1.id+1 = r2.id and r2.id+1 = r3.id))
group by 1,2,3
```
### Text extraction 
```Swift
where phone_number REGEXP '^1-[0-9]{3}-[0-9]{3}-[0-9]{4}$'
or phone_number REGEXP '^\\(1\\)[0-9]{3}-[0-9]{3}-[0-9]{4}$'
```
