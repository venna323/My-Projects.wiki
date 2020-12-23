### New Users
<details>
<summary>
Month
</summary>
<i>Measuring new users between hardcoded dates:
Outputs User Pseudo ID's
</i>

Code:
<pre>
SELECT
  DISTINCT user_pseudo_id
FROM
  `map-project-refactor.analytics_174510887.events*`
WHERE
  event_name='first_open'
  AND event_date>='20201001'
  AND event_date<='20201031'

</pre> 
</details>

### Churned users

<details>
<summary>
Hardcoded dates for month
</summary>
<i>Measuring churned users between hardcoded dates:
Outputs Pseudo ID's
</i>


Code: 
<pre>
WITH Activ_x AS (select  
                   distinct user_pseudo_id
               from 
                   `map-project-refactor.analytics_174510887.events_*` temp1
               where event_name='user_engagement' 
               and event_date BETWEEN '20200901' and '20200930' 
               and temp1.user_pseudo_id in (select 
                                                      distinct user_pseudo_id 
                                                from 
                                                     `map-project-refactor.analytics_174510887.events_*` temp2 
                                                where temp1.user_pseudo_id=temp2.user_pseudo_id and 
                                                event_name='first_open'
                                                and event_date BETWEEN '20200901' and '20200930'  )),  
  
Inactiv_x1 AS (SELECT
                       DISTINCT user_pseudo_id
                 FROM
                     `map-project-refactor.analytics_174510887.events_*` tmp1
                 WHERE
                     event_name <> 'user_engagement'
                     AND event_date BETWEEN '20201001' AND '20201031' and tmp1.user_pseudo_id not in(select user_pseudo_id
                     from  `map-project-refactor.analytics_174510887.events_*` tmp2
                     where tmp1.user_pseudo_id=tmp2.user_pseudo_id and 
                     event_name='user_engagement' and event_date BETWEEN '20201001' AND '20201031'))
SELECT
     DISTINCT activ_x.user_pseudo_id
FROM activ_x
WHERE activ_x.user_pseudo_id  IN (SELECT
                                          inactiv_x1.user_pseudo_id
                                     FROM inactiv_x1)

</pre> 
</details>

<details>
<summary>
Rolling 30 days 
</summary>
<i>Measuring churned users between Rolling days:
Outputs Pseudo ID's
</i>

Code: 
<pre>
WITH Activ_x AS (select  
                   distinct user_pseudo_id
               from 
                   `map-project-refactor.analytics_174510887.events_*` temp1
               where event_name='user_engagement' 
               and PARSE_DATE("%Y%m%d",event_date) between DATE_ADD(CURRENT_DATE(), INTERVAL -60 DAY)  and DATE_ADD(CURRENT_DATE(), INTERVAL -31 DAY)          
               and temp1.user_pseudo_id in (select 
                                                      distinct user_pseudo_id 
                                                from 
                                                     `map-project-refactor.analytics_174510887.events_*` temp2 
                                                where temp1.user_pseudo_id=temp2.user_pseudo_id and 
                                                event_name='first_open'
                                                and PARSE_DATE("%Y%m%d",event_date) between DATE_ADD(CURRENT_DATE(), INTERVAL -60 DAY)  and DATE_ADD(CURRENT_DATE(), INTERVAL -31 DAY)      )),  
  
Inactiv_x1 AS (SELECT
                       DISTINCT user_pseudo_id
                 FROM
                     `map-project-refactor.analytics_174510887.events_*` tmp1
                 WHERE
                     event_name <> 'user_engagement'
                     AND PARSE_DATE("%Y%m%d",event_date) >= DATE_ADD(CURRENT_DATE(), INTERVAL -30 DAY) 
                     and tmp1.user_pseudo_id not in(select user_pseudo_id  
                     from  `map-project-refactor.analytics_174510887.events_*` tmp2
                     where tmp1.user_pseudo_id=tmp2.user_pseudo_id and 
                     event_name='user_engagement' and PARSE_DATE("%Y%m%d",event_date) >= DATE_ADD(CURRENT_DATE(), INTERVAL -30 DAY) ))
SELECT
     DISTINCT activ_x.user_pseudo_id
FROM activ_x
WHERE activ_x.user_pseudo_id  IN (SELECT
                                          inactiv_x1.user_pseudo_id
                                     FROM inactiv_x1)
</pre> 
</details>

### Resurrected users
<details>
<summary>
Month
</summary>
<i>Measuring resurrected users:
Outputs User pseudo ID's for users in a month</i>


Code:
<pre>

SELECT distinct user_pseudo_id
                              FROM 
                                  `map-project-refactor.analytics_174510887.events_*` 
                              where event_name ='user_engagement' and event_date between '20200801' and '20200831' and  user_pseudo_id in(SELECT distinct user_pseudo_id
                              FROM 
                                  `map-project-refactor.analytics_174510887.events_*` 
                              where event_name ='first_open' and event_date between '20200801' and '20200831') 
                                
                              
and user_pseudo_id in( SELECT 
 user_pseudo_id
FROM 
     `map-project-refactor.analytics_174510887.events_*` temp1
WHERE  event_name<>'user_engagement'
        and event_date between '20200901' and '20200930' and not exists( SELECT 
 user_pseudo_id
FROM 
     `map-project-refactor.analytics_174510887.events_*` temp2
WHERE  temp1.user_pseudo_id=temp2.user_pseudo_id and  event_name='user_engagement'
        and event_date between '20200901' and '20200930')     
 
and user_pseudo_id in(SELECT 
user_pseudo_id
FROM 
     `map-project-refactor.analytics_174510887.events_*` 
WHERE  event_name='user_engagement'
        and event_date between '20201001' and '20201031' )    )   
 
</pre>

</details>  

<details>
<summary>
Rolling days
</summary>
<i>Measuring resurrected users:
Outputs User pseudo ID's for users in a rolling days</i>

Code:
<pre>
SELECT distinct user_pseudo_id
                              FROM 
                                  `map-project-refactor.analytics_174510887.events_*` 
                              where event_name ='user_engagement' and PARSE_DATE("%Y%m%d",event_date) between  DATE_ADD(CURRENT_DATE(), INTERVAL -90 DAY)  and DATE_ADD(CURRENT_DATE(), INTERVAL -61 DAY) and  user_pseudo_id in(SELECT distinct user_pseudo_id
                              FROM 
                                  `map-project-refactor.analytics_174510887.events_*` 
                              where event_name ='first_open' and PARSE_DATE("%Y%m%d",event_date) between  DATE_ADD(CURRENT_DATE(), INTERVAL -90 DAY)  and DATE_ADD(CURRENT_DATE(), INTERVAL -61 DAY)) 
                                
                              
and user_pseudo_id in( SELECT 
 user_pseudo_id
FROM 
     `map-project-refactor.analytics_174510887.events_*` temp1
WHERE  event_name<>'user_engagement'
        and PARSE_DATE("%Y%m%d",event_date) between DATE_ADD(CURRENT_DATE(), INTERVAL -60 DAY)  and DATE_ADD(CURRENT_DATE(), INTERVAL -31 DAY) and not exists( SELECT 
 user_pseudo_id
FROM 
     `map-project-refactor.analytics_174510887.events_*` temp2
WHERE  temp1.user_pseudo_id=temp2.user_pseudo_id and  event_name='user_engagement'
        and PARSE_DATE("%Y%m%d",event_date) between DATE_ADD(CURRENT_DATE(), INTERVAL -60 DAY)  and DATE_ADD(CURRENT_DATE(), INTERVAL -31 DAY) )     
 
and user_pseudo_id in(SELECT 
user_pseudo_id
FROM 
     `map-project-refactor.analytics_174510887.events_*` 
WHERE  event_name='user_engagement'
        and  PARSE_DATE("%Y%m%d",event_date) >= DATE_ADD(CURRENT_DATE(), INTERVAL -30 DAY)  ))  
        

</pre>

</details>  

### Quick Ratio: New User, Churned, Resurrected 
<details>
<summary>
Monthly
</summary>

<i>Dashboard: Quick ratio link: **file:///C:/Users/Venee/OneDrive/DashBoards/Task_5__Quick_Ratio(Automated).pdf)**</i>

Code:

<pre>

select id,Month_Year_Actual,
case when Month_Year_Actual=Month_Year then 0 else NewUser end NewUser, 
case when Month_Year_Actual=Month_Year then 0 else Churned end Churned,
case when Month_Year_Actual=Month_Year then 0 else Resurcted end Resurcted,case when Month_Year_Actual=Month_Year then 0 else QuickRatio end QuickRatio from
(select id,Month_Year_Actual,NewUser,Churned,Resurcted,round((-(NewUser+resurcted)/Churned), 2) as QuickRatio from (select id,Month_Year_Actual,NewUser,	
lag(Churned,1) over (order by ID) Churned,
lag(resurcted,2) over (order by ID) resurcted from(

select Row_Number() over() id,tmp.*

from (with churned as (select Month_Year_Actual,A_date,Month_Year_A,NewUser,user  from
(select Month_Year_Actual,A_date,Month_Year_A,NewUser,Churned as user  from(
WITH Activ_x AS (select distinct user_pseudo_id , 
                
                 extract(year from DATE_ADD(PARSE_DATE("%Y%m%d",event_date), INTERVAL 1 MONTH)) * 100 + extract(month from DATE_ADD(PARSE_DATE("%Y%m%d",event_date), INTERVAL 1 MONTH)) as A_date,
                  CONCAT(format_date('%B ',DATE_ADD(PARSE_DATE("%Y%m%d",event_date), INTERVAL 1 MONTH)),EXTRACT(YEAR FROM DATE_ADD(PARSE_DATE("%Y%m%d",event_date), INTERVAL 1 MONTH))) as Month_Year_A,
                  extract(year from PARSE_DATE("%Y%m%d",event_date)) * 100 + extract(month from PARSE_DATE("%Y%m%d",event_date)) as Actual_date,
                   CONCAT(format_date('%B ',PARSE_DATE("%Y%m%d",event_date)),EXTRACT(YEAR FROM PARSE_DATE("%Y%m%d",event_date))) as Month_Year_Actual
                 
               from 
                   `map-project-refactor.analytics_174510887.events_*` temp1
               where event_name='user_engagement' 
               and temp1.user_pseudo_id  in (select 
                                                      temp2.user_pseudo_id
                                                from 
                                                     `map-project-refactor.analytics_174510887.events_*` temp2 
                                                where temp1.user_pseudo_id=temp2.user_pseudo_id and 
                                                 substring(temp1.event_date,1,6)=substring(temp2.event_date,1,6)
                                              and  event_name='first_open' 
                                               )  order by A_date
                 ),  
Inactiv_x1 AS (SELECT
                       user_pseudo_id ,
     (extract(year from PARSE_DATE("%Y%m%d",event_date)) * 100 + extract(month from PARSE_DATE("%Y%m%d",event_date))) as I_date
                 FROM
                     `map-project-refactor.analytics_174510887.events_*` tmp1
                 WHERE
                     event_name <> 'user_engagement'  and event_date >= '20190701'
                     and tmp1.user_pseudo_id not in 
                     (select tmp2.user_pseudo_id  
                     from  `map-project-refactor.analytics_174510887.events_*` tmp2
                     where tmp1.user_pseudo_id=tmp2.user_pseudo_id and substring(tmp1.event_date,1,6)=substring(tmp2.event_date,1,6)
                     and  event_name='user_engagement' and event_date >= '20190701' 
                       )     )

SELECT  Month_Year_Actual,A_date,Month_Year_A,activ_x.user_pseudo_id NewUser,
( case when A_date=I_date and Activ_x.user_pseudo_id=Inactiv_x1.user_pseudo_id then Inactiv_x1.user_pseudo_id end) Churned,
FROM Activ_x
left join Inactiv_x1 on Activ_x.user_pseudo_id=Inactiv_x1.user_pseudo_id and A_date=I_date
order by 1))),

resurcted as   (select distinct user_pseudo_id , 
                                 extract(year from DATE_SUB(PARSE_DATE("%Y%m%d",event_date), INTERVAL 1 MONTH)) * 100 + extract(month from DATE_SUB(PARSE_DATE("%Y%m%d",event_date), INTERVAL 1 MONTH)) as R_date
               from 
                   `map-project-refactor.analytics_174510887.events_*` temp1
               where event_name = 'user_engagement' and event_date >= '20190801')
               
         SELECT  Month_Year_Actual,A_date,count(distinct churned.NewUser)NewUser,-count(distinct churned.User) churned,
count( distinct case when A_date=R_date and churned.User=resurcted.user_pseudo_id then resurcted.user_pseudo_id end) resurcted

FROM churned
left join resurcted on churned.NewUser=resurcted.user_pseudo_id  
group by 1,2
order by A_date ) tmp) order by id)
)

left join (select CONCAT(format_date('%B ',current_date()),EXTRACT(YEAR FROM current_date())) as Month_Year) on Month_Year_Actual=Month_Year
ORDER BY ID

</pre>

</details>
     

<details>
<summary>
Weekly
</summary>

<i>Dashboard: Quick ratio link: **file:///C:/Users/Venee/OneDrive/DashBoards/Task_5__Quick_Ratio(Automated).pdf)**</i>

Code:

<pre>

select ID,WeekNum,Year,
concat(WeekNum ,' ' ,Year) as week_year,
CASE WHEN WeekNum=WeekN AND YearN=Year THEN 0 ELSE NewUser END NewUser,
CASE WHEN WeekNum=WeekN AND YearN=Year THEN 0 ELSE Churned END Churned,
CASE WHEN WeekNum=WeekN AND YearN=Year THEN 0 ELSE resurcted END resurcted,
CASE WHEN WeekNum=WeekN AND YearN=Year THEN 0 ELSE QuickRatio END QuickRatio FROM
(select ID,WeekNum,Year,NewUser,Churned,resurcted,round((-(NewUser+ resurcted)*(case when churned =0 then 0 else 1 end)/(case when churned =0 then 1 else churned end)),2) as QuickRatio from (select ID,	N_week_Number_Actual WeekNum,	N_Month_Year Year,	NewUser,	
lag(Churned,1) over (order by ID) Churned,
lag(resurcted,2) over (order by ID) resurcted
from  (SELECT ROW_NUMBER() OVER() ID,tmp.* from(with churned as(select N_week_Number_Actual,N_week_Number,N_Month_Year,NewUser,Churned as User from (
WITH Activ_x AS (select distinct user_pseudo_id ,
                 CONCAT('WEEK ',EXTRACT(WEEK FROM PARSE_DATE("%Y%m%d",event_date))+1) AS N_week_Number,
                 CONCAT('WEEK ',EXTRACT(WEEK FROM PARSE_DATE("%Y%m%d",event_date))) AS N_week_Number_Actual,
                 EXTRACT(YEAR FROM PARSE_DATE("%Y%m%d",event_date)) as N_Month_Year,
               from  `map-project-refactor.analytics_174510887.events_*` temp1
               where event_name='user_engagement' 
               and temp1.user_pseudo_id  in (select  temp2.user_pseudo_id
                                                from  `map-project-refactor.analytics_174510887.events_*` temp2 
                                                where temp1.user_pseudo_id=temp2.user_pseudo_id and                
 CONCAT('WEEK ',EXTRACT(WEEK FROM PARSE_DATE("%Y%m%d",temp2.event_date)))=CONCAT('WEEK ',EXTRACT(WEEK FROM PARSE_DATE("%Y%m%d",temp1.event_date)))and EXTRACT(YEAR FROM PARSE_DATE("%Y%m%d",temp2.event_date))=
EXTRACT(YEAR FROM PARSE_DATE("%Y%m%d",temp1.event_date)) and  event_name='first_open')  order by N_Month_Year,cast (SUBSTR(N_week_Number, 5, LENGTH(N_week_Number)) AS int64)
                 ),  
Inactiv_x1 AS (SELECT user_pseudo_id ,
     CONCAT('WEEK ',EXTRACT(WEEK FROM PARSE_DATE("%Y%m%d",event_date))) AS C_week_Number,
                          EXTRACT(YEAR FROM PARSE_DATE("%Y%m%d",event_date)) as C_Month_Year
                 FROM `map-project-refactor.analytics_174510887.events_*` temp1
                 WHERE event_name <> 'user_engagement'  and event_date >= '20190609'
                     and temp1.user_pseudo_id not in 
                     (select temp2.user_pseudo_id  
                     from  `map-project-refactor.analytics_174510887.events_*` temp2
                     where temp1.user_pseudo_id=temp2.user_pseudo_id 
                     and  event_name='user_engagement' and event_date >= '20190609' and
                     CONCAT('WEEK ',EXTRACT(WEEK FROM PARSE_DATE("%Y%m%d",temp2.event_date)))=CONCAT('WEEK ',EXTRACT(WEEK FROM PARSE_DATE("%Y%m%d",temp1.event_date)))
and EXTRACT(YEAR FROM PARSE_DATE("%Y%m%d",temp2.event_date))=
EXTRACT(YEAR FROM PARSE_DATE("%Y%m%d",temp1.event_date))
                       )order by C_Month_Year,cast (SUBSTR(C_week_Number, 5, LENGTH(C_week_Number)) AS int64))

SELECT  N_week_Number_Actual,N_week_Number,N_Month_Year,activ_x.user_pseudo_id NewUser,
(case when N_week_Number=C_week_Number and N_Month_Year=C_Month_Year and Inactiv_x1.user_pseudo_id=Activ_x.user_pseudo_id then Inactiv_x1.user_pseudo_id end) Churned
FROM Activ_x
left join Inactiv_x1 on Activ_x.user_pseudo_id=Inactiv_x1.user_pseudo_id and N_week_Number=C_week_Number and N_Month_Year=C_Month_Year
order by N_Month_Year,cast (SUBSTR(N_week_Number, 5, LENGTH(N_week_Number)) AS int64))),

resurcted as   (select distinct user_pseudo_id , 
                                 CONCAT('WEEK ',EXTRACT(WEEK FROM PARSE_DATE("%Y%m%d",event_date))-1) AS R_week_Number,
                          EXTRACT(YEAR FROM PARSE_DATE("%Y%m%d",event_date)) as R_Month_Year
               from  `map-project-refactor.analytics_174510887.events_*` temp1
               where event_name in('user_engagement') and event_date >= '20190616')  
			   
			              
      SELECT  N_week_Number_Actual,N_Month_Year,count(distinct NewUser) NewUser,-count(distinct Churned.User) Churned,
count(distinct case when N_week_Number=R_week_Number and N_Month_Year=R_Month_Year and churned.User=resurcted.user_pseudo_id then resurcted.user_pseudo_id end) resurcted

FROM churned
left join resurcted on NewUser=resurcted.user_pseudo_id 
group by 1,2
order by N_Month_Year,cast (SUBSTR(N_week_Number_Actual, 5, LENGTH(N_week_Number_Actual)) AS int64))tmp)
order by id))
left join (select CONCAT('WEEK ',EXTRACT(WEEK FROM current_date())) as WeekN,Extract(Year from current_date()) as YearN) on WeekNum=WeekN AND YearN=Year
ORDER BY ID

</pre>

</details>

### Retained users
<details>
<summary>
Month
</summary>
<i>Measuring retained users by monthly basis:
Outputs User Pseudo ID's
</i>


Code:
<pre>
with Active_X as (select  
                   distinct user_pseudo_id
               from 
                   `map-project-refactor.analytics_174510887.events_*` temp1
               where event_name='user_engagement' 
               and PARSE_DATE("%Y%m%d",event_date) between '2020-09-01' and '2020-09-30' /*x month dates'*/
               and temp1.user_pseudo_id in (select 
                                                      distinct user_pseudo_id 
                                                from 
                                                     `map-project-refactor.analytics_174510887.events_*` temp2 
                                                where temp1.user_pseudo_id=temp2.user_pseudo_id and 
                                                event_name='first_open'
                                                and PARSE_DATE("%Y%m%d",event_date) between '2020-09-01' and '2020-09-30' )),/*x month dates'*/

Active_X1 as (select
                 distinct user_pseudo_id
           from 
                `map-project-refactor.analytics_174510887.events_*` 
           where event_name='user_engagement' 
                 and PARSE_DATE("%Y%m%d",event_date) between '2020-10-01' and '2020-10-31'  )  /*x+1 month dates' */
                 /*x+1 month dates'*/

select
      Active_X.user_pseudo_id as Retained
from 
    Active_X
where Active_X.user_pseudo_id in (select
                                     Active_X1.user_pseudo_id from Active_X1)

</pre> 
</details>

<details>
<summary>
Week
</summary>

<i>Measuring retained users by weekly basis:
Outputs User Pseudo ID's
</i>


Code:
<pre>
with Active_X as (select  
                   distinct user_pseudo_id
               from 
                   `map-project-refactor.analytics_174510887.events_*` temp1
               where event_name='user_engagement' 
               and PARSE_DATE("%Y%m%d",event_date) between '2020-10-25' and '2020-10-31' /*x week dates'*/
               and temp1.user_pseudo_id in (select 
                                                      distinct user_pseudo_id 
                                                from 
                                                     `map-project-refactor.analytics_174510887.events_*` temp2 
                                                where temp1.user_pseudo_id=temp2.user_pseudo_id and 
                                                event_name='first_open'
                                                and PARSE_DATE("%Y%m%d",event_date) between '2020-10-25' and '2020-10-31' )),/*x week dates'*/

Active_X1 as (select
                 distinct user_pseudo_id
           from 
                `map-project-refactor.analytics_174510887.events_*` 
           where event_name='user_engagement' 
                 and PARSE_DATE("%Y%m%d",event_date) between '2020-11-01' and '2020-11-07'  )  /*x+1 week dates' */
                 /*x+1 month dates'*/

select
      Active_X.user_pseudo_id as Retained
from 
    Active_X
where Active_X.user_pseudo_id in (select
                                     Active_X1.user_pseudo_id from Active_X1)

</pre> 
</details>



<details>
<summary>
Day
</summary>

<i>Measuring retained users by daily basis:
Outputs User Pseudo ID's
</i>


Code:
<pre>
with Active_X as (select  
                   distinct user_pseudo_id
               from 
                   `map-project-refactor.analytics_174510887.events_*` temp1
               where event_name='user_engagement' 
               and PARSE_DATE("%Y%m%d",event_date)  = '2020-11-11'  /*x month dates'*/
               and temp1.user_pseudo_id in (select 
                                                      distinct user_pseudo_id 
                                                from 
                                                     `map-project-refactor.analytics_174510887.events_*` temp2 
                                                where temp1.user_pseudo_id=temp2.user_pseudo_id and 
                                                event_name='first_open'
                                                and PARSE_DATE("%Y%m%d",event_date)  = '2020-11-11'  )),/*x month dates'*/

Active_X1 as (select
                 distinct user_pseudo_id
           from 
                `map-project-refactor.analytics_174510887.events_*` 
           where event_name='user_engagement' 
                 and PARSE_DATE("%Y%m%d",event_date) = '2020-11-12'  )  /*x+1 month dates' */
                 /*x+1 month dates'*/

select
      Active_X.user_pseudo_id as Retained
from 
    Active_X
where Active_X.user_pseudo_id in (select
                                     Active_X1.user_pseudo_id from Active_X1)


</pre> 
</details>


     