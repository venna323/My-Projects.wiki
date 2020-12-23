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
